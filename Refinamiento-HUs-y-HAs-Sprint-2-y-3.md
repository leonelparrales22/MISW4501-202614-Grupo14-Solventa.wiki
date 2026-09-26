# Sprint 2

_Pendiente — Nicolás detalla los ítems 1-8 y Maycol los ítems 9-16 del [plan de trabajo](Plan-de-trabajo-por-sprints), cada uno agrega su sección aquí._

# Sprint 3

Las historias se presentan con su **orden de implementación dentro del Sprint 3** (posición X de 21), tomado del orden global de la [priorización](Priorización-Historias-de-usuario) y del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

_Carlos detalla los ítems 1-8 y Cristhian los ítems 9-16; a continuación, los ítems 17-21 de Leonel._

## HU-M2.4-01 — Consulta y seguimiento del siniestro (móvil)

| Campo | Detalle |
|---|---|
| ID | HU-M2.4-01 |
| Orden de implementación (Sprint 3) | 17 de 21 |
| Épica / feature | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo / F2.4 — Consulta del estado del siniestro |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Línea de tiempo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-1936): Etapas del siniestro, etapa actual y fechas. <br> [- Siniestro paramétrico resuelto automáticamente](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-2079): Parámetro objetivo y valor que generó el pago. <br> [- Detalle del siniestro sin conexión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-2213): Última versión sincronizada localmente, con indicador de última actualización. |

**Descripción.** Como cliente asegurado, quiero consultar desde la app móvil la línea de tiempo y el detalle de mi siniestro —incluyendo su estado, etapas, fechas y, cuando corresponda, los parámetros que generaron una resolución automática—, para conocer en todo momento el avance y el resultado de mi trámite sin tener que contactar a la aseguradora.

**Criterios de aceptación.**

- Cuando el cliente autenticado con un siniestro radicado ingresa a "Mis siniestros" y lo selecciona, la app debe mostrar una línea de tiempo con las etapas del siniestro, las etapas cumplidas resaltadas, la etapa actual identificada y la fecha y hora de cada una.
- Cuando el siniestro se encuentra en la etapa "en evaluación", el sistema debe mostrar la fecha de inicio de la evaluación y el tiempo estimado de resolución, si está disponible.
- Cuando un siniestro paramétrico es resuelto automáticamente por un evento externo, la línea de tiempo debe identificar la resolución como automática —distinguiéndola con un rótulo o ícono específico de un siniestro evaluado manualmente— y mostrar el parámetro objetivo y el valor que generó el pago.
- Cuando el backend de consulta responde en modo degradado —*fallback* a la caché de lectura según el mecanismo de HA-L02—, la línea de tiempo debe mostrarse marcada como desactualizada (`stale`), sin que la latencia percibida supere el presupuesto p95 ≤ 2 s validado en el experimento EC-L02.
- Cuando el dispositivo no tiene conexión a internet, la app debe mostrar la última versión sincronizada localmente de la línea de tiempo junto con un indicador de "última actualización", distinguiendo este caso del anterior (degradación del backend con conectividad presente).

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-M3.3-01 — Notificación por cambio de etapa del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-M3.3-01 |
| Orden de implementación (Sprint 3) | 18 de 21 |
| Épica / feature | Épica 3 Móvil — Notificaciones y experiencia proactiva / F3.3 — Notificación de cambio de estado del siniestro |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | Parcial — el prototipo solo tiene pantallas genéricas de notificación: [- Centro de notificaciones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=53-2691) y [- Push del sistema (pantalla bloqueada)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=53-2828), compartidas con HU-M3.2-01. Falta un estado que muestre el contenido específico de una notificación de cambio de etapa. |

**Descripción.** Como cliente asegurado con un siniestro en curso, quiero recibir una notificación cada vez que mi siniestro avance de etapa (evaluado, aprobado, pagado), para mantenerme informado sin tener que revisar manualmente el estado ni llamar a la aseguradora.

**Criterios de aceptación.**

- Cuando un siniestro radicado pasa a la etapa "en evaluación", el cliente debe recibir una notificación push indicando dicho cambio.
- Cuando un siniestro es aprobado, el cliente debe recibir una notificación push indicando la aprobación y, si aplica, el monto aprobado.
- Cuando se ejecuta el desembolso de la indemnización, el cliente debe recibir una notificación push confirmando el pago, con el monto y la fecha de desembolso.
- Cuando la aplicación está cerrada o en segundo plano, el sistema operativo debe mostrar la notificación push igualmente, respetando los permisos otorgados, y la notificación debe quedar disponible en el centro de notificaciones al reingresar.
- La etapa comunicada en la notificación debe coincidir siempre con la etapa mostrada en la línea de tiempo del siniestro (HU-M2.4-01), sin desincronización.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-M3.2-01 — Alertas anticipadas de vencimiento de póliza

