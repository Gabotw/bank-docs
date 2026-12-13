# Bank – Proyecto Integral (Bootcamp Microservicios BC11-2026)

Sistema bancario con microservicios reactivos (**Spring Boot 3 + Spring WebFlux + RxJava 3 + MongoDB**).
Cada microservicio vive en su propio repositorio.

## Repositorios

| Repositorio | Puerto | Rol |
|---|---|---|
| `config-server` | 8888 | Configuración centralizada (externalizada) |
| `eureka-server` | 8761 | Registro de APIs y panel de control |
| `api-gateway` | 8080 | Puerta de entrada única; valida el JWT |
| `auth-service` | 8084 | Registro, login y emisión de JWT |
| `customer-service` | 8081 | Clientes personales y empresariales (STANDARD, VIP, PYME) + caché Redis |
| `account-service` | 8082 | Cuentas, depósitos, retiros, comisiones, transferencias y reportes |
| `credit-service` | 8083 | Créditos, tarjetas de crédito, pagos, consumos, deuda vencida y reportes |
| `debit-card-service` | 8085 | Tarjetas de débito, pagos con cuentas en cascada, últimos 10 movimientos (Kafka) |
| `yanki-service` | 8086 | Monedero móvil Yanki: pagos por celular y vinculación con tarjeta (solo Kafka) |
| `bank-docs` | – | docker-compose, diagramas y colección Postman |

## Cómo levantar todo (en este orden)

1. **Infraestructura** (MongoDB, Kafka, Redis):
   ```bash
   docker compose up -d
   ```
2. `config-server` → `mvn spring-boot:run`
3. `eureka-server` → `mvn spring-boot:run` (panel: http://localhost:8761)
4. `auth-service`, `customer-service`, `account-service`, `credit-service`, `debit-card-service` y `yanki-service` → `mvn spring-boot:run`
5. `api-gateway` → `mvn spring-boot:run`

Todas las peticiones de Postman van por el gateway: `http://localhost:8080/...`

### Autenticación
1. `POST /api/v1/auth/login` con `{"username": "admin", "password": "admin123"}`.
2. Copiar `accessToken` y enviarlo en cada petición: `Authorization: Bearer <token>`.
3. Usuarios `CUSTOMER` (vía `/api/v1/auth/register`) no pueden hacer `DELETE` ni ver reportes (403).

## Calidad
En cada microservicio de negocio:
```bash
mvn clean verify
```
- Pruebas unitarias reactivas con **JUnit 5 + Mockito + TestObserver (RxJava)**
- Reporte de cobertura **Jacoco**: `target/site/jacoco/index.html`
- **Checkstyle** (`google_checks.xml`) en la fase `verify`

## Comunicación asíncrona (Kafka)

| Tópico | Publica | Consume |
|---|---|---|
| `bank.account.snapshots` | account-service | debit-card-service (vista local de cuentas) |
| `bank.account.movement-requests` | debit-card-service, yanki-service | account-service |
| `bank.account.movement-results` | account-service | debit-card-service, yanki-service (filtran por `source`) |
| `bank.yanki.card-link-requests` | yanki-service | debit-card-service |
| `bank.yanki.card-link-results` | debit-card-service | yanki-service |

Los pagos con tarjeta de débito y los pagos Yanki con cuenta vinculada responden **202 PENDING**:
el estado final (`APPROVED`/`COMPLETED` o `REJECTED`) se consulta después con su `GET`.

## Diagramas
`diagrams/bank-architecture.drawio` (ábrelo en https://app.diagrams.net o con la extensión Draw.io de VS Code/IntelliJ). Tiene 7 páginas:
1. Arquitectura de microservicios
2. Secuencia: login y acceso con JWT
3. Secuencia: apertura de cuenta con Circuit Breaker
4. Secuencia: pago con tarjeta de débito (Kafka)
5. Secuencia: pago Yanki con tarjeta vinculada (Saga y compensación)
6. Secuencia: consulta de cliente con caché Redis (Cache Aside)
7. Secuencia: pago de un crédito por un tercero

## Postman
`postman/bank.postman_collection.json` → Postman › Import.
1. Ejecuta **00 Auth › Login ADMIN**: el script guarda el JWT en `{{token}}` y toda la colección lo envía como Bearer.
2. Recorre las carpetas en orden (01 → 07): cada request guarda los ids que usa la siguiente (cliente, cuentas, tarjetas, celulares).
3. Documentos y celulares se generan aleatorios, así que la colección se puede ejecutar varias veces.
4. También funciona con **Run collection** (delay de 500 ms).

## Todo en Docker (cada microservicio en su contenedor)
Cada servicio tiene su `Dockerfile` (imagen `eclipse-temurin:17-jre` con el jar).

```bash
# 1. Construir los jars (en cada carpeta de servicio)
mvn clean package -DskipTests
# 2. Levantar infraestructura + los 9 microservicios
cd bank-docs
docker compose --profile apps up -d --build
```
- Los servicios esperan al config-server (se reinician solos hasta que responde).
- Gateway en http://localhost:8080 y Eureka en http://localhost:8761, igual que en local.
- Para volver a ejecutar desde IntelliJ: `docker compose --profile apps down` y luego `docker compose up -d` (solo infraestructura).

## Database per service
Un solo servidor MongoDB con **una base de datos por microservicio** (`customer_db`, `account_db`, `credit_db`, `auth_db`, `debitcard_db`, `yanki_db`).
Cada servicio solo conoce su propia URI: ningún servicio lee la base de otro. Lo que necesita de otro servicio lo pide por REST (Parte I/II) o lo recibe por eventos de Kafka (Parte III).

## Repositorios
| Servicio | Repositorio |
|---|---|
| Config Server | https://github.com/Gabotw/bank-config-server |
| Eureka Server | https://github.com/Gabotw/bank-eureka-server |
| API Gateway | https://github.com/Gabotw/bank-api-gateway |
| Auth | https://github.com/Gabotw/bank-auth-service |
| Customer | https://github.com/Gabotw/bank-customer-service |
| Account | https://github.com/Gabotw/bank-account-service |
| Credit | https://github.com/Gabotw/bank-credit-service |
| Debit Card | https://github.com/Gabotw/bank-debit-card-service |
| Yanki | https://github.com/Gabotw/bank-yanki-service |

## Arquitectura
![Arquitectura](diagrams/arquitectura.png)
