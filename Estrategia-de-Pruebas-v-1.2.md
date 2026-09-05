> **Versión 1.1** — Actualiza la versión 1.0 con: (i) pruebas unitarias sobre la totalidad de los componentes desarrollados, con cobertura superior al 70 % en todas las capas (retroalimentación de la semana 2); (ii) pruebas de accesibilidad (OBJ 13); (iii) los frameworks, herramientas y ambientes definidos por el equipo en la semana 3.

> **Versión 1.2** — Actualiza la versión 1.1 con: (i) cambio en el tipo de canal de comunicacion asincrona, de RabbitMq a Amazon SNS + SQS
# 1. Aplicación Bajo Pruebas

## 1.1. Nombre Aplicación: Solventa

## 1.2. Versión: 0.1 (Etapa 1 — análisis y diseño)

El sistema se encuentra actualmente en etapa de análisis y diseño (Etapa 1 del proyecto). La versión 0.1 corresponde a la línea base de arquitectura sobre la cual se ejecutarán los experimentos.

## 1.3. Descripción

Solventa es una insurtech nativa en la nube y sin sistemas heredados, que distribuye seguros embebidos a través de socios comerciales mediante integración vía API (modelo B2B). Su propósito es cotizar, suscribir, emitir y gestionar siniestros de forma casi instantánea, personalizando coberturas y precios a partir de datos de Finanzas Abiertas obtenidos con el consentimiento del cliente, en cumplimiento de la Ley 1581 de 2012, el Decreto 1297 de 2022 y la Circular 004 de 2024 de la SFC.

La solución comprende tres frentes: (i) un cliente web para la operación del negocio, la atención de siniestros, la gestión B2B de socios y la analítica de cumplimiento; (ii) un cliente móvil para el autoservicio del asegurado, con autenticación biométrica, billetera de pólizas con modo sin conexión y reporte de siniestros en campo; y (iii) un conjunto de servicios de backend expuestos vía API que orquestan la integración con el ecosistema externo (Open Finance / Open Data, KYC/AML, pasarela de pagos y firma electrónica), el cual se simula durante el proyecto mediante stubs, mocks y entornos sandbox.

El reto central del proyecto es demostrar, con evidencia cuantitativa, que la arquitectura satisface simultáneamente seis atributos de calidad: latencia, escalabilidad, disponibilidad, seguridad, facilidad de modificación y facilidad de integración. Por esta razón, la presente estrategia integra tanto las pruebas de software tradicionales como los experimentos de arquitectura definidos en el plan del proyecto.

## 1.4. Funcionalidades Core

Las funcionalidades base de la aplicación bajo pruebas corresponden a las épicas definidas por el equipo en la semana 1, cuatro para el cliente web y tres para el cliente móvil:

- Web — Originación y ciclo de vida de la póliza: cotización y venta asistida por asesor, generación de oferta personalizada de vida hipotecario, emisión, modificaciones (endosos), renovación y cancelaciones con reembolso.

- Web — Atención y resolución de siniestros: radicación y seguimiento por parte del asegurado, priorización automática (triage) y asignación y seguimiento de peritos y talleres.

- Web — Gestión B2B para socios comerciales (seguro embebido): incorporación de socios, gestión de credenciales y tablero de desempeño de las integraciones.

- Web — Analítica, cumplimiento y trazabilidad: auditoría de las decisiones de suscripción y pricing, y gestión de los consentimientos de Open Finance.

- Móvil — Identidad y autoservicio del asegurado: identidad digital con biometría, billetera de pólizas con modo sin conexión y gestión del consentimiento desde el dispositivo.

- Móvil — Reporte y seguimiento de siniestros en campo: captura de evidencia con cámara geoetiquetada, reporte guiado paso a paso, solicitud de asistencia con prestadores cercanos y consulta del estado del siniestro.

- Móvil — Notificaciones y experiencia proactiva: push de pago paramétrico automático, alertas de vencimiento y renovación, y notificación de cambios de estado del siniestro.

## 1.5. Diagrama de Arquitectura

El diagrama de arquitectura corresponde al modelo de componentes, complementado por el modelo de despliegue.

