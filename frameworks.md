# Definición de Frameworks y Ambientes — Solventa

**MISW4501 · Proyecto Final · Grupo 14 — Semana 3, Criterio 4**

Stack base definido: 
* **Backend: Go** 
* **Web: Angular**
* **Móvil: Kotlin**
* **Cloud: AWS**

---

## a. Framework para pruebas

**Respuesta:** se definió un framework de pruebas por capa, según la pirámide de automatización, adicional se tendrá en cuenta un paquete de herramientas para las pruebas no funcionales.

### Frameworks por capa

| Capa | Nivel unitario | Nivel integración | Nivel E2E |
|---|---|---|---|
| **Backend (Go)** | `testing` (estándar) + **Testify** | `net/http/httptest` + **Testcontainers-Go** | — |
| **Web (Angular)** | **Vitest** + Testing Library | Testing Library | **Playwright** |
| **Móvil (Kotlin)** | **JUnit 5** + **MockK** | Robolectric | **Espresso** + Compose UI Test |

### Herramientas transversales (pruebas no funcionales)

| Herramienta | Tipo de prueba | Objetivo |
|---|---|---|
| **k6** | Rendimiento: carga, estrés y picos de 100× | OBJ 08 |
| **Toxiproxy** | Resiliencia: inyección de latencia y fallos en dependencias | OBJ 09 |
| **Schemathesis** | Contrato: validación contra especificación OpenAPI | OBJ 05 |
| **OWASP ZAP** | Seguridad: análisis dinámico (DAST) | OBJ 10 |
| **Dependabot** | Seguridad: dependencias vulnerables | OBJ 10 |
| **GitHub Actions** | Orquestación: ejecución en cada PR y corrida nocturna | OBJ 03 |


### Metas de cobertura

- Backend Go: **≥ 70 %** .
- Web y móvil: **≥ 70 %** .
- Ningún *pull request* puede integrarse a la rama principal con pruebas fallidas.

---

## b. Framework para el componente web + test e internacionalización

**Respuesta:** **Angular**, con componentes standalone y estado gestionado con Signals, sobre TypeScript.

### Plan de testing

| Nivel | Herramienta | Alcance | Objetivo |
|---|---|---|---|
| Unitario / componente | **Vitest** + Testing Library | Lógica de componentes, servicios y validaciones del portal | OBJ 02 (≥ 70 % cobertura) |
| Extremo a extremo | **Playwright** | Tres flujos críticos: cotización y emisión de póliza, radicación y seguimiento de siniestro, incorporación de socio B2B. Mínimo tres escenarios por flujo (happy path y manejo de errores) | OBJ 06 |
| Accesibilidad | **axe-core** sobre Playwright | Back-office usado a diario por asesores y operaciones | Refuerza OBJ 11 |


### Alineación con internacionalización

Se adopta **Transloco** como librería de i18n, en lugar del `@angular/localize` nativo.

| Aspecto | Solución |
|---|---|
| Externalización de textos | **Transloco** — diccionarios JSON por idioma, cargados en tiempo de ejecución |
| Cambio de idioma | En caliente, sin recargar la aplicación ni redesplegar |
| Fechas, números y moneda | API **`Intl`** nativa del navegador, según el *locale* activo |
| Multimoneda | `Intl.NumberFormat` con COP, MXN, CLP y PEN |

**¿Por qué Transloco y no el i18n nativo de Angular?** Con Aangular/localize se compila una versión distinta de la aplicación por cada idioma, y hay que desplegar y mantener cada una. Con Transloco se despliega una sola versión y los textos se cargan según el idioma que elija el usuario. Esto reduce el consumo de infraestructura, que es limitada en el proyecto, y facilita sumar México, Chile y Perú más adelante.
Esta combinación satisface **OBJ 12**, que exige verificar textos externalizados y formatos regionales de fecha, número y moneda con soporte multimoneda.

---

## c. Framework para el componente móvil + internacionalización

**Respuesta:** **Android nativo en Kotlin** con **Jetpack Compose** como toolkit de interfaz.

### Componentes del stack

| Necesidad | Librería |
|---|---|
| Interfaz declarativa | Jetpack Compose |
| Inyección de dependencias | Hilt |
| Cliente HTTP | Retrofit + OkHttp |
| Persistencia local | **Room** (SQLite embebido) |
| Sincronización en segundo plano | WorkManager |
| Biometría | AndroidX Biometric |
| Cámara | CameraX |
| Notificaciones push | Firebase Cloud Messaging |


### Alineación con test

| Nivel | Herramienta | Alcance | Objetivo |
|---|---|---|---|
| Unitario | **JUnit 5** + **MockK** | ViewModels, casos de uso y repositorios | OBJ 02 (≥ 70 % cobertura) |
| Flujos asíncronos | **Turbine** | Prueba determinista de `Flow` — sincronización *offline* de HA-04 | OBJ 07 |
| Android en JVM | **Robolectric** | Pruebas con dependencias de Android sin emulador; acelera CI | OBJ 02 |
| Interfaz Compose | **Compose UI Test** | Componentes de interfaz declarativa | OBJ 07 |
| Extremo a extremo | **Espresso** + emulador y dispositivo físico | Cámara, biometría, permisos y modo sin conexión con posterior sincronización. Mínimo tres escenarios por flujo | OBJ 07 |

