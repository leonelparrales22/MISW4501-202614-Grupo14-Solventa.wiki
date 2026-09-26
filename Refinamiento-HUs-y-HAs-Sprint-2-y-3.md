# Sprint 2

_Pendiente — Nicolás detalla los ítems 1-8 y Maycol los ítems 9-16 del [plan de trabajo](Plan-de-trabajo-por-sprints), cada uno agrega su sección aquí._

# Sprint 3

Las historias se presentan con su **orden de implementación dentro del Sprint 3** (posición X de 21), tomado del orden global de la [priorización](Priorización-Historias-de-usuario) y del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

Cristhian los ítems 9-16; a continuación, los ítems 17-21 de Leonel._

## HU-W1.5-01 — Consulta de pólizas próximas a vencer

| Campo | Detalle |
|---|---|
| ID | HU-W1.5-01 |
| Orden de implementación (Sprint 3) | 1 de 21 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.5 — Renovación de pólizas |
| Estimación | 2 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Pólizas próximas a vencer](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=30-2326): Listado del asesor con póliza, cliente, producto, fecha de vencimiento, prima y estado; filtros por rango de vencimiento, estado y producto; contador de resultados y acción *Renovar* por fila. Incluye los estados *Por vencer*, *Renovación en curso* y *Cancelada por no pago*. <br> Parcial — falta el estado del listado sin resultados en el rango seleccionado (cuarto criterio). |

**Descripción.** Como asesor de Solventa, quiero consultar las pólizas próximas a vencer, para gestionar a tiempo su renovación con los clientes. Este listado es la entrada de la renovación asistida (HU-W1.5-03): sin él, el asesor no tiene forma de saber sobre qué pólizas actuar.

**Criterios de aceptación.**

- Cuando el asesor accede al listado, debe ver las pólizas próximas a vencer con su fecha de vencimiento y su estado.
- El asesor debe poder filtrar el listado por rango de fechas de vencimiento.
- Cuando no hay pólizas en el rango seleccionado, el listado debe mostrarse vacío sin errores.
- Desde el listado, el asesor debe poder iniciar la renovación asistida de una póliza (HU-W1.5-03).

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W1.5-03 — Renovación asistida con recotización

| Campo | Detalle |
|---|---|
| ID | HU-W1.5-03 |
| Orden de implementación (Sprint 3) | 2 de 21 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.5 — Renovación de pólizas |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Renovación asistida con recotización](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=30-2693): Comparativo de vigencia actual frente a condiciones recotizadas (prima, vigencia, valor asegurado, coberturas), Información de la aceptación del cliente (medio, fecha y hora, referencia), información de las fuentes consultadas y la versión del motor de rating. <br> [- Renovación formalizada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=326-7198): Aceptación registrada, condiciones aplicadas y paso al flujo de emisión. |

**Descripción.** Como asesor de Solventa, quiero recotizar las condiciones de una póliza próxima a vencer y formalizar su renovación en nombre del cliente, registrando la aceptación que él me dio, para conservar su cobertura con condiciones actualizadas.

**Criterios de aceptación.**

- Cuando el asesor selecciona una póliza próxima a vencer, debe poder recotizar sus condiciones con el motor de rating y ver las condiciones resultantes.
- Cuando el cliente manifiesta su acuerdo, el asesor debe registrar esa aceptación (fecha y medio por el que el cliente la dio) antes de poder formalizar la renovación.
- Cuando el asesor formaliza la renovación, deben dispararse el cobro y la emisión del certificado renovado reutilizando el flujo de emisión (F1.3).
- La renovación debe quedar registrada con el asesor que la gestionó, la fecha, la aceptación del cliente y las condiciones aplicadas.
- Cuando la recotización opera en modo degradado (fuentes externas no disponibles), debe usarse el último perfil disponible en caché y el sistema debe informárselo al asesor.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W1.4-01 — Solicitud de modificación por el asegurado (autogestión)