[Diagrama de Componentes — Modelos de Arquitectura](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/modelos-patrones#diagrama-de-componentes)

[Diagrama de Despliegue — Modelos de Arquitectura](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/modelos-patrones#diagrama-de-despliegue)

## 1.6. Diagrama de Contexto

[Modelo de Contexto — Modelos de Arquitectura](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/modelos-patrones#modelo-de-contexto)

## 1.7. Modelo de Datos
- [Modelo de Dominio — Visión de Arquitectura](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/VisArquitectura#7-modelo-de-dominio)
## 1.8. Modelo de GUI
Los diseños de interfaz gráfica de los clientes web y móvil aún no se han elaborado, dado que el proyecto se encuentra en etapa de análisis y diseño. Esta sección se actualizará con el enlace a los mockups cuando estén disponibles

## 1.9. Componentes a probar

La siguiente lista de componentes se deriva del backlog de arquitectura (historias HA-01 a HA-05), de las épicas del producto y de la EDT del proyecto. Las pruebas unitarias cubren la totalidad de los componentes de software desarrollados por el equipo (backend, cliente web y cliente móvil); los componentes administrados o de terceros (API Gateway, broker, bases de datos) se validan mediante pruebas de integración.

| **Componente**                          | **Descripción**                                                                                            | **Origen**                    | **Foco principal de pruebas**                           |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------|---------------------------------------------------------|
| API Gateway                             | Punto único de entrada a los servicios, con limitación de tasa (rate limiting) y caché distribuida. Componente administrado. | HA-01                         | Integración, rendimiento, seguridad                     |
| Servicio de originación                 | Cotización y venta asistida, generación de oferta, emisión, endosos, renovación y cancelaciones.           | Épica web 1                   | Unitarias, integración, E2E, rendimiento (p95 ≤ 250 ms) |
| Servicio de siniestros                  | Radicación, priorización automática (triage), asignación de peritos y eventos de pago paramétrico.         | Épicas web 2 y móvil 2; HA-05 | Unitarias, integración, E2E, resiliencia                |
| Servicio de gestión de socios B2B       | Incorporación de socios, gestión de credenciales y tablero de desempeño de integraciones.                  | Épica web 3                   | Unitarias, integración, seguridad, E2E                  |
| Servicio de auditoría y consentimientos | Registro inmutable de decisiones de suscripción/pricing y trazabilidad de consentimientos de Open Finance. | Épica web 4; HA-03            | Unitarias, integración (integridad y trazabilidad)      |
| Adaptadores de integración externa      | Conectores hacia los servicios externos, con circuit breakers y manejo de degradación.                     | HA-02                         | Unitarias, contrato, resiliencia                        |
| Stubs del ecosistema externo            | Simuladores de Open Finance / Open Data, KYC/AML, pasarela de pagos y firma electrónica.                   | EDT 3.3                       | Unitarias, contrato, inyección de fallos y latencia     |
| Servicio de notificaciones              | Envío de notificaciones push: pagos paramétricos, vencimientos y cambios de estado.                        | Épica móvil 3                 | Unitarias, integración, E2E                             |
| Cliente web (Angular / TypeScript)      | Portal de operación, siniestros, gestión B2B y analítica de cumplimiento.                                  | Épicas web 1–4                | Unitarias, E2E, usabilidad, accesibilidad, internacionalización |
| Cliente móvil (Kotlin / Android)        | Autoservicio del asegurado: biometría, billetera con modo sin conexión, cámara y notificaciones.           | Épicas móvil 1–3; HA-04       | Unitarias, E2E, sincronización offline, usabilidad, accesibilidad |
| Mensajería (Amazon SNS + SQS) | Canal de comunicación asíncrona entre servicios: los tópicos SNS transportan los eventos de pago paramétrico y los cambios de estado de siniestros, y las colas SQS (una por consumidor, con dead-letter queue) los entregan a auditoría y notificaciones. Componente administrado. | HA-05; vista de componentes | Integración (publicación y consumo de eventos, reentrega y DLQ), resiliencia |

Las tecnologías que materializan cada componente (Amazon API Gateway, ECS Fargate, RDS PostgreSQL, ElastiCache Redis, Amazon SNS y SQS) quedaron definidas en el documento *Definición de frameworks y ambientes* (semana 3) y se actualizaron en la semana 5 al reemplazar RabbitMQ por SNS + SQS.

# 2. Contexto de la estrategia de pruebas

## 2.1. Objetivos

A diferencia de una estrategia formulada sobre una aplicación existente, Solventa es un proyecto greenfield: al momento el sistema se encuentra en etapa de análisis y diseño. Por lo tanto, los objetivos son prospectivos: definen las metas de calidad que el proceso de pruebas deberá garantizar sobre el software que se construirá en la Etapa 2, así como sobre los experimentos de arquitectura de la Etapa 1. Los umbrales de rendimiento y disponibilidad provienen de los objetivos de nivel de servicio declarados como restricciones de diseño en la visión de arquitectura; los experimentos se ejecutarán sobre los escenarios de calidad que resulten seleccionados en la priorización de la semana 3.

**OBJ 01:** Alcanzar y mantener una cobertura de líneas de código **superior al 70 %** con pruebas unitarias en los servicios de backend (Go), incluyendo los adaptadores de integración y los stubs del ecosistema externo, al cierre de la Etapa 2, medida en el pipeline de integración continua.

**OBJ 02:** Alcanzar y mantener una cobertura de líneas de código **superior al 70 %** con pruebas unitarias en el cliente web (Angular / TypeScript) y en el cliente móvil (Kotlin) al cierre de la Etapa 2. Las pruebas unitarias cubren la totalidad de los componentes de software desarrollados por el equipo —backend, front web y aplicativo móvil—, no únicamente los componentes críticos.

**OBJ 03:** Integrar la ejecución automática de pruebas unitarias y análisis estático en GitHub Actions, de forma que ningún pull request pueda integrarse a la rama principal con pruebas fallidas, a partir del hito H4 (18/09/2026), fecha límite para la configuración de CI/CD.

**OBJ 04:** Construir pruebas de integración (nivel módulo) que validen la interacción de cada servicio con su capa de persistencia, la comunicación entre el API Gateway y los servicios de negocio, y la publicación y el consumo de eventos a través del broker de mensajería, para los componentes listados en el numeral 1.9.

**OBJ 05:** Implementar pruebas de contrato basadas en las especificaciones OpenAPI y AsyncAPI (EDT 2.3), que detecten rupturas de compatibilidad entre el backend, los clientes web y móvil y los socios embebidos, como mitigación del riesgo R10 (versionado de API no planificado).

**OBJ 06:** Construir un set de pruebas de extremo a extremo automatizadas para los flujos críticos del cliente web —cotización y emisión de póliza, radicación y seguimiento de siniestro, e incorporación de un socio B2B—, con al menos tres escenarios por flujo que cubran el happy path y el manejo de errores.

**OBJ 07:** Construir un set de pruebas de extremo a extremo automatizadas para los flujos críticos del cliente móvil, incluyendo la operación de la billetera de pólizas en modo sin conexión y su posterior sincronización, con al menos tres escenarios por flujo.

**OBJ 08:** Validar mediante pruebas de carga (experimento EDT 2.4.1) el objetivo a nivel de servicio de latencia p95 ≤ 250 ms en el flujo de cotización embebida, bajo carga nominal y bajo picos de hasta 100 veces la carga base.

**OBJ 09:** Validar mediante pruebas de resiliencia y caos (experimento EDT 2.4.2) la degradación elegante del sistema ante fallas y latencias de los servicios externos simulados, verificando el comportamiento de los circuit breakers (HA-02) y contribuyendo a la meta de disponibilidad ≥ 99,97 %; mitiga el riesgo R4 (los stubs no representan la variabilidad real de los terceros).

**OBJ 10:** Ejecutar pruebas de seguridad sobre el API Gateway y los servicios expuestos, mediante tres actividades: una corrida de análisis dinámico (DAST) con OWASP ZAP sobre el ambiente desplegado, la habilitación del análisis automático de dependencias vulnerables en el repositorio, y una revisión manual del manejo de credenciales de socios B2B y de la validación de consentimientos de Open Finance.

**OBJ 11:** Ejecutar pruebas manuales de usabilidad, de tipo exploratorio con guion, sobre los flujos principales de ambos clientes, con al menos una sesión por sprint de la Etapa 2.

**OBJ 12:** Verificar la internacionalización de ambos clientes (textos externalizados y formatos de fecha, número y moneda, con soporte multimoneda) mediante casos de prueba manuales apoyados en la revisión de los archivos de recursos.

**OBJ 13:** Verificar la accesibilidad de ambos clientes: verificación automática con axe-core integrada a las pruebas E2E del cliente web sobre los flujos críticos, y revisión con Accessibility Scanner sobre las pantallas principales del cliente móvil, cubriendo criterios básicos de accesibilidad (contraste, etiquetas de los elementos interactivos y navegación).

## 2.2. Duración de la iteración de pruebas

El proceso de pruebas se ejecuta en dos etapas, alineadas con el calendario del proyecto: la Etapa 1 de análisis y diseño (03/08/2026 – 18/09/2026), en la que se concentran el diseño del plan de experimentos, la ejecución de los experimentos de arquitectura y la configuración del pipeline de CI/CD; y la Etapa 2 de desarrollo (05/10/2026 – 27/11/2026), organizada en tres sprints, durante la cual las pruebas de software se ejecutan de forma continua. Las fases y fechas son las siguientes:

| **Fase**                                           | **Periodo**                                  | **Alcance de pruebas**                                                                                                                                                                         |
|----------------------------------------------------|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| F1 — Definición de la estrategia                   | Etapa 1 · semana 2 (10/08 – 16/08/2026)      | Elaboración del presente documento y selección de herramientas por nivel y por stack.                                                                                                          |
| F2 — Diseño del plan de experimentos               | Etapa 1 · semanas 4–5 (24/08 – 06/09/2026)   | Formulación de hipótesis medibles sobre los escenarios de calidad seleccionados; construcción de los guiones de carga, resiliencia y spikes.                                                   |
| F3 — Experimentos de arquitectura y CI/CD          | Etapa 1 · semanas 5–6 (31/08 – 18/09/2026)   | Ejecución de los experimentos de latencia, escalabilidad, disponibilidad y seguridad; configuración del pipeline de CI con validaciones de pruebas (hito H4).                                  |
| F4 — Pruebas continuas de construcción             | Etapa 2 · sprints 1 a 3 (05/10 – 22/11/2026) | Pruebas unitarias y de integración dentro del sprint de cada historia; pruebas de contrato en CI; pruebas E2E incrementales a partir del sprint 2, con verificación de accesibilidad (axe-core) integrada a las E2E del cliente web; una sesión manual de usabilidad por sprint. |
| F5 — Experimentos de modificabilidad e integración | Etapa 2 · semana 7 (16/11 – 22/11/2026)      | Experimentos de facilidad de modificación y de integración (EDT 2.4.4).                                                                                                                        |
| F6 — Regresión y cierre                            | Etapa 2 · semana 8 (23/11 – 27/11/2026)      | Ejecución completa del set automatizado, pruebas de humo (smoke) sobre el despliegue final y consolidación de resultados y conclusiones.                                                       |

Dentro de la Etapa 2, las iteraciones de pruebas siguen la cadencia de los sprints del proyecto: las pruebas unitarias y de integración se diseñan y ejecutan dentro del mismo sprint de la historia que validan. El set automatizado se ejecuta en dos momentos: las pruebas unitarias y de contrato en cada pull request, y las pruebas de integración y de extremo a extremo en una corrida nocturna programada en GitHub Actions, cuyos resultados se revisan al inicio de la jornada siguiente.

**Avance F2 (semana 4):** los dos experimentos de Disponibilidad (EC-D01 — circuit breaker + caché de perfil; EC-D02 — cobro idempotente con reintentos) quedaron diseñados con Toxiproxy (inyección de fallos sobre los stubs de Open Finance y de la pasarela de pago) y k6 (carga concurrente), confirmando el guion de resiliencia previsto en RT-02. Detalle completo en [Experimentos de Arquitectura](Experimentos-de-Arquitectura).

## 2.3. Presupuesto de pruebas

### 2.3.1. Recursos Humanos

El equipo está conformado por cinco ingenieros. Dado el estado temprano del proyecto y el tamaño del equipo, los roles de pruebas se asignan de manera referencial: todos los integrantes participarán en actividades de todos los niveles, y el rol indica el frente del cual cada persona es responsable de hacer seguimiento y consolidar resultados. Cada integrante destina en promedio 5 horas semanales a actividades de pruebas durante la Etapa 2, con una dedicación concentrada durante las semanas de experimentos de la Etapa 1 (fases F2 y F3).

| **Rol de pruebas**                        | **Responsable** | **Frente de responsabilidad**                                                                                                                                        |
|-------------------------------------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Líder de estrategia de pruebas            | Nicolás         | Mantiene y refina este documento, consolida los resultados de todos los niveles, hace seguimiento a los umbrales de cobertura y coordina las sesiones de usabilidad. |
| Pruebas de backend (Go)                   | Leonel          | Pruebas unitarias y de integración de los servicios y su persistencia; pruebas de contrato sobre las especificaciones OpenAPI/AsyncAPI.                              |
| Pruebas de cliente web (Angular)          | Maycol          | Pruebas unitarias del cliente web, pruebas E2E con Playwright sobre los flujos críticos del portal y verificación de accesibilidad con axe-core.                     |
| Pruebas de cliente móvil (Kotlin)         | Cristhian       | Pruebas unitarias e instrumentadas del cliente móvil, pruebas E2E con Espresso y escenarios de modo sin conexión y sincronización.                                   |
| Pruebas de infraestructura y experimentos | Carlos          | Guiones de carga con k6, inyección de fallos para resiliencia, pruebas de seguridad (OWASP ZAP) y mantenimiento del pipeline de CI.                                  |

### 2.3.2. Recursos Computacionales

- Equipos personales: cada uno de los cinco integrantes cuenta con un computador personal para el diseño y la ejecución local de pruebas y de los ambientes de desarrollo.

- Dispositivos móviles: dispositivos Android físicos propios de los integrantes, complementados con emuladores de Android Studio para cubrir la matriz de versiones del sistema operativo.

- GitHub Actions: ejecutores hospedados para la integración continua; ejecutan las pruebas unitarias y de contrato en cada pull request y la corrida nocturna de integración y E2E, dentro de los minutos incluidos en el plan del repositorio.

- AWS (créditos gratuitos y educativos): ambientes efímeros para el despliegue de la solución y la ejecución de los experimentos de carga, resiliencia y seguridad, definidos como código con Terraform para que sean reproducibles.

Los ambientes de ejecución de pruebas, definidos junto con los frameworks del proyecto (semana 3), son cuatro:

| **Ambiente** | **Propósito** | **Composición** |
|---|---|---|
| Local | Desarrollo diario | Docker Compose: PostgreSQL, Redis, LocalStack (emula SNS y SQS) y stubs del ecosistema externo. Sin consumo de nube. |
| Test / CI | Validación automática en cada pull request | Efímero: Testcontainers levanta PostgreSQL real y LocalStack (SNS/SQS) por ejecución y los destruye al finalizar. |
| Staging | Experimentos de arquitectura | Réplica reducida de producción; se aprovisiona y destruye por experimento. |
| Producción (demo) | Entrega evaluable | Despliegue final del sistema completo mediante CI/CD. |

Restricciones sobre la infraestructura: los créditos de nube son limitados, por lo cual los experimentos de rendimiento y resiliencia se ejecutan en ventanas puntuales y programadas —no de forma continua—, los ambientes de experimentación se aprovisionan y destruyen por experimento, y staging no permanece encendido fuera de las ventanas de experimentación.

### 2.3.3. Recursos Económicos para la contratación de servicios/personal

No se cuenta con presupuesto para tercerizar tareas ni contratar servicios o personal externo. Todas las herramientas seleccionadas en esta estrategia son de código abierto o cuentan con planes gratuitos (k6, OWASP ZAP, Playwright, axe-core, Espresso, Testcontainers, Toxiproxy, Schemathesis), y la infraestructura se cubre con los créditos gratuitos y educativos de AWS y con los minutos incluidos de GitHub Actions.

## 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas

En esta sección se especifican los niveles (alcance de las pruebas), los tipos y las técnicas a utilizar, junto con su relación con los objetivos de la sección 2.1 y con los componentes del numeral 1.9.

### 2.4.1. Alcance de las pruebas (niveles)

El alcance de las pruebas cubre tres niveles:

- **Pruebas unitarias:** validan funciones, métodos y clases de forma aislada, empleando dobles de prueba para las dependencias. Cubren la **totalidad de los componentes de software desarrollados por el equipo** —servicios de backend, adaptadores, stubs y la lógica de los clientes web y móvil—, no únicamente los componentes críticos, con una cobertura **superior al 70 % en todas las capas**. Los componentes administrados o de terceros (API Gateway, broker de mensajería, bases de datos) no se prueban unitariamente: se validan mediante pruebas de integración. Constituyen la base de la pirámide de automatización y se ejecutan en cada pull request. Abordan los objetivos OBJ 01, OBJ 02 y OBJ 03.

- **Pruebas de módulo (integración):** validan la interacción entre componentes: cada servicio con su capa de persistencia (mediante contenedores efímeros), el API Gateway con los servicios de negocio, y la compatibilidad de contratos entre productores y consumidores de las APIs. Abordan los objetivos OBJ 04 y OBJ 05.

- **Pruebas integrales (sistema / extremo a extremo):** validan los recorridos completos del negocio sobre un ambiente desplegado, desde los clientes web y móvil hasta los stubs del ecosistema externo. En este nivel se ejecutan también las pruebas no funcionales (rendimiento, resiliencia, seguridad, usabilidad, accesibilidad e internacionalización); las tres primeras se materializan como experimentos de arquitectura (EDT 2.4), de modo que exista una única fuente de resultados tanto para esta estrategia como para la validación de los escenarios de calidad. Abordan los objetivos OBJ 06 a OBJ 13.

### 2.4.2. Tipos de pruebas

| **Tipo**                     | **Alcance en Solventa**                                                                                                                                                                                             | **Nivel**             | **Herramientas**                                  | **Objetivos**   |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|---------------------------------------------------|-----------------|
| Manuales                     | Pruebas exploratorias con guion sobre las funcionalidades de cada sprint, pruebas de humo (smoke) posteriores a cada despliegue y sesiones de usabilidad. Permiten evaluar aspectos que la automatización no captura. | Sistema               | Guiones y protocolos de sesión                    | OBJ 11, OBJ 12  |
| Automáticas                  | Columna vertebral de la estrategia: pruebas unitarias, de integración, de contrato y E2E ejecutadas en GitHub Actions, por pull request y en corrida nocturna.                                                      | Todos                 | Frameworks por stack + GitHub Actions             | OBJ 01 a OBJ 07 |
| Rendimiento                  | Carga nominal, estrés y picos de hasta 100× sobre el flujo de cotización embebida y el API Gateway; validan el objetivo a nivel de servicio p95 ≤ 250 ms. Se ejecutan como experimento de arquitectura (EDT 2.4.1). | Sistema               | k6 sobre el ambiente staging efímero en AWS       | OBJ 08          |
| Resiliencia (complementario) | Inyección de fallos y latencia en las dependencias simuladas para validar la degradación elegante y los circuit breakers. Se ejecutan como experimento de arquitectura (EDT 2.4.2).                                 | Sistema               | Toxiproxy / fallos configurables en los stubs     | OBJ 09          |
| Usabilidad                   | Sesiones moderadas con protocolo de tareas sobre los flujos principales de ambos clientes; una sesión por sprint de la Etapa 2.                                                                                     | Sistema               | Protocolo de tareas y guion de observación        | OBJ 11          |
| Seguridad                    | Análisis dinámico (DAST) sobre las APIs expuestas, revisión del manejo de credenciales de socios B2B y de consentimientos, y análisis de dependencias vulnerables.                                                  | Integración y sistema | OWASP ZAP; Dependabot                             | OBJ 10          |
| Internacionalización         | Verificación de textos externalizados y de formatos de fecha, número y moneda (soporte multimoneda) en los clientes web y móvil.                                                                                    | Sistema               | Revisión de archivos de recursos + casos manuales | OBJ 12          |
| Accesibilidad                | Verificación automática sobre los flujos críticos del cliente web, integrada a las pruebas E2E, y revisión de las pantallas principales del cliente móvil; criterios básicos: contraste, etiquetas de los elementos interactivos y navegación. | Sistema | axe-core sobre Playwright (web); Accessibility Scanner (móvil) | OBJ 13          |

### 2.4.3. Tabla TNT consolidada

La siguiente tabla consolida la relación entre niveles, tipos, técnicas, herramientas, componentes y objetivos:

| **Nivel** | **Tipo**                                      | **Técnica**                                                                                                                     | **Herramientas**                                                    | **Componentes (ref. 1.9)**                                                                                       | **Objetivos**                             |
|-----------|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| Unitario  | Funcional (positiva y negativa), automatizada | Caja blanca (cobertura de ramas); caja negra (particiones de equivalencia y valores límite sobre reglas de cotización y triage) | Go testing + testify (backend); Vitest + Testing Library (Angular); JUnit 5 + MockK + Turbine + Robolectric (Kotlin) | Totalidad de los componentes desarrollados: servicios de backend, adaptadores, stubs y lógica de los clientes web y móvil | OBJ 01, OBJ 02, OBJ 03                    |
| Módulo    | Funcional, automatizada                       | Caja gris sobre las interfaces internas; dobles de los servicios externos                                                       | httptest (Go); Testcontainers; Testing Library (web)                | Servicio ↔ persistencia; API Gateway ↔ servicios de negocio                                                      | OBJ 04                                    |
| Módulo    | Contrato, automatizada                        | Validación de peticiones y respuestas contra las especificaciones OpenAPI y AsyncAPI                                            | Validación de esquemas en CI (Schemathesis)                         | Adaptadores de integración externa; API Gateway; stubs del ecosistema                                            | OBJ 05 (mitiga R10)                       |
| Módulo | Funcional de eventos, automatizada | Publicación en tópicos SNS y consumo desde colas SQS efímeras; verificación de idempotencia ante mensajes duplicados y del envío a la dead-letter queue tras agotar los reintentos | Testcontainers (LocalStack: SNS/SQS) | SNS/SQS ↔ servicios de siniestros, notificaciones y auditoría | OBJ 04 |
| Sistema   | Funcional E2E, automatizada                   | Escenarios de recorrido completo: happy path y manejo de errores, con generación de datos de prueba                             | Playwright (web); Espresso + Compose UI Test (móvil)                | Clientes web y móvil contra el backend desplegado                                                                | OBJ 06, OBJ 07                            |
| Sistema   | Rendimiento                                   | Perfiles de carga escalonada (de 500 a 50.000 cotizaciones/min), estrés y spikes de 100×                                        | k6 sobre el ambiente staging en AWS                                 | Flujo de cotización; API Gateway                                                                                 | OBJ 08 (experimento EDT 2.4.1)            |
| Sistema   | Resiliencia y caos                            | Inyección de fallos y latencia en las dependencias simuladas                                                                    | Toxiproxy; fallos configurables en los stubs                        | Adaptadores con circuit breaker (HA-02); flujo de siniestros paramétricos (HA-05)                                | OBJ 09 (experimento EDT 2.4.2; mitiga R4) |
| Sistema   | Seguridad, automatizada y manual              | DAST; revisión de autenticación y credenciales; análisis de dependencias                                                        | OWASP ZAP; Dependabot                                               | API Gateway; servicio de socios B2B; auditoría y consentimientos                                                 | OBJ 10                                    |
| Sistema   | Usabilidad, manual                            | Exploratorias con guion; protocolo de tareas con observación                                                                    | Sesiones moderadas por sprint                                       | Clientes web y móvil                                                                                             | OBJ 11                                    |
| Sistema   | Internacionalización, manual                  | Revisión de recursos externalizados; casos de formatos regionales y multimoneda                                                 | Inspección + casos guiados                                          | Clientes web y móvil                                                                                             | OBJ 12                                    |
| Sistema   | Accesibilidad, automatizada y manual          | Verificación de criterios básicos (contraste, etiquetas, navegación) sobre los flujos críticos                                  | axe-core sobre Playwright (web); Accessibility Scanner (móvil)      | Clientes web y móvil                                                                                             | OBJ 13                                    |
| Sistema   | Humo (smoke), manual y automatizada           | Verificación mínima de disponibilidad y flujos vitales tras cada despliegue                                                     | Suite reducida en CI                                                | Todos los componentes desplegados                                                                                | OBJ 03                                    |

## 2.5. Distribución de Esfuerzo

Para el desarrollo del ejercicio de pruebas se utilizará una distribución de pirámide de automatización: se dará prioridad al mayor volumen de pruebas unitarias sobre la totalidad de los componentes desarrollados —servicios de negocio, adaptadores, stubs y la lógica de los clientes—; en segundo lugar, a las pruebas de integración y de contrato que garanticen la calidad de las interacciones entre los componentes y la estabilidad de las APIs frente a sus consumidores; y en tercer lugar, a un conjunto selectivo de pruebas de extremo a extremo sobre los recorridos críticos del negocio. Este conjunto se complementa con los experimentos de arquitectura (rendimiento, resiliencia y seguridad), que se ejecutan en ventanas puntuales, y con las sesiones manuales de usabilidad, las verificaciones de accesibilidad y la internacionalización.

Los momentos de ejecución de esta estrategia son los siguientes: durante la Etapa 1 se concentran el diseño del plan de experimentos, su ejecución y el montaje del pipeline de CI con validaciones de pruebas (fases F2 y F3, con el hito H4 como fecha límite del pipeline). Durante la Etapa 2, las pruebas de software acompañan la construcción dentro de cada sprint: las unitarias y de integración se desarrollan junto con cada historia de usuario, las E2E se construyen de forma incremental a partir del sprint 2 —cuando existen flujos completos que recorrer— e incluyen la verificación de accesibilidad del cliente web, los experimentos de modificabilidad e integración se ejecutan en la semana 7, y la semana 8 se dedica a la regresión completa, las pruebas de humo (smoke) sobre el despliegue final y la consolidación de resultados.

La asignación de los recursos del presupuesto de pruebas a las actividades de la sección 2.4 se resume así:

| **Fase** | **Actividades de pruebas**                                                                                                                                                         | **Responsables**                   | **Dedicación estimada**  |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|--------------------------|
| F1       | Redacción de la estrategia; selección y validación de herramientas por stack.                                                                                                      | Líder de pruebas                   | 5 h en la semana         |
| F2       | Construcción de guiones de carga (k6), plan de inyección de fallos e hipótesis medibles de los experimentos.                                                                       | Infraestructura y líder de pruebas | 4 h/persona/semana       |
| F3       | Ejecución de experimentos de latencia, escalabilidad, disponibilidad y seguridad; montaje del pipeline de CI con validaciones.                                                     | Infraestructura y backend          | 5 h/persona/semana       |
| F4       | Unitarias e integración por historia (cada integrante en su frente); contrato en CI; E2E web y móvil desde el sprint 2, con accesibilidad (axe-core) en las E2E web; una sesión de usabilidad por sprint (moderación rotativa). | Todo el equipo, según frente       | 5 h/persona/semana       |
| F5       | Experimentos de facilidad de modificación e integración; cierre de evidencia.                                                                                                      | Líder de pruebas e infraestructura | 4 h/persona en la semana |
| F6       | Regresión completa del set automatizado, pruebas de humo del despliegue final y consolidación de resultados.                                                                       | Todo el equipo                     | 6 h/persona en la semana |

Las corridas nocturnas programadas en GitHub Actions no consumen tiempo del equipo; sus resultados se revisan al inicio de la jornada siguiente y los defectos encontrados se registran en el tablero del proyecto.