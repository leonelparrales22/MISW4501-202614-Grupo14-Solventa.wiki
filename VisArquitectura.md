# Visión de Arquitectura — Solventa

## 1. Definición del Problema de Negocio

El mercado asegurador latinoamericano opera con baja penetración, procesos manuales y una experiencia de siniestros que erosiona la confianza del cliente. La regulación colombiana de Finanzas Abiertas (Decreto 1297/2022 y Circular 004/2024 de la SFC) abre la posibilidad de personalizar coberturas y precios a partir de la vida financiera real del cliente, pero exige una arquitectura diseñada desde el origen para soportarlo.

**Solventa** es una *insurtech* nativa en la nube, sin sistemas heredados, cuyo propósito es cotizar, suscribir, emitir y pagar siniestros de forma casi instantánea, embebiendo seguros en el punto de necesidad del cliente mediante integración vía API.

El problema central no es solo construir una aseguradora digital: es justificar y validar —con evidencia— cómo una arquitectura satisface simultáneamente **seis atributos de calidad exigentes**: latencia, escalabilidad, disponibilidad, seguridad, facilidad de modificación y facilidad de integración. Ningún estilo arquitectónico está prescrito; cada decisión debe defenderse frente a las tensiones reales del negocio.

**Meta de negocio a 36 meses:** 5 millones de pólizas activas, 30+ socios de distribución y un ratio combinado saludable soportado por suscripción basada en datos.

---

## 2. Objetivos de los Stakeholders

### Stakeholders internos

| Stakeholder | Interés clave |
|:---|:---|
| **CEO / Junta directiva** | Time-to-market, costo unitario, continuidad del negocio y reputación. |
| **CTO / Arquitectura** | Evolvabilidad, sostenibilidad técnica y control del costo de la nube. |
| **Actuaría / Riesgo** | Trazabilidad y explicabilidad del pricing y de las decisiones de suscripción. |
| **Producto y crecimiento** | Velocidad para lanzar nuevos ramos; latencia de cotización embebida (p95 ≤ 250 ms). |
| **Operaciones y siniestros** | Automatización, disponibilidad del canal de siniestros y tiempos de respuesta. |
| **CISO** | Confidencialidad, gestión de consentimiento, superficie de ataque y cumplimiento normativo. |
| **Cumplimiento y legal** | Cumplimiento de Ley 1581, Decreto 1297 y Circular 004 SFC. |
| **CFO** | Costo total de propiedad y previsibilidad del gasto en infraestructura. |
| **Equipos de desarrollo (SRE/Dev)** | Autonomía de despliegue, observabilidad y baja carga cognitiva. |

### Stakeholders externos

| Stakeholder | Interés clave |
|:---|:---|
| **Cliente asegurado final** | Inmediatez (cotización en segundos, emisión inmediata) y disponibilidad 24/7. |
| **Socios de distribución** | API confiable, baja latencia de cotización, aislamiento de carga por socio y seguridad de credenciales. |
| **Regulador (SFC)** | Solvencia, protección al consumidor y estándares de Finanzas Abiertas. |
| **Reaseguradoras** | Intercambio de datos de cartera y siniestralidad con exactitud y conciliación. |
| **Proveedores Open Finance / Open Data** | Contratos claros, calidad y disponibilidad de datos consentidos. |

---

## 3. Identificación de Riesgos

### Arquitectura

| # | Riesgo |
|:--|:---|
| **R1** | **Deuda técnica por elección arquitectónica prematura.** Estilo elegido sin análisis suficiente de trade-offs. |
| **R2** | **Erosión de fronteras del módulo.** Los límites entre componentes se difuminan con el tiempo. |
| **R3** | **Complejidad operativa de la arquitectura elegida.** Una arquitectura distribuida (microservicios/EDA) consume tiempo desproporcionado en operación. |

### Operaciones y calidad

| # | Riesgo |
|:--|:---|
| **R4** | **Incumplimiento del presupuesto de latencia.** Los stubs/mocks no representan fielmente la variabilidad real de Open Finance, KYC o pagos. |
| **R5** | **Evidencia insuficiente en experimentos.** Los experimentos no generan evidencia convincente de cumplimiento de los escenarios de calidad. |

### Equipo y alcance