| Campo | Detalle |
|---|---|
| ID | HU-M3.2-01 |
| Orden de implementación (Sprint 3) | 19 de 21 |
| Épica / feature | Épica 3 Móvil — Notificaciones y experiencia proactiva / F3.2 — Alertas de vencimiento y renovación próxima |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | Parcial — mismas pantallas genéricas que HU-M3.3-01: [- Centro de notificaciones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=53-2691) y [- Push del sistema (pantalla bloqueada)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=53-2828). Falta un estado dedicado a la alerta de vencimiento. |

**Descripción.** Como cliente asegurado, quiero recibir alertas con anticipación (30, 15 y 5 días antes) de que mi póliza está por vencer, para tener tiempo suficiente de decidir si la renuevo o modifico mi cobertura.

**Criterios de aceptación.**

- Cuando una póliza activa llega a 30, 15 o 5 días antes de su vencimiento, el sistema debe enviar una notificación push y un mensaje en el centro de notificaciones indicando la fecha exacta de vencimiento.
- Cuando ya se notificó un hito de vencimiento, el sistema no debe repetir esa alerta al llegar nuevamente a la misma fecha.
- Cuando el cliente ya renovó su póliza antes del vencimiento, el sistema no debe enviar nuevas alertas de vencimiento para esa póliza.
- Cuando la aplicación está cerrada o en segundo plano, el sistema operativo debe mostrar la notificación push igualmente, respetando los permisos otorgados, y la alerta debe quedar disponible en el centro de notificaciones al reingresar.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W3.2-01 — Resumen del tablero para socios

| Campo | Detalle |
|---|---|
| ID | HU-W3.2-01 |
| Orden de implementación (Sprint 3) | 20 de 21 |
| Épica / feature | Épica 3 Web — Gestión B2B para socios comerciales / F3.2 — Tablero de desempeño de integraciones para socios |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Tablero · Resumen](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=46-5476): Tarjetas de cotizaciones, pólizas emitidas y tasa de conversión. <br> [- Resumen sin datos en el rango](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=47-6183) <br> [- Tablero · Últimos 7 días](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=701-9288) <br> [- Tablero · Rango personalizado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=701-9426) |

**Descripción.** Como socio comercial de Solventa, quiero ver en el tablero un resumen con el volumen de cotizaciones solicitadas y las pólizas emitidas en un rango de tiempo seleccionable, para conocer el rendimiento agregado de mi integración y tomar decisiones de negocio basadas en datos reales.

**Criterios de aceptación.**

- Cuando el socio accede al tablero, debe ver tarjetas de resumen con: total de cotizaciones solicitadas, total de pólizas emitidas y tasa de conversión (pólizas / cotizaciones × 100), correspondientes al rango de fechas seleccionado.
- Cuando el socio cambia el rango de fechas (hoy, últimos 7 días, últimos 30 días, rango personalizado), las métricas deben actualizarse.
- Cuando el rango de fechas seleccionado no tiene datos, el sistema debe mostrar el valor "0" en las métricas, sin mostrar errores.
- Los datos mostrados deben corresponder únicamente al socio autenticado —identificado por las claims de titularidad verificadas por HA-S01—; en ningún caso se deben exponer datos de otros socios.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W3.2-03 — Disponibilidad y tiempos de respuesta de la API

| Campo | Detalle |
|---|---|
| ID | HU-W3.2-03 |
| Orden de implementación (Sprint 3) | 21 de 21 |
| Épica / feature | Épica 3 Web — Gestión B2B para socios comerciales / F3.2 — Tablero de desempeño de integraciones para socios |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Desempeño técnico de la API](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=701-9012) <br> [- API degradada e incidente abierto](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=701-9150) <br> [- Desempeño técnico · Últimos 30 días](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=701-9564) |

**Descripción.** Como socio comercial de Solventa, quiero ver el estado de disponibilidad y los tiempos de respuesta de la API que utilizo en mi integración, para identificar si mi canal está operando con normalidad o si existe alguna degradación que deba reportar a Solventa.

**Criterios de aceptación.**

- Cuando el socio accede a la sección de desempeño técnico del tablero, debe ver el estado actual de disponibilidad de la API (operativo / degradado / no disponible) y el tiempo de respuesta promedio del período seleccionado.
- Cuando el estado de disponibilidad es "degradado" o "no disponible", el indicador debe resaltarse visualmente de forma diferenciada respecto al estado normal, para que el socio lo identifique de inmediato.
- Cuando el socio selecciona un período en el tablero, debe poder ver el historial de incidentes de disponibilidad ocurridos en ese período, con fecha, hora de inicio, duración y estado de resolución de cada uno.
- Cuando no se han registrado incidentes en el período seleccionado, el sistema debe mostrar un mensaje indicando que la integración operó sin interrupciones.
- Las métricas mostradas deben derivarse de los mismos indicadores de disponibilidad y latencia que Solventa monitorea internamente sobre el canal embebido (HA-L01), de modo que lo que ve el socio sea consistente con el SLO comprometido para su integración.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |
