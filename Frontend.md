# Frontend

HTML + CSS + JavaScript **vanilla**, sin frameworks, sin bundler y sin `node_modules`. Se
sirve directamente desde Spring Boot.

---

## Páginas

| Archivo | Título | Scripts | Descripción |
|---|---|---|---|
| `index.html` | Hotel Eclipse - Tu Refugio de Elegancia | `session.js`, `principal.js` | Portada: hero, catálogo resumido, CTA |
| `habitaciones.html` | Nuestras Habitaciones - Hotel Eclipse | `session.js`, `principal.js` | Catálogo completo con precios |
| `reservar.html` | Reservar Habitación - Hotel Eclipse | `session.js`, `principal.js`, `reservas.js` | Formulario de reserva |
| `perfil.html` | Mi Perfil - Hotel Eclipse | `session.js`, `principal.js`, `perfil.js` | Datos del usuario + historial |
| `iniciar-sesion.html` | Iniciar Sesión - Eclipse Suites Hotel | `session.js`, `login.js` | Formulario de acceso |
| `registro.html` | Registrarse - Eclipse Suites Hotel | `session.js`, `registro.js` | Formulario de registro |

**`session.js` va siempre primero**: el resto de scripts dependen de `window.HotelSession`.

## Hojas de estilo

| Archivo | Uso |
|---|---|
| `reset.css` | Normalización base |
| `variables.css` | Variables CSS (colores, tipografías, espaciados) |
| `principal.css` | Estilos compartidos (nav, footer, tarjetas, hero) |
| `login.css` / `registro.css` | Formularios de acceso y registro |
| `reservas.css` | Formulario de reserva y resumen lateral |
| `perfil.css` | Tarjetas de reserva y datos del perfil |

## Imágenes

- `img/logo.webp` — logo del hotel.
- `img/icons/` — iconos auxiliares.
- `img/habitaciones/{tipo}.jpg` — una imagen por cada tipo de habitación
  (`suite-presidencial.jpg`, `habitacion-deluxe.jpg`, `suite-junior.jpg`,
  `habitacion-estandar.jpg`).

---

## Módulos JavaScript

### `session.js` — gestión de sesión (el módulo central)

Expone `window.HotelSession`:

| Método | Función |
|---|---|
| `getUser()` | Devuelve el usuario en sesión o `null` |
| `saveUser(usuario, recordar)` | Guarda la sesión |
| `clear()` / `logout()` | Borra la sesión |
| `isLoggedIn()` | `true` si hay usuario |
| `escapeHtml(valor)` | Escapa `& < > " '` para insertar HTML de forma segura |
| `apiBase` | Base de la API (`''` en puerto 8080, `http://localhost:8080` en otro caso) |

**Almacenamiento:**

| Clave | Cuándo | Contenido |
|---|---|---|
| `hotelUser` en `localStorage` | Marca "recordar sesión" o desde `registro.js` | JSON completo del usuario |
| `hotelUser` en `sessionStorage` | Sesión sin recordar | JSON completo del usuario |
| `userId`, `userName`, `userEmail` en `localStorage` | Respaldo legado | Datos individuales |

`getUser()` también lee esas claves de respaldo para mantener compatibilidad con versiones
anteriores del proyecto. `saveUser()` limpia todas las claves antes de escribir, para que no
queden combinaciones mezcladas de `localStorage` y `sessionStorage`.

> `localStorage` sobrevive al cerrar el navegador; `sessionStorage` se borra al cerrar la
> pestaña. Por eso la opción "recordarme" determina cuál de los dos se usa.

### `principal.js` — navegación y chrome de la página

- Renderiza el estado de la cuenta en la barra de navegación: si hay sesión muestra el
  nombre del usuario y un botón **Cerrar sesión**; si no, un enlace **Mi Cuenta**.
- Detecta el clic en `[data-logout]`: limpia la sesión y redirige a `index.html`.
- Menú hamburguesa con overlay para móvil (`.nav__hamburger--activo`, `.nav__menu--activo`).
- Sombrea el header al hacer scroll (`window.scrollY > 50`).
- Incluye una copia de respaldo (`sesionRespaldo()`) por si `session.js` no cargó.

### `login.js` — inicio de sesión

