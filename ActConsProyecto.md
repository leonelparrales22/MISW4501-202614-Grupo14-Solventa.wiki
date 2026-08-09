# Acta de Constitución del Proyecto

## Información General

| Campo | Valor |
| :---- | :---- |
| **Nombre del proyecto** | Solventa — Diseño, arquitectura y desarrollo de una aseguradora digital sobre Finanzas Abiertas |
| **Patrocinador** | Solventa |
| **Gerente del proyecto** | Leonel Parrales |
| **Cliente** | Solventa |
| **Responsable** | Nicolas Jaramillo |
| **Fecha de inicio esperada** | 03/08/2026 |
| **Fecha de finalización esperada** | 27/11/2026 |

## Definición del Problema

El mercado asegurador en América Latina opera con baja penetración, procesos manuales y una experiencia de siniestros que erosiona la confianza del cliente. La regulación colombiana de Finanzas Abiertas (Decreto 1297 de 2022 y Circular Externa 004 de 2024 de la Superintendencia Financiera) abre la posibilidad de personalizar coberturas y precios a partir de la vida financiera real del cliente, pero aprovecharla exige una arquitectura sólida desde el diseño. En paralelo, el crecimiento del seguro embebido (embedded insurance) plantea que la ventaja competitiva ya no depende únicamente del precio del producto, sino de la capacidad de integrarse rápida, confiable y seguramente con terceros en el punto exacto de necesidad del cliente.

Solventa nace como una aseguradora digital (insurtech) sin sistemas heredados, concebida desde cero sobre la nube, con el propósito de cotizar, suscribir, emitir y pagar siniestros de forma casi instantánea, embebiendo seguros en el punto de necesidad del cliente. El problema central es diseñar y construir una plataforma que satisfaga simultáneamente seis atributos de calidad exigentes —latencia, escalabilidad, disponibilidad, seguridad, facilidad de modificación y facilidad de integración— sin que el equipo cuente con un estilo arquitectónico prescrito, de modo que cada decisión de diseño deba justificarse frente a las tensiones reales del negocio.

## Definición de los Objetivos

| Objetivos | Criterios de evaluación de los objetivos |
| :---- | :---- |
| **O1.** Diseñar y justificar la arquitectura de Solventa, eligiendo el estilo o combinación de estilos arquitectónicos más adecuados para resolver las tensiones del negocio. | El equipo entrega vistas y modelos de arquitectura que comunican y justifican explícitamente las decisiones tomadas y las alternativas descartadas. |
| **O2.** Demostrar mediante experimentos de arquitectura que la solución cumple los seis atributos de calidad definidos (latencia, escalabilidad, disponibilidad, seguridad, facilidad de modificación y facilidad de integración). | Cada atributo de calidad tiene al menos un escenario formulado como hipótesis medible y un experimento ejecutado que aporta evidencia cuantitativa de su cumplimiento. |
| **O3.** Desarrollar una aplicación web que cubra la totalidad funcional del negocio (venta asistida por asesor, originación y ciclo de vida de pólizas, siniestros, gestión B2B para socios y analítica/cumplimiento). | La aplicación web implementa las cuatro épicas definidas y es verificable en un entorno de despliegue en la nube.  |
| **O4.** Desarrollar una aplicación móvil que explote las capacidades del dispositivo para los momentos de verdad del cliente asegurado. | La aplicación móvil implementa las tres épicas del canal móvil (onboarding/autenticación, reporte de siniestros en campo y notificaciones proactivas). |
| **O5.** Integrar el sistema con el ecosistema de Finanzas Abiertas y Datos Abiertos para habilitar el perfilamiento individualizado y la cotización personalizada del seguro de vida hipotecario (caso insignia). | El recorrido de perfilamiento y oferta de vida hipotecario funciona de extremo a extremo, cumpliendo el presupuesto de latencia (p95 ≤ 400 ms) y la trazabilidad requerida por actuaría y regulación. |
| **O6.** Analizar y registrar los trade-offs de las decisiones de arquitectura tomadas a lo largo del proyecto. | Se documentan las decisiones de arquitectura (qué se ganó y qué se sacrificó) en un registro explícito y consultable. |
| **O7.** Demostrar que la arquitectura propuesta de Solventa es capaz de soportar la meta de negocio simulada de crecimiento a 36 meses (5 millones de pólizas activas, 30+ socios de distribución y un ratio combinado saludable soportado por suscripción basada en datos), mediante los resultados de los experimentos de escalabilidad y disponibilidad | Los experimentos de escalabilidad (campaña masiva de socio, originación hipotecaria a fin de mes, evento paramétrico masivo) ejecutados antes del 18/09/2026 (H4) muestran evidencia cuantitativa de que la arquitectura es capaz de escalar hacia los volúmenes proyectados en la meta de negocio a 36 meses, sin comprometer los presupuestos de latencia definidos. |

## Alcance

| Dentro del alcance | Fuera del alcance |
| :---- | :---- |
| Diseño de la arquitectura de software de Solventa (vistas C4: contexto, contenedor, componente; ADRs y registro de trade-offs).  | Contratación y gestión de proveedores cloud en entornos productivos reales. |
| Desarrollo del cliente web — Épica 1: Originación y ciclo de vida de la póliza (cotización y venta asistida por asesor, generación de oferta personalizada de vida hipotecario, emisión, modificaciones/endosos, renovación de pólizas, cancelaciones/reembolsos).  | Integración con proveedores reales de Open Finance, KYC/AML, pasarelas de pago o reaseguradoras (se reemplaza por stubs/mocks/sandbox). |
| Desarrollo del cliente web — Épica 2: Atención y resolución de siniestros (radicación y seguimiento por el asegurado, priorización automática/triage, asignación y seguimiento de peritos y talleres).  | Integración real con bancos, aerolíneas u otros socios de distribución externos. |
| Desarrollo del cliente web — Épica 3: Gestión B2B para socios comerciales — seguro embebido (incorporación de socios y gestión de credenciales, tablero de desempeño de integraciones).  | Expansión a mercados internacionales (México, Chile, Perú). |
| Desarrollo del cliente web — Épica 4: Analítica, cumplimiento y trazabilidad (auditoría de decisiones de suscripción y pricing, gestión de consentimientos de Open Finance)  | Gestión operativa real de la aseguradora (cartera actuarial, recaudo real, conciliación financiera). |
| Desarrollo del cliente móvil — Épica 1: Identidad y autoservicio del asegurado en movilidad (identidad digital con biometría, billetera de pólizas sin conexión, gestión del consentimiento de Open Finance desde el dispositivo).  | Certificaciones y auditorías regulatorias de producción (PCI-DSS, SFC). |
| Desarrollo del cliente móvil — Épica 2: Reporte y seguimiento de siniestros en campo (captura de evidencia con cámara geoetiquetada, reporte guiado paso a paso, solicitud de asistencia con prestadores cercanos, consulta del estado del siniestro).  | Mantenimiento y soporte post-entrega del sistema. |
| Desarrollo del cliente móvil — Épica 3: Notificaciones y experiencia proactiva (push de pago paramétrico automático, alertas de vencimiento y renovación, notificación de cambio de estado del siniestro).  | Comercialización de otros ramos de seguro distintos al vida hipotecario (viaje, dispositivos, microseguros, paramétrico clima/vuelos como catálogo comercial completo).  |
| Despliegue en la nube con integración y despliegue continuo (CI/CD). | Desarrollo de modelos avanzados de detección de fraude (scoring, machine learning).  |
| Diseño y ejecución de experimentos de arquitectura para los seis atributos de calidad (pruebas de carga, resiliencia, caos, spikes y pruebas de concepto). | Aplicación móvil o portal dedicado para socios de distribución (los socios solo usan el portal web B2B).  |
| Integración simulada con ecosistema externo: Open Finance, Open Data, KYC, pagos, firma electrónica, telemetría/IoT y socios embebidos (mediante stubs, mocks o sandbox). | Programas de fidelización, marketing y adquisición de clientes.  |

## Suposiciones

- Las integraciones con sistemas externos (Open Finance, KYC, pasarelas de pago) se implementarán mediante stubs, mocks o entornos de sandbox que simulan el comportamiento de los sistemas reales.

