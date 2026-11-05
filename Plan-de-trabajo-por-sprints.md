**Grupo 14 — Solventa** · Alcance comprometido: historias **Must** y **Should** de la [priorización](Priorización-Historias-de-usuario) — **51 ítems · 221 SP** (27 Must · 138 SP + 24 Should · 83 SP). Las 8 historias **Could** (18 SP) quedan fuera del alcance de las tres iteraciones (ver [alcance excluido](#alcance-excluido-las-could)).

**Reglas de conformación.**

1. **El orden global de la priorización se respeta estrictamente** (#1–#51): ningún ítem se adelanta a uno anterior, de modo que cada habilitador —historia de arquitectura o historia funcional prerrequisito— queda siempre en el mismo sprint o antes que sus consumidores.
2. **Sprints equilibrados por puntos de historia.** Los 221 SP se reparten en tres cortes de **76 / 73 / 72 SP**. Con tamaños Fibonacci y el orden fijo, este es el corte más parejo posible: la diferencia máxima entre sprints es de 4 SP.
3. **Los dos canales avanzan desde el inicio.** El móvil entra en el sprint 1 con el registro KYC y la autenticación biométrica; el sprint 2 concentra sus capacidades diferenciales (cámara geoetiquetada, push, billetera offline).
4. **Valor de negocio (suma 100).** Cada ítem del alcance recibe un valor proporcional a su tamaño y a su prioridad: `valor = 100 × SP × peso / Σ(SP × peso)`, con peso 2 para Must y 1 para Should, redondeado a un decimal y uniforme por clase (Must 3/5/8 SP = 1,7/2,8/4,4; Should 2/3/5/8 SP = 0,6/0,8/1,4/2,3). Los 51 ítems suman exactamente **100**: Sprint 1 = 42,3 · Sprint 2 = 37,7 · Sprint 3 = 20,0. Es la base de la gráfica de valor de cada semana (ver [evidencias del Sprint 1](Sprint-1-Evidencias-Semana-1)).

| Sprint | Semanas | Ítems | SP | Valor de negocio | Rango del orden global |
|---|---|---|---|---|---|
| Sprint 1 | 1–2 | 14 | 76 | 42,3 | #1–#14 |
| Sprint 2 | 3–4 | 16 | 73 | 37,7 | #15–#30 |
| Sprint 3 | 5–7 | 21 | 72 | 20,0 | #31–#51 |

El sprint 3 tiene la menor carga en puntos y una semana adicional: absorbe la integración final de los dos canales, las suites E2E completas (mínimo tres escenarios por flujo crítico, con Playwright y Espresso) y la estabilización de la entrega.

---

## Sprint 1 — Recorrido embebido completo, venta asistida y acceso móvil (76 SP · 14 ítems · semanas 1–2)

**Objetivo del sprint.** Al cierre, el recorrido insignia del enunciado funciona de extremo a extremo por el canal embebido (consentimiento → perfilamiento → oferta → aceptación → cobro → emisión → documento y notificación), con sus tres historias de arquitectura de latencia y disponibilidad debajo; el portal tiene autenticación por roles, cotización asistida y bandeja de decisión humana; y la app móvil permite registrarse con KYC y autenticarse con biometría. Son exactamente las capacidades que el equipo ya desriesgó en los experimentos (EC-D01, EC-D02, EXP-D03, EXP-L01) y prototipó en Figma, lo que hace viable el sprint más cargado del plan.

| # | Orden en el sprint | ID | Historia | SP | Prioridad | Valor de negocio | Detalle y criterios |
|---|---|----|----------|----|-----------|---|---|
| 1 | 1 de 14 | HU-W1.2-01 | Consentimiento en el flujo del crédito | 3 | Must | 1,7 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w12-01--consentimiento-explícito-dentro-del-flujo-del-crédito) |
| 2 | 2 de 14 | HA-L01 | Cotización embebida rápida bajo tráfico pico | 8 | Must | 4,4 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#ha-l01--cotización-embebida-rápida-bajo-tráfico-pico) |
| 3 | 3 de 14 | HA-D01 | Oferta continua ante caída de la fuente de datos externa | 8 | Must | 4,4 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#ha-d01--oferta-continua-ante-caída-de-la-fuente-de-datos-externa) |
| 4 | 4 de 14 | HU-W1.2-02 | Cálculo del perfil de riesgo individualizado | 8 | Must | 4,4 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w12-02--cálculo-del-perfil-de-riesgo-individualizado) |
| 5 | 5 de 14 | HU-W1.2-03 | Oferta personalizada en el flujo de originación | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w12-03--entrega-de-la-oferta-personalizada-en-el-flujo-de-originación) |
| 6 | 6 de 14 | HU-W1.3-01 | Aceptación de la oferta y disparo de la emisión | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w13-01--aceptación-de-la-oferta-y-disparo-de-la-emisión) |
| 7 | 7 de 14 | HA-D02 | Cobro de la prima sin pérdida ante caída de la pasarela de pago | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#ha-d02--cobro-de-la-prima-sin-pérdida-ante-caída-de-la-pasarela-de-pago) |
| 8 | 8 de 14 | HU-W1.3-02 | Cobro de la prima y activación de la cobertura | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w13-02--cobro-de-la-prima-y-activación-de-la-cobertura) |
| 9 | 9 de 14 | HU-W1.3-03 | Documento contractual y notificación | 3 | Must | 1,7 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w13-03--documento-contractual-y-notificación-de-emisión) |
| 10 | 10 de 14 | HA-S01 | Autenticación y autorización por roles | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#ha-s01--autenticación-y-autorización-por-roles) |
| 11 | 11 de 14 | HU-W1.1-01 | Cotización asistida por asesor | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w11-01--generación-de-cotización-asistida-por-asesor) |
| 12 | 12 de 14 | HU-W1.1-02 | Bandeja de solicitudes a decisión humana | 5 | Must | 2,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-w11-02--bandeja-de-solicitudes-enrutadas-a-decisión-humana) |
| 13 | 13 de 14 | HU-M1.1-01 | Registro con verificación de identidad (KYC) | 8 | Must | 4,4 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-m11-01--registrarse-en-solventa-con-verificación-de-identidad-biométrica-kyc) |
| 14 | 14 de 14 | HU-M1.1-02 | Autenticación con biometría del dispositivo | 3 | Must | 1,7 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs#hu-m11-02--autenticarse-en-la-aplicación-móvil-usando-la-biometría-del-dispositivo) |