1. Valida que email y contraseña no estén vacíos.
2. `POST /api/usuarios/login`.
3. `401` → mensaje *"Credenciales inválidas"*; cualquier otro error → mensaje genérico.
4. Guarda la sesión con `saveUser(usuario, remember)`.
5. Redirige a la página indicada en el parámetro `?redirect=`, o a `perfil.html` por
   defecto.

El parámetro `redirect` solo acepta rutas relativas: se descarta si empieza por
`http://`, `https://` o contiene `://` (previene *open redirect*).

### `registro.js` — creación de cuenta

1. Valida campos obligatorios y que la contraseña tenga **6 caracteres o más**.
2. `POST /api/usuarios` con `rol: "CLIENTE"`.
3. `409` → *"Ese correo ya está registrado. Inicia sesión."*
4. Guarda la sesión (`recordar = true`) y redirige a `perfil.html`.

### `reservas.js` — formulario de reserva

Puntos clave:

- **Catálogo:** llama a `GET /api/habitaciones`, filtra `disponible !== false` y construye
  un mapa por `tipo` con `id`, `nombre` e `imagen`.
- **Selección:** lee `?habitacion={tipo}` de la URL; si no viene o no existe, usa la
  primera disponible. Si no hay ninguna, deshabilita el botón con el texto *"Sin
  disponibilidad"*.
- **Cálculo del total:** `noches × precio`, con `Math.ceil` sobre la diferencia en
  milisegundos. Muestra el importe en soles (`S/`, formato `es-PE`).
- **Fechas mínimas:** check-in no puede ser anterior a hoy; check-out mínimo es
  check-in + 1 día. Si el usuario cambia el check-in y el check-out quedó antes o igual,
  se limpia el campo.
- **Huésped:** si hay sesión, nombre y email se precargan y quedan en `readOnly`. Si no
  hay sesión, el teléfono es obligatorio.
- **Usuario:** `obtenerOCrearUsuario()` devuelve el `id` del usuario en sesión; si no hay
  sesión, busca por email (`GET /api/usuarios/email/{email}`) y, si no existe, lo crea con
  `POST /api/usuarios` usando el teléfono como contraseña provisional. Si la creación
  devuelve `409`, reintenta la búsqueda (carrera entre pestañas).
- **Envío:** `POST /api/reservas` con `estado: "CONFIRMADA"`. Tras el `alert` de éxito,
  si había sesión redirige a `perfil.html`; si no, limpia el formulario.
- **Validación en cliente:** marca en rojo los campos inválidos y usa `alert()` para
  avisar. El backend vuelve a validar las fechas (ver [API REST](API-REST)).

### `perfil.js` — mi perfil

1. **Guardia de acceso:** si no hay usuario con `id`, redirige a
   `iniciar-sesion.html?redirect=perfil.html`.
2. `GET /api/usuarios/{id}` → si responde `404`, borra la sesión y vuelve al login. Si
   falla la red, muestra los datos guardados localmente con un aviso.
3. `GET /api/reservas/usuario/{id}` → pinta las tarjetas ordenadas por `fechaInicio`
   descendente.
4. Para cada reserva calcula noches, total (`precio × noches`), formatea fechas en
   `es-ES` y asigna una clase de estado (`confirmada`, `cancelada`, `pendiente`, `otra`).
5. Todo lo que se inserta con `innerHTML` pasa por `escapeHtml()` (previene XSS con
   nombres de usuario maliciosos).

---

## Convenciones del código

- Todo se ejecuta dentro de `document.addEventListener('DOMContentLoaded', ...)`.
- Se usa `async/await` en los manejadores de `fetch`.
- Errores de red → mensaje amable en la interfaz o `alert()`, sin errores por consola.
- Los elementos se buscan por `id` (`getElementById`) y la navegación por
  `querySelector`.

---

## Limitaciones conocidas

| Limitación | Impacto |
|---|---|
| Sesión solo en el navegador | Cualquiera que abra las DevTools puede leer el usuario en `localStorage` |
| Sin protección contra doble envío | El botón se deshabilita, pero dos pestañas pueden crear reservas duplicadas |
| `alert()` / `confirm()` | Bloquean la interfaz y no se pueden personalizar |
| Sin `index.html` de imágenes | Si falta un `.jpg`, se rompe la tarjeta |
| Sin pruebas de frontend | No hay suite de tests para el JavaScript |

---

**Anterior:** [API REST](API-REST) · **Siguiente:** [Flujo de reservas](Flujo-de-reservas)