- Los datos utilizados en experimentos y pruebas son ficticios o sintéticos; no se manejan datos reales de clientes.

- El **marco regulatorio** (Ley 1581, Decreto 1297, Circular 004 SFC, PCI-DSS) se implementa como requisito de diseño; los mecanismos de cumplimiento quedan sujetos a revisión de arquitectura, no a auditoría externa.

- Las **metas de atributos de calidad** (p. ej. p95 ≤ 250 ms en cotización) son objetivos que el equipo buscará alcanzar y validar con experimentos dentro de las restricciones de tiempo y recursos disponibles.

- El equipo puede elegir **libremente el estilo arquitectónico** (monolito modular, microservicios, EDA o híbrido) siempre que justifique la elección con evidencia frente a los seis atributos de calidad.

- Las **tecnologías, lenguajes y plataformas** de implementación son decisión del equipo, siempre que sean coherentes con la justificación arquitectónica.

- El proyecto se ejecuta en dos etapas consecutivas: **Etapa 1** de análisis y diseño (03/08–18/09/2026) y **Etapa 2** de desarrollo e implementación (05/10–27/11/2026).

- Se asume que el equipo cuenta con experiencia previa suficiente en al menos una tecnología o proveedor cloud, de modo que la curva de aprendizaje básica no consume tiempo adicional significativo dentro de las ventanas de ejecución definidas para la Etapa 1 y la Etapa 2\. 

## Restricciones

- **Equipo de cinco personas:** el equipo está conformado por 5 integrantes; no hay personal adicional (SRE, especialistas de seguridad, equipo de datos independiente), lo que limita la velocidad de desarrollo y la profundidad de los experimentos.

- **Sin sistemas heredados:** el proyecto parte de cero (greenfield); toda la arquitectura debe construirse desde la base.

- **Ventana de ejecución por etapas:** la Etapa 1 (análisis y diseño) tiene una duración aproximada de 4 semanas (03/08–18/09/2026); la Etapa 2 (desarrollo e implementación) tiene una duración de 8 semanas (05/10–27/11/2026). Cualquier entrega debe ajustarse a estos plazos.

- **Presupuesto limitado para infraestructura:** los experimentos y el despliegue deben ejecutarse sobre créditos gratuitos o de prueba de proveedores de nube; no se dispone de presupuesto para infraestructura productiva.

- **Integraciones externas simuladas:** las integraciones con Open Finance, KYC, pasarelas de pago y socios embebidos se realizan con stubs/mocks/sandbox, lo que limita la fidelidad de algunos experimentos de latencia y disponibilidad.

- **Regulación evolutiva:** el marco normativo de Finanzas Abiertas (Decreto 1297 y Circular 004 SFC) sigue madurando; las decisiones de diseño basadas en la normativa vigente pueden requerir ajustes.

- **Complejidad operativa vs. tiempo disponible:** la elección de estilos arquitectónicos distribuidos (microservicios, EDA) implica mayor carga operativa (observabilidad, despliegues, gestión de fallos) que debe balancearse con el tiempo disponible para la entrega funcional.

- **Tecnología de implementación fija una vez decidida:** una vez el equipo seleccione el stack tecnológico (lenguajes, frameworks, proveedor cloud) al inicio de la Etapa 2, dicho stack se mantiene fijo durante el resto del proyecto para evitar retrabajo; cualquier cambio de tecnología debe justificarse formalmente y evaluarse su impacto en el cronograma. 

## Factores Generales de Riesgo