| Campo | Detalle |
|---|---|
| ID | HU-W1.4-01 |
| Orden de implementación (Sprint 3) | 3 de 21 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.4 — Gestión de modificaciones y endosos |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Solicitud de modificación](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=20-529): Selección del tipo de cambio (beneficiarios, sumas aseguradas, datos personales), captura de la información nueva y resumen antes de radicar. <br> [- Solicitud radicada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=20-866): Confirmación con el identificador de la solicitud y los pasos a seguir. <br> [- Mis solicitudes](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=291-6869): Estado de cada solicitud (en revisión, aplicada, rechazada) con el motivo cuando fue rechazada.  |

**Descripción.** Como asegurado, quiero solicitar en línea cambios sobre mi póliza vigente (beneficiarios, sumas aseguradas o mis datos personales), para mantener mi cobertura al día sin depender de un asesor.

**Criterios de aceptación.**

- Cuando el asegurado autenticado entra a su póliza vigente, debe poder seleccionar el tipo de cambio (beneficiarios, sumas aseguradas o datos personales) y capturar la información nueva.
- Cuando el asegurado radica la solicitud, debe recibir la confirmación con su identificador y poder consultar su estado (radicada, en revisión, aplicada o rechazada).
- Cuando la información capturada es inválida o está incompleta, el sistema debe señalarlo antes de permitir radicar la solicitud.
- Solo el titular autenticado de la póliza debe poder solicitar cambios sobre ella; en ningún caso debe poder hacerlo sobre pólizas de otros asegurados.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W1.4-02 — Aplicación controlada del endoso

| Campo | Detalle |
|---|---|
| ID | HU-W1.4-02 |
| Orden de implementación (Sprint 3) | 4 de 21 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.4 — Gestión de modificaciones y endosos |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Bandeja de endosos](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=34-3012): Solicitudes radicadas por los asegurados con asegurado, póliza, tipo de cambio, fecha y estado (radicada, en revisión, aplicada); filtros y acción *Revisar*. <br>[- Detalle del endoso](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=34-3402): Tabla de campo, valor anterior y valor nuevo; las cinco validaciones de negocio con su resultado; observaciones obligatorias al rechazar, visibles para el asegurado; acciones *Aplicar endoso* y *Rechazar*. <br> [- Historial de endosos de la póliza](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=39-4018): Registro inmutable con fecha, endoso, qué cambió, valor anterior, valor nuevo y quién lo hizo. <br> [- Mis solicitudes (asegurado)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=291-6869): Estado que ve el asegurado después de la decisión del analista. <br> [- Endoso no aplicado (validación fallida)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=836-9166): Al incumplirse alguna regla de negocio el endoso queda en estado *No aplicado*, la póliza conserva sus condiciones actuales, el motivo queda registrado y el analista devuelve la solicitud al asegurado con las observaciones. <br> 

**Descripción.** Como analista de operaciones, quiero revisar y aplicar endosos sobre una póliza vigente con las validaciones de negocio correspondientes, para que cada cambio quede controlado y el nuevo estado contractual se refleje de inmediato en todos los canales.

**Criterios de aceptación.**

- Cuando llega una solicitud de modificación, el analista debe poder revisarla con la información del cambio solicitado y de la póliza afectada.
- Cuando el analista aplica el endoso, deben ejecutarse las validaciones de negocio correspondientes; si alguna falla, el endoso no debe aplicarse y el motivo debe quedar registrado.
- Cuando el endoso se aplica, el nuevo estado contractual debe reflejarse de inmediato en todos los canales (equipo interno y autoservicio del cliente), sin inconsistencias entre ellos.
- Cada endoso aplicado debe quedar registrado con su autor, la fecha y el detalle del cambio (valor anterior y valor nuevo).
- Cuando el analista decide (aplicar o rechazar), el asegurado debe ver el estado actualizado de su solicitud.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W1.6-01 — Cancelación de póliza con reembolso prorrateado

| Campo | Detalle |
|---|---|
| ID | HU-W1.6-01 |
| Orden de implementación (Sprint 3) | 5 de 21 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.6 — Cancelaciones y reembolsos |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Cancelación con reembolso prorrateado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=21-972): Fecha de cancelación, motivo, cálculo del prorrateo y monto a reembolsar, se muestran antes de confirmar, con la opción de conservar la póliza. <br> [- Póliza cancelada y reembolso registrado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=21-1211): Confirmación con el monto, la fecha, el método de pago del reembolso y el estado de la póliza. <br>
--- 
<br>