| # | Riesgo |
|:--|:---|
| **R6** | **Alcance funcional superior a la capacidad del equipo.** 4 épicas web + 3 épicas móvil + experimentos pueden exceder la capacidad de 5 personas en 8 semanas. |
| **R7** | **Desfase entre diseño y construcción.** La arquitectura documentada no corresponde a la implementada. |

### Datos y consistencia

| # | Riesgo |
|:--|:---|
| **R8** | **Inconsistencia de datos entre componentes.** Con consistencia eventual, los recorridos críticos presentan estados difíciles de depurar. |
| **R9** | **Falta de trazabilidad y auditabilidad.** El linaje del perfilamiento y las decisiones de suscripción no quedan registrados de forma reconstruible. |

### Integración y APIs

| # | Riesgo |
|:--|:---|
| **R10** | **Versionado de API no planificado.** Cambios en APIs rompen el cliente web, el móvil o los socios simultáneamente. |

---

## 4. Restricciones de Negocio y Tecnología

### 4.1 Restricciones de negocio

| Restricción | Descripción |
|:---|:---|
| **Equipo de cinco personas** | Sin personal adicional (SRE, especialistas de seguridad, equipo de datos). Limita la velocidad de desarrollo y la profundidad de los experimentos. |
| **Ventana de ejecución por etapas** | **Etapa 1** (análisis y diseño): ~6 semanas, 03/08–18/09/2026. **Etapa 2** (desarrollo): ~8 semanas, 05/10–27/11/2026. |
| **Presupuesto acotado de infraestructura** | El despliegue y los experimentos deben ejecutarse sobre créditos gratuitos o de prueba de un proveedor cloud; sin presupuesto para infraestructura productiva. |
| **Integraciones externas simuladas** | Open Finance, KYC, pagos y socios embebidos se sustituyen por stubs/mocks/sandbox; limita la fidelidad de experimentos de latencia y disponibilidad. |
| **Marco regulatorio vigente y evolutivo** | El diseño debe cumplir Ley 1581/2012, Decreto 1297/2022, Circular 004/2024 SFC y PCI-DSS. La normativa de Finanzas Abiertas sigue madurando y puede requerir ajustes. |
| **Alcance acotado** | Fuera del alcance: integraciones con proveedores reales, socios externos, expansión internacional, certificaciones regulatorias de producción y mantenimiento post-entrega. |

### 4.2 Restricciones de tecnología

| Restricción | Descripción |
|:---|:---|
| **Proyecto greenfield** | Arquitectura construida desde cero; sin restricciones de compatibilidad con sistemas existentes. |
| **Nube primero** | Infraestructura elástica, multi-zona y con posibilidad multi-región, ejecutada sobre créditos gratuitos o de prueba. |
| **Estilo arquitectónico: decisión justificada del equipo** | El equipo selecciona el estilo (monolito modular, microservicios, EDA o híbrido), pero debe justificar la elección con evidencia cuantitativa frente a los seis atributos de calidad. La decisión no es libre: debe estar respaldada por experimentos. |
| **Stack tecnológico definido y fijo** | Una vez iniciada la Etapa 2, el stack queda fijo: **Go** (backend), **TypeScript** (cliente web), **Kotlin** (cliente móvil). Cualquier cambio requiere justificación formal y evaluación de impacto en cronograma. |
| **CI/CD obligatorio desde Etapa 1** | Integración y despliegue continuos configurados antes del hito H4 (18/09/2026). |
| **Dos clientes con capacidades diferenciadas** | Cliente web (gestión completa) y cliente móvil (modo offline, biometría, cámara, geolocalización). No son intercambiables. |
| **SLOs como restricciones de diseño** | Las metas de rendimiento (p. ej. p95 ≤ 250 ms en cotización, disponibilidad ≥ 99,97%, escalabilidad 100×) son restricciones que deben cumplirse y validarse con experimentos, no aspiraciones opcionales. |

---

## 5. Esfuerzo Estimado

**Duración total:** ~14 semanas calendario · **Equipo:** 5 personas · **Roles:** Arquitectura, Desarrollo Web (Go + TypeScript), Desarrollo Móvil (Kotlin), Infraestructura