### Base técnica del sprint 1 — infraestructura y CI/CD

El sprint 1 incluye, además de sus historias, el montaje del pipeline de pruebas y de la infraestructura. Son tareas técnicas —sin puntos de historia— que se ejecutan durante la semana 1 en paralelo con las primeras historias y que condicionan el *Definition of Done* de todas: **ninguna historia se cierra sin pasar por el pipeline**. La selección de herramientas es la ya definida en [frameworks y ambientes](frameworks).

**T1. Repositorio y flujo de trabajo**

- Estructura del repositorio por componente (`services/` para los microservicios Go, `web/` Angular, `mobile/` Kotlin, `infra/` Terraform), con workflows de GitHub Actions filtrados por ruta para no reconstruir lo que no cambió.

**T2. Ambiente local reproducible**

- `docker-compose` con PostgreSQL, Redis, LocalStack (SNS/SQS) y los *stubs* del ecosistema externo (Open Finance, Open Data, KYC y pasarela de pago), más Toxiproxy para inyectar latencia y fallos desde el primer día.
- `Dockerfile` *multi-stage* por servicio Go: la misma imagen corre en local, en CI y en AWS.

**T3. Integración continua (GitHub Actions)**

- **Backend Go:** `golangci-lint` → compilación → pruebas unitarias (`testing` + Testify) con umbral de cobertura ≥ 70 % como *gate* → pruebas de integración con Testcontainers-Go (PostgreSQL real + LocalStack efímeros) → pruebas de contrato con Schemathesis contra la especificación OpenAPI de cada servicio.
- **Web Angular:** ESLint → build de producción → Vitest + Testing Library con cobertura ≥ 70 %; los E2E de Playwright se incorporan al pipeline en cuanto exista el primer flujo navegable.
- **Móvil Kotlin:** ktlint → build del APK → JUnit 5 + MockK y Robolectric en JVM (sin emulador en CI).
- Regla de integración de la estrategia de pruebas: ningún cambio entra a `main` con pruebas fallidas.
- Corrida nocturna programada: suite completa de los tres componentes + E2E disponibles + revisión de dependencias.

**T4. Infraestructura como código (Terraform)**

- Módulos base: VPC en dos zonas de disponibilidad, ECR, clúster ECS Fargate, ALB con los health checks y el *deregistration delay* fijados por EXP-D03 (ADR-02), API Gateway con *usage plans* y *API keys* por socio (HA-01), RDS PostgreSQL Multi-AZ, ElastiCache Redis, SNS/SQS con *dead-letter queues*, S3, Secrets Manager y el *user pool* de Cognito con el *authorizer* JWT (HA-S01).
- Estado remoto de Terraform en S3 con bloqueo, y variables por ambiente (staging / producción demo).

