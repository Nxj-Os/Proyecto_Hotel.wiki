# Guía de desarrollo

Convenciones del proyecto y checklist para agregar funcionalidad sin romper nada.

---

## Flujo de trabajo

```
main ──► crear rama ──► commits ──► push ──► Pull Request ──► CI en verde ──► merge
```

1. **Rama desde `main`:**

   ```bash
   git checkout main
   git pull
   git checkout -b feat/nombre-corto
   ```

2. **Commits convencionales** (así está hecho todo el historial del repositorio):

   ```
   tipo(alcance): descripción en minúsculas, sin punto final

   feat(reservas): agregar validacion de solapamiento
   fix(perfil): corregir calculo de noches en tarjetas
   ci: actualizar version de actions/setup-java
   docs(api): documentar endpoint de login
   refactor(backend): extraer logica de fechas a un servicio
   ```

   Tipos usados: `feat`, `fix`, `ci`, `docs`, `refactor`, `test`, `chore`.

3. **Abrir el Pull Request** contra `main` y esperar a que **Java CI with Maven** pase.

4. **Merge** (en este repositorio se han usado merges de PR, no rebase).

---

## Estructura de cambios típica

Para agregar un recurso nuevo (por ejemplo, `servicios`):

| Paso | Archivo |
|---|---|
| 1. Entidad | `backend/src/main/java/com/hotel/demo/model/Servicio.java` |
| 2. Repositorio | `backend/src/main/java/com/hotel/demo/repository/ServicioRepository.java` |
| 3. Controlador | `backend/src/main/java/com/hotel/demo/controller/ServicioController.java` |
| 4. Datos semilla (opcional) | `backend/src/main/java/com/hotel/demo/config/DataInitializer.java` |
| 5. Frontend | `frontend/*.html` + `frontend/js/*.js` + `frontend/css/*.css` |
| 6. Documentación | Actualizar [API REST](API-REST) y [Modelo de datos](Modelo-de-datos) en este wiki |
| 7. Tests | `backend/src/test/java/com/hotel/demo/...` |

### Plantilla del controlador

```java
@RestController
@RequestMapping("/api/servicios")
@CrossOrigin
public class ServicioController {

    private final ServicioRepository servicioRepository;

    public ServicioController(ServicioRepository servicioRepository) {
        this.servicioRepository = servicioRepository;
    }

    @GetMapping
    public List<Servicio> listar() {
        return servicioRepository.findAll();
    }

    @GetMapping("/{id}")
    public Servicio buscarPorId(@PathVariable Long id) {
        return servicioRepository.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND,
                        "Servicio no encontrado con id " + id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Servicio crear(@RequestBody Servicio servicio) {
        return servicioRepository.save(servicio);
    }

    // PUT y DELETE siguen el mismo patrón que los controladores existentes
}
```

### Reglas que siguen los tres controladores

- Devolver el objeto directamente (no `ResponseEntity`) salvo que necesites un código
  distinto del que ya infiere Spring.
- Lanzar `ResponseStatusException` en lugar de devolver `null` o lanzar excepciones
  genéricas.
- `@ResponseStatus(HttpStatus.CREATED)` en `POST`, `NO_CONTENT` en `DELETE`.
- Validar **antes** de persistir (como hace `validarFechas()`).

---

## Checklist antes de abrir un PR

- [ ] `.\mvnw.cmd clean verify` pasa en local (Windows) o `./mvnw clean verify` (Linux/macOS).
- [ ] El servidor arranca y la app carga en `http://localhost:8080`.
- [ ] Probaste el flujo completo en el navegador (no solo la API con `curl`).
- [ ] Si tocaste el modelo, verificaste que Hibernate regenera el esquema sin errores.
- [ ] Si cambiaste una respuesta de la API, revisaste que el frontend la maneja.
- [ ] Si agregaste una funcionalidad visible, actualizaste este wiki.
- [ ] No dejaste credenciales, tokens ni `System.out.println` de depuración.
- [ ] Los commits siguen la convención `tipo(alcance): descripción`.

---

## Mejoras pendientes

Lista de deuda técnica conocida, útil como inspiración para futuros PRs:

### Seguridad (prioridad alta)

| Mejora | Detalle |
|---|---|
| Cifrar contraseñas | Usar BCrypt (`spring-security-crypto`) en lugar de texto plano |
| Autenticación real | JWT o sesiones de servidor en lugar de `localStorage` |
| Autorización por rol | El campo `rol` ya existe (`CLIENTE`, …) pero no se usa para nada |
| Restringir CORS | `@CrossOrigin` sin argumentos acepta cualquier origen |
| Validar en servidor los campos de usuario | Ahora el registro solo valida en el navegador |

### Integridad de datos (prioridad media)

| Mejora | Detalle |
|---|---|
| Bloquear habitación al reservar | Poner `disponible = false` o validar disponibilidad en `POST /api/reservas` |
| Evitar solapimientos | Consultar las reservas existentes de la habitación en el rango de fechas |
| Evitar duplicados al editar email | Comprobar unicidad en `PUT /api/usuarios/{id}` |
| Cascada de eliminación | Definir qué pasa al borrar un usuario con reservas |
| Validar `fechaInicio >= hoy` en el backend | Ahora solo lo valida el frontend |

### Código (prioridad baja)

| Mejora | Detalle |
|---|---|
| Capa de servicios | Extraer la lógica de negocio de los controladores |
| Enums | `estado` y `rol` como `enum` en lugar de `String` libre |
| Migraciones | Flyway o Liquibase en lugar de `ddl-auto=update` |
| Más tests | Cubrir controladores con `@WebMvcTest` y flujos con `@DataJpaTest` |
| Paginación | `PagedModel` en los `GET` que listan muchos registros |
| Tests de frontend | Aunque sea con Playwright o una prueba manual documentada |

---

## Preguntas frecuentes al desarrollar

**¿Por qué `mvnw` y no `mvn`?**
Para que todos usen la misma versión de Maven sin instalar nada. CI hace
`chmod +x mvnw` porque los permisos de ejecutable no se guardan de forma fiable en git.

**¿Cómo reiniciar la base de datos de pruebas?**
Borra las tablas o la base completa: `DROP DATABASE hotel_db;` y vuelve a crearla. El
`DataInitializer` repoblará con las 4 habitaciones y el usuario demo.

**¿Por qué el frontend no necesita `npm install`?**
Es JavaScript sin dependencias externas. Todo lo que usa está en `frontend/js/`.

**¿Puedo correr el frontend por separado?**
Sí, abriendo los HTML con un servidor estático (por ejemplo `npx serve frontend`), pero
entonces `session.js` apunta a `http://localhost:8080` para la API y necesitas el backend
corriendo y `@CrossOrigin` (que ya está activo).

**¿Dónde están los logs de la aplicación?**
En la consola donde corre `mvnw`: con `spring.jpa.show-sql=true` verás cada SQL ejecutado.

---

**Anterior:** [CI y despliegue](CI-y-despliegue) · Volver al [Inicio](Home)
