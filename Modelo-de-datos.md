# Modelo de datos

Tres tablas, creadas automáticamente por Hibernate con `spring.jpa.hibernate.ddl-auto=update`
la primera vez que arranca la aplicación.

---

## Diagrama

```
usuarios                          habitaciones
────────                          ────────────
id          PK  BIGSERIAL         id           PK  BIGSERIAL
nombre      VARCHAR(255)          numero       VARCHAR(255)
email       VARCHAR(255) UNIQUE   tipo         VARCHAR(255)
password    VARCHAR(255)          precio       DOUBLE PRECISION
rol         VARCHAR(255)          disponible   BOOLEAN
        ▲                                 ▲
        │  N                             │  N
        │                                │
        └──────────┐      ┌──────────────┘
                   │      │
                reservas  │
                ──────────
                id            PK  BIGSERIAL
                usuario_id    FK → usuarios.id        NOT NULL
                habitacion_id FK → habitaciones.id    NOT NULL
                fecha_inicio  DATE
                fecha_fin     DATE
                estado        VARCHAR(255)
```

Relación: **muchas reservas** pertenecen a **un usuario** y a **una habitación**
(`@ManyToOne` en `Reserva`, `@OneToMany` implícito del lado inverso).

---

## Entidades

### `Usuario` → tabla `usuarios`

`backend/src/main/java/com/hotel/demo/model/Usuario.java`

| Campo | Tipo Java | Columna | Restricciones |
|---|---|---|---|
| `id` | `Long` | `id` | `@Id`, `GenerationType.IDENTITY` |
| `nombre` | `String` | `nombre` | — |
| `email` | `String` | `email` | `@Column(unique = true, nullable = false)` |
| `password` | `String` | `password` | `@JsonProperty(access = WRITE_ONLY)` |
| `rol` | `String` | `rol` | Valor usado: `CLIENTE` |

> **Dato importante sobre `password`:** la anotación `@JsonProperty(access = WRITE_ONLY)`
> hace que el campo **se acepta** en los cuerpos de `POST`/`PUT` pero **nunca se serialice**
> en la respuesta. Por eso `GET /api/usuarios` y `POST /api/usuarios/login` devuelven el
> usuario sin contraseña. Si necesitas leerla (por ejemplo para depurar), hazlo desde
> pgAdmin, no desde la API.

`rol` es un `String` libre: no hay enum ni validación. Los valores que aparecen en el
código son `CLIENTE` (semilla y registro) y el campo se muestra tal cual en el perfil.

---

### `Habitacion` → tabla `habitaciones`

`backend/src/main/java/com/hotel/demo/model/Habitacion.java`

| Campo | Tipo Java | Columna | Restricciones |
|---|---|---|---|
| `id` | `Long` | `id` | `@Id`, `IDENTITY` |
| `numero` | `String` | `numero` | `"101"`, `"102"`, … |
| `tipo` | `String` | `tipo` | Clave técnica usada por el frontend (ver abajo) |
| `precio` | `Double` | `precio` | Precio **por noche** |
| `disponible` | `Boolean` | `disponible` | `GET /api/habitaciones/disponibles` filtra por `true` |

### Valores de `tipo` y su nombre en pantalla

El frontend mapea el `tipo` a un nombre legible y a la imagen correspondiente
(`img/habitaciones/{tipo}.jpg`):

| `tipo` | Nombre en la interfaz | Imagen | Precio |
|---|---|---|---|
| `suite-presidencial` | Suite Presidencial | `img/habitaciones/suite-presidencial.jpg` | S/ 400.00 |
| `habitacion-deluxe` | Habitación Deluxe | `img/habitaciones/habitacion-deluxe.jpg` | S/ 250.00 |
| `suite-junior` | Suite Junior | `img/habitaciones/suite-junior.jpg` | S/ 180.00 |
| `habitacion-estandar` | Habitación Estándar | `img/habitaciones/habitacion-estandar.jpg` | S/ 120.00 |