| \# | Factor de riesgo | Consecuencias potenciales | Dueño del plan de respuesta |
| :---- | :---- | :---- | :---- |
| R1 | **Deuda técnica por elección arquitectónica prematura.** El equipo elige un estilo arquitectónico sin suficiente análisis de trade-offs, lo que encarece los cambios posteriores y dificulta cumplir los atributos de calidad. | Arquitectura que no escala, alto costo de modificación, evidencia insuficiente en experimentos. | Maycol Avendaño |
| R2 | **Incumplimiento del presupuesto de latencia por dependencias externas.** Los stubs/mocks de Open Finance, KYC o pagos no representan fielmente la latencia y variabilidad de los sistemas reales. | Los experimentos de latencia no son representativos; la arquitectura podría no cumplir los SLOs en un entorno real. | Cristhian Contreras |
| R3 | **Erosión de fronteras del módulo.** Las fronteras entre componentes (cotización, suscripción, siniestros, pagos) se difuminan con el tiempo, creando acoplamiento oculto que compromete la facilidad de modificación. | Cambios en un componente rompen otros; los experimentos de modificabilidad fallan. | Maycol Avendaño |
| R4 | **Alcance funcional superior a la capacidad del equipo en el tiempo disponible.** La cobertura de cuatro épicas web y tres épicas móvil, más los experimentos de arquitectura, puede exceder la capacidad del equipo de cinco personas en las ocho semanas de la Etapa 2\. | Entrega incompleta de épicas o funcionalidades del canal móvil sin implementar. | Leonel Parrales |
| R5 | **Evidencia insuficiente en experimentos de arquitectura.** Los experimentos de carga, resiliencia y caos no logran generar evidencia convincente de que la arquitectura cumple los escenarios de calidad. | Objetivos de calidad sin validación; incumplimiento de criterios de evaluación del proyecto. | Nicolas Jaramillo |
| R6 | **Complejidad operativa de la arquitectura elegida.** Si el equipo elige una arquitectura distribuida (microservicios/EDA), la operación (observabilidad, despliegues, gestión de fallos) puede consumir tiempo desproporcionado respecto a la entrega funcional. | Retraso en la entrega de funcionalidades; evidencia de atributos de calidad incompleta. | Leonel Parrales |
| R7 | **Inconsistencia de datos entre componentes.** Si se adopta consistencia eventual, los recorridos críticos (cotización, emisión, pago de siniestros) pueden presentar estados inconsistentes difíciles de depurar en entornos de prueba. | Bugs difíciles de reproducir; experiencia de cliente degradada en demos y evaluaciones. | Carlos Rios |
| R8 | **Versionado de API no planificado.** Cambios en las APIs rompen el cliente web, el cliente móvil o los socios embebidos simultáneamente, generando regresiones difíciles de gestionar. | Ciclos de corrección costosos; incompatibilidad entre clientes y back-end. | Cristhian Contreras |
| R9 | **Falta de trazabilidad y auditabilidad.** Las decisiones de suscripción y el linaje del perfilamiento no quedan registrados de forma reconstruible, incumpliendo el requisito de explicabilidad para actuaría y regulación. | Escenarios de seguridad y auditoría sin evidencia; observaciones críticas en la evaluación. | Carlos Rios |
| R10 | **Desfase entre diseño y construcción.** La arquitectura diseñada y documentada no corresponde a la que realmente se implementa, generando una brecha entre los modelos y el código entregado. | Evaluaciones inconsistentes; documentación que no refleja la realidad del sistema. | Nicolas Jaramillo |

## Interesados