La matriz de dispositivos combina teléfonos Android físicos del equipo con emuladores de Android Studio, para cubrir distintas versiones del sistema operativo.

### Alineación con internacionalización

Se emplea el **sistema de recursos nativo de Android**, mecanismo estándar de la plataforma que no requiere librerías adicionales.

| Aspecto | Solución |
|---|---|
| Externalización de textos | `res/values/strings.xml`, `values-es/`, `values-en/` |
| Selección de idioma | **Per-app language** (`AppCompatDelegate.setApplicationLocales`), independiente del idioma del sistema |
| Plurales | Recurso `<plurals>` de Android, con reglas correctas para español |
| Fechas y números | `DateTimeFormatter` y `NumberFormat` según el `Locale` activo |
| Multimoneda | `NumberFormat.getCurrencyInstance(Locale)` para COP, MXN, CLP y PEN |
| Escritura derecha-izquierda | Atributos `start`/`end` en lugar de `left`/`right` |



---

## d. Ambiente cloud para backend + herramientas para test

**Respuesta:** **AWS**, con cómputo en contenedores sobre **ECS Fargate** y cuatro ambientes diferenciados.

### Servicios de infraestructura

| Componente | Servicio | Justificación |
|---|---|---|
| Cómputo | **ECS Fargate** | Contenedores sin administrar servidores. Se descarta EKS (Kubernetes) por carga operativa desproporcionada para un equipo de cinco personas *part-time* |
| Entrada de API | **Amazon API Gateway** | Los *usage plans* y *API keys* proveen cuota y aislamiento por socio de forma nativa (implementa HA-01) |
| Caché distribuida | **ElastiCache (Redis)** | Perfiles actuariales en caché; sostiene el presupuesto de latencia de 250 ms |
| Base de datos | **RDS PostgreSQL (Multi-AZ)** | Núcleo relacional de pólizas, siniestros y socios; Multi-AZ cubre el RTO ≤ 10 min |
| Mensajería asíncrona | **Amazon SNS + Amazon SQS** | SNS publica los eventos de pago paramétrico, los cambios de estado de siniestros y los eventos de originación en tópicos por dominio; SQS entrega una cola estándar por consumidor (auditoría, notificaciones, reintentos de cobro) con *dead-letter queue*. Servicios regionales multi-AZ, sin broker que operar ni failover que probar y con pago por uso; reemplazan a RabbitMQ / Amazon MQ (ADR-01). Implementa HA-05 |
| Almacenamiento de objetos | **S3** | Fotos y video geoetiquetados de siniestros |
| Gestión de secretos | **AWS Secrets Manager** | Credenciales de socios y de proveedores externos |
| Observabilidad | **OpenTelemetry** → CloudWatch + X-Ray | Instrumentación *vendor-neutral*; permite cambiar de backend de observabilidad sin reinstrumentar |
| Infraestructura como código | **Terraform** | Infraestructura versionada y reproducible junto al código |
| Integración y despliegue continuos | **GitHub Actions** | Donde ya residen el repositorio y el tablero del proyecto |

### Ambientes

| Ambiente | Propósito | Composición |
|---|---|---|
| **Local** | Desarrollo diario | Docker Compose: PostgreSQL, Redis, LocalStack (emula SNS y SQS) y *stubs* del ecosistema externo. Sin consumo de nube |
| **Test / CI** | Validación automática en cada *pull request* | Efímero: Testcontainers levanta PostgreSQL real y LocalStack (SNS/SQS) por ejecución y los destruye al finalizar |
| **Staging** | Experimentos de arquitectura | Réplica reducida de producción; se aprovisiona y destruye por experimento |
| **Producción (demo)** | Entrega evaluable | Despliegue final del sistema completo mediante CI/CD |

Los cuatro ambientes se sostienen sobre **créditos gratuitos y educativos de AWS** y los minutos incluidos de GitHub Actions. Por esa restricción, *staging* no permanece encendido: se levanta únicamente durante las ventanas de experimentación y Fargate escala a cero fuera de ellas.

### Herramientas para test del backend

| Herramienta | Uso | Ambiente | Objetivo |
|---|---|---|---|
| **k6** | Carga escalonada de 500 a 50.000 cotizaciones/min; validación de p95 ≤ 250 ms | Staging | OBJ 08 |
| **Toxiproxy** | Latencia variable y caídas inyectadas sobre las dependencias simuladas | Local, CI, Staging | OBJ 09 |
| **Testcontainers** | PostgreSQL y LocalStack (SNS/SQS) efímeros por ejecución de pruebas | CI | OBJ 04 |
| **Schemathesis** | Validación de peticiones y respuestas contra la especificación OpenAPI | CI | OBJ 05 |
| **OWASP ZAP** | Análisis dinámico (DAST) sobre las APIs desplegadas | Staging (posterior al despliegue) | OBJ 10 |
| **Dependabot** | Análisis de dependencias vulnerables | Repositorio | OBJ 10 |

Todas las herramientas seleccionadas son de código abierto o cuentan con plan gratuito, en coherencia con el presupuesto del proyecto: no se contemplan servicios ni personal externo.
