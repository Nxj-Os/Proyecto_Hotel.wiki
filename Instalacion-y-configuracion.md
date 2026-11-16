# Instalación y configuración

Guía para levantar el proyecto desde cero en tu máquina.

---

## 1. Requisitos

| Requisito | Versión / detalle | Verificar con |
|---|---|---|
| JDK | **21** (obligatorio) | `java -version` |
| PostgreSQL | Cualquier versión reciente, corriendo en `localhost:5432` | conectar con pgAdmin |
| pgAdmin | Para administrar la base de datos | — |
| Git | Cualquier versión reciente | `git --version` |

**No** necesitas instalar Maven: el proyecto trae el *Maven Wrapper* (`mvnw` en Linux/macOS
y `mvnw.cmd` en Windows) dentro de la carpeta `backend/`.

Tampoco necesitas instalar Node.js ni npm: el frontend es JavaScript puro que se sirve
directamente desde Spring Boot.

---

## 2. Base de datos

1. Abre **pgAdmin** y conéctate al servidor local (host `localhost`, puerto `5432`,
   usuario `postgres`).
2. Crea la base de datos `hotel_db` desde el **Query Tool**:

   ```sql
   CREATE DATABASE hotel_db WITH OWNER = postgres ENCODING = 'UTF8';
   ```

3. Las tablas (`usuarios`, `habitaciones`, `reservas`) **las crea Hibernate automáticamente**
   la primera vez que arranca la aplicación, gracias a `spring.jpa.hibernate.ddl-auto=update`.
   No ejecutes ningún `CREATE TABLE`.

---

## 3. Configuración

Archivo: `backend/src/main/resources/application.properties`

| Parámetro | Valor por defecto |
|---|---|
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/hotel_db` |
| `spring.datasource.username` | `postgres` |
| `spring.datasource.password` | `123456` |
| `spring.jpa.hibernate.ddl-auto` | `update` |
| `spring.jpa.show-sql` | `true` (imprime cada SQL en consola) |
| `spring.web.resources.static-locations` | `classpath:/static/,file:../frontend/` |
| `spring.web.resources.cache.cachecontrol.no-store` | `true` |

> ⚠️ **Atención:** el `README.md` del repositorio indica `postgres` como contraseña, pero el
> valor real que hay en el código es **`123456`**. Si tu contraseña es otra, edita este
> archivo o define la variable de entorno `SPRING_DATASOURCE_PASSWORD` antes de arrancar.

### Cambiar la ubicación del frontend

`spring.web.resources.static-locations` incluye `file:../frontend/`, es decir, una ruta
**relativa al directorio de trabajo desde el que arrancas**. Por eso hay que ejecutar
`mvnw` siempre **desde dentro de `backend/`**: si lo lanzas desde la raíz del proyecto, la
ruta `../frontend/` apunta fuera del repositorio y la app web no carga.

---

## 4. Ejecutar

Desde la carpeta `backend/`:

**Windows (PowerShell / CMD)**

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
cd backend
./mvnw spring-boot:run
```

La primera ejecución descarga dependencias y tarda unos minutos; las siguientes son
rápidas.

| Recurso | URL |
|---|---|
| Aplicación web (frontend) | http://localhost:8080 |
| API REST | http://localhost:8080/api |
| Habitaciones disponibles | http://localhost:8080/api/habitaciones/disponibles |

Para detener el servidor: `Ctrl + C`.

---

## 5. Usuario de prueba y datos semilla

Al arrancar, `DataInitializer` crea datos solo si las tablas están vacías:

| Correo | Contraseña | Rol |
|---|---|---|
| `demo@hotel.com` | `demo123` | `CLIENTE` |

| Habitación | Tipo | Precio por noche |
|---|---|---|
| 101 | `suite-presidencial` | S/ 400.00 |
| 102 | `habitacion-deluxe` | S/ 250.00 |
| 103 | `suite-junior` | S/ 180.00 |
| 104 | `habitacion-estandar` | S/ 120.00 |

También puedes crear tu propia cuenta desde **Crear cuenta** en la interfaz: se guarda en
la base de datos mediante `POST /api/usuarios`.

---

## 6. Ver los datos en pgAdmin

Refresca `hotel_db → Schemas → public → Tables` y consulta:

```sql
SELECT * FROM usuarios;
SELECT * FROM habitaciones;

SELECT r.id, u.email, h.numero, r.fecha_inicio, r.fecha_fin, r.estado
FROM reservas r
JOIN usuarios u ON u.id = r.usuario_id
JOIN habitaciones h ON h.id = r.habitacion_id;
```

---

## 7. Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Connection refused` en el arranque | PostgreSQL no está corriendo | Inicia el servicio de PostgreSQL |
| `password authentication failed` | Contraseña distinta a `123456` | Ajusta `spring.datasource.password` o usa `SPRING_DATASOURCE_PASSWORD` |
| `database hotel_db does not exist` | No creaste la base de datos | Ejecuta el `CREATE DATABASE` del paso 2 |
| La app carga pero sin estilos ni imágenes | Ruta del frontend mal resuelta | Arranca `mvnw` desde dentro de `backend/` |
| `java: invalid source release: 21` | JDK anterior a 21 | Instala JDK 21 y verifica con `java -version` |
| Puerto 8080 ocupado | Otro proceso usa el 8080 | Detenlo o cambia `server.port` en `application.properties` |
| El navegador muestra datos viejos | Caché del navegador | `application.properties` ya envía `no-store`; fuerza recarga con `Ctrl + F5` |

---

**Siguiente:** [Arquitectura](Arquitectura) · Volver al [Inicio](Home)