| \# | Interesado | Tipo | Interés / Impacto en el proyecto |
| :---- | :---- | :---- | :---- |
| 1 | **CEO / Junta directiva de Solventa** | Interno | Crecimiento, time-to-market, costo unitario, reputación y continuidad del negocio. |
| 2 | **CTO / Arquitectura de Solventa** | Interno | Sostenibilidad técnica, evolvabilidad y control del costo de la nube. |
| 3 | **Actuaría / Riesgo de Solventa** | Interno | Precisión y trazabilidad del pricing y de la suscripción; explicabilidad de decisiones. |
| 4 | **Producto y crecimiento de Solventa** | Interno | Rapidez para lanzar productos y experimentar; latencia de la cotización embebida. |
| 5 | **Operaciones y siniestros de Solventa** | Interno | Automatización, disponibilidad del canal de siniestros, tiempos de respuesta. |
| 6 | **CISO (Seguridad de la información)** | Interno | Confidencialidad, gestión de consentimiento, superficie de ataque, cumplimiento. |
| 7 | **Cumplimiento y legal de Solventa** | Interno | Habeas data (Ley 1581), regulación del sector asegurador y de Finanzas Abiertas. |
| 8 | **CFO (Finanzas) de Solventa** | Interno | Costo total de propiedad, eficiencia operativa, previsibilidad del gasto. |
| 9 | **Equipos de desarrollo (SRE/Dev)** | Interno | Autonomía, velocidad de despliegue, observabilidad, carga cognitiva. |
| 10 | **Cliente asegurado final** | Externo | Inmediatez, transparencia y disponibilidad 24/7 en compra y siniestros. |
| 11 | **Socios de distribución (bancos, aerolíneas, e-commerce, fintech, retailers)** | Externo | Integración vía API confiable, baja latencia de cotización, aislamiento de carga y seguridad de credenciales. |
| 12 | **Reaseguradoras** | Externo | Intercambio de datos de cartera y siniestralidad; volumen, exactitud y conciliación. |
| 13 | **Regulador (Superintendencia Financiera de Colombia)** | Externo | Solvencia, protección al consumidor, estándares de Finanzas Abiertas. |
| 14 | **Proveedores de datos (Open Finance / Open Data)** | Externo | Datos financieros consentidos y fuentes públicas con calidad, disponibilidad y contratos claros. |
| 15 | **Equipo del proyecto** | Interno | Diseñan, construyen y despliegan el producto (web \+ móvil) con su arquitectura justificada y los experimentos de calidad dentro del plazo definido. |

## Hitos Principales

### Etapa 1 — Análisis y Diseño (PF I: 03/08/2026 – 18/09/2026)

| Hito | Descripción | Fecha estimada |
| :---- | :---- | :---- |
| **H1 — Inicio del proyecto** | Acta de constitución aprobada, épicas y features definidas, equipo conformado y roles asignados. | 08/08/2026 |
| **H2 — Arquitectura definida** | Estilo arquitectónico seleccionado y justificado. Vistas C4 (contexto, contenedor, componente) y ADRs con trade-offs documentados. | 29/08/2026 |
| **H3 — Escenarios de calidad y plan de experimentos** | Los seis atributos de calidad formulados como hipótesis medibles. Plan de experimentos de arquitectura diseñado (carga, resiliencia, caos, spikes). | 12/09/2026 |
| **H4 — Cierre Etapa 1: experimentos de arquitectura ejecutados** | Experimentos ejecutados para latencia, escalabilidad, disponibilidad y seguridad. Evidencia cuantitativa recopilada. CI/CD configurado. | 18/09/2026 |

### Etapa 2 — Desarrollo e Implementación (PF II: 05/10/2026 – 27/11/2026)

| Hito | Descripción | Fecha estimada |
| :---- | :---- | :---- |
| **H5 — Web: Épicas 1 y 2 implementadas** | Cliente web con Épica 1 — Originación y ciclo de vida de la póliza (cotización y venta asistida, oferta personalizada de vida hipotecario, emisión, endosos, renovación, cancelaciones) y Épica 2 — Atención y resolución de siniestros (radicación y seguimiento, triage, asignación de peritos) disponibles en la nube  | 19/10/2026 |
| **H6 — Móvil: Épicas 1 y 2 implementadas** | Cliente móvil con Épica 1 — Identidad y autoservicio del asegurado en movilidad (biometría, billetera offline, consentimiento Open Finance) y Épica 2 — Reporte y seguimiento de siniestros en campo (cámara geoetiquetada, formulario guiado, asistencia con prestadores cercanos, consulta de estado) disponibles.  | 02/11/2026 |
| **H7 — Web: Épicas 3 y 4 \+ Móvil: Épica 3 implementadas** | Cliente web con Épica 3 — Gestión B2B para socios comerciales (credenciales, tablero de desempeño) y Épica 4 — Analítica, cumplimiento y trazabilidad (auditoría de decisiones, consentimientos). Cliente móvil con Épica 3 — Notificaciones y experiencia proactiva (push paramétrico, alertas de vencimiento, estado de siniestro).  | 16/11/2026 |
| **H8 — Entrega final del proyecto** | Sistema completo desplegado en la nube con CI/CD. Clientes web y móvil integrados. Experimentos de facilidad de modificación e integración ejecutados. ADRs y registro de trade-offs finalizado. | 27/11/2026 |