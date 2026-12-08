# README — Configuración YAML de Microservicios

Guía de referencia de las propiedades `application.yml` de los microservicios del sistema.

## Resumen de servicios

| Servicio | Puerto | BD / Caché | Integraciones clave |
| :--- | :--- | :--- | :--- |
| `api-gateway` | `8080` | — | Spring Cloud Gateway (WebFlux), Eureka, JWT |
| `auth-service` | `8081` | PostgreSQL (`auth`), Redis | Spring Security, JWT, Resilience4j, Eureka |
| `catalog-service` | `8082` | PostgreSQL (`catalog`) | JPA, JasperReports, Apache POI, Eureka |
| `finance-service` | `8083` | PostgreSQL (`finance`), Redis | OpenFeign, Resilience4j, Eureka |
| `ai-service` | `8090` | Redis | Spring AI, Ollama (`tinyllama`), Eureka |
| `eureka-server` | `8761` | — | Service Registry (standalone) |

---

## Convenciones y ajustes comunes

* **Arranque rápido y logs:** `spring.main.lazy-initialization: true`, `banner-mode: off` y `logging.level.root: warn`.
* **PostgreSQL + HikariCP:** `jpa.hibernate.ddl-auto: none`, `jpa.open-in-view: false` y `initializationFailTimeout: 0` (en servicios con pool configurado) para no bloquear el arranque si la BD tarda.
* **Service Discovery (Eureka):** `prefer-ip-address: true`, `lease-renewal-interval-seconds: 15`, `lease-expiration-duration-seconds: 40` y `metadata-map` con `app-name`, `version` y `environment`.
* **Actuator y métricas:** exposición de `info`, `health` y `prometheus` con tag `application: \${spring.application.name}` e `info.env.enabled: true`.

---

## Detalle por servicio

### `api-gateway` (`:8080`)
* Excluye `DataSourceAutoConfiguration` por ser un gateway reactivo (WebFlux) sin base de datos propia.
* Configura rutas con balanceo `lb://<servicio>` hacia `/api/auth/**`, `/api/catalog/**`, `/api/finance/**`, `/api/audit/**` y `/api/ai/**`.
* Aplica `DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials` y define `jwt.secret`.

### `auth-service` (`:8081`)
* Serializa fechas en formato ISO-8601 (`write-dates-as-timestamps: false`) en zona `UTC`.
* Usa Redis (`TTL: 600000 ms`, sin valores nulos) con pool Lettuce y **Circuit Breaker** (`resilience4j.circuitbreaker.instances.redis`).
* Expone detalles de salud (`show-details: always`, `show-components: always`), health check de Redis y `jwt.expiration-ms` (`28800000` ms = 8 h).

### `catalog-service` (`:8082`)
* Conecta a PostgreSQL en `container-postgres:5432/catalog` con pool HikariCP (`max-pool-size: 15`, `min-idle: 3`).
* Define `app.images.path: ../assets` para la ruta base de recursos gráficos.

### `finance-service` (`:8083`)
* Conecta a `container-postgres:5432/finance` y usa caché Redis (`TTL: 600000 ms`).
* Configura timeouts de **OpenFeign** (`5000` ms) y **Circuit Breaker** (`catalogService`) ignorando `feign.FeignException\$NotFound`.
* Incluye `app.images.path: ../assets`.

### `ai-service` (`:8090`)
* Configura Spring AI con Ollama en `http://container-ollama:11434` usando el modelo `tinyllama`.
* Usa Redis con TTL corto de `6s` y timeout de `2s`.

### `eureka-server` (`:8761`)
* Opera en modo independiente con `register-with-eureka: false` y `fetch-registry: false`.
* Expone `info`, `health` y `prometheus` mediante Actuator.