# Eclipse Suites — Wiki del proyecto

Documentación técnica del **sistema hotelero Eclipse Suites**, proyecto del curso de
Herramientas de Desarrollo.

El sistema permite registrar usuarios, consultar el catálogo de habitaciones y crear
reservas. Está formado por un backend **Spring Boot** que expone una API REST y, al mismo
tiempo, sirve los archivos estáticos del frontend, por lo que **todo corre en un solo
proceso y una sola terminal**.

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Java 21 · Spring Boot · Spring Data JPA |
| Base de datos | PostgreSQL (H2 en memoria para los tests) |
| Frontend | HTML + CSS + JavaScript vanilla (sin frameworks ni bundler) |
| CI | GitHub Actions (`mvnw clean verify`) |
| Build | Maven Wrapper (`mvnw` / `mvnw.cmd`) — no requiere Maven instalado |

---

## Puesta en marcha en 3 pasos

```powershell
# 1. Crear la base de datos en pgAdmin (Query Tool)
CREATE DATABASE hotel_db WITH OWNER = postgres ENCODING = 'UTF8';

# 2. Arrancar el backend desde la carpeta backend/
cd backend
.\mvnw.cmd spring-boot:run

# 3. Abrir el navegador
#    App web:  http://localhost:8080
#    API:      http://localhost:8080/api
```

Usuario de prueba: `demo@hotel.com` / `demo123`

> Detalles completos en [Instalación y configuración](Instalacion-y-configuracion).

---

## Contenido del wiki

### Empezar aquí
- [Instalación y configuración](Instalacion-y-configuracion) — requisitos, base de datos, ejecución y solución de problemas.
- [Arquitectura](Arquitectura) — estructura de carpetas, capas y cómo se conectan frontend y backend.

### Diseño
- [Modelo de datos](Modelo-de-datos) — tablas, entidades, relaciones y datos semilla.
- [API REST](API-REST) — todos los endpoints con ejemplos `curl` y códigos de estado.

### Aplicación
- [Frontend](Frontend) — páginas, scripts, manejo de sesión y seguridad del lado cliente.
- [Flujo de reservas](Flujo-de-reservas) — el caso de uso principal, de punta a punta.

### Proyecto
- [CI y despliegue](CI-y-despliegue) — GitHub Actions, tests y cómo verificar los cambios.
- [Guía de desarrollo](Guia-de-desarrollo) — convenciones, ramas, pull requests y checklist para crecer el proyecto.

---

## Mapa del repositorio

```
Proyecto_Hotel/
├── backend/                  Spring Boot (API REST + sirve el frontend)
│   ├── mvnw, mvnw.cmd        Maven Wrapper
│   ├── pom.xml               Dependencias y plugin de Spring Boot
│   └── src/main/java/com/hotel/demo/
│       ├── HotelApplication.java
│       ├── config/           DataInitializer (datos semilla)
│       ├── controller/       UsuarioController, HabitacionController, ReservaController
│       ├── model/            Usuario, Habitacion, Reserva
│       └── repository/       Spring Data JPA
├── frontend/                 HTML + CSS + JS (vanilla)
│   ├── *.html                6 páginas
│   ├── css/                  reset, variables, principal, login, registro, reservas, perfil
│   ├── js/                   session, principal, login, registro, reservas, perfil
│   └── img/                  logo, iconos e imágenes de habitaciones
└── .github/workflows/        maven.yml (CI)
```

> **Nota:** este wiki es un repositorio aparte (`Proyecto_Hotel.wiki.git`) y no vive dentro
> del código. Si un comando o un valor cambian en el código, hay que actualizar la página
> correspondiente aquí.