> Si agregas una habitación con un `tipo` nuevo, **crea también la imagen** en
> `frontend/img/habitaciones/` o la tarjeta se romperá. Si el `tipo` no está en el mapa de
> nombres, el frontend lo formatea automáticamente (`"mi-tipo"` → `"Mi Tipo"`).

---

### `Reserva` → tabla `reservas`

`backend/src/main/java/com/hotel/demo/model/Reserva.java`

| Campo | Tipo Java | Columna | Restricciones |
|---|---|---|---|
| `id` | `Long` | `id` | `@Id`, `IDENTITY` |
| `usuario` | `Usuario` | `usuario_id` | `@ManyToOne`, `@JoinColumn(nullable = false)` |
| `habitacion` | `Habitacion` | `habitacion_id` | `@ManyToOne`, `@JoinColumn(nullable = false)` |
| `fechaInicio` | `LocalDate` | `fecha_inicio` | Check-in |
| `fechaFin` | `LocalDate` | `fecha_fin` | Check-out |
| `estado` | `String` | `estado` | `CONFIRMADA`, `PENDIENTE`, `CANCELADA` |

`estado` es un `String` libre (no hay enum). La interfaz solo define estilos para
`CONFIRMADA`, `CANCELADA` y `PENDIENTE`; cualquier otro valor se muestra con la clase
`otra`. El frontend siempre envía `CONFIRMADA` al crear.

### Validación de fechas

`ReservaController.validarFechas()` se ejecuta en `POST` y `PUT`:

1. `fechaInicio` y `fechaFin` son **obligatorias** → `400 Bad Request` si falta alguna.
2. `fechaInicio` debe ser **anterior** a `fechaFin` → `400 Bad Request` en caso contrario.

No hay validación de solapamiento: **dos reservas pueden cubrir las mismas fechas para la
misma habitación**. Tampoco se marca `habitacion.disponible = false` al reservar. Ver
[Guía de desarrollo](Guia-de-desarrollo) para las mejoras pendientes.

---

## Cómo se traduce Java → SQL

Spring Boot usa una estrategia de nombres que convierte `camelCase` a `snake_case`:

| Campo Java | Columna SQL |
|---|---|
| `fechaInicio` | `fecha_inicio` |
| `fechaFin` | `fecha_fin` |
| `usuarioId` | `usuario_id` |

Por eso los `@JoinColumn(name = "usuario_id")` coinciden con los nombres de columna.

---

## Datos semilla

`backend/src/main/java/com/hotel/demo/config/DataInitializer.java` declara un
`CommandLineRunner` que se ejecuta **en cada arranque**, pero solo inserta si la tabla
está vacía:

```java
if (habitacionRepository.count() == 0) { ...4 habitaciones... }
if (usuarioRepository.findByEmail("demo@hotel.com").isEmpty()) { ...usuario demo... }
```

Consecuencias prácticas:

- Si borras todas las habitaciones, **se recrean solas** en el siguiente arranque.
- Si borras al usuario `demo@hotel.com`, **vuelve a aparecer**.
- Para "reiniciar" el entorno de prueba: borra la base de datos
  (`DROP DATABASE hotel_db;` + `CREATE DATABASE ...`) y arranca de nuevo.

---

## Queries derivadas disponibles

| Método | Devuelve | Uso |
|---|---|---|
| `findByEmail(String)` | `Optional<Usuario>` | Login y búsqueda por email |
| `findByDisponible(Boolean)` | `List<Habitacion>` | `GET /api/habitaciones/disponibles` |
| `findByUsuarioId(Long)` | `List<Reserva>` | Historial del perfil |

El resto de consultas usan los métodos heredados de `JpaRepository`: `findAll()`,
`findById(Long)`, `save(...)`, `delete(...)`.

---

**Anterior:** [Arquitectura](Arquitectura) · **Siguiente:** [API REST](API-REST)