**T5. Despliegue continuo (al integrar a `main`)**

- Pipeline de entrega: build de la imagen → push a ECR → despliegue *rolling* del servicio en ECS Fargate detrás del ALB, en el ambiente de producción (demo).
- El camino completo se prueba en la semana 1 con un servicio mínimo de *health check*, antes de que llegue la primera historia: el despliegue continuo queda operativo desde el inicio y no al final del sprint.

**T6. Observabilidad y operación**

- Instrumentación OpenTelemetry en los servicios Go exportando a CloudWatch y X-Ray; logs estructurados con identificador de correlación.
- Alarmas mínimas: errores 5xx del ALB, saturación de CPU/memoria de las tareas y estado de la réplica Multi-AZ.
- AWS Budgets con alerta de consumo, por la restricción de presupuesto acotado del proyecto.

**T7. Andamiaje de las aplicaciones**

- **Angular:** proyecto con componentes *standalone* y Signals, guardas de sesión y navegación por rol, y las pantallas estructurales que las historias presuponen (inicio de sesión del portal e inicios por rol).
- **Kotlin:** proyecto Jetpack Compose con Hilt, Retrofit/OkHttp, Room y WorkManager; navegación base y pantalla de acceso.
- **Contratos:** especificación OpenAPI inicial de los servicios del sprint (originación —con motor de rating y adaptadores de fuentes y de pasarela—, auditoría/consentimientos y notificaciones), que alimenta las pruebas de contrato de T3.

---

## Sprint 2 — Cumplimiento, núcleo de siniestros y capacidades diferenciales del móvil (73 SP · 16 ítems · semanas 3–4)

**Objetivo del sprint.** Cierra las obligaciones regulatorias en ambos canales (consulta y revocación biométrica del consentimiento desde la app, listado y revocación ≤ 5 min desde el portal de cumplimiento, registro de auditoría); construye el núcleo de siniestros (radicación con soportes, triage automático, evaluación y pago —reutilizando el mecanismo idempotente de HA-D02—); entrega las capacidades que justifican el canal móvil (captura geoetiquetada, asistente de radicación, push del pago paramétrico, billetera offline); incorpora el alta de socios B2B (ON-02); y arranca la posventa con el monitoreo de emisiones, la formalización del asesor y la renovación en línea.

| Bloque | Orden | ID | Historia | SP | Prioridad | # en el wiki | Detalle y criterios |
|---|---|---|---|---|---|---|---|
| **1. Cumplimiento de consentimientos** | 1 | HU-M1.3-01 | Consulta de consentimientos en movilidad | 5 | Must | #15 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-m13-01--consulta-de-consentimientos-de-open-finance-en-movilidad) |
| | 2 | HU-M1.3-02 | Revocación efectiva del consentimiento en movilidad | 5 | Must | #16 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-m13-02--revocación-efectiva-del-consentimiento-en-movilidad) |
| | 3 | HU-W4.2-01 | Listado de consentimientos (cumplimiento) | 3 | Must | #17 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w42-01--consultar-el-listado-de-consentimientos-de-open-finance-de-los-clientes) |
| | 4 | HU-W4.2-02 | Revocación de consentimiento desde el portal (≤ 5 min) | 5 | Must | #18 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w42-02--revocar-un-consentimiento-de-open-finance-desde-el-portal-de-cumplimiento) |
| **2. Auditoría** | 5 | HU-W4.1-01 | Consulta del registro de auditoría | 5 | Must | #27 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w41-01--buscar-y-consultar-el-registro-de-auditoría-de-una-póliza) |
| **3. Núcleo de siniestros** | 6 | HU-W2.1-01 | Radicación de siniestro con soportes | 3 | Must | #19 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w21-01--radicación-de-siniestro-con-soportes) |
| | 7 | HU-W2.2-01 | Cálculo automático de prioridad (triage) | 8 | Must | #20 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w22-01--cálculo-automático-de-prioridad-del-siniestro) |
| | 8 | HU-W2.2-03 | Evaluación, aprobación y pago del siniestro | 5 | Must | #21 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w22-03--evaluación-aprobación-y-pago-del-siniestro) |
| **4. Canal móvil de siniestros** | 9 | HU-M2.1-01 | Captura de evidencia con geoetiquetado | 5 | Must | #22 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-m21-01--captura-de-evidencia-multimedia-con-geoetiquetado-y-marca-de-tiempo) |
| | 10 | HU-M2.2-01 | Asistente guiado de radicación | 3 | Must | #23 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-m22-01--asistente-guiado-adaptativo-para-radicación-de-siniestros) |
| **5. Capacidades diferenciales del móvil** | 11 | HU-M1.2-01 | Billetera de pólizas con consulta offline | 5 | Must | #26 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-m12-01--consultar-pólizas-activas-y-coberturas-sin-conexión-a-internet) |
| | 12 | HU-M3.1-01 | Push del pago paramétrico automático | 5 | Must | #24 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-m31-01--notificación-push-del-pago-paramétrico-automático) |
| **6. Socios B2B** | 13 | HU-W3.1-01 | Generación de credenciales para socio nuevo | 5 | Must | #25 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w31-01--generación-de-credenciales-para-socio-nuevo) |
| **7. Posventa (Should)** | 14 | HU-W1.3-04 | Monitoreo de emisiones y gestión de excepciones | 5 | Should | #28 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w13-04--monitoreo-de-emisiones-y-gestión-de-excepciones) |
| | 15 | HU-W1.1-03 | Formalización de la compra por el asesor | 3 | Should | #29 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w11-03--formalización-de-la-compra-en-nombre-del-cliente) |
| | 16 | HU-W1.5-02 | Renovación en línea por el asegurado | 3 | Should | #30 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#user-content-hu-w15-02--renovación-en-línea-por-el-asegurado) |

