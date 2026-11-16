# Flujo de reservas

El caso de uso principal del sistema, explicado de punta a punta: desde que el usuario
entra hasta que la reserva queda guardada en PostgreSQL.

---

## Resumen en una imagen

```
 Usuario                Frontend (JS)                 API (Spring)              PostgreSQL
 ───────                ─────────────                 ────────────              ──────────
 1. Abre reservar.html
        ────────────►  2. GET /api/habitaciones
                              ─────────────────────►  findAll()
                                                            ───────────────────►  SELECT * FROM habitaciones
                              ◄─────────────────────  JSON[]
        ◄───────────  3. Pinta el catálogo y el resumen
                       (imagen, precio, total = noches × precio)

 4. Elige fechas
        ────────────►  5. Valida en cliente
                           · check-in ≥ hoy
                           · check-out > check-in
                           · campos obligatorios
                        Calcula el total en pantalla

 6. Pulsa "Confirmar Reserva"
        ────────────►  7. ¿Hay sesión?
                           SÍ  → usa usuario.id
                           NO  → GET /api/usuarios/email/{email}
                                 └─ 404 → POST /api/usuarios (lo crea)
                              ─────────────────────►  findByEmail() / save()
        ◄───────────  8. alert("Reserva confirmada…")

 9. Redirige a perfil.html (si había sesión)
        ────────────► 10. GET /api/usuarios/{id}
                        GET /api/reservas/usuario/{id}
                              ─────────────────────►  findByUsuarioId()
                                                            ───────────────────►  SELECT … WHERE usuario_id = ?
```

---

## Paso a paso

### 1. Carga del catálogo

`reservas.js` llama a `GET /api/habitaciones` y filtra las que tengan
`disponible !== false`. Con cada habitación arma un catálogo indexado por `tipo`:

```javascript
catalogo[h.tipo] = {
    id: h.id,
    nombre: nombreDesdeTipo(h.tipo),          // "suite-presidencial" → "Suite Presidencial"
    precio: Number(h.precio),
    imagen: `img/habitaciones/${h.tipo}.jpg`
};
```

La habitación a mostrar se elige con `?habitacion={tipo}` en la URL. Si no se indica, se
usa la primera del catálogo. **Si no hay ninguna, el botón se deshabilita** con el texto
*"Sin disponibilidad"*.

### 2. Selección de fechas y cálculo del precio

| Regla | Dónde se aplica |
|---|---|
| Check-in no puede ser anterior a hoy | `min` del input + validación al enviar |
| Check-out mínimo = check-in + 1 día | Se recalcula en cada cambio de check-in |
| Cambiar el check-in limpia un check-out inválido | `addEventListener('change', ...)` |
| Total = noches × precio | `calcularNoches()` con `Math.ceil` |

```javascript
const total = noches * habitacion.precio;   // se muestra como "S/ 1,080.00"
```

### 3. Identificación del huésped

`obtenerOCrearUsuario(nombre, email, telefono)`:

| Situación | Acción |
|---|---|
| Hay sesión con `id` | Devuelve ese `id` sin llamar a la API |
| No hay sesión y el email ya existe | `GET /api/usuarios/email/{email}` → devuelve su `id` |
| No hay sesión y el email es nuevo | `POST /api/usuarios` con `password: telefono \|\| 'invitado'`, `rol: "CLIENTE"` |
| La creación responde `409` (carrera) | Reintenta `GET …/email/{email}` |

> Esto significa que **un usuario sin cuenta puede reservar**: el sistema lo da de alta en
> el momento. La contraseña usada es el teléfono (o `invitado` si no se indicó), lo cual es
> una práctica que solo se tolera en un ejercicio.

### 4. Creación de la reserva

```http
POST /api/reservas
Content-Type: application/json

{
  "usuario":    { "id": 7 },
  "habitacion": { "id": 1 },
  "fechaInicio": "2026-03-10",
  "fechaFin":    "2026-03-13",
  "estado": "CONFIRMADA"
}
```

En el backend, `ReservaController.crear()`:

1. `validarFechas(reserva)` → si falta una fecha o `fechaInicio >= fechaFin`, devuelve
   `400 Bad Request`.
2. `reservaRepository.save(reserva)` → Hibernate genera el `INSERT` con los FK
   `usuario_id` y `habitacion_id`.
3. `201 Created` con la reserva y su `id`.

### 5. Después de confirmar

| ¿Hay sesión? | Qué pasa |
|---|---|
| Sí | `window.location.href = 'perfil.html'` → el perfil carga el historial |
| No | Se limpia el formulario y se vuelve a precargar el huésped |

En ambos casos se muestra un `alert()` con habitación, fechas y total.

---

## Lo que ve el usuario en el perfil

`perfil.js` llama a `GET /api/reservas/usuario/{id}` y pinta una tarjeta por reserva:

- Imagen de la habitación (`img/habitaciones/{tipo}.jpg`)
- Nombre de la habitación y número
- Estado con color (`CONFIRMADA` / `CANCELADA` / `PENDIENTE`)
- Check-in, check-out y número de noches
- Total calculado: `precio × noches`

Las reservas se ordenan de más reciente a más antigua por `fechaInicio`.

---

## Verificación manual

Con el servidor en marcha y `demo@hotel.com` / `demo123`:

1. Abre http://localhost:8080/reservar.html
2. Comprueba que aparecen las 4 habitaciones con su precio.
3. Selecciona check-in mañana y check-out en 3 noches → el total debe ser
   `precio × 3`.
4. Confirma la reserva → `alert` de éxito y salto a `perfil.html`.
5. En pgAdmin:

   ```sql
   SELECT r.id, u.email, h.numero, h.precio,
          r.fecha_inicio, r.fecha_fin, r.estado,
          (r.fecha_fin - r.fecha_inicio) * h.precio AS total
   FROM reservas r
   JOIN usuarios u ON u.id = r.usuario_id
   JOIN habitaciones h ON h.id = r.habitacion_id
   ORDER BY r.id DESC;
   ```

6. Prueba los casos borde:
   - Check-out igual al check-in → debe rechazarse (`400` en la API).
   - Check-in ayer → el formulario lo marca en rojo.
   - Email ya registrado sin sesión → debe reutilizar el usuario existente (no crear otro).

---

## Comportamientos a tener en cuenta

- **No se bloquea la habitación:** `habitacion.disponible` sigue en `true` después de
  reservar, por lo que la misma habitación puede reservarse dos veces para las mismas
  fechas.
- **No hay número máximo de reservas** ni límite de fechas futuras.
- **El total no se guarda:** solo se guardan las fechas; el importe se recalcula en cada
  lectura a partir del precio vigente de la habitación. Si el precio cambia, el histórico
  cambia también.
- **`estado` se envía fijo en `CONFIRMADA`** desde el frontend; no hay flujo de
  aprobación ni cancelación en la interfaz.

---

**Anterior:** [Frontend](Frontend) · **Siguiente:** [CI y despliegue](CI-y-despliegue)
