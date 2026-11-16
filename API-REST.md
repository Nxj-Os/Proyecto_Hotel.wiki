# API REST

**Base URL:** `http://localhost:8080/api`

Todas las respuestas son JSON (`Content-Type: application/json`). Los tres controladores
están anotados con `@CrossOrigin` sin restricciones.

---

## Resumen de endpoints

### Usuarios — `/api/usuarios`

| Método | Ruta | Descripción | Éxito | Error |
|---|---|---|---|---|
| GET | `/api/usuarios` | Listar todos | `200` | — |
| GET | `/api/usuarios/{id}` | Buscar por id | `200` | `404` |
| GET | `/api/usuarios/email/{email}` | Buscar por email | `200` | `404` |
| POST | `/api/usuarios` | Crear usuario | `201` | `409` si el email ya existe |
| POST | `/api/usuarios/login` | Iniciar sesión | `200` | `401` si las credenciales no coinciden |
| PUT | `/api/usuarios/{id}` | Actualizar | `200` | `404` |
| DELETE | `/api/usuarios/{id}` | Eliminar | `204` | `404` |

### Habitaciones — `/api/habitaciones`

| Método | Ruta | Descripción | Éxito | Error |
|---|---|---|---|---|
| GET | `/api/habitaciones` | Listar todas | `200` | — |
| GET | `/api/habitaciones/disponibles` | Solo las disponibles | `200` | — |
| GET | `/api/habitaciones/{id}` | Buscar por id | `200` | `404` |
| POST | `/api/habitaciones` | Crear | `201` | — |
| PUT | `/api/habitaciones/{id}` | Actualizar | `200` | `404` |
| DELETE | `/api/habitaciones/{id}` | Eliminar | `204` | `404` |

### Reservas — `/api/reservas`

| Método | Ruta | Descripción | Éxito | Error |
|---|---|---|---|---|
| GET | `/api/reservas` | Listar todas | `200` | — |
| GET | `/api/reservas/{id}` | Buscar por id | `200` | `404` |
| GET | `/api/reservas/usuario/{usuarioId}` | Reservas de un usuario | `200` | — |
| POST | `/api/reservas` | Crear reserva | `201` | `400` si las fechas son inválidas |
| PUT | `/api/reservas/{id}` | Actualizar | `200` | `404`, `400` |
| DELETE | `/api/reservas/{id}` | Eliminar | `204` | `404` |

---

## Formato de error

Los controladores lanzan `ResponseStatusException` y Spring devuelve:

```json
{
  "timestamp": "2026-01-01T10:00:00.000+00:00",
  "status": 409,
  "error": "Conflict",
  "message": "El email ya está registrado",
  "path": "/api/usuarios"
}
```

El campo `message` es el texto que se pasa en el `ResponseStatusException` y es el que
puedes mostrar directamente al usuario.

---

## Ejemplos

### 1. Iniciar sesión

```bash
curl -X POST http://localhost:8080/api/usuarios/login \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@hotel.com","password":"demo123"}'
```

`200 OK`:

```json
{
  "id": 1,
  "nombre": "Usuario Demo",
  "email": "demo@hotel.com",
  "rol": "CLIENTE"
}
```

> Fíjate que **`password` no aparece** en la respuesta: `Usuario` lo marca como
> `WRITE_ONLY`.

`401 Unauthorized` si el email no existe o la contraseña no coincide
(`"message": "Credenciales inválidas"`).

### 2. Registrar usuario

```bash
curl -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Ana Torres","email":"ana@ejemplo.com","password":"secreta1","rol":"CLIENTE"}'
```

- `201 Created` → devuelve el usuario creado con su `id`.
- `409 Conflict` → el email ya está registrado.

### 3. Buscar usuario por email

```bash
curl http://localhost:8080/api/usuarios/email/demo%40hotel.com
```

`200` con el usuario, o `404 Not Found`. Recuerda codificar `@` como `%40`.

### 4. Listar habitaciones disponibles

```bash
curl http://localhost:8080/api/habitaciones/disponibles
```

```json
[
  { "id": 1, "numero": "101", "tipo": "suite-presidencial", "precio": 400.0, "disponible": true },
  { "id": 2, "numero": "102", "tipo": "habitacion-deluxe",  "precio": 250.0, "disponible": true }
]
```

### 5. Crear una reserva

```bash
curl -X POST http://localhost:8080/api/reservas \
  -H "Content-Type: application/json" \
  -d '{
    "usuario":    { "id": 1 },
    "habitacion": { "id": 1 },
    "fechaInicio": "2026-03-10",
    "fechaFin":    "2026-03-13",
    "estado": "CONFIRMADA"
  }'
```

- `201 Created` → devuelve la reserva con su `id`.
- `400 Bad Request` si falta alguna fecha o si `fechaInicio >= fechaFin`
  (`"message": "La fecha de inicio (check-in) debe ser anterior a la fecha de fin (check-out)."`).

> Solo se envían los `id` anidados (`"usuario": {"id": 1}`); JPA los resuelve al
> persistir. No hace necesario reconstruir el objeto completo.

### 6. Historial de reservas de un usuario

```bash
curl http://localhost:8080/api/reservas/usuario/1
```

Devuelve un arreglo (vacío `[]` si no hay reservas), **nunca** `404`, aunque el usuario no
exista.

### 7. Actualizar y eliminar

```bash
curl -X PUT http://localhost:8080/api/reservas/1 \
  -H "Content-Type: application/json" \
  -d '{"usuario":{"id":1},"habitacion":{"id":1},"fechaInicio":"2026-03-11","fechaFin":"2026-03-14","estado":"CANCELADA"}'

curl -X DELETE http://localhost:8080/api/reservas/1     # 204 No Content, sin cuerpo
```

---

## Notas de comportamiento

| Tema | Detalle |
|---|---|
| **Contraseñas** | Se reciben en texto plano y se guardan sin cifrar. Nunca se devuelven en las respuestas. |
| **`PUT` sin `id` en el body** | El `id` lo toma de la ruta (`usuario.setId(id)`), así que no es obligatorio enviarlo. |
| **`PUT` no valida unicidad** | `actualizar()` no comprueba si el nuevo email pertenece a otro usuario → puede fallar con un `500` por la restricción `unique`. |
| **`DELETE` en cascada** | No hay `cascade` ni `orphanRemoval`: borrar un usuario con reservas puede fallar por la FK `NOT NULL`. |
| **Sin paginación** | Todos los `GET` listados devuelven el conjunto completo. |
| **Sin autenticación** | Cualquier cliente puede leer, crear o borrar cualquier registro. |
| **IDs inexistentes** | `GET`, `PUT` y `DELETE` sobre un `id` que no existe devuelven `404` con el mensaje `"… no encontrado con id N"`. |

---

**Anterior:** [Modelo de datos](Modelo-de-datos) · **Siguiente:** [Frontend](Frontend)
