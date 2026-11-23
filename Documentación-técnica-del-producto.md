**Grupo 14 — Solventa** · Proyecto Final 2 · Documentación técnica del producto construido (corte: cierre del Sprint 3, 22 nov 2026).

Esta página es la puerta de entrada técnica a Solventa. Cuenta qué construimos, cómo está organizado el código, cómo se ejecuta y se prueba, y dónde está el detalle de cada parte. Para quien usa el producto, la guía es el [Instructivo de usuario](Instructivo-de-usuario). La arquitectura, con sus modelos y su justificación, está en [Arquitectura final](Arquitectura_final).

## 1. Qué es Solventa

Solventa es una aseguradora digital que vende seguros embebidos en el proceso de compra de un aliado (un banco o un comercio) y que atiende al cliente después de la venta: pólizas, renovaciones, cambios, cancelaciones, siniestros y asistencia en sitio. Se apoya en datos de Finanzas Abiertas para perfilar el riesgo en línea.

El producto tiene tres piezas que usan las personas y una que no se ve:

| Pieza | Para quién | Repositorio |
|---|---|---|
| **Portal web** | Asegurado, asesor comercial, analista de operaciones y socio comercial. Incluye la demo del canal embebido del aliado | [FrontWeb](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb) (Angular) |
| **App móvil** | Asegurado, para lo que hace en la calle: siniestros con fotos y ubicación, asistencia, pólizas sin conexión y avisos | [Movil](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil) (Kotlin) |
| **API para socios** | Los aliados que integran la cotización en su propio canal | Expuesta por el API Gateway del backend |
| **Backend e infraestructura** | Los cinco microservicios, los simuladores de terceros y la infraestructura en AWS | [Solventa](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa) (Go + Terraform) |

**Alcance entregado:** los 51 ítems comprometidos en los tres sprints (221 puntos), entre historias de usuario y de arquitectura, con el valor de negocio completo. El detalle por sprint está en las páginas de evidencias del [Sprint 1](Sprint-1-Evidencias-Semana-2), el [Sprint 2](Sprint-2-Evidencias-Semana-4) y el [Sprint 3](Sprint-3-Evidencias-Semana-7).

## 2. Arquitectura en una vista

```mermaid
flowchart LR
    subgraph Clientes
        W["Portal web<br/>Angular · S3 + CloudFront"]
        M["App móvil<br/>Kotlin · Android"]
        P["Sistema del socio<br/>API key"]
    end
    subgraph AWS
        G["API Gateway<br/>Cognito · usage plans"]
        A["ALB interno"]
        subgraph ECS["ECS Fargate"]
            O["origination"]
            C["claims"]
            PA["partners"]
            AU["audit"]
            N["notifications"]
        end
        DB[("RDS PostgreSQL<br/>un esquema por servicio")]
        R[("ElastiCache Redis")]
        Q["SNS + SQS<br/>eventos con outbox"]
        S3[("S3<br/>evidencia, soportes, documentos")]
    end
    X["Stubs de terceros<br/>Open Finance, KYC, pagos, core de pólizas…"]
    FCM["Firebase Cloud Messaging"]

    W --> G
    M --> G
    P --> G
    G --> A --> ECS
    ECS --> DB
    O --> R
    C --> R
    ECS <--> Q
    C --> S3
    O --> S3
    ECS --> X
    N --> FCM --> M
```

- **Estilo:** capas (clientes, gateway, lógica de negocio, persistencia) con microservicios separados por capacidad de negocio, y publicador/suscriptor para lo que no necesita respuesta inmediata.
- **Entrada única:** todo pasa por Amazon API Gateway. Las personas se autentican con Amazon Cognito (OIDC) y los socios con *API key* y cuota por plan.
- **Datos:** cada servicio es dueño de su base de datos y ningún servicio lee la de otro. Entre servicios la consistencia es eventual, con eventos en SNS/SQS publicados por *transactional outbox* y consumidos de forma idempotente.
- **Terceros:** Open Finance, Open Data, KYC, pasarela de pagos, firma electrónica, core de pólizas, IoT y correo se simulan con `stubs/`. Cada llamada va detrás de un adaptador con *circuit breaker*, 120 ms de presupuesto y corte a 700 ms.

Los atributos que guiaron el diseño fueron latencia y disponibilidad. Los experimentos que lo respaldan están en [Experimentos de arquitectura (final)](Experimentos-de-Arquitectura_final).

## 3. Los cinco microservicios