Con el cierre de este sprint quedan entregadas las **27 Must completas** (138 SP): todo lo restante es Should.

---

## Sprint 3 — Posventa completa, asistencia y cierre de la entrega (72 SP · 21 ítems · semanas 5–7)

**Objetivo del sprint.** Completa la posventa del ciclo de vida de la póliza (renovaciones sobre el listado de próximas a vencer, endosos, cancelaciones); construye el ciclo de asistencia de punta a punta en el orden de sus dependencias (asignación de prestador, solicitud móvil, bandeja web que la atiende, seguimiento y cierre); entrega la experiencia móvil de siniestros (borrador offline con sincronización y consulta con la caché de HA-L02); suma las notificaciones restantes sobre la infraestructura de push del sprint 2; y cierra el tablero de socios. Al ser el sprint de tres semanas con la menor carga en puntos, reserva capacidad para la integración final, las suites E2E completas y la estabilización.

| # | Orden en el sprint | ID | Historia | SP | Prioridad | Valor de negocio | Detalle y criterios |
|---|---|----|----------|----|-----------|---|---|
| 31 | 1 de 21 | HU-W1.5-01 | Consulta de pólizas próximas a vencer | 2 | Should | 0,6 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w15-01--consulta-de-pólizas-próximas-a-vencer) |
| 32 | 2 de 21 | HU-W1.5-03 | Renovación asistida con recotización | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w15-03--renovación-asistida-con-recotización) |
| 33 | 3 de 21 | HU-W1.4-01 | Solicitud de modificación (autogestión) | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w14-01--solicitud-de-modificación-por-el-asegurado-autogestión) |
| 34 | 4 de 21 | HU-W1.4-02 | Aplicación controlada del endoso | 5 | Should | 1,4 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w14-02--aplicación-controlada-del-endoso) |
| 35 | 5 de 21 | HU-W1.6-01 | Cancelación con reembolso prorrateado | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w16-01--cancelación-de-póliza-con-reembolso-prorrateado) |
| 36 | 6 de 21 | HU-W1.6-02 | Cancelación automática por impago | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w16-02--cancelación-de-póliza-por-incumplimiento-de-pago) |
| 37 | 7 de 21 | HU-W2.1-02 | Consulta de estado del siniestro | 2 | Should | 0,6 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w21-02--consulta-de-estado-del-siniestro-por-el-cliente) |
| 38 | 8 de 21 | HU-W2.1-03 | Intervención del asesor en la aprobación | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w21-03--intervención-del-asesor-en-la-aprobación-de-la-radicación) |
| 39 | 9 de 21 | HU-W2.1-04 | Edición de la radicación devuelta | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w21-04--edición-de-la-radicación-devuelta) |
| 40 | 10 de 21 | HU-W2.2-02 | Cola de trabajo ordenada por prioridad | 2 | Should | 0,6 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w22-02--cola-de-trabajo-ordenada-por-prioridad) |
| 41 | 11 de 21 | HU-W2.3-01 | Asignación de prestador más cercano | 8 | Should | 2,3 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w23-01--asignación-de-prestador-más-cercano) |
| 42 | 12 de 21 | HU-M2.3-01 | Solicitud de asistencia (GPS + llamada) | 2 | Should | 0,6 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-m23-01--solicitud-de-asistencia-gps--llamada) |
| 43 | 13 de 21 | HU-W2.3-03 | Atención de solicitudes de asistencia entrantes | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w23-03--atención-de-solicitudes-de-asistencia-entrantes) |
| 44 | 14 de 21 | HU-W2.3-02 | Seguimiento y cierre del caso | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-w23-02--seguimiento-y-cierre-del-caso) |
| 45 | 15 de 21 | HU-M2.2-02 | Borrador local y sincronización offline | 8 | Should | 2,3 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-m22-02--borrador-local-y-sincronización-offline) |
| 46 | 16 de 21 | HA-L02 | Consulta ágil del estado del siniestro en la app móvil | 2 | Should | 0,6 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#ha-l02--consulta-ágil-del-estado-del-siniestro-en-la-app-móvil) |
| 47 | 17 de 21 | HU-M2.4-01 | Consulta y seguimiento del siniestro (móvil) | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#hu-m24-01--consulta-y-seguimiento-del-siniestro-móvil) |
| 48 | 18 de 21 | HU-M3.3-01 | Notificación por cambio de etapa | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#revisión-invest-32) |
| 49 | 19 de 21 | HU-M3.2-01 | Alertas de vencimiento de póliza | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#revisión-invest-33) |
| 50 | 20 de 21 | HU-W3.2-01 | Resumen del tablero para socios | 3 | Should | 0,8 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#revisión-invest-34) |
| 51 | 21 de 21 | HU-W3.2-03 | Disponibilidad y tiempos de respuesta de la API | 5 | Should | 1,4 | [Ver detalle](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/Refinamiento-HUs-y-HAs-Sprint-2-y-3#revisión-invest-35) |

---

## Alcance excluido: las Could

Se revisó ítem por ítem que ninguna historia Could sea prerrequisito de una Must o una Should. Las que sí lo eran ya fueron reubicadas en la priorización vigente: HU-W4.2-01 subió a Must como entrada de la revocación desde el portal, HU-W1.5-01 subió a Should como entrada de la renovación asistida y HU-M2.3-01 se adelantó para preceder a la bandeja web que consume sus solicitudes. Las ocho restantes no bloquean ningún recorrido:

| # | ID | Historia | SP | Por qué puede quedar fuera |
|---|----|----------|----|----------------------------|
| 52 | HU-W1.4-03 | Historial de endosos para auditoría | 2 | La trazabilidad regulatoria ya la cubre el registro de auditoría (HU-W4.1-01, Must); el historial es una vista de conveniencia. |
| 53 | HU-M1.2-02 | Certificado digital: visualizar y compartir | 3 | La billetera (HU-M1.2-01, Must) ya da la consulta de la póliza y el documento contractual queda disponible desde HU-W1.3-03; compartir el certificado es complementario. |
| 54 | HU-M2.4-02 | Estados vacíos y degradación en la consulta | 2 | La consulta móvil del siniestro (HU-M2.4-01) queda completa; los estados degradados adicionales son pulido de experiencia. |
| 55 | HU-M3.2-02 | Acceso directo a la renovación desde la alerta | 2 | La alerta (HU-M3.2-01) ya notifica el vencimiento y la renovación sigue disponible desde el portal (HU-W1.5-02). |
| 56 | HU-M3.3-02 | Indicación de acción pendiente | 2 | Complementa la notificación por cambio de etapa (HU-M3.3-01) sin condicionarla. |
| 57 | HU-W3.2-02 | Cotizaciones y pólizas por producto | 2 | El resumen del tablero (HU-W3.2-01) satisface la visibilidad de ON-02; el desglose por producto es profundización. |
| 58 | HU-W4.1-02 | Exportación del registro de auditoría (JSON) | 2 | La consulta en línea del registro (HU-W4.1-01, Must) satisface RC-03; la exportación es conveniencia. |
| 59 | HU-W3.1-02 | Ciclo de vida de credenciales y baja del socio | 3 | El alta con aislamiento (HU-W3.1-01, Must) habilita a los cinco socios de ON-02; la rotación y la baja no bloquean ningún recorrido. |

Si al ejecutar surge la necesidad real de alguna de ellas, entra al final del sprint 3 desplazando Should de menor orden, nunca antes.