# CI y despliegue

Integración continua con GitHub Actions y cómo ejecutar la misma verificación en local.

---

## Workflow

Archivo: `.github/workflows/maven.yml`

```yaml
name: Java CI with Maven

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: "21"
          distribution: "temurin"
          cache: maven
          cache-dependency-path: backend/pom.xml
      - name: Build and Test with Maven
        working-directory: ./backend
        run: chmod +x mvnw && ./mvnw clean verify
```

| Aspecto | Detalle |
|---|---|
| **Disparadores** | Cada `push` y cada `pull_request` dirigidos a `main` |
| **Runner** | `ubuntu-latest` |
| **JDK** | 21 (Eclipse Temurin) |
| **Caché** | Maven, indexada con `backend/pom.xml` |
| **Comando** | `./mvnw clean verify` desde `backend/` |
| **Duración** | Los primeros minutos (descarga de dependencias); luego ~1–2 min con caché |

### Qué hace `mvnw clean verify`

| Fase | Resultado |
|---|---|
| `clean` | Borra `backend/target/` |
| `compile` | Compila el código Java |
| `testCompile` | Compila los tests |
| `test` | Ejecuta los tests con Surefire (resultados en `target/surefire-reports/`) |
| `verify` | Empaqueta y valida; es la fase que usa CI para fallar la ejecución |

Si cualquier test falla, **el workflow queda en rojo** y el pull request no debería
hacerse merge.

---

## Tests

| Archivo | Qué cubre |
|---|---|
| `backend/src/test/java/com/hotel/demo/DemoApplicationTests.java` | Un único test: `contextLoads()` — comprueba que el contexto de Spring arranca |

```java
@SpringBootTest
class DemoApplicationTests {
    @Test
    void contextLoads() { }
}
```

### Configuración de tests

`backend/src/test/resources/application.properties` **sustituye** al de producción cuando
corren los tests:

| Parámetro | Valor (tests) | Valor (producción) |
|---|---|---|
| `spring.datasource.url` | `jdbc:h2:mem:testdb` | `jdbc:postgresql://localhost:5432/hotel_db` |
| `spring.datasource.username` | `sa` | `postgres` |
| `spring.jpa.hibernate.ddl-auto` | `create-drop` | `update` |

Por eso **los tests no necesitan PostgreSQL**: usan H2 en memoria y borran el esquema al
terminar. La dependencia `h2` está declarada en el `pom.xml` precisamente para esto.

---

## Ejecutar la verificación en local

**Windows:**

```powershell
cd backend
.\mvnw.cmd clean verify
```

**Linux / macOS:**

```bash
cd backend
chmod +x mvnw      # solo la primera vez
./mvnw clean verify
```

Ver los resultados:

```powershell
Get-Content backend\target\surefire-reports\*.txt
```

O abre `backend/target/surefire-reports/index.html` en el navegador.

---

## Estrategia de ramas e historial

El historial del repositorio muestra un flujo de trabajo consistente:

```
feat/…  ──►  Pull Request  ──►  merge en main
fix/…   ──►  Pull Request  ──►  merge en main
ci/…    ──►  Pull Request  ──►  merge en main
```

Ejemplos reales del repositorio:

| Commit | Tipo |
|---|---|
| `ci: configurar workflow de GitHub Actions para Maven con Java 21` | `ci:` |
| `fix(reservas): implementar validacion de fechas de check-in y check-out` | `fix(scope):` |
| `feat(mejoras)`, `feat(database)`, `feat/repositories` | `feat` |

Ver [Guía de desarrollo](Guia-de-desarrollo) para las convenciones completas.

---

## Despliegue

**Hoy el proyecto no tiene despliegue automatizado**: solo corre en local. Si quieres
publicarlo, estas son las opciones, ordenadas de menor a mayor esfuerzo:

| Opción | Esfuerzo | Notas |
|---|---|---|
| **Railway / Render / Fly.io** | Bajo | Suben el JAR; necesitas una base de datos PostgreSQL gestionada y variables de entorno |
| **VPS (DigitalOcean, etc.)** | Medio | `java -jar` con systemd + Nginx delante |
| **Docker** | Medio | Añadir un `Dockerfile` multi-stage (build con Maven, runtime con JRE 21) |

### Consideraciones antes de desplegar

1. **Frontend embebido:** `file:../frontend/` es una ruta relativa al directorio de
   trabajo. En un entorno remoto conviene empaquetar el frontend dentro del JAR (copiándolo
   a `src/main/resources/static/`) o usar una variable para la ruta.
2. **Credenciales:** nunca subas la contraseña de la base de datos. Usa
   `SPRING_DATASOURCE_PASSWORD` (y `SPRING_DATASOURCE_URL`) como variables de entorno.
3. **`ddl-auto=update`:** en producción se recomienda `validate` + migraciones
   (Flyway/Liquibase).
4. **Seguridad:** cifrar contraseñas, restringir `@CrossOrigin` y añadir autenticación con
   autorización por rol. Ver [Guía de desarrollo](Guia-de-desarrollo).

---

**Anterior:** [Flujo de reservas](Flujo-de-reservas) ·
**Siguiente:** [Guía de desarrollo](Guia-de-desarrollo)