**Descripción.** Como cliente con una póliza activa, quiero solicitar la cancelación de mi póliza, para que el sistema calcule automáticamente el prorrateo de la prima no consumida y procese mi reembolso.

**Criterios de aceptación.**

- Cuando el cliente solicita la cancelación de una póliza activa, el sistema debe calcular el prorrateo de la prima según el tiempo de cobertura no utilizado y mostrar el monto a reembolsar antes de confirmar.
- Cuando el cliente confirma la cancelación, la póliza debe cambiar a estado "Cancelada" y el reembolso debe quedar registrado con su monto, fecha y método de pago asociado.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W1.6-02 — Cancelación de póliza por incumplimiento de pago

| Campo | Detalle |
|---|---|
| ID | HU-W1.6-02 |
| Orden de implementación (Sprint 3) | 6 de 21 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.6 — Cancelaciones y reembolsos |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Póliza cancelada por no pago](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=19-666): Motivo de la cancelación, periodo de gracia vencido, historial de los cobros rechazados, "reembolso: no aplica" y constancia de la notificación enviada al cliente. <br> [- Mis pólizas (asegurado)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=17-266): La póliza cancelada aparece en el listado con el estado *No pago* y sin cobertura. <br> [- Pólizas próximas a vencer (asesor)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=30-2326): Vista del asesor con el contador de canceladas por no pago de los últimos 30 días y la póliza marcada en el listado. |

**Descripción.** Como asesor de Solventa, quiero que una póliza se cancele automáticamente cuando el cliente no paga la prima, para dejar de asumir riesgo sobre una cobertura no pagada.

**Criterios de aceptación.**

- Cuando se supera el periodo de gracia sin pago, el sistema debe cancelar la póliza automáticamente.
- Cuando la cancelación es por incumplimiento de pago, el sistema no debe generar reembolso y debe notificar al cliente el motivo.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W2.1-02 — Consulta de estado del siniestro por el cliente

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-02 |
| Orden de implementación (Sprint 3) | 7 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 2 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Detalle y estado del siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1591): Línea de tiempo con las etapas (radicado, revisión del asesor, en evaluación, aprobado, pagado), la etapa actual con su fecha, la prioridad del triage y qué sigue. <br> [- Mis siniestros](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1297): Listado con el estado actual y la fecha del último cambio de cada siniestro. |

**Descripción.** Como cliente, quiero consultar el estado de mi siniestro en cada etapa, para no depender de llamadas telefónicas.

**Criterios de aceptación.**

- Cuando el cliente consulta un siniestro radicado, debe ver el estado actual y la fecha del último cambio.
- Cuando el estado cambia, el cambio debe quedar reflejado en el portal sin un retraso mayor a unos minutos.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

## HU-W2.1-03 — Intervención del asesor en la aprobación de la radicación

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-03 |
| Orden de implementación (Sprint 3) | 8 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Revisión de radicación de siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=30-2987): Datos reportados y soportes adjuntos, con la decisión de aprobar o devolver indicando el motivo y los soportes faltantes. <br> [- Edición de la radicación devuelta](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=24-1340): Lo que ve el asegurado cuando el asesor devuelve el caso: motivo, soportes faltantes y reenvío. <br> [- Detalle y estado del siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1591): La revisión del asesor queda registrada como etapa de la línea de tiempo y el caso pasa a *En evaluación*. |

**Descripción.** Como asesor de siniestros, quiero revisar una radicación entrante y aprobarla o devolverla al cliente indicando qué falta, para asegurar que solo se radiquen casos con información completa y válida.

**Criterios de aceptación.**

- Cuando el asesor abre una radicación pendiente de revisión, debe ver los datos reportados y los soportes adjuntos, para poder tomar una decisión.
- Cuando el asesor aprueba la radicación, el caso debe pasar a estado "En evaluación" y entrar a la cola de triage.
- Cuando el asesor devuelve la radicación, debe registrar el motivo y los soportes faltantes, y el caso debe pasar a estado "Devuelto al cliente".

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |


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
