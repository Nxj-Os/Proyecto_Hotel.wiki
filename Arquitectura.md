# Arquitectura

Cómo está organizado el proyecto y por qué frontend y backend conviven en un mismo
proceso.

---

## Visión general

```
                        ┌──────────────────────────────────────────┐
  Navegador             │  Spring Boot  (puerto 8080)              │
  ─────────             │                                          │
  *.html  ──────────►   │  1. Recursos estáticos  ◄── file:../frontend/
  *.css   ──────────►   │  2. /api/**            ◄── Controllers
  *.js    ──────────►   │         │                                 │
  fetch() ──────────►   │         ▼                                 │
                        │     Repository (Spring Data JPA)         │
                        │         │                                 │
                        │         ▼                                 │
                        │     PostgreSQL  (hotel_db)               │
                        └──────────────────────────────────────────┘
```

No hay servidor de desarrollo aparte (ni `npm run dev`, ni nginx): **el mismo proceso
Spring Boot sirve la interfaz y la API**, y por eso no hay problemas de CORS en el uso
normal y basta un solo comando para levantar todo.

---

## Estructura de carpetas

```
Proyecto_Hotel/
├── backend/
│   ├── mvnw / mvnw.cmd          Wrapper de Maven
│   ├── pom.xml                  Dependencias y versión de Spring Boot
│   └── src/
│       ├── main/
│       │   ├── java/com/hotel/demo/
│       │   │   ├── HotelApplication.java      Punto de entrada (@SpringBootApplication)
│       │   │   ├── config/DataInitializer.java
│       │   │   ├── controller/                Capa HTTP
│       │   │   ├── model/                     Entidades JPA
│       │   │   └── repository/                Acceso a datos
│       │   └── resources/application.properties
│       └── test/
│           ├── java/.../DemoApplicationTests.java
│           └── resources/application.properties   Configuración de tests (H2)
├── frontend/
│   ├── *.html                    6 páginas
│   ├── css/                      7 hojas de estilo
│   ├── js/                       6 scripts
│   └── img/                      logo, iconos e imágenes de habitaciones
└── .github/workflows/maven.yml   Integración continua
```

---

## Las tres capas del backend

El patrón es el clásico **Controller → Repository → Entity**, sin capa de servicios: la
lógica vive en los controladores y en las consultas derivadas de Spring Data.

| Capa | Paquete | Responsabilidad |
|---|---|---|
| **Controller** | `com.hotel.demo.controller` | Recibe HTTP, valida y devuelve JSON o un error con código de estado |
| **Repository** | `com.hotel.demo.repository` | Interfaces `JpaRepository` con consultas derivadas (`findByEmail`, …) |
| **Model** | `com.hotel.demo.model` | Entidades `@Entity` mapeadas a las tablas |

```java
@RestController
@RequestMapping("/api/usuarios")
@CrossOrigin
public class UsuarioController {
    private final UsuarioRepository usuarioRepository;
    // ...
}
```

### Repositorios

```java
public interface UsuarioRepository    extends JpaRepository<Usuario, Long>     { Optional<Usuario> findByEmail(String email); }
public interface HabitacionRepository extends JpaRepository<Habitacion, Long>  { List<Habitacion> findByDisponible(Boolean disponible); }
public interface ReservaRepository    extends JpaRepository<Reserva, Long>     { List<Reserva> findByUsuarioId(Long usuarioId); }
```

Spring Data genera la implementación y el SQL a partir del nombre del método; no hay
archivos XML ni consultas JPQL escritas a mano.

### Manejo de errores

Los controladores no devuelven `ResponseEntity`: lanzan `ResponseStatusException` y Spring
se encarga de traducirla a JSON con el código correspondiente.

```java
.orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND,
        "Usuario no encontrado con id " + id));
```

Esto produce una respuesta con forma:

```json
{
  "timestamp": "2026-01-01T10:00:00.000+00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Usuario no encontrado con id 99",
  "path": "/api/usuarios/99"
}
```

---

## Cómo se conecta el frontend

La clave está en esta línea de `application.properties`:

```properties
spring.web.resources.static-locations=classpath:/static/,file:../frontend/
```

| Valor | Significado |
|---|---|
| `classpath:/static/` | Recursos empaquetados dentro del JAR (por defecto) |
| `file:../frontend/` | La carpeta `frontend/` del repositorio, en tiempo de ejecución |

Al servir `frontend/index.html` desde el mismo origen (`localhost:8080`), las llamadas
`fetch('/api/...')` no cruzan dominios.

El script `session.js` calcula la base de la API de esta forma:

```javascript
const API_BASE = location.port === '8080' ? '' : 'http://localhost:8080';
```

- Si la página se sirve **desde el backend** (puerto 8080), las rutas son relativas (`''`).
- Si abres el HTML **abriendo el archivo directamente** (`file://...`, sin puerto), usa
  `http://localhost:8080` y entra en juego `@CrossOrigin` de los controladores.

---

## Seguridad (estado actual)

- **No hay autenticación real**: `POST /api/usuarios/login` compara email y contraseña en
  texto plano y devuelve el usuario; el frontend lo guarda en `localStorage` /
  `sessionStorage`.
- Las contraseñas se almacenan **sin cifrar** en la base de datos.
- `@CrossOrigin` está sin restricciones en los tres controladores (cualquier origen puede
  llamar a la API).
- Cualquier cliente puede llamar a `GET/POST/PUT/DELETE` de usuarios, habitaciones y
  reservas: **no hay roles ni autorización**.

> Esto es aceptable en un ejercicio académico, pero **no en producción**. Ver
> [Guía de desarrollo](Guia-de-desarrollo) para la lista de mejoras pendientes.

---

## Decisiones de diseño relevantes

| Decisión | Motivo |
|---|---|
| Un solo proceso para API y estáticos | Un solo comando para arrancar; sin CORS en el uso normal |
| Sin capa de servicios | Proyecto pequeño; la lógica vive en los controladores |
| `ddl-auto=update` | Crea/actualiza el esquema automáticamente; cómodo en desarrollo |
| Consultas derivadas (`findByX`) | Menos código que escribir SQL o JPQL a mano |
| Frontend sin build | Se sirve tal cual, sin Node ni bundler |
| Datos semilla en `CommandLineRunner` | Garantiza un entorno demo funcional en la primera ejecución |

---

**Anterior:** [Instalación y configuración](Instalacion-y-configuracion) ·
**Siguiente:** [Modelo de datos](Modelo-de-datos)