| Etapa / Semana | Fase / Actividad | Descripción | Responsable(s) | Duración estimada | Tipo |
|:---|:---|:---|:---|:---|:---|
| **E1 · S1** | Visión y constitución | Acta de constitución, épicas, roles y documento de visión de arquitectura. | Arquitectura | 1 semana | Part-time |
| **E1 · S2–S4** | Diseño de arquitectura | Selección y justificación del estilo; vistas C4 (contexto, contenedor, componente); ADRs y registro de trade-offs. | Arquitectura, Desarrollo Web | 3 semanas | Part-time |
| **E1 · S4–S5** | Escenarios de calidad y plan de experimentos | Formulación de hipótesis medibles para los 6 atributos de calidad; diseño del plan de experimentos (carga, resiliencia, caos, spikes). | Arquitectura, Infraestructura | 2 semanas | Part-time |
| **E1 · S5–S6** | Experimentos de arquitectura + CI/CD | Experimentos de latencia, escalabilidad, disponibilidad y seguridad; recopilación de evidencia cuantitativa; configuración de CI/CD. | Arquitectura, Infraestructura, Desarrollo Web | 2 semanas | Part-time |
| **E2 · S1–S2** | Web — Épica 1: Originación y ciclo de vida | Cotización asistida, oferta hipotecaria, emisión, endosos, renovación y cancelaciones. | Desarrollo Web | 2 semanas | Part-time |
| **E2 · S2–S3** | Web — Épica 2: Siniestros | Radicación y seguimiento, priorización automática (triage), asignación de peritos. | Desarrollo Web | 1,5 semanas | Part-time |
| **E2 · S1–S2** | Móvil — Épica 1: Identidad y autoservicio | Biometría (KYC), billetera de pólizas offline, gestión de consentimiento Open Finance. | Desarrollo Móvil, Desarrollo Web | 1,5 semanas | Part-time |
| **E2 · S2–S3** | Móvil — Épica 2: Siniestros en campo | Cámara geoetiquetada, formulario guiado, asistencia con prestadores, consulta de estado. | Desarrollo Móvil, Desarrollo Web | 1,5 semanas | Part-time |
| **E2 · S3–S5** | Integración simulada con ecosistema externo | Stubs/mocks de Open Finance, Open Data, KYC, pagos, firma electrónica, telemetría/IoT y socios embebidos. | Desarrollo Web, Infraestructura | 3 semanas | Part-time |
| **E2 · S5–S6** | Web — Épica 3: Gestión B2B socios | Incorporación de socios, credenciales, tablero de desempeño de integraciones. | Desarrollo Web | 1 semana | Part-time |
| **E2 · S6–S7** | Web — Épica 4: Analítica y cumplimiento | Auditoría de decisiones de suscripción/pricing, gestión de consentimientos Open Finance. | Desarrollo Web | 1 semana | Part-time |
| **E2 · S6–S7** | Móvil — Épica 3: Notificaciones | Push de pago paramétrico automático, alertas de vencimiento, notificación de estado del siniestro. | Desarrollo Móvil, Desarrollo Web | 0,5 semanas | Part-time |
| **E2 · S7** | Experimentos de modificabilidad e integración | Experimentos de facilidad de modificación e integración; cierre de ADRs y registro de trade-offs. | Arquitectura, Infraestructura | 0,5 semanas | Part-time |
| **E2 · S8** | Despliegue final y cierre | Sistema completo en la nube con CI/CD; integración web + móvil verificada; documentación finalizada. | Arquitectura, Infraestructura | 1 semana | Part-time |

## 6. Modelo de Contexto

<img width="966" height="769" alt="image" src="https://github.com/user-attachments/assets/18677c28-2607-40cf-bb51-723f3143f47b" />


## 7. Modelo de Dominio

<img width="1033" height="731" alt="image" src="https://github.com/user-attachments/assets/087ffbb4-c477-4afc-815d-4cfd51e9850a" />


## 8. Modelo de Componentes

<img width="1513" height="791" alt="image" src="https://github.com/user-attachments/assets/15cce51f-a1b3-4572-88fc-881859d7f5f2" />


## 9. Modelo de Despliegue

<img width="1337" height="833" alt="image" src="https://github.com/user-attachments/assets/0b275231-0551-4212-9a8c-5598ab2da2bb" />

## 10. Modelo de Concurrencia

<img width="1281" height="741" alt="image" src="https://github.com/user-attachments/assets/1debbc85-ae22-42ab-89fc-648791b9f729" />