| Servicio | De qué se encarga | Historias principales |
|---|---|---|
| `origination` | Cotización y perfilamiento en línea, tarificación, emisión, cobro de la prima, bandeja de decisión humana, renovaciones, endosos, cancelaciones y tablero del socio | HU-W1.x, HU-W3.2-01, HU-M1.2-01, HU-M3.2-01, HA-L01, HA-D01, HA-D02 |
| `claims` | Radicación desde la web y la app, evidencia con ubicación, triage, revisión del asesor, evaluación y pago, prestadores, asistencia en sitio, seguimiento y cierre, siniestros paramétricos | HU-W2.x, HU-M2.x, HA-L02 |
| `partners` | Alta de socios, credenciales, cuotas y desempeño técnico de su API | HU-W3.1-01, HU-W3.2-03 |
| `audit` | Registro inmutable de las decisiones de suscripción y de los consentimientos de Open Finance, con su revocación | HU-W4.x, HU-W1.2-01, HU-M1.3-x |
| `notifications` | Notificaciones *push* a la app por Firebase Cloud Messaging | HU-M3.x |

Cada servicio sigue **Puertos y Adaptadores**: el dominio y los casos de uso no dependen de la base de datos, del HTTP ni de AWS. Las fronteras se revisan solas en el CI con `depguard`: si un servicio importa a otro, el *lint* falla. La estructura de carpetas está en el [README del backend](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa#estructura-de-un-servicio-puertos-y-adaptadores) y cada servicio tiene su propio README con su estado, sus módulos y sus variables de entorno.

## 4. Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Go 1.23, `chi`, `pgx`, Testify, Testcontainers |
| Portal web | Angular 22 (componentes *standalone*, Signals, sin Zone.js), TypeScript, Transloco (es-CO y en-US), Leaflet, Vitest, Playwright y axe-core |
| App móvil | Kotlin, Jetpack Compose, Hilt, Retrofit, Room (sin conexión), WorkManager (sincronización), CameraX, Biometric, Firebase Cloud Messaging, Kover |
| Nube | AWS: API Gateway, Cognito, ALB, ECS Fargate, RDS PostgreSQL, ElastiCache Redis, SNS/SQS, S3, Secrets Manager, CloudWatch y CloudFront |
| Infraestructura como código | Terraform 1.11 con estado remoto en S3 |
| CI/CD | GitHub Actions con OIDC hacia AWS, sin credenciales guardadas |

## 5. Contratos y documentación de cada parte

| Qué | Dónde |
|---|---|
| Contrato de cada API (OpenAPI 3) | `services/<servicio>/api/openapi.yaml` en el backend, validado con Schemathesis |
| Guía de cada contrato para los clientes, por historia | [`docs/contratos`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/docs/contratos) (45 documentos, con ejemplos reales de petición y respuesta) |
| Autenticación, roles y errores comunes | [`docs/api`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/docs/api/README.md) |
| Catálogo de eventos (quién publica, quién consume y su forma) | [`docs/events`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/docs/events) |
| Decisiones del repositorio y su motivo | [`docs/decisions`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/docs/decisions/README.md) y [Recopilación de decisiones de arquitectura](Recopilación-Decisiones-de-Arquitectura) |
| Operación: qué hacer ante una alarma o una falla | [`docs/runbooks`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/docs/runbooks/README.md) |
| Infraestructura (módulos, ambientes, estado remoto) | [`infra/README.md`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/infra/README.md) |
| Pantallas del portal: ruta, rol, carpeta e historia de cada una | [`docs/pantallas.md`](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/blob/develop/docs/pantallas.md) del portal |
| Cómo está armado el portal (capas, sesión, i18n, despliegue) | [`docs/arquitectura.md`](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/blob/develop/docs/arquitectura.md) del portal |
| Cómo se instala y se compila la app | [README de la app](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil#readme) |

## 6. Cómo ejecutarlo

### 6.1 En local

**Backend.** Se necesita Go 1.23 o superior, Docker y `golangci-lint` v2.

```bash
git clone https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa.git
cd MISW4501-202614-Grupo14-Solventa
make lint && make test && make build      # binarios en bin/
```

Cada servicio arranca con `go run ./services/<servicio>/cmd/<servicio>` y lee su configuración de variables de entorno. Sin `DATABASE_URL` guarda los datos en memoria, lo que sirve para probar rápido. La tabla de variables está en el README de cada servicio.

La forma más corta de ver una historia completa funcionando es su recorrido de punta a punta en contenedores, en `tests/e2e/<historia>/run.sh`. El script levanta el servicio real con PostgreSQL, Moto (Cognito y S3 locales), los *stubs* y Toxiproxy, recorre los criterios de aceptación y apaga todo al terminar.

**Portal web.** Se necesitan Node.js 24 y npm 11.

```bash
git clone https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb.git
cd MISW4501-202614-Grupo14-Solventa-FrontWeb
npm ci
npm start                  # http://localhost:4200
```

En local, el portal habla con el backend en `localhost:8080` (por `proxy.conf.json`) y con el Cognito local de Moto en `localhost:5100`. Los recorridos de usuario (`npm run e2e`) no necesitan backend, porque simulan el API Gateway.

**App móvil.** Se abre la carpeta del repositorio en Android Studio y se ejecuta en un emulador o un teléfono con Android 8.0 o superior. El paso a paso, con los problemas comunes del primer *sync*, está en el [README de la app](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil#2-how-to).

### 6.2 En la nube

Tenemos dos ambientes en AWS, definidos con Terraform:

| Ambiente | Para qué | Cómo se enciende |
|---|---|---|
| `staging` | Validar historias y ventanas de experimentos. Se crea y se destruye para ahorrar créditos | `scripts/environment/up.sh staging` y `down.sh staging` |
| `production-demo` | La demo evaluable. El sitio del portal y el *user pool* de Cognito son permanentes; lo demás se enciende para la sesión | `up.sh production-demo --confirm-production-demo` |

`up.sh` enciende el ambiente en orden: plataforma, base de datos, portal, servicios, front y una prueba de humo. Las fases y sus opciones están en el [README de scripts](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/scripts/README.md).

Los usuarios de prueba son uno por rol (asegurado, asesor, operaciones y socio). Viven en el *user pool* permanente y sus contraseñas no están en ningún repositorio.

## 7. Integración y despliegue continuo

| Repositorio | En cada PR y en `develop` | Al llegar a `main` |
|---|---|---|
| Backend | `backend-ci`: *lint*, compilación, pruebas con cobertura por paquete y reporte por prueba | `backend-cd`: publica las imágenes en ECR y despliega en staging con Terraform |
| Portal web | `CI · Cliente web`: *lint*, compilación, pruebas unitarias con umbral de 70 % y recorridos en el navegador con axe-core | `cd-portal`: publica el sitio en S3 y refresca CloudFront |
| App móvil | `CI · Cliente móvil`: Android Lint, compilación y pruebas con umbral de 70 % en Kover; deja el APK como artefacto | `Publicar APK` con cada tag `v*` |

Las tres tienen además una corrida nocturna: los recorridos completos y `npm audit` en web, y las pruebas de interfaz en emulador en la app.

El flujo de ramas es GitFlow: cada historia en `feature/<ID>-<descripción>` con el mismo nombre en los repositorios que toca, PR con *squash* a `develop` y, al cerrar cada sprint, PR de *release* con *merge commit* a `main`. Las versiones publicadas son la 1.0.0, la 2.0.x y la 3.0.0 en backend y portal, y la 0.1.0, la 0.2.x y la 0.3.0 en la app.

## 8. Pruebas

Al cierre del Sprint 3 hay **7 520 pruebas automáticas** en verde. La estrategia completa está en [Estrategia de pruebas](Estrategia-de-Pruebas-v-1.2).

| Tipo | Backend | Portal web | App móvil |
|---|---|---|---|
| Unitarias | `testing` + Testify, con dobles escritos a mano | Vitest + Testing Library (2 360) | JUnit + MockK + Turbine |
| Integración | `httptest` y PostgreSQL real con Testcontainers, una por criterio de aceptación | — | Base local (Room) y sus migraciones |
| Recorridos de usuario | Recorridos en contenedores por historia (`tests/e2e`) | Playwright con axe-core (257) | Compose UI Test en emulador |
| Contrato | Schemathesis contra el OpenAPI de cada servicio | — | — |
| No funcionales | k6 (carga), Toxiproxy (fallas de terceros) y ZAP (seguridad), en `tests/` | — | — |
| **Cobertura** | **89,0 %** de sentencias | **97,7 %** de líneas | **84,0 %** de líneas |

## 9. Seguridad

- **Identidad:** Cognito con cuatro grupos (`insured`, `advisor`, `operations`, `partner`). El API Gateway valida el token y cada servicio vuelve a revisar el rol de cada ruta.
- **Socios:** *API key* por socio, con cuota diaria y aislamiento: un socio nunca ve datos de otro. El secreto se muestra una sola vez y se puede rotar.
- **Datos:** cifrado en tránsito (TLS) y en reposo (RDS, S3 y Secrets Manager). Las contraseñas y llaves viven en Secrets Manager, nunca en el código.
- **Archivos:** la evidencia y los soportes se suben directo a S3 con URL firmada de corta duración, y el servicio verifica tipo, tamaño y resumen de integridad.
- **Trazabilidad:** las decisiones de suscripción y los consentimientos quedan en registros de solo inserción, que la base de datos no deja modificar ni borrar.
