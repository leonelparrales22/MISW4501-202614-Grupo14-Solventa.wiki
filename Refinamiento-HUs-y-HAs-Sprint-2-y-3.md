# Sprint 2

Las historias se presentan con su **orden de implementación dentro del Sprint 2** (posición X de 16), tomado del orden global de la [priorización](Priorización-Historias-de-usuario) y del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

## HU-M1.3-01 — Consulta de consentimientos de Open Finance en movilidad

| Campo | Detalle |
|---|---|
| ID | HU-M1.3-01 |
| Orden de implementación (Sprint 2) | 1 de 16 |
| Épica / feature | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad / F1.3 — Gestión del consentimiento de Open Finance desde el dispositivo |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Privacidad y consentimientos](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=37-1233): Lista separada en *Activos* y *Revocados y vencidos*; cada consentimiento muestra la entidad financiera, la fecha de otorgamiento, la fecha de vencimiento o de revocación, el estado y la última consulta realizada; los revocados muestran el número de su comprobante. <br> [- Detalle del consentimiento](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=37-1418): Identificador, fecha y hora de otorgamiento con el canal y el dispositivo, vencimiento, alcance autorizado, finalidad, última consulta con la oferta que la originó, historial de estados y descarga del comprobante de otorgamiento; la vista es de solo lectura (la única acción, *Revocar consentimiento*, pertenece a HU-M1.3-02). <br> [- Lista sin conexión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=38-1503): La sección se muestra con la última información sincronizada y el indicador de que no hay conexión. <br> [- Perfil](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=55-3017): Punto de entrada *Privacidad y consentimientos* desde el perfil del asegurado. |

**Descripción.** Como cliente asegurado de Solventa, quiero consultar desde la aplicación móvil los consentimientos de Open Finance que tengo registrados —los que otorgué en el flujo del crédito del banco aliado o en una venta asistida—, para conocer en cualquier momento qué entidades autoricé, con qué alcance y finalidad, hasta cuándo y en qué estado está cada autorización. Es la vista de transparencia que exige el tratamiento de datos con consentimiento informado (RN-02) y la entrada de la revocación desde el dispositivo (HU-M1.3-02).

**Criterios de aceptación.**

- Cuando el asegurado autenticado entra a *Privacidad y consentimientos*, la aplicación debe mostrar sus consentimientos agrupados en activos y en revocados o vencidos, indicando para cada uno la entidad financiera, la fecha de otorgamiento, la vigencia y el estado actual.
- Cuando el asegurado selecciona un consentimiento, la aplicación debe mostrar su detalle: identificador, entidad autorizada, alcance de los datos autorizados, finalidad, fecha y hora de otorgamiento con el canal por el que se otorgó, vigencia, estado actual e historial de cambios de estado con su fecha y hora.
- Los consentimientos revocados o vencidos deben consultarse como historial, claramente diferenciados de los activos, con la fecha en que dejaron de estar vigentes y, cuando exista, el comprobante de la revocación.
- La consulta debe ser de solo lectura: desde estas vistas no debe poder modificarse el alcance, la vigencia ni el estado de un consentimiento; la única acción disponible sobre un consentimiento activo es iniciar su revocación (HU-M1.3-02).
- Cuando el dispositivo no tiene conexión, la aplicación debe mostrar la última información sincronizada de los consentimientos, indicando que se está consultando sin conexión, y actualizarla automáticamente al recuperarla.
- Solo el titular autenticado debe ver sus propios consentimientos; la aplicación no debe exponer en ningún caso consentimientos de otros clientes.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Depende de la autenticación móvil y de HA-S01, que van antes en el plan. La consulta no requiere que exista la revocación. | Cumple |  |
| Negociable | Describe qué debe ver el titular sin imponer almacenamiento local, formato ni mecanismo de sincronización. | Cumple |  |
| Valiosa | El titular ve qué autorizó, a quién y hasta cuándo: es el soporte del derecho de Habeas Data en el canal móvil. | Cumple |  |
| Estimable | El quinto criterio exige mostrar la última información sincronizada sin conexión, y esa capacidad la entrega HU-M1.2-01, que va en la posición 12 del mismo sprint. Estimar la consulta obliga a estimar también el mecanismo sin conexión. | Cumple |  |
| Pequeña | Cubre lista, detalle, historial, solo lectura, modo sin conexión y titularidad. | Cumple |
| Comprobable | Cada criterio es observable: agrupación por estado, campos del detalle, ausencia de acciones de edición y aislamiento por titular. | Cumple |  |

## HU-M1.3-02 — Revocación efectiva del consentimiento en movilidad

| Campo | Detalle |
|---|---|
| ID | HU-M1.3-02 |
| Orden de implementación (Sprint 2) | 2 de 16 |
| Épica / feature | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad / F1.3 — Gestión del consentimiento de Open Finance desde el dispositivo |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Detalle del consentimiento](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=37-1418): Acción *Revocar consentimiento* disponible sobre un consentimiento activo. <br> [- Confirmar revocación con biometría](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=37-1519): Hoja inferior que explica el efecto (Solventa deja de consultar de inmediato; las ofertas futuras pueden ser menos personalizadas) y pide confirmar con huella o rostro, con la opción de cancelar. <br> [- Consentimiento revocado y comprobante](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=38-1414): Estado *Revocado*, tiempo en que fue efectivo, hora de la solicitud y hora efectiva, número de comprobante con descarga en PDF y aviso de qué cambia. <br> [- Revocación en cola sin conexión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=38-1503): La solicitud queda guardada como *pendiente de envío*, ya figura como revocada en el dispositivo, se reintenta con prioridad alta al recuperar señal y permite reintentar manualmente. |

**Descripción.** Como cliente asegurado de Solventa, quiero revocar desde la aplicación móvil un consentimiento activo de Open Finance confirmando con la biometría de mi dispositivo, para ejercer mi derecho de Habeas Data y detener de inmediato el acceso a mis fuentes de información cuando así lo decida. Junto con la revocación desde el portal de cumplimiento (HU-W4.2-02) materializa la obligación de revocación efectiva en un máximo de 5 minutos (RN-02) y responde al escenario de calidad EC-S01.

**Criterios de aceptación.**

- Cuando el asegurado selecciona *Revocar consentimiento* sobre un consentimiento activo, la aplicación debe explicarle el efecto de la revocación y pedirle una confirmación explícita con la autenticación disponible en el dispositivo (biometría o, en su defecto, la contraseña, según HU-M1.1-02).
- Cuando la autenticación falla o el asegurado cancela, el consentimiento no debe cambiar de estado y la aplicación debe dejarlo en la vista anterior.
- Cuando la revocación se confirma, el estado del consentimiento debe cambiar a *Revocado* en la aplicación en un máximo de 5 segundos, el sistema debe bloquear de inmediato cualquier consulta nueva a las fuentes autorizadas y la notificación a las entidades financieras debe completarse dentro del plazo máximo de 5 minutos exigido por RN-02.
- Cada revocación debe quedar registrada de forma inmutable (titular, consentimiento, alcance, fecha y hora de la solicitud, fecha y hora efectiva, canal y dispositivo) antes de que el asegurado reciba la confirmación en pantalla, y debe generar un comprobante descargable con la fecha y hora exactas en que terminó la autorización.
- Cuando el dispositivo no tiene conexión, la solicitud de revocación debe guardarse localmente, mostrarse como *pendiente de envío* y enviarse automáticamente con prioridad alta al restablecerse la conexión, con la opción de reintentar manualmente; como fecha de la solicitud se conserva la del momento en que el asegurado la confirmó.
- Un consentimiento revocado o vencido no debe poder revocarse de nuevo: la acción no debe estar disponible sobre él.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Se apoya en HU-M1.3-01, que va inmediatamente antes, y reutiliza el proceso de revocación que también usa HU-W4.2-02. El orden es correcto. | Cumple |  |
| Negociable | Pide confirmación con la autenticación disponible en el dispositivo y admite alternativa cuando no hay biometría; no impone proveedor ni mecanismo. | Cumple |  |
| Valiosa | Permite al titular detener el acceso a sus datos financieros desde el canal que más usa, y deja comprobante. | Cumple |  |
| Estimable | Alcance claro: confirmación, cambio de estado, bloqueo de consultas, registro y comprobante. Coherente con 5 SP. | Cumple |  |
| Pequeña | El quinto criterio agrega la cola de envíos pendientes con reintento manual. | Cumple |  |
| Comprobable | Resultados medibles: cambio de estado en 5 segundos, bloqueo inmediato de consultas nuevas, registro previo a la confirmación y acción no disponible sobre un consentimiento ya revocado. | Cumple |  |

## HU-W4.2-01 — Consultar el listado de consentimientos de Open Finance de los clientes

| Campo | Detalle |
|---|---|
| ID | HU-W4.2-01 |
| Orden de implementación (Sprint 2) | 3 de 16 |
| Épica / feature | Épica 4 Web — Analítica, cumplimiento y trazabilidad / F4.2 — Gestión de consentimientos de Open Finance (cumplimiento) |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Consentimientos Open Finance](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=44-4954): Tabla paginada con el cliente (nombre, documento e identificador del consentimiento), fecha y hora de otorgamiento, vencimiento, estado (*Activo*, *Revocado*, *Vencido*) y alcance con las entidades; filtros por estado, rango de fechas de otorgamiento, entidad y búsqueda por cliente; indicadores de activos, revocados en 30 días, vencidos y revocaciones fuera de plazo; paginación que conserva el filtro al navegar. <br> [- Detalle del consentimiento](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=44-5400): Datos del cliente y del consentimiento (canal de otorgamiento, evidencia inmutable, finalidad, vigencia), alcance detallado, historial de estados con fecha y hora, y entidades financieras autorizadas con su estado y última consulta. <br> [- Sin resultados para el filtro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=877-9304): Tabla vacía con el mensaje del filtro aplicado, acción *Limpiar filtros* y paginación deshabilitada; el filtro se conserva (tercer criterio). |

**Descripción.** Como analista de operaciones con el rol de cumplimiento, quiero consultar el listado completo de consentimientos de Open Finance otorgados por los clientes, filtrando por estado y por fecha de otorgamiento, y abrir el detalle de cada uno, para tener visibilidad del universo de consentimientos vigentes, auditar el cumplimiento de la normativa de finanzas abiertas y llegar al consentimiento sobre el que debo actuar. Es la entrada de la revocación desde el portal (HU-W4.2-02) y por eso hereda su criticidad.

**Criterios de aceptación.**

- Cuando el usuario de cumplimiento accede a la gestión de consentimientos, debe ver una tabla paginada con, como mínimo: identificación del cliente, identificador del consentimiento, fecha y hora de otorgamiento, fecha de vencimiento, estado actual (activo, revocado o vencido) y alcance autorizado.
- Cuando el usuario aplica el filtro por estado, por rango de fechas de otorgamiento o ambos, la tabla debe actualizarse mostrando únicamente los registros que cumplen el filtro, y la paginación debe conservar el filtro al navegar entre páginas.
- Cuando no existen consentimientos para el filtro aplicado, la tabla debe mostrarse vacía con un mensaje que lo indique, sin errores.
- Cuando el usuario abre un registro, debe ver el detalle completo del consentimiento: datos del cliente, canal y fecha de otorgamiento, finalidad, vigencia, alcance detallado, entidades financieras autorizadas e historial de estados con la fecha y hora de cada cambio.
- El listado y el detalle deben mostrar el estado real y actualizado del consentimiento: cualquier revocación registrada por la plataforma, sea desde la aplicación móvil (HU-M1.3-02) o desde el portal, debe verse reflejada en la siguiente consulta.
- Solo los usuarios del área de operaciones con el rol de cumplimiento deben poder acceder a esta consulta; la autorización por rol se resuelve con el mecanismo de HA-S01.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Es una consulta; no necesita que exista la revocación desde el portal. Su único requisito previo es la autorización por rol de HA-S01, entregada en el Sprint 1. | Cumple |  |
| Negociable | Fija qué información debe verse y cómo se filtra, sin imponer motor de búsqueda, paginación ni modelo de datos. | Cumple |  |
| Valiosa | Da a cumplimiento la visibilidad que exige el regulador sobre los consentimientos vigentes y revocados. | Cumple |  |
| Estimable | Listado, filtros, estado vacío y detalle están definidos; 3 SP es coherente con historias de consulta equivalentes. | Cumple |  |
| Pequeña | Una sola capacidad: consultar. La revocación vive en HU-W4.2-02. | Cumple |  |
| Comprobable | Campos mínimos de la tabla, comportamiento de los filtros con paginación, estado vacío sin errores y reflejo de las revocaciones hechas desde la app. | Cumple |  |

## HU-W4.2-02 — Revocar un consentimiento de Open Finance desde el portal de cumplimiento

| Campo | Detalle |
|---|---|
| ID | HU-W4.2-02 |
| Orden de implementación (Sprint 2) | 4 de 16 |
| Épica / feature | Épica 4 Web — Analítica, cumplimiento y trazabilidad / F4.2 — Gestión de consentimientos de Open Finance (cumplimiento) |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Detalle del consentimiento](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=44-5400): Acción *Revocar consentimiento* disponible solo sobre consentimientos activos, con el recordatorio de las reglas (rol autorizado, plazo de 5 minutos, reintento, no revocable si ya está revocado o vencido). <br> [- Confirmar revocación](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=45-5220): Modal con el cliente, el alcance que se revoca, las entidades, el efecto inmediato sobre las consultas, el motivo (solicitud del cliente u orden regulatoria), la referencia del ticket u orden, la casilla de confirmación del rol y la marca *Efectivo en ≤ 5 min*. <br> [- Revocación parcial y reintento](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=45-5641): Alerta con la entidad que no confirmó dentro de los 5 minutos y la hora en que se agotó el plazo, estado por entidad, reintento manual, efecto inmediato en Solventa, registro de la operación (quién, motivo, referencia, comprobante enviado al cliente) e historial de estados. <br> [- Consentimientos Open Finance](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=44-4954): El consentimiento aparece en el listado con el estado *Revocado* y la fecha de la revocación. |

**Descripción.** Como analista de operaciones con el rol de responsable de cumplimiento, quiero revocar desde el portal el consentimiento de Open Finance de un cliente, para atender de inmediato una solicitud del titular o una orden de la autoridad dentro del plazo máximo de 5 minutos que exige la normativa (RN-02), dejando evidencia de quién lo hizo, por qué y con qué resultado. Es la respuesta del canal web al escenario de calidad EC-S01.

**Criterios de aceptación.**

- Cuando el responsable de cumplimiento elige *Revocar* sobre un consentimiento activo, el sistema debe pedir confirmación explícita mostrando el nombre del cliente, el alcance y las entidades que se revocarán, y debe exigir el motivo (solicitud del cliente u orden regulatoria) y la referencia del caso antes de ejecutar.
- Cuando el usuario confirma, el sistema debe bloquear de inmediato toda consulta nueva a las fuentes del cliente, enviar la solicitud de revocación a todas las entidades financieras autorizadas —reutilizando el proceso de revocación de la plataforma construido en HU-M1.3-02— y cambiar el estado del consentimiento a *Revocado* cuando todas la confirmen; el proceso completo debe terminar en un máximo de 5 minutos desde la confirmación.
- Cuando alguna entidad no confirma dentro de los 5 minutos, el sistema debe mostrar una alerta que identifique qué entidades no procesaron la revocación y la hora en que se agotó el plazo, dejar el consentimiento en estado *Revocación parcial* y permitir reintentar manualmente solo con las entidades pendientes, sin repetir la revocación en las que ya confirmaron.
- Cuando el consentimiento ya está en estado *Revocado* o *Vencido*, la acción de revocar no debe estar disponible y, si se intenta por otra vía, el sistema debe rechazarla con un mensaje informativo.
- Cada revocación debe quedar registrada de forma inmutable (quién la solicitó, cuándo, motivo, referencia, alcance y respuesta de cada entidad con su hora) antes de mostrar la confirmación en pantalla; el cliente debe recibir el comprobante con la fecha y hora de la revocación por su canal de contacto configurado y el nuevo estado debe verse en su aplicación móvil (HU-M1.3-01).
- Solo los usuarios con el rol de responsable de cumplimiento deben poder ejecutar la revocación; cualquier otro rol debe recibir un rechazo de autorización (HA-S01) sin que la operación se ejecute.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Llega después del listado (posición 3) y reutiliza el proceso de revocación de HU-M1.3-02 (posición 2). Las dependencias están resueltas dentro del mismo sprint. | Cumple |  |
| Negociable | El plazo de 5 minutos y los motivos son reglas de negocio derivadas de la norma, no decisiones de implementación. | Cumple |  |
| Valiosa | Permite atender una solicitud del titular o una orden de la autoridad dentro del plazo exigido, con evidencia de lo actuado. | Cumple |  |
| Estimable | El alcance está acotado, aunque el manejo de respuestas por entidad concentra la mayor parte del esfuerzo; 5 SP es razonable. | Cumple |  |
| Pequeña | El tercer criterio agrega el estado de revocación parcial con reintento por entidad: es un flujo de excepción con su propia pantalla y su propia lógica. | Cumple |  |
| Comprobable | Confirmación con alcance y motivo, bloqueo inmediato, plazo de 5 minutos, acción no disponible sobre un consentimiento ya revocado y registro previo a la confirmación. | Cumple |  |

## HU-W2.1-01 — Radicación de siniestro con soportes

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-01 |
| Orden de implementación (Sprint 2) | 5 de 16 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Radicar un siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=24-988): Formulario con la póliza afectada (solo pólizas activas del asegurado), el tipo de siniestro, la fecha y hora del hecho, el lugar y la descripción; lista de soportes según el tipo, con los obligatorios y su estado (adjunto, falta, no aplica), las validaciones previas (póliza activa que cubre el tipo, fecha dentro de la vigencia) y el bloqueo de *Radicar siniestro* con el aviso del soporte que falta. <br> [- Siniestro radicado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=279-6690): Confirmación con el número de radicado, el estado, la póliza, la fecha del hecho, los soportes adjuntos, la descarga del radicado, las etapas que siguen y el acceso al estado del siniestro. <br> [- Mis siniestros](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1297): El caso recién creado aparece en el listado del asegurado con su etapa (la consulta detallada del estado es HU-W2.1-02). |

**Descripción.** Como cliente con una póliza activa, quiero radicar un siniestro desde el portal adjuntando los soportes que exige el tipo de siniestro, para que el caso quede creado y en trámite sin tener que llamar ni acudir a una oficina. Es el inicio del recorrido de siniestro asistido del enunciado (recorrido 3): el caso que aquí se crea es el que después recibe su prioridad (HU-W2.2-01) y se evalúa y paga (HU-W2.2-03).

**Criterios de aceptación.**

- Cuando el asegurado autenticado inicia una radicación, solo debe poder elegir entre sus pólizas activas, y al seleccionar el tipo de siniestro el sistema debe mostrar la lista de soportes que ese tipo exige, indicando cuáles son obligatorios.
- Cuando faltan soportes obligatorios o datos requeridos (tipo de siniestro, fecha y hora del hecho, lugar y descripción), el sistema debe impedir el envío y señalar exactamente qué falta.
- Cuando la fecha del hecho está fuera de la vigencia de la póliza o el tipo de siniestro no está cubierto por ella, el sistema no debe permitir radicar y debe informar el motivo.
- Cuando el asegurado radica con los soportes obligatorios completos, el caso debe crearse en estado *Activo* con un número de radicado único, la fecha y hora de radicación y los soportes asociados, y el asegurado debe ver la confirmación con ese número y poder descargarla.
- Cuando un archivo adjunto no cumple el tipo o el tamaño permitido (imágenes JPG o PNG y documentos PDF de hasta 10 MB cada uno), el sistema debe rechazarlo indicando el motivo, sin perder lo ya diligenciado.
- El asegurado solo debe poder radicar siniestros sobre sus propias pólizas, y el caso creado debe quedar visible en su listado de siniestros con su estado.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | No depende de otra historia del sprint: crea el caso que después consumen el triage y la evaluación. | Cumple |  |
| Negociable | Los formatos y el tamaño máximo de los adjuntos son reglas de producto; el criterio no impone almacenamiento ni forma de carga. | Cumple |  |
| Valiosa | Es la puerta de entrada del recorrido de siniestros y evita la llamada o la visita a una oficina. | Cumple |  |
| Estimable | Seis criterios con validaciones claras.  | Cumple |  |
| Pequeña | Una sola capacidad: crear el caso con sus soportes. El seguimiento posterior vive en HU-W2.1-02. | Cumple |  |
| Comprobable | Resultados binarios: no permite radicar sin soportes obligatorios, rechaza fecha fuera de vigencia, genera número de radicado y rechaza archivos que no cumplen formato o tamaño. | Cumple |  |

## HU-W2.2-01 — Cálculo automático de prioridad del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-W2.2-01 |
| Orden de implementación (Sprint 2) | 6 de 16 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.2 — Priorización automática de siniestros entrantes (triage) |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Cola de siniestros por prioridad](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-3351): Cada caso muestra su nivel *Triage 1*, *2* o *3*, el monto estimado, el estado y el tiempo de espera; los indicadores por nivel muestran el objetivo de atención de cada uno; el encabezado explica que la prioridad se calcula automáticamente por severidad y monto estimado y se recalcula cuando cambia información relevante (el orden de la cola por prioridad es HU-W2.2-02). <br> [- Evaluación del siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-3779): La prioridad aparece en el detalle con la severidad y el rango de monto que la determinaron, y el historial registra *Triage asignado · automático* con su fecha y hora. <br> [- Detalle y estado del siniestro (asegurado)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1591): El cliente ve la prioridad asignada y el tiempo estimado de resolución en la etapa *En evaluación*. |

**Descripción.** Como analista de operaciones, quiero que cada siniestro que entra a evaluación reciba automáticamente un nivel de prioridad (Triage 1, 2 o 3) según su severidad y su monto estimado, para atender primero los casos más urgentes sin depender de una clasificación manual. El nivel y su objetivo de atención quedan disponibles en el caso durante toda su vida; las vistas que los consumen llegan después: la cola priorizada (HU-W2.2-02) y la consulta del cliente (HU-W2.1-02). Cuando en el sprint 3 se implemente la revisión del asesor (HU-W2.1-03), el cálculo se ejecutará al aprobarse la radicación.

**Criterios de aceptación.**

- Cuando un siniestro queda radicado con sus soportes completos y entra a evaluación, el sistema debe calcular su nivel de prioridad sin intervención manual, en un máximo de 60 segundos, y dejarlo registrado en el caso con la fecha y hora del cálculo.
- El nivel debe resultar de combinar la severidad (derivada del tipo de siniestro y de la cobertura afectada: alta, media o baja) con el rango del monto estimado: Triage 1 cuando la severidad es alta o el monto supera el umbral alto; Triage 3 cuando la severidad es baja y el monto está por debajo del umbral bajo; Triage 2 en los demás casos. La tabla de severidad por tipo de siniestro y los umbrales de monto son definidos por el negocio.
- El nivel debe mantenerse válido durante toda la vida del caso: cuando cambia la información que lo determina (monto estimado, tipo de siniestro o cobertura aplicable), el sistema debe aplicar la misma regla de nuevo y registrar el cambio con su causa y su fecha y hora.
- El nivel de prioridad, con la severidad y el rango de monto que lo determinaron, debe ser visible para el analista en el listado de siniestros en evaluación y en el detalle del caso. El nivel y su objetivo de atención deben quedar expuestos en el caso para que otras vistas los consuman, sin que esta historia dependa de ellas.
- Cada nivel debe tener asociado un objetivo de tiempo de atención (Triage 1: atención inmediata; Triage 2 y 3: plazos en días hábiles definidos por el negocio) que el listado muestre junto al nivel.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume el caso creado en HU-W2.1-01, que va antes en el mismo sprint. Expone el nivel en el caso sin depender de las vistas que lo consumen: la cola priorizada y la consulta del cliente llegan después y no la bloquean. | Cumple |  |
| Negociable | Define la regla de negocio —severidad combinada con rango de monto— y deja la tabla de severidad y los umbrales a cargo del negocio, sin imponer cómo se implementa. | Cumple |  |
| Valiosa | Ordena la atención por urgencia real y sostiene el compromiso de tiempos de respuesta del recorrido de siniestros. | Cumple |  |
| Estimable | La regla está definida por completo y el recálculo aplica esa misma regla, sin lógica adicional: el equipo puede dimensionar el trabajo. | Cumple |  |
| Pequeña | Una sola capacidad: mantener válido el nivel de prioridad del caso, al crearlo y cuando cambia la información que lo determina. | Cumple |  |
| Comprobable | Cálculo sin intervención manual en máximo 60 segundos, nivel registrado con fecha y hora, recorrido de la regla verificable con casos de cada combinación y recálculo con su causa registrada. | Cumple |  |

## HU-W2.2-03 — Evaluación, aprobación y pago del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-W2.2-03 |
| Orden de implementación (Sprint 2) | 7 de 16 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.2 — Priorización automática de siniestros entrantes (triage) |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Cola de siniestros por prioridad](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-3351): Acción *Evaluar* sobre cada caso en evaluación. <br> [- Evaluación, aprobación y pago del siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-3779): Información del caso, póliza y asegurado con su medio de pago registrado, resultado de la intervención del prestador cuando existe (causa y daño verificados, costo estimado, recomendación, soportes), decisión de aprobar con el monto (con el deducible descontado) o rechazar con motivo obligatorio, e historial del caso. <br> [- Pago de la indemnización fallido](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-4168): El caso queda en *Excepción de pago* con el motivo del rechazo de la pasarela, la aprobación se conserva con su referencia de pago, se ven los intentos automáticos agotados y el analista corrige el dato de la cuenta y reintenta el pago o contacta al asegurado. <br> [- Mis siniestros (asegurado)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1297): El cliente ve el resultado en su listado, *Pagado* o *Rechazado*, con la fecha del último cambio. |

**Descripción.** Como analista de operaciones, quiero evaluar un siniestro en evaluación con toda su información y soportes, registrar su aprobación con el monto a indemnizar o su rechazo con el motivo, y que el pago de la indemnización se ejecute automáticamente al aprobar, para resolver el caso hasta el pago como lo promete el proceso de atención. El pago reutiliza el mecanismo de cobro sin pérdida ni duplicados construido en HA-D02, cuya adopción para las indemnizaciones se verifica en esta historia.

**Criterios de aceptación.**

- Cuando el analista abre un siniestro desde el listado de casos en evaluación, debe ver la información del caso (hechos, monto estimado, prioridad, póliza y cobertura aplicable), los soportes adjuntos, el medio de pago registrado del asegurado y, si existe, el resultado de la intervención del prestador, para tomar la decisión.
- Cuando el analista aprueba, debe registrar el monto aprobado —que no puede superar el valor asegurado de la cobertura y al que se descuenta el deducible aplicable— y el sistema debe ejecutar el pago de la indemnización al medio de pago registrado a través de la pasarela; con el pago confirmado el caso pasa a estado *Pagado*.
- Cuando el analista rechaza, el motivo debe ser obligatorio, el caso debe pasar a estado *Rechazado* y el cliente debe ser notificado por su canal de contacto configurado con el motivo.
- Cuando el pago falla o la pasarela no responde, la aprobación no debe perderse: el caso debe quedar en estado *Excepción de pago* con el motivo, el sistema debe reintentar de forma controlada y el analista debe poder corregir los datos de destino y reintentar manualmente. Por cada aprobación debe ejecutarse exactamente un desembolso, aunque se reintente varias veces (mecanismo de HA-D02).
- Cada decisión debe quedar registrada en el caso con el analista que la tomó, la fecha y hora, el monto aprobado o el motivo del rechazo, y el cliente debe ver el nuevo estado en la consulta de su siniestro.
- Solo los analistas de operaciones autorizados deben poder aprobar o rechazar (HA-S01); el asegurado y el asesor no deben poder ejecutar estas acciones.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume la cola priorizada de HU-W2.2-01, que va antes, y reutiliza los reintentos de pago de HA-D02, ya entregada en el Sprint 1. | Cumple |  |
| Negociable | Define qué debe pasar en cada decisión sin imponer pasarela, cola ni mecanismo de reintento. | Cumple |  |
| Valiosa | Cierra el recorrido del siniestro: sin esta historia el caso nunca llega al pago. | Cumple |  |
| Estimable | Evaluación, aprobación con tope de valor asegurado y deducible, rechazo y excepción de pago están definidos; 5 SP es coherente. | Cumple |  |
| Pequeña | Describe los reintentos de pago, estos se detallan en HA-D02. | Cumple |  |
| Comprobable | Monto aprobado acotado al valor asegurado, motivo obligatorio al rechazar, estado de excepción cuando el pago falla y registro de cada decisión con su autor. | Cumple |  |

## HU-M2.1-01 — Captura de evidencia multimedia con geoetiquetado y marca de tiempo

| Campo | Detalle |
|---|---|
| ID | HU-M2.1-01 |
| Orden de implementación (Sprint 2) | 8 de 16 |
| Épica / feature | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo / F2.1 — Captura de evidencia con cámara (fotos y video geoetiquetados) |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Permisos de cámara y ubicación](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=48-2293): Diálogo del sistema que explica para qué se usan la cámara y la ubicación precisa (fotos y video con lugar y hora verificables, sin acceso a la galería ni rastreo fuera de la captura), con las opciones de permitir una vez, mientras se usa la app o no permitir. <br> [- Cámara · captura de evidencia](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=48-2222): Visor con el contador de evidencias del siniestro en radicación, guía de encuadre, cambio entre foto y video y el acceso a la galería deshabilitado para los tipos que exigen evidencia en el lugar. <br> [- Precisión del GPS insuficiente](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=48-2413): Aviso previo a la captura cuando la precisión supera los 50 m, con el valor actual y las opciones de esperar mejor señal o capturar de todas formas. <br> [- Radicación · Paso 3 Evidencias](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=43-2208): Las capturas quedan en la radicación con su hora y ubicación, el mínimo de fotos exigido por el tipo, el video opcional de hasta 30 segundos y el aviso de evidencia verificable (latitud, longitud, altitud, fecha y hora en UTC y sello de integridad; compresión en segundo plano). |

**Descripción.** Como asegurado que está en el lugar donde ocurrió un siniestro, quiero tomar fotografías y videos cortos directamente desde la aplicación, con la ubicación GPS, la fecha y hora de la captura y un sello que garantice que no fueron alterados, para enviar evidencia confiable que respalde mi reclamación y facilite su evaluación. Es una de las capacidades diferenciales del canal móvil (cámara y geolocalización, RT-01) y alimenta el asistente de radicación (HU-M2.2-01) y la evaluación del analista (HU-W2.2-03).

**Criterios de aceptación.**

- Cuando el asegurado inicia la captura de evidencia, la aplicación debe solicitar los permisos de cámara y de ubicación precisa explicando para qué se usan; si el asegurado no los concede, la aplicación debe informar que no es posible capturar evidencia verificable y no debe ofrecer la galería como alternativa para los tipos de siniestro que exigen evidencia tomada en el lugar.
- Cuando el tipo de siniestro exige evidencia tomada en el lugar de los hechos, la aplicación no debe permitir seleccionar fotografías o videos existentes de la galería del dispositivo; solo se aceptan capturas hechas desde la aplicación.
- Cuando la ubicación disponible no es confiable (precisión peor que 50 metros, valor configurable, o sin lectura reciente), la aplicación debe advertirlo antes de capturar, mostrando la precisión actual y permitiendo esperar mejor señal; si el asegurado captura de todas formas, la evidencia debe quedar marcada como de ubicación no confiable.
- Cuando el asegurado toma una fotografía o un video de máximo 30 segundos, la aplicación debe registrar junto con la captura la latitud, la longitud, la altitud, la precisión de la ubicación, la fecha y hora en UTC y el resumen de integridad del archivo, para que pueda comprobarse después que la evidencia no fue alterada.
- Las fotografías y los videos deben capturarse con un tamaño acotado, ubicación confiable y enviarse en segundo plano sin bloquear al asegurado ni impedirle seguir capturando; si el envío falla, la aplicación lo reintenta por su cuenta al recuperar la red, y cada evidencia se muestra en la lista de evidencias capturadas con su hora, su ubicación y su estado de envío.
- Cuando la evidencia llega a la plataforma, debe quedar asociada al siniestro con sus metadatos y su resumen de integridad, y el analista debe poder consultarlos junto al archivo al evaluar el caso (HU-W2.2-03).

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | El segundo criterio se activa según el tipo de siniestro, y el tipo se elige en el asistente guiado HU-M2.2-01 | Cumple | |
| Negociable | Fija 2048 px, 720p, 30 segundos y 50 metros de precisión. | Cumple |  |
| Valiosa | Da evidencia tomada en el lugar y en el momento del hecho, con ubicación y hora, que es lo que acelera la evaluación posterior. | Cumple |  |
| Estimable | El alcance está claro y el prototipo cubre los casos de permisos y de precisión insuficiente; 5 SP es coherente. | Cumple |  |
| Pequeña | Reúne permisos, bloqueo de la galería, control de precisión, metadatos con sello de integridad y envío en segundo plano con reintento. | Cumple |  |
| Comprobable | Resultados observables: no permite capturar sin permisos, no acepta archivos de la galería, advierte con precisión peor a la definida y la evidencia llega con sus metadatos al caso. | Cumple |  |
## HU-M2.2-01 — Asistente guiado adaptativo para radicación de siniestros

| Campo | Detalle |
|---|---|
| ID | HU-M2.2-01 |
| Orden de implementación (Sprint 2) | 9 de 16 |
| Épica / feature | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo / F2.2 — Reporte guiado del siniestro paso a paso |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Paso 1 · Identificación](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=43-1925): Primera etapa del asistente. <br> [- Radicado generado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=51-2519): Código único y resumen del caso al confirmar la declaración. <br> [- Avanzar deshabilitado por faltantes](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=51-2686): Validación de campos y evidencia mínima. |

**Descripción.** Como asegurado que necesita reportar un siniestro, quiero contar con un formulario que me guíe paso a paso y que se adapte al tipo de póliza y al incidente ocurrido, para ingresar toda la información necesaria sin omitir datos importantes y poder generar correctamente mi radicado.

**Criterios de aceptación.**

- Al iniciar el reporte, la aplicación debe mostrar las etapas correspondientes al proceso: Identificación → Hechos → Evidencias → Declaración.
- Cuando el usuario ingrese información en un campo que condicione el flujo, las siguientes preguntas deben ajustarse automáticamente de acuerdo con la categoría del incidente.
- Si falta un campo obligatorio o no se ha adjuntado la evidencia mínima requerida, el botón para avanzar debe permanecer deshabilitado y mostrar claramente qué información falta.
- Al completar todas las etapas y confirmar la declaración bajo gravedad de juramento, el sistema debe generar un código único de radicado y mostrar un resumen completo del caso.
- La aplicación debe mostrar una barra de progreso que permita al usuario conocer en qué etapa del proceso se encuentra y cuánto le falta para finalizar.
-Cuando el usuario adjunte una evidencia con un formato o tamaño no permitido, el sistema debe rechazarla de inmediato e indicar claramente el motivo (formato no soportado, archivo muy pesado, imagen ilegible), sin bloquear el resto del flujo.
-Si el usuario abandona o cierra la aplicación antes de confirmar la declaración, el sistema debe guardar automáticamente el progreso como borrador y permitir retomarlo desde la misma etapa al reingresar, sin perder la información ya ingresada.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | No depende de otras HUs de este mismo lote del Sprint 2; solo presume identidad/autenticación ya resuelta en Épica 1 Móvil de un sprint previo. | Cumple | Ninguno de los 5 AC referencia otra HU del sprint. |
| Negociable | Las 4 etapas fijas (Identificación → Hechos → Evidencias → Declaración) son un requisito legal/de negocio —declaración bajo gravedad de juramento— y no una imposición de UI o tecnología. | Cumple | El "cómo" de cada etapa (diseño visual, tipo de control) queda abierto; solo la secuencia y el resultado (radicado) están fijados. |
| Valiosa | Evita omisión de datos y genera un radicado válido; protege la experiencia crítica de reporte de siniestros. | Cumple | AC4: genera código único de radicado y resumen del caso. |
| Estimable | 3 SP es optimista para un motor de preguntas condicionales por tipo de póliza/incidente + validación de campos obligatorios + captura de evidencia + generación de radicado. | Por ajustar | Recomendación: confirmar si la etapa "Evidencias" reutiliza un componente de captura ya construido en otra HU (p. ej. cámara/adjuntos); si no, separarlo o reestimar. |
| Pequeña | Agrupa lógica adaptativa de branching + validación + declaración + radicado en una sola historia. | Por ajustar | Recomendación: validar el alcance con el equipo o extraer el motor de preguntas condicionales como historia técnica aparte. |
| Comprobable | Estado del botón, radicado generado, barra de progreso y transición de etapas son verificables directamente. | Cumple | AC3 (botón deshabilitado y mensaje de faltantes) y AC4 (radicado) son casos de prueba concretos. |

## HU-M3.1-01 — Notificación push del pago paramétrico automático

| Campo | Detalle |
|---|---|
| ID | HU-M3.1-01 |
| Orden de implementación (Sprint 2) | 10 de 16 |
| Épica / feature | Épica 3 Móvil — Notificaciones y experiencia proactiva / F3.1 — Notificación push del pago paramétrico automático |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | Parcial — el prototipo solo tiene pantallas genéricas de notificación: [- Centro de notificaciones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=53-2691) y [- Push del sistema (pantalla bloqueada)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=53-2828), compartidas con HU-M3.2-01/HU-M3.3-01. Falta un estado que muestre el contenido específico de un pago paramétrico automático. |

**Descripción.** Como cliente asegurado con una cobertura paramétrica, quiero recibir una notificación cuando se ejecute automáticamente el pago de mi siniestro, con la información relevante del evento y acceso directo al detalle del pago, para enterarme oportunamente de lo ocurrido y consultar la información sin tener que buscarla manualmente en la aplicación.

**Criterios de aceptación.**

- Cuando un evento externo supera el umbral configurado y se ejecuta el pago automático, el cliente debe recibir una notificación push en un tiempo menor o igual a 60 segundos desde la confirmación del pago, la cual debe permanecer disponible en el centro de notificaciones de la app.
- Cuando la notificación es generada por un pago paramétrico automático, esta debe incluir el monto pagado, la moneda y una referencia breve al evento que originó el pago, permitiendo al cliente identificar qué ocurrió sin necesidad de ingresar a la aplicación.
- Cuando la aplicación está cerrada o en segundo plano, el sistema operativo debe mostrar la notificación push igualmente, respetando los permisos de notificación otorgados.
- Cuando el usuario selecciona la notificación push, la aplicación debe abrir directamente el detalle del siniestro o pago correspondiente, sin requerir pasos intermedios de navegación.
- Cuando el usuario no ha otorgado permisos de notificaciones push, el sistema debe registrar el evento y mostrarlo en el centro de notificaciones dentro de la app en su próximo ingreso.
- Cuando el usuario tenga múltiples pagos paramétricos automáticos en un período corto (ej. varios vuelos retrasados en el mismo día), el sistema debe agrupar o priorizar las notificaciones de forma que ninguna se pierda ni se sobrescriba en el centro de notificaciones.
- Si el envío de la notificación push falla (por ejemplo, error del proveedor de notificaciones), el sistema debe reintentar el envío y garantizar que el evento quede registrado en el centro de notificaciones de la app aunque el push nunca llegue al dispositivo.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Solo consume un evento de "pago ejecutado"; no depende de otra HU de este sprint, aunque sí de que el motor de pago paramétrico exista como productor de ese evento. | Cumple | El AC no referencia ninguna otra HU del lote. |
| Negociable | Los AC fijan un SLA medible (≤60 s) y el contenido mínimo del payload, sin imponer proveedor de push. | Cumple | AC1 y AC2 son requisitos de resultado, no de tecnología. |
| Valiosa | Da visibilidad proactiva de un pago automático, reforzando confianza en la cobertura paramétrica. | Cumple | Evita que el cliente tenga que buscar manualmente si el pago ya ocurrió. |
| Estimable | Los mockups están marcados como "Parcial" en la ficha (solo pantallas genéricas compartidas con HU-M3.2-01/HU-M3.3-01; falta el estado con contenido específico de pago paramétrico), lo que añade incertidumbre al estimado. | Por ajustar | Recomendación: completar el mockup del estado específico antes de comprometer 5 SP, y confirmar si el SLA de 60 s se mide de punta a punta incluyendo la latencia del proveedor push (FCM), que el equipo no controla del todo. |
| Pequeña | Se limita a entrega de la notificación, deep link y respaldo in-app; no incluye el cálculo ni la ejecución del pago. | Cumple | El AC no incluye lógica de pago, solo la notificación del evento ya ejecutado. |
| Comprobable | Tiempo ≤60 s, contenido del payload, navegación por deep link y registro in-app sin permisos son verificables. | Cumple | Los 5 AC son casos de prueba directos (incluye camino sin permisos, AC5). |

## HU-W3.1-01 — Generación de credenciales para socio nuevo

| Campo | Detalle |
|---|---|
| ID | HU-W3.1-01 |
| Orden de implementación (Sprint 2) | 11 de 16 |
| Épica / feature | Épica 3 Web — Gestión B2B para socios comerciales / F3.1 — Incorporación de socios y gestión de credenciales |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Socios comerciales (listado)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=40-4257) <br> [- Detalle del socio y credenciales](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=40-4634): Cuota de transacciones asignada y estado de aislamiento de recursos. |

**Descripción.** Como socio comercial nuevo aprobado, quiero que se generen mis credenciales de acceso, para operar con una cuota de transacciones y un aislamiento de recursos propios que no dependan de otros socios.

**Criterios de aceptación.**

- Cuando un socio es aprobado, el sistema debe generar credenciales únicas con una cuota de transacciones asignada y recursos aislados de los demás socios.
- Cuando el socio excede su cuota asignada, sus peticiones deben limitarse (HTTP 429 con mensaje estándar) sin afectar el consumo de los demás socios activos.
- Las credenciales generadas deben quedar registradas en el registro de auditoría de suscripción (HU-W4.1-01), con la fecha de generación y el analista o proceso que las emitió.
-Cuando se generen las credenciales del socio, el sistema debe mostrar el secreto (client secret o API key) una única vez en pantalla y no debe permitir consultarlo nuevamente después de esa visualización, solo su regeneración.
- Si un socio necesita rotar sus credenciales, el sistema debe permitir generar unas nuevas sin interrumpir las transacciones en curso, manteniendo las credenciales anteriores vigentes durante un período de transición configurable antes de revocarlas.


### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | AC3 referencia directamente "el registro de auditoría de suscripción (HU-W4.1-01)", pero esa HU describe auditoría de decisiones de suscripción/pricing de **pólizas** (motor de rating, fuentes Open Finance/Open Data/KYC), no eventos de emisión de credenciales de socios. Hay una colisión de término ("suscripción" = underwriting de póliza vs. onboarding de socio). | Por ajustar | Ajuste propuesto: aclarar si el registro de auditoría de credenciales de socios es un campo/ámbito nuevo dentro de HU-W4.1-01 (habría que ampliar su AC) o si necesita su propio registro, para no crear una dependencia cruzada no verificable entre dos historias Must del mismo sprint. |
| Negociable | Define cuota, aislamiento y límite (HTTP 429) como comportamiento observable, sin prescribir el mecanismo de credenciales. | Cumple | AC1 y AC2 describen resultado, no implementación. |
| Valiosa | Protege la estabilidad multi-tenant y soporta el objetivo de Integrabilidad (onboardear un socio nuevo en ≤1 semana). | Cumple | Aislamiento y cuota evitan que un socio afecte a otros. |
| Estimable | 5 SP es razonable si se apoya en throttling nativo de API Gateway (stack fijo en frameworks.md) en vez de construir rate limiting propio. | Cumple | AC2 (HTTP 429) es una capacidad estándar de API Gateway. |
| Pequeña | Acotada a emisión de credenciales + cuota + aislamiento; no incluye el flujo completo de aprobación del socio. | Cumple | La descripción parte de "socio nuevo aprobado", es decir, la aprobación queda fuera de esta HU. |
| Comprobable | AC1 y AC2 son verificables directamente; AC3 (registro en auditoría) no es comprobable hasta resolver a qué registro apunta realmente. | Por ajustar | Ver fila Independiente — mismo hallazgo. |

## HU-M1.2-01 — Consultar pólizas activas y coberturas sin conexión a internet

| Campo | Detalle |
|---|---|
| ID | HU-M1.2-01 |
| Orden de implementación (Sprint 2) | 12 de 16 |
| Épica / feature | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad / F1.2 — Billetera de pólizas con consulta sin conexión |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- M3 · Inicio](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=PENDIENTE-M3) <br> [- Mis pólizas (billetera)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=28-774) <br> [- Mis pólizas sin conexión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=28-945): Indicador de última sincronización. <br> [- Cambios detectados tras sincronizar](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=28-1133) |

**Descripción.** Como asegurado de Solventa, quisiera consultar el listado de mis pólizas activas y el detalle de las coberturas de cada una desde mi teléfono sin necesidad de conexión a internet, para poder acceder a esta información en el momento de necesitarla —por ejemplo, al presentar un siniestro en un lugar sin señal— sin depender de la disponibilidad de la red.

**Criterios de aceptación.**

- Cuando el asegurado accede a la sección "Mis pólizas" sin conexión a internet, la aplicación debe mostrar las pólizas y coberturas que fueron sincronizadas durante la última sesión con conexión, indicando claramente la fecha y hora de la última sincronización.
- Cuando el usuario selecciona una póliza en modo sin conexión, debe poder ver: número de póliza, tipo de seguro, vigencia (fecha de inicio y fin), coberturas incluidas con sus montos asegurados, y datos del asegurado principal.
- Cuando el dispositivo recupera conexión a internet mientras la aplicación está en uso, la sincronización de datos debe iniciarse automáticamente en segundo plano sin interrumpir la experiencia del usuario; al completarse, debe actualizarse el indicador de "Última sincronización".
- Cuando la sincronización automática detecta cambios en alguna póliza (modificaciones, renovaciones, cancelaciones), la aplicación debe mostrar una notificación dentro de la app informando al usuario sobre los cambios.
- Cuando la información almacenada localmente supere un tiempo máximo sin sincronizar (por ejemplo, 30 días), la aplicación debe advertir al usuario que los datos mostrados podrían estar desactualizados, sin impedirle consultarlos.
- Los datos de pólizas y coberturas almacenados en el dispositivo para consulta sin conexión deben guardarse cifrados en el almacenamiento local, de modo que no queden expuestos si el dispositivo es perdido, robado o accedido sin autorización.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Depende de que exista una sincronización inicial "en la última sesión con conexión" (AC1); no queda claro si ese primer fetch online es parte de esta misma HU o de una historia previa de F1.2 no incluida en este lote. | Por ajustar | Recomendación: confirmar el origen de la sincronización inicial (¿existe ya una HU online de "Mis pólizas"?) para no bloquear la implementación offline. |
| Negociable | Los campos a mostrar offline (número, tipo, vigencia, coberturas, asegurado — AC2) son un requisito de datos, no de implementación; Room/WorkManager son decisión de stack (frameworks.md), no de la HU. | Cumple | El AC no menciona tecnología de persistencia. |
| Valiosa | Habilita consulta de pólizas sin señal, caso de uso explícito al reportar un siniestro en campo (mencionado en la propia descripción). | Cumple | Conecta directamente con el journey de HU-M2.2-01. |
| Estimable | 5 SP es coherente dado que Room + WorkManager ya son stack fijo, reduciendo incertidumbre técnica de persistencia y sync en segundo plano. | Cumple | AC3 y AC4 son comportamientos estándar de esas librerías. |
| Pequeña | Al límite: agrupa lectura offline + sync en segundo plano + detección/notificación de cambios (3 comportamientos distintos), pero se mantiene como una sola pieza vertical razonable para 5 SP. | Cumple | Aceptable, pero vigilar si "detectar cambios" (AC4: modificaciones, renovaciones, cancelaciones) crece en complejidad de diffing. |
| Comprobable | Modo avión, timestamp de última sincronización, disparo de sync en segundo plano y aviso de cambios son verificables. | Cumple | Los 4 AC son casos de prueba directos. |

## HU-W4.1-01 — Buscar y consultar el registro de auditoría de una póliza

| Campo | Detalle |
|---|---|
| ID | HU-W4.1-01 |
| Orden de implementación (Sprint 2) | 13 de 16 |
| Épica / feature | Épica 4 Web — Analítica, cumplimiento y trazabilidad / F4.1 — Auditoría de decisiones de suscripción y pricing |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Auditoría · búsqueda por identificador](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=41-4627) <br> [- Auditoría sin resultados](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=41-5312) <br> [- Registro de auditoría de la suscripción](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=41-4943): Fuentes consultadas, reglas de rating aplicadas y decisión final. |

**Descripción.** Como analista de operaciones, quisiera buscar una póliza por su identificador y consultar el registro completo de auditoría de su proceso de suscripción, para reconstruir con exactitud qué datos de entrada y qué reglas de rating determinaron el precio y la decisión de aceptación o rechazo del riesgo.

**Criterios de aceptación.**

- Cuando el usuario ingresa un identificador de póliza válido y realiza la búsqueda, el sistema debe mostrar el registro de auditoría correspondiente.
- Cuando el usuario ingresa un identificador de póliza que no existe en el sistema, debe mostrarse un mensaje claro indicando que no se encontraron resultados, sin exponer información interna del sistema.
- El registro de auditoría debe incluir, como mínimo: fecha y hora de la solicitud de suscripción (con zona horaria), versión del motor de rating utilizado, lista de fuentes de datos consultadas (Open Finance, Open Data, KYC) con el valor devuelto por cada fuente, reglas de rating aplicadas con su orden de ejecución y el valor de salida de cada regla, prima calculada y decisión final (aceptado / rechazado / diferido con motivo).
- Cuando se calcula un perfil de riesgo y cuando se genera una oferta, el registro de auditoría debe conservar su linaje: fuentes consultadas con el valor devuelto por cada una, reglas de rating aplicadas en su orden de ejecución con el valor de salida de cada una y versión del motor, de modo que el precio y la decisión puedan reconstruirse después desde el registro.
- El registro de auditoría debe ser de solo lectura; el sistema no debe permitir modificación de ningún campo.
-El acceso al registro de auditoría debe quedar restringido a roles autorizados (por ejemplo, analista de operaciones, actuaría, cumplimiento), y cada consulta realizada debe quedarse registrada a su vez (quién consultó, qué póliza y cuándo), como evidencia de trazabilidad sobre el propio proceso de auditoría.
-El registro de auditoría debe conservarse íntegro durante todo el período exigido por la regulación aplicable (habeas data y normas del sector asegurador), sin posibilidad de eliminación aunque la póliza asociada sea cancelada o el cliente ya no esté activo.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Es de solo lectura sobre datos que debe producir el motor de rating/originación (versión del motor, fuentes consultadas, reglas con orden y salida — AC3); no queda explícito qué HU/componente es responsable de escribir cada campo. | Por ajustar | Recomendación: confirmar el componente responsable de generar/persistir el registro de auditoría (probablemente transversal al flujo de originación de Épica 1 Web), para no bloquear esta historia por falta de datos de origen. |
| Negociable | El AC3 detalla los campos obligatorios del registro (trazabilidad/cumplimiento), no una UI específica. | Cumple | El AC fija el "qué" del registro, no el "cómo" de la pantalla. |
| Valiosa | Sustenta defensibilidad regulatoria del precio y la decisión de riesgo (Seguridad/trazabilidad, atributo transversal del árbol de utilidad). | Cumple | Permite reconstruir exactamente qué determinó el precio y la decisión. |
| Estimable | 5 SP asume que el modelo de datos de auditoría ya existe; si el diseño de ese modelo es parte de esta historia, el estimado se queda corto. | Por ajustar | Misma recomendación que en Independiente: aclarar si el modelado de datos de auditoría es parte del alcance. |
| Pequeña | Un único flujo de búsqueda + detalle de solo lectura; alcance acotado. | Cumple | AC1, AC2 y AC4 son comportamientos de una sola pantalla. |
| Comprobable | ID válido (AC1), ID inexistente con mensaje "sin resultados" (AC2), y solo-lectura sin controles de edición (AC4) son verificables directamente. | Cumple | Los 4 AC son casos de prueba concretos. |

## HU-W1.3-04 — Monitoreo de emisiones y gestión de excepciones

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-04 |
| Orden de implementación (Sprint 2) | 14 de 16 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Monitoreo de emisiones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-2707): Vista centralizada con estado en tiempo real. <br> [- Detalle de excepción (modal)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-4168) |

**Descripción.** Como analista de operaciones, quiero consultar en una vista centralizada el estado de las emisiones en curso y sus excepciones (por ejemplo, pago rechazado o dependencia externa caída), para intervenir únicamente cuando el flujo automático no pudo completarse.

**Criterios de aceptación.**

- Cuando el analista accede a la vista, debe ver las emisiones en curso con su estado actual (aceptada, en cobro, activa, notificada, en excepción) reflejado en tiempo real.
- Cuando una emisión falla (pago rechazado, dependencia externa caída), debe aparecer como excepción con el motivo de la falla.
- Cuando el analista lo indica, el sistema debe permitir reintentar el paso fallido o gestionar el caso manualmente, y la acción debe quedar registrada con su autor y fecha.
- La vista debe permitir filtrar por estado y por rango de fechas; cuando no hay emisiones en el filtro, debe mostrarse vacía sin errores.
- Las emisiones que fluyen sin excepciones no deben requerir ninguna acción del analista.
- Cuando una excepción supere un tiempo máximo sin ser atendida por un analista (por ejemplo, 30 minutos), el sistema debe escalarla automáticamente (alerta, cambio de prioridad o notificación a un responsable) para evitar que quede indefinidamente sin resolver.
- Cuando el analista reintenta el paso fallido de una emisión, el sistema debe garantizar que la operación sea idempotente, de modo que no se genere una emisión duplicada, un doble cobro o una notificación repetida al cliente si el reintento coincide con un proceso automático que ya se estaba ejecutando.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Depende de que el flujo de emisión (F1.3) ya emita los estados descritos en AC1 (aceptada/en cobro/activa/notificada/en excepción) como contrato consumible; esta historia solo puede probarse una vez ese contrato de estados existe. | Por ajustar | Recomendación: confirmar que el motor de emisión que produce esos estados ya está construido (o se construye en paralelo) antes de comprometer esta HU en la posición 14. |
| Negociable | Estados, motivo de excepción y comportamiento de filtros son reglas de negocio/operatividad, no imposición técnica. | Cumple | El AC no prescribe tecnología de tiempo real ni de UI. |
| Valiosa | Reduce la intervención manual a solo casos de excepción (AC5), protegiendo la disponibilidad del journey crítico de emisión. | Cumple | Alinea con el objetivo de Availability de los journeys críticos (≥99.97% mensual). |
| Estimable | 5 SP es plausible solo si "tiempo real" (AC1) se resuelve con refresco periódico; si requiere infraestructura de eventos/streaming nueva, el estimado se queda corto. | Por ajustar | Recomendación: aclarar el mecanismo de "tiempo real" (polling vs. push de eventos) antes de comprometer el sprint. |
| Pequeña | Un tablero + acción de reintento/gestión manual; alcance acotado a la vista y la acción, no al motor de emisión. | Cumple | AC2, AC3 y AC4 son comportamientos de una sola vista. |
| Comprobable | Estado por emisión, motivo de excepción, registro de autor/fecha al reintentar, filtros combinados y estado vacío son verificables. | Cumple | Los 5 AC son casos de prueba directos, incluido el estado vacío sin errores. |

## HU-W1.1-03 — Formalización de la compra en nombre del cliente

| Campo | Detalle |
|---|---|
| ID | HU-W1.1-03 |
| Orden de implementación (Sprint 2) | 15 de 16 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.1 — Cotización y venta asistida por asesor |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Formalización de la compra](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=27-1916) <br> [- Cotización vencida (no se puede formalizar)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=326-7198) <br> [- Compra formalizada y emisión iniciada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=326-6972) |

**Descripción.** Como asesor de Solventa, quiero formalizar la compra del seguro en nombre del cliente a partir de una cotización vigente, para iniciar la emisión de la póliza sin que el cliente tenga que repetir el proceso en otro canal.

**Criterios de aceptación.**

- Cuando el asesor selecciona una cotización vigente del cliente, debe poder confirmar los datos y las condiciones ofertadas y formalizar la compra en nombre del cliente.
- Cuando la cotización está vencida, el sistema no debe permitir formalizar la compra y debe ofrecer generar una nueva cotización.
- Cuando la compra se formaliza, debe dispararse el flujo de emisión (F1.3, HU-W1.3-04) sin pasos manuales adicionales.
- La formalización debe quedar registrada con el asesor que la realizó, la fecha y la cotización de origen.
- Cuando el asesor formaliza la compra en nombre del cliente, el sistema debe registrar el consentimiento explícito del cliente para la contratación (por ejemplo, aceptación verbal grabada, firma remota o código de confirmación enviado al cliente), de modo que la compra quede respaldada y no dependa únicamente de la palabra del asesor.
- Si dos asesores intentan formalizar la misma cotización simultáneamente, el sistema debe garantizar que solo una formalización se complete exitosamente y bloquear o rechazar la segunda, evitando la doble emisión de una misma póliza.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | AC3 dispara "el flujo de emisión (F1.3, HU-W1.3-04)", pero HU-W1.3-04 es el tablero de **monitoreo y gestión de excepciones** de emisiones, no el motor que ejecuta la emisión en sí (su propia descripción dice "intervenir únicamente cuando el flujo automático no se completó"). La referencia parece apuntar a la HU equivocada. | Por ajustar | Ajuste propuesto: corregir la cita a la HU que efectivamente ejecuta la emisión (no listada en este lote), dejando HU-W1.3-04 solo como consumidor/observador del estado que esta formalización origina. |
| Negociable | Reglas de negocio (vigencia de cotización, registro de asesor/fecha) sin prescribir tecnología. | Cumple | AC1, AC2 y AC4 son requisitos de comportamiento. |
| Valiosa | Elimina fricción de cambio de canal para el cliente en venta asistida. | Cumple | La descripción indica explícitamente que evita repetir el proceso en otro canal. |
| Estimable | 3 SP es coherente: confirmar + formalizar + disparar emisión + registrar asesor, asumiendo que cotización y emisión ya existen como capacidades. | Cumple | Ver salvedad de Independiente sobre a qué capacidad de emisión se dispara realmente. |
| Pequeña | Acotada a la formalización; no incluye cotización ni emisión en sí. | Cumple | AC1 parte de "una cotización vigente" ya existente. |
| Comprobable | Cotización vigente vs. vencida (AC1/AC2), disparo de emisión (AC3), y registro de asesor/fecha/cotización de origen (AC4) son verificables. | Cumple | Los 4 AC son casos de prueba concretos. |

## HU-W1.5-02 — Renovación en línea por el asegurado

| Campo | Detalle |
|---|---|
| ID | HU-W1.5-02 |
| Orden de implementación (Sprint 2) | 16 de 16 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.5 — Renovación de pólizas |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | Parcial — [- Renovación en línea](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=21-738) y [- Renovación confirmada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=283-6783) cubren el camino feliz; no existe un frame dedicado para "fuera de la ventana de renovación" ni para "pago fallido". |

**Descripción.** Como asegurado, quiero renovar desde el portal mi póliza próxima a vencer, aceptando las condiciones recotizadas cuando apliquen, para extender mi cobertura sin interrupciones.

**Criterios de aceptación.**

- Cuando el asegurado entra a su póliza próxima a vencer, debe ver las condiciones de la renovación (recotizadas cuando aplique) antes de aceptarla.
- Cuando el asegurado acepta, deben ejecutarse el cobro y la emisión del certificado renovado reutilizando el flujo de emisión (F1.3, HU-W1.3-04), y la vigencia debe extenderse sin interrupción de la cobertura.
- Cuando la póliza no está dentro de la ventana de renovación, la opción de renovar no debe estar disponible.
- Cuando el pago falla, la renovación debe quedar como excepción visible para operaciones (HU-W1.3-04), sin perder la solicitud del asegurado.
- Cuando el asegurado no responde antes del cierre de la ventana de renovación, el sistema debe registrar la póliza como no renovada y notificarle (por ejemplo, por correo o push) que su cobertura ha finalizado, indicando si aplica algún período de gracia.
- Cuando el pago de la renovación falla, el sistema debe permitir al asegurado reintentarlo con otro medio de pago dentro de un plazo definido antes de dar la póliza por no renovada, sin generar una nueva solicitud ni duplicar el registro ya creado.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | AC2 reutiliza "el flujo de emisión (F1.3, HU-W1.3-04)" para cobro+emisión, con la misma imprecisión ya señalada en HU-W1.1-03: HU-W1.3-04 es el tablero de monitoreo/excepciones, no el motor de emisión. AC4, en cambio, sí usa HU-W1.3-04 correctamente como destino de visibilidad de la excepción. | Por ajustar | Ajuste propuesto: en AC2, corregir la cita al componente que ejecuta cobro+emisión (no listado en este lote); dejar la referencia a HU-W1.3-04 únicamente en AC4, donde sí aplica. |
| Negociable | Ventana de renovación, recotización condicional y no interrupción de cobertura son reglas de negocio, sin imponer implementación. | Cumple | AC1, AC3 y AC4 describen comportamiento, no tecnología. |
| Valiosa | Protege continuidad de cobertura y retención de ingresos — alto valor de negocio. | Cumple | La descripción indica explícitamente "extender mi cobertura sin interrupciones". |
| Estimable | 3 SP asume que la recotización reutiliza el motor de pricing ya existente; si implica lógica de rating nueva, el estimado se queda corto. Además, la ficha marca los mockups como "Parcial" (sin frame para "fuera de la ventana de renovación" ni para "pago fallido"), lo que añade incertidumbre. | Por ajustar | Recomendación: confirmar que la recotización invoca el motor de pricing existente, y completar los mockups de los dos casos borde antes de comprometer el estimado. |
| Pequeña | Acotada a la decisión/disparo de renovación, no al motor de cotización subyacente. | Cumple | AC1 solo consulta condiciones recotizadas, no las calcula. |
| Comprobable | Límite de la ventana de renovación (AC3), visualización de recotización (AC1), renovación exitosa sin interrupción (AC2), y pago fallido registrado como excepción sin perder la solicitud (AC4) son verificables. | Cumple | Los 4 AC son casos de prueba concretos, incluidos los dos casos borde. |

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño|
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | El listado es funcionalmente autocontenible; el único vínculo con HU-W1.5-03 es el botón "Renovar" (salida, no entrada). El plan de sprints confirma que esta historia fue promovida de Could a Should justamente por ser prerrequisito de la renovación asistida, y quedó secuenciada como ítem 1 de 21 del Sprint 3, inmediatamente antes de HU-W1.5-03 (ítem 2 de 21). Como ambas historias están comprometidas en el mismo sprint con orden fijo (regla de conformación #1: el orden global se respeta estrictamente), no existe un escenario real dentro de las reglas del proyecto en que HU-W1.5-03 no esté disponible al cerrar esta historia. | Cumple | Ninguno.
Negociable | La descripción no impone solución técnica; los mockups son referencia visual, no especificación cerrada. | Cumple | Ninguno.
Valiosa | Su valor es doble: individual (visibilidad para el asesor) y como habilitador de negocio (entrada de la renovación, evita fuga de cartera por no-pago). El plan de sprints refuerza esto al usarla explícitamente como justificación para subirla de Could a Should. | Cumple | Ninguno.
Estimable | 2 SP es consistente con otras historias de listado simple del backlog (p. ej. HU-W2.1-02 "Consulta de estado del siniestro", también 2 SP), lo que valida la estimación por comparación. | Cumple | Ninguno.
Pequeña | Alcance acotado: listado, un filtro, un estado vacío y una acción de navegación; consistente en tamaño con otras historias de 2 SP del mismo sprint. | Cumple | Ninguno.
Comprobable | Los tres primeros criterios son verificables sin ambigüedad. El estado vacío (AC3) carece de mockup, lo que deja el "cómo se ve" sin oráculo visual de prueba — relevante porque el Sprint 3 exige suites E2E completas (mínimo tres escenarios por flujo crítico con Playwright/Espresso) antes del cierre. | Por ajustar | Completar el mockup del estado vacío antes de diseñar el escenario E2E correspondiente, para no dejarlo a interpretación del equipo de QA.|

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

### Revisión INVEST

| Responsable de la revisión | Nombre: |
|---|---|


|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | Depende de HU-W1.5-01 (listado de origen) y reutiliza el motor de rating y el flujo de emisión de F1.3, pero todos esos habilitadores ya están construidos en sprints previos o justo antes en el mismo sprint. Es una dependencia de negocio bien secuenciada, no un bloqueo real. | Cumple | Ninguno. Opcionalmente, mencionar en la HU que reutiliza F1.3 y el motor de rating, solo como nota de trazabilidad.
Negociable | La descripción plantea el objetivo sin fijar mecanismos de UI específicos; el mockup ilustra pero no cierra la solución. | Cumple | Ninguno.
Valiosa | Valor claro: evita fuga de cartera al vencimiento y conserva cobertura del cliente con condiciones actualizadas, cerrando el ciclo iniciado por HU-W1.5-01. | Cumple | Ninguno.
Estimable | 3 SP es razonable asumiendo reutilización directa de componentes ya construidos (motor de rating, flujo de emisión). | Cumple | Ninguno.
Pequeña | Agrupa recotización, aceptación, disparo de cobro/emisión, trazabilidad y modo degradado, pero todo gira en torno a una sola acción de negocio (renovar) y cabe en 3 SP. | Cumple | Ninguno.
Comprobable | Los cinco criterios son verificables: los cuatro primeros de forma directa, y el quinto (modo degradado) apoyándose en la infraestructura de Toxiproxy ya prevista desde el Sprint 1. | Cumple | Ninguno.|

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño |
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | La historia captura y radica la solicitud de forma autocontenible; no requiere que la aplicación del endoso (HU-W1.4-02, ítem 4 de 21) esté construida para poder cerrarse, ya que el flujo termina en "radicada" y deja el procesamiento a la siguiente historia. | Cumple | Ninguno.
Negociable | La descripción plantea el objetivo de autogestión sin fijar mecanismos de UI; el mockup ilustra el flujo pero no cierra la solución de captura por tipo de cambio. | Cumple | Ninguno.
Valiosa | Valor claro: reduce dependencia del asesor para cambios simples y mejora la experiencia de autoservicio del asegurado, alineado con la propuesta de valor de autogestión del caso. | Cumple | Ninguno.
Estimable | 3 SP es razonable para un formulario con selección de tipo de cambio, captura, validación y consulta de estado, siendo comparable en complejidad a otras historias de 3 SP del mismo sprint. | Cumple | Ninguno.
Pequeña | El alcance cubre selección del tipo de cambio, captura, radicación, validación y consulta de estado — cohesivo en torno a una sola acción de negocio (solicitar un cambio) y acotado para 3 SP. | Cumple | Ninguno.
Comprobable | Los cuatro criterios son verificables sin ambigüedad: captura por tipo de cambio, confirmación con identificador y estados, validación de datos incompletos, y restricción de acceso solo al titular. | Cumple | Ninguno.|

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño|
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | Consume directamente las solicitudes radicadas por HU-W1.4-01 (ítem 3 de 21, inmediatamente anterior en el mismo sprint), respetando la regla de conformación #1 del plan. La dependencia de entrada está bien gestionada por la secuenciación, aunque la historia no es ejecutable sin datos de origen de la solicitud. | Cumple | Ninguno. La secuenciación inmediata en el sprint mitiga el riesgo de bloqueo.
Negociable | La descripción plantea el objetivo de control y consistencia sin fijar el mecanismo técnico de las "validaciones de negocio correspondientes"; los mockups ilustran la bandeja y el detalle sin cerrar la solución. | Cumple | Ninguno.
Valiosa | Valor claro: garantiza integridad contractual y consistencia entre canales antes de aplicar un cambio, protegiendo tanto al negocio (control de riesgo) como al asegurado (transparencia del resultado). | Cumple | Ninguno.
Estimable | 5 SP es razonable dado que incluye bandeja, detalle con validaciones, historial inmutable y consistencia multicanal — más piezas que una historia típica de 3 SP del mismo sprint. | Cumple | Ninguno.
Pequeña | El alcance combina revisión, validación, aplicación/rechazo, historial inmutable y visibilidad del resultado para el asegurado, pero todo gira en torno a una sola acción de negocio (decidir sobre el endoso) sobre una única fuente de verdad; la "consistencia multicanal" no es una capacidad nueva que construir, sino la consecuencia natural de no duplicar el estado de la póliza entre el portal interno y el autoservicio del cliente. Cabe razonablemente en 5 SP. | Cumple | Ninguno.
Comprobable | Los cuatro primeros criterios son verificables sin ambigüedad: revisión con contexto, validación con registro de motivo si falla, reflejo del nuevo estado en ambos canales, y registro con autor/fecha/detalle. El segundo criterio menciona "las validaciones de negocio correspondientes" sin enumerarlas, lo que deja abierto cuáles son exactamente las cinco validaciones referidas en el mockup "Detalle del endoso". | Por ajustar | Enumerar explícitamente en la HU (o enlazar) las cinco validaciones de negocio mencionadas en el mockup, para que el criterio de aceptación tenga un oráculo de prueba completo y no dependa solo del diseño visual.|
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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño |
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | La historia calcula el prorrateo, cancela la póliza y registra el reembolso sin depender de otras historias del sprint; no requiere que HU-W1.6-02 (cancelación automática por impago, ítem 6 de 21) esté construida, ya que atienden triggers distintos (solicitud voluntaria vs. impago). | Cumple | Ninguno.
Negociable | La descripción plantea el objetivo (cancelar con reembolso prorrateado) sin fijar el mecanismo de cálculo ni el medio de pago del reembolso; el mockup ilustra pero no cierra la solución. | Cumple | Ninguno.
Valiosa | Valor claro y directo: da autoservicio al cliente para cancelar sin fricción y con transparencia del monto antes de confirmar, evitando reclamos posteriores por reembolsos no claros. | Cumple | Ninguno.
Estimable | 3 SP es razonable para un flujo de cálculo de prorrateo, confirmación y registro de reembolso, comparable en complejidad a otras historias de 3 SP del mismo sprint. | Cumple | Ninguno.
Pequeña | El alcance cubre cálculo del prorrateo, confirmación y registro del reembolso — cohesivo en torno a una sola acción de negocio (cancelar) y acotado para 3 SP. | Cumple | Ninguno.
Comprobable | Los dos criterios son verificables sin ambigüedad: cálculo y visualización del prorrateo antes de confirmar, y cambio de estado con registro del reembolso (monto, fecha, método). | Cumple | Ninguno.|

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño|
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | La historia opera de forma autocontenible: cancela automáticamente al vencer el periodo de gracia sin depender de HU-W1.6-01 (cancelación voluntaria con reembolso), ya que atienden triggers distintos. Sí depende de que exista un mecanismo previo de cobro/periodo de gracia (fuera del alcance del sprint 3), pero eso es infraestructura de negocio ya asumida, no una historia consumidora del mismo sprint. | Cumple | Ninguno.
Negociable | La descripción plantea el objetivo (cancelar automáticamente por no pago) sin fijar el mecanismo técnico del disparador (job programado, evento, etc.); el mockup ilustra el resultado visual sin cerrar la solución. | Cumple | Ninguno.
Valiosa | Valor claro para el negocio: evita que Solventa asuma riesgo sobre coberturas no pagadas, protegiendo el ratio combinado mencionado en el caso de negocio. | Cumple | Ninguno.
Estimable | 3 SP es razonable para una automatización de cancelación con notificación, comparable en complejidad a otras historias de 3 SP del mismo sprint. | Cumple | Ninguno.
Pequeña | El alcance cubre la detección del vencimiento del periodo de gracia, la cancelación automática y la notificación sin reembolso — cohesivo en torno a una sola acción de negocio y acotado para 3 SP. | Cumple | Ninguno.
Comprobable | Los dos criterios son verificables: cancelación automática al superar el periodo de gracia, y ausencia de reembolso con notificación del motivo. El mockup menciona además un "historial de los cobros rechazados" y un "contador de canceladas por no pago" en la vista del asesor, que no están cubiertos por ningún criterio de aceptación. | Por ajustar | Agregar un criterio que cubra la trazabilidad del historial de cobros rechazados y la visibilidad del contador en la vista del asesor, ya que el mockup los presenta como parte del resultado esperado pero los criterios de aceptación no los mencionan.|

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño |
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | La consulta depende de que existan siniestros radicados con cambios de estado, lo cual ya está cubierto por historias del Sprint 2 (HU-W2.1-01 radicación, HU-W2.2-01 triage, HU-W2.2-03 evaluación/pago). Esas historias ya están construidas al llegar al Sprint 3, por lo que la dependencia de datos no es un bloqueo para esta HU. | Cumple | Ninguno.
Negociable | La descripción plantea el objetivo (consultar sin depender de llamadas) sin fijar mecanismo técnico (polling, push, websocket); el mockup ilustra una línea de tiempo pero no cierra la solución. | Cumple | Ninguno.
Valiosa | Valor claro: reduce la carga operativa del canal telefónico y mejora la transparencia y confianza del cliente en el proceso de siniestros, alineado con la expectativa de "inmediatez y transparencia 24/7" del stakeholder cliente asegurado. | Cumple | Ninguno.
Estimable | 2 SP es razonable para una consulta de estado con listado y línea de tiempo, comparable en complejidad a otras historias de 2 SP del mismo sprint (p. ej. HU-W1.5-01). | Cumple | Ninguno.
Pequeña | El alcance cubre listado de siniestros con estado y fecha, y detalle con línea de tiempo — cohesivo en torno a una sola acción de negocio (consultar) y acotado para 2 SP. | Cumple | Ninguno.
Comprobable | El primer criterio es verificable sin ambigüedad. El segundo introduce el término "sin un retraso mayor a unos minutos", que no es una magnitud medible ni objetiva, dejando abierto el umbral real de actualización que debe cumplir el sistema. | Por ajustar | Reemplazar "unos minutos" por un valor numérico concreto (p. ej. "≤ 5 min"), siguiendo el estilo de los escenarios de calidad medibles para que el criterio tenga un umbral verificable en pruebas.|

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño|
|---|---|

|Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto
-- | -- | -- | --
Independiente | Consume las radicaciones creadas por HU-W2.1-01 (Sprint 2, ya construida) y entrega al triage de HU-W2.2-01 (Sprint 2, ya construido). Ambos habilitadores están disponibles antes de esta historia según el orden global del plan, por lo que la dependencia no es un bloqueo real en el Sprint 3. | Cumple | Ninguno.
Negociable | La descripción plantea el objetivo (filtrar radicaciones completas y válidas) sin fijar el mecanismo de revisión; el mockup ilustra la pantalla pero no cierra la solución de captura del motivo o soportes faltantes. | Cumple | Ninguno.
Valiosa | Valor claro: evita que casos incompletos avancen al triage y evaluación, protegiendo la calidad del proceso de siniestros y reduciendo reprocesos, alineado con el interés de "Operaciones y siniestros" del caso Solventa. | Cumple | Ninguno.
Estimable | 3 SP es razonable para una revisión con dos caminos de decisión (aprobar/devolver) y cambio de estado, comparable en complejidad a otras historias de 3 SP del mismo sprint. | Cumple | Ninguno.
Pequeña | El alcance cubre visualización de datos y soportes, aprobación con paso a evaluación, y devolución con motivo y soportes faltantes — cohesivo en torno a una sola acción de negocio (decidir sobre la radicación) y acotado para 3 SP. | Cumple | Ninguno.
Comprobable | Los tres criterios son verificables sin ambigüedad: visualización de datos/soportes, aprobación con cambio de estado a "En evaluación", y devolución con motivo/soportes faltantes y cambio de estado a "Devuelto al cliente". | Cumple | Ninguno.|

## HU-W2.1-04 — Edición de la radicación devuelta

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-04 |
| Orden de implementación (Sprint 3) | 9 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Edición de la radicación devuelta](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=24-1340): muestra el motivo de devolución, los soportes solicitados y el reenvío de la radicación. <br> [- Detalle y estado del siniestro](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=25-1591): refleja la etapa y el historial del caso. |

**Descripción.** Como cliente con una radicación devuelta, quiero corregir sus datos y completar los soportes solicitados sin perder lo que ya reporté, para reenviarla a revisión sin tener que crear otro siniestro.

**Criterios de aceptación.**

- Cuando el cliente abre uno de sus casos en estado **Devuelto al cliente**, debe ver el motivo de la devolución, los datos previamente diligenciados, los soportes ya adjuntos y los soportes o datos solicitados por el asesor.
- El cliente debe poder modificar los datos habilitados y adjuntar o reemplazar los soportes solicitados; la información y los archivos que no cambie deben conservarse.
- Antes de reenviar, el sistema debe validar los datos requeridos y los soportes obligatorios del tipo de siniestro, e identificar concretamente lo que aún falta.
- Cuando el cliente reenvía una radicación válida, el caso debe pasar a estado **Activo** para una nueva revisión del asesor, conservando el mismo número de radicado.
- Cada reenvío debe registrar fecha y hora, el cliente que lo realizó y los campos o soportes modificados; el cliente solo puede editar sus propios casos devueltos.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume el estado *Devuelto al cliente* que produce HU-W2.1-03 (posición 8, inmediatamente anterior) y el formulario de HU-W2.1-01 (sprint 2); se construye y prueba con un caso devuelto cargado como dato de prueba, sin ejecutar la revisión del asesor. | Cumple | Prueba autónoma: caso en estado devuelto con motivo y soportes faltantes definidos. |
| Negociable | Describe qué ve y qué puede hacer el cliente (motivo, datos editables, soportes, reenvío) sin fijar tecnología ni diseño del formulario. | Cumple | Los mockups ilustran el flujo, no la implementación. |
| Valiosa | Evita que el cliente vuelva a reportar el siniestro desde cero y destraba los casos devueltos, que de otra forma quedarían abandonados. | Cumple | Cierra el ciclo devolución → corrección → nueva revisión del recorrido 3 del enunciado. |
| Estimable | Reutiliza el formulario y las validaciones de HU-W2.1-01; los estados y el resultado de cada acción están definidos. | Cumple | 3 SP coherentes con HU-W2.1-01 (también 3 SP). |
| Pequeña | Se limita a corregir y reenviar; no revisa ni decide (HU-W2.1-03) ni consulta el estado (HU-W2.1-02). | Cumple |  |
| Comprobable | Cada criterio tiene un resultado observable: motivo visible, datos conservados, validación de faltantes, estado *Activo* con el mismo radicado y registro del reenvío. | Cumple | Mockups A9 (edición de la radicación devuelta) y A8 (detalle y estado). |


## HU-W2.2-02 — Cola de trabajo ordenada por prioridad

| Campo | Detalle |
|---|---|
| ID | HU-W2.2-02 |
| Orden de implementación (Sprint 3) | 10 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.2 — Priorización automática de siniestros entrantes (triage) |
| Estimación | 2 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Cola de siniestros por prioridad](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=35-3351): lista de casos con nivel de triage, monto estimado, estado, tiempo de espera e indicadores por nivel. |

**Descripción.** Como analista de operaciones, quiero consultar la cola de siniestros en evaluación ordenada automáticamente por prioridad, para atender primero los casos más urgentes sin reorganizar la lista manualmente.

**Criterios de aceptación.**

- Cuando el analista autorizado abre la cola, debe ver los siniestros pendientes de decisión del analista —en evaluación, con o sin informe del prestador—, con su nivel de triage, fecha y hora de radicación, monto estimado, estado y tiempo de espera.
- La cola debe ordenar los casos por **Triage 1**, luego **Triage 2** y finalmente **Triage 3**; dentro de un mismo nivel, debe aparecer primero el caso con mayor tiempo de espera desde su radicación.
- Cuando un caso recibe o cambia su nivel de triage, su posición debe actualizarse en la siguiente consulta de la cola, sin requerir una reordenación manual del analista.
- Cuando no existan casos en evaluación, la cola debe mostrar un estado vacío sin errores y sin indicadores con datos ficticios.
- Solo los analistas de operaciones autorizados pueden consultar la cola; un usuario sin ese rol no debe acceder a los datos de los casos.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Ordena los niveles que calcula HU-W2.2-01 (sprint 2) sobre el listado que abre HU-W2.2-03 (sprint 2); se prueba con casos que ya tienen nivel asignado, sin ejecutar el triage. | Cumple | Prueba autónoma: casos de prueba con niveles 1, 2 y 3 y distintas horas de radicación. |
| Negociable | Fija el resultado (orden por nivel y antigüedad, actualización al cambiar el nivel, estado vacío, control de acceso) sin decir cómo se ordena ni se refresca. | Cumple |  |
| Valiosa | Convierte la prioridad calculada en el orden real de trabajo del analista; sin ella el triage no cambia la atención. | Cumple | Completa la promesa de la feature F2.2. |
| Estimable | Es la historia ancla de la estimación (2 SP): un orden y un estado vacío sobre un listado que ya existe. | Cumple |  |
| Pequeña | No calcula la prioridad ni evalúa el caso; solo ordena y muestra. | Cumple |  |
| Comprobable | El primer criterio limitaba la cola a los casos "en estado En evaluación", pero HU-W2.2-03 y HU-W2.3-02 producen casos que esperan decisión con el informe del prestador ya recibido (el mockup O5 los muestra como *Perito informó*); tal como estaba, quedaba ambiguo si esos casos entraban a la cola. | Por ajustar | Ajuste aplicado: el criterio 1 define la cola como los siniestros pendientes de decisión del analista, con o sin informe del prestador. La regla de orden y el estado vacío son verificables; mockup O5. |


## HU-W2.3-01 — Asignación de prestador más cercano

| Campo | Detalle |
|---|---|
| ID | HU-W2.3-01 |
| Orden de implementación (Sprint 3) | 11 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.3 — Asignación y seguimiento de peritos y talleres |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Asignación de prestador más cercano](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=36-3746): coordenadas del incidente capturadas desde la app o dirección alternativa, radio de búsqueda ampliable, mapa ilustrativo, prestadores con la especialidad requerida con su distancia, disponibilidad y el sugerido, acción *Asignar* y explicación del criterio de asignación. <br> [- Prestador no encontrado · Pendiente de asignación](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=1088-9443): aviso con el motivo (radio máximo agotado sin prestadores disponibles con la especialidad), registro de los intentos por radio, prestadores no disponibles con la acción deshabilitada y *Reintentar búsqueda* (sexto criterio). |

**Descripción.** Como analista de operaciones, quiero que los siniestros que requieren atención en sitio se asignen al prestador disponible más cercano con la especialidad requerida, para iniciar la intervención oportunamente. Como ninguna otra historia lo construye, esta incluye el registro mínimo de prestadores (nombre, especialidad, ubicación, disponibilidad y canal de contacto) cargado como datos de referencia.

**Criterios de aceptación.**

- Cuando un siniestro requiere evaluación en sitio, el sistema debe usar las coordenadas del incidente; si estas no están disponibles, el analista debe poder registrar la dirección del incidente como alternativa antes de buscar prestadores.
- La búsqueda debe considerar únicamente prestadores disponibles y con la especialidad requerida para el tipo de siniestro, tomados del registro de prestadores (nombre, especialidad, ubicación, disponibilidad y canal de contacto) que esta historia incorpora como datos de referencia administrables por operaciones.
- Cuando existen varios prestadores elegibles, el sistema debe proponer el de menor distancia al incidente, calculada desde la ubicación del caso hasta la ubicación registrada del prestador.
- Cuando no existe un prestador elegible dentro del radio inicial configurado, el sistema debe ampliar el radio de búsqueda de forma progresiva y conservar el registro de cada intento.
- Cuando se confirma la asignación, el caso debe registrar el prestador, la fecha y hora, la distancia calculada y la ubicación del incidente que se compartió; el prestador debe recibir por su canal de contacto registrado la información necesaria para desplazarse al sitio.
- Si no se encuentra un prestador disponible después de agotar el radio configurado, el caso debe quedar **Pendiente de asignación** y el analista debe ver el motivo, sin asignar un prestador que no cumpla los criterios.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Los criterios presuponían un registro de prestadores con especialidad, ubicación y disponibilidad que ninguna otra historia del backlog construye; sin él la historia no podía terminarse por sí sola. | Por ajustar | Ajuste aplicado: la descripción y el criterio 2 incorporan el registro mínimo de prestadores como datos de referencia de esta historia. Con eso se construye y prueba con las coordenadas de un caso radicado (sprint 2). |
| Negociable | Define el resultado (elegibilidad, menor distancia, ampliación del radio, registro de la asignación) sin fijar el cálculo geográfico ni la herramienta de mapas; el radio inicial es un parámetro. | Cumple |  |
| Valiosa | Sin prestador asignado no hay intervención en sitio; la historia arranca el ciclo de asistencia del recorrido 3 y alimenta la sugerencia de HU-W2.3-03. | Cumple |  |
| Estimable | Búsqueda geográfica con ampliación de radio, registro de prestadores y notificación al prestador; el alcance quedó delimitado con el ajuste. | Por ajustar | Ajuste aplicado: al hacer explícito el registro de prestadores, 8 SP (tope de la escala) queda justificado y sin trabajo escondido. |
| Pequeña | Termina en la asignación registrada y notificada; el seguimiento y cierre son HU-W2.3-02 y la sugerencia en asistencias reutiliza esta lógica en HU-W2.3-03. | Cumple |  |
| Comprobable | La fila de Mockups decía "Pendiente", pero el prototipo sí contiene la pantalla de asignación (O7: coordenadas o dirección, radio, prestadores con distancia, especialidad y disponibilidad). El criterio 5 no decía por dónde recibe el prestador la información. | Por ajustar | Ajuste aplicado: enlaces a O7 y al estado *Pendiente de asignación* (O7b), y precisión "por su canal de contacto registrado" en el criterio 5. |


## HU-M2.3-01 — Solicitud de asistencia (GPS + llamada)

| Campo | Detalle |
|---|---|
| ID | HU-M2.3-01 |
| Orden de implementación (Sprint 3) | 12 de 21 |
| Épica / feature | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo / F2.3 — Solicitud de asistencia con prestadores cercanos |
| Estimación | 2 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Asistencia en sitio](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=52-2559): confirmación de la ubicación enviada con su precisión, apertura del marcador con la línea de atención, datos enviados (póliza, ubicación, hora UTC), estado de la solicitud y opción de volver a llamar. <br> [- Ubicación o permiso desactivados](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=52-2668): diálogo del sistema para activar la ubicación, con las opciones de llamar sin ubicación o cancelar. <br> [- Sin señal de satélite](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=52-2773): la llamada se inicia igual, la solicitud se envía sin coordenadas y el asegurado describe el lugar por voz. |

**Descripción.** Como asegurado que sufre un percance en sitio, quiero solicitar asistencia desde la aplicación enviando mi ubicación e iniciando una llamada con Solventa, para recibir atención por voz mientras se gestiona la ayuda.

**Criterios de aceptación.**

- Cuando el asegurado selecciona **Solicitar asistencia**, la aplicación debe verificar el permiso de ubicación y el servicio de localización; si falta alguno, debe explicar por qué se requiere y solicitarlo mediante el flujo del sistema operativo.
- Cuando obtiene una ubicación, la aplicación debe registrar una solicitud con la póliza seleccionada, fecha y hora UTC, latitud, longitud y precisión, y mostrar al asegurado que la ubicación fue enviada.
- Al crear la solicitud, la aplicación debe abrir el marcador nativo del dispositivo con la línea de atención de Solventa para que el asegurado pueda iniciar la llamada sin buscar el número.
- Si el asegurado rechaza el permiso, el GPS está apagado o no se obtiene una ubicación, la aplicación debe informar que no fue posible compartirla y aun así debe permitir abrir el marcador para no bloquear la atención.
- El asegurado solo puede solicitar asistencia para una de sus pólizas activas; cada solicitud debe quedar registrada con su resultado de ubicación (enviada o no disponible).

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Solo necesita las pólizas activas del asegurado (HU-M1.2-01, sprint 2) y produce la solicitud que después consume la bandeja web (HU-W2.3-03, posición 13); se prueba con ubicación simulada en el emulador y el marcador del sistema. | Cumple | Va antes que su consumidor, como pide la regla de dependencias de la priorización. |
| Negociable | Describe el comportamiento visible (permiso, ubicación enviada o no disponible, apertura del marcador) sin fijar proveedor de ubicación ni la forma de la petición; la versión fuente hablaba de "petición POST" y aquí se retiró correctamente. | Cumple |  |
| Valiosa | Es la capacidad de geolocalización y asistencia que el enunciado exige al canal móvil, y la llamada nunca se bloquea aunque falle la ubicación. | Cumple |  |
| Estimable | Permiso, lectura de ubicación, registro de la solicitud y apertura del marcador; estados de éxito y fallo definidos. | Cumple | 2 SP coherentes con la historia ancla. |
| Pequeña | No incluye mapa, sugerencia ni despacho de prestador; eso ocurre en el portal (HU-W2.3-03). | Cumple |  |
| Comprobable | La fila de Mockups decía "Parcial" y citaba el diálogo de permisos de cámara de HU-M2.1-01, pero el prototipo tiene las tres pantallas propias de la asistencia (M14, M14b y M14c). | Por ajustar | Ajuste aplicado: enlaces a M14 (ubicación enviada y llamada), M14b (permiso o GPS desactivados) y M14c (sin señal, llamada igual). Los cinco criterios tienen resultado observable. |


## HU-W2.3-03 — Atención de solicitudes de asistencia entrantes

| Campo | Detalle |
|---|---|
| ID | HU-W2.3-03 |
| Orden de implementación (Sprint 3) | 13 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.3 — Asignación y seguimiento de peritos y talleres |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Asistencias en sitio](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=39-4301): bandeja con solicitud, asegurado, póliza, ubicación con precisión o "sin GPS · ubicación por voz", hora y estado (*Nueva*, *En llamada*, *Despachada*, *Cerrada*), indicadores y aviso para solicitudes sin GPS. <br> [- Detalle de la asistencia](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=39-4662): mapa con la ubicación del asegurado, hora UTC, necesidad y especialidad, llamada en curso, cierre por otro medio con motivo obligatorio, prestadores cercanos con distancia y llegada estimada (mismo criterio de HU-W2.3-01) y despacho del sugerido. |

**Descripción.** Como analista de operaciones, quiero atender las solicitudes de asistencia entrantes con la ubicación del asegurado y una sugerencia de prestador, para despachar la ayuda mientras se brinda atención telefónica.

**Criterios de aceptación.**

- Cuando se registra una solicitud de asistencia desde la aplicación, debe aparecer en la bandeja de solicitudes entrantes en un máximo de 60 segundos, con póliza, fecha y hora, estado de ubicación y un mapa cuando existan coordenadas.
- Al abrir una solicitud, el analista debe ver la información necesaria para atenderla y la sugerencia de prestador calculada con el mismo mecanismo de distancia, disponibilidad y especialidad de HU-W2.3-01.
- Cuando el analista confirma el despacho, el prestador debe recibir el caso con la ubicación disponible y la solicitud debe pasar a estado **Despachada**, registrando la fecha y hora y el prestador seleccionado.
- Cuando la solicitud se resuelve por otro medio durante la atención, el analista debe poder cerrarla con un motivo obligatorio, sin despachar un prestador.
- Cada solicitud atendida debe conservar el analista que la gestionó, las decisiones tomadas y sus fechas y horas para trazabilidad.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume las solicitudes que crea HU-M2.3-01 (posición 12) y la lógica de asignación de HU-W2.3-01 (posición 11), ambas anteriores; se prueba con solicitudes cargadas como datos de prueba, con y sin coordenadas. | Cumple | Orden coherente: la app produce antes de que la bandeja consuma. |
| Negociable | Fija resultados (aparición en 60 s, sugerencia, despacho, cierre con motivo, registro) sin imponer mapa, proveedor ni forma de actualización. | Cumple |  |
| Valiosa | Cierra el recorrido de asistencia del enunciado: el operador ve dónde está el asegurado y despacha ayuda mientras lo atiende por teléfono. | Cumple |  |
| Estimable | Bandeja, detalle, despacho y cierre sobre una lógica de sugerencia que ya existe. | Cumple | 3 SP coherentes porque la sugerencia reutiliza HU-W2.3-01. |
| Pequeña | El criterio 2 pedía una "sugerencia de prestador resultante de distancia, disponibilidad y especialidad" sin decir de dónde sale; podía leerse como construir una segunda lógica de asignación. | Por ajustar | Ajuste aplicado: el criterio 2 indica que la sugerencia se calcula con el mecanismo de HU-W2.3-01, como decía la historia fuente. |
| Comprobable | La fila de Mockups decía "Pendiente", pero el prototipo tiene la bandeja (O9) y el detalle con mapa, llamada, cierre por otro medio y despacho (O9b). | Por ajustar | Ajuste aplicado: enlaces a O9 y O9b. Los 60 segundos, los estados y el motivo obligatorio son verificables. |


## HU-W2.3-02 — Seguimiento y cierre del caso

| Campo | Detalle |
|---|---|
| ID | HU-W2.3-02 |
| Orden de implementación (Sprint 3) | 14 de 21 |
| Épica / feature | Épica 2 Web — Atención y resolución de siniestros / F2.3 — Asignación y seguimiento de peritos y talleres |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Intervención del prestador y cierre del caso](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=36-4127): línea de tiempo de la intervención (asignado, aceptado, en desplazamiento, visita e informe, reparación autorizada, ejecución y cierre), informe del prestador con causa, daño, costo, tiempo y fotos, datos del prestador y de la asegurada, y cierre del caso con resultado obligatorio, fecha, observaciones y confirmación. |

**Descripción.** Como analista de operaciones, quiero hacer seguimiento a la intervención del prestador y cerrar el caso cuando termine, para asegurar que la atención en sitio quede resuelta y trazable.

**Criterios de aceptación.**

- Cuando el prestador informa un avance de su intervención (aceptación, desplazamiento, visita realizada, reparación ejecutada) por el canal acordado, el analista debe poder registrarlo en el caso con el nuevo estado, la fecha y hora y la observación o resultado reportado, y el caso debe reflejarlo de inmediato.
- El analista debe poder consultar el historial cronológico de la asignación, los avances y los soportes o comentarios disponibles de la intervención.
- Cuando el prestador reporta la intervención finalizada, el analista debe poder cerrar el caso registrando un resultado de cierre obligatorio y la fecha y hora de cierre.
- Un caso no debe cerrarse si no tiene una intervención finalizada o si el analista no registra el resultado de cierre; debe indicarse qué condición falta.
- El cierre no aprueba, rechaza ni ejecuta pagos de indemnización: esas decisiones permanecen fuera de esta historia. Cada cierre debe registrar al analista responsable.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | El criterio 1 decía "cuando el prestador informa un cambio de estado", pero ninguna historia del backlog da al prestador un acceso propio a la plataforma (portal o app de prestadores); tal como estaba, dependía de algo que nadie construye. | Por ajustar | Ajuste aplicado: el analista registra en el caso los avances que el prestador informa por el canal acordado; la historia se completa con la asignación de HU-W2.3-01 (posición 11) y sin acceso del prestador. |
| Negociable | Define estados, historial y condiciones de cierre sin fijar canal, herramienta ni formato del informe. | Cumple |  |
| Valiosa | Sin seguimiento ni cierre, la asignación del prestador queda sin resolución trazable; da al analista y al asegurado el fin del caso en sitio. | Cumple |  |
| Estimable | Registro de avances, historial y cierre con dos validaciones, sobre el caso ya asignado. | Cumple | 3 SP coherentes con el ajuste; sin construir un canal para prestadores. |
| Pequeña | El criterio 5 deja fuera explícitamente la aprobación, el rechazo y el pago (HU-W2.2-03), lo que evita solapar decisiones. | Cumple |  |
| Comprobable | La fila de Mockups decía "Pendiente", pero el prototipo tiene la pantalla de intervención y cierre (O8) con la línea de tiempo, el informe del prestador y el formulario de cierre. | Por ajustar | Ajuste aplicado: enlace a O8. Las condiciones de cierre (intervención finalizada y resultado obligatorio) son verificables. |


## HU-M2.2-02 — Borrador local y sincronización offline

| Campo | Detalle |
|---|---|
| ID | HU-M2.2-02 |
| Orden de implementación (Sprint 3) | 15 de 21 |
| Épica / feature | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo / F2.2 — Reporte guiado del siniestro paso a paso |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Sin conexión durante el reporte](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=51-2329): formulario y evidencias guardados en el teléfono como borrador local, con su hora y el tamaño de las evidencias comprimidas; el asegurado puede continuar o guardar y salir. <br> [- Continuar borrador al reabrir la app](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=51-2519): el borrador aparece en *Mis siniestros* con el paso y la hora en que quedó, con las opciones de continuar o descartar. <br> [- Sincronización completada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=51-2686): el reporte se envió al recuperar la señal, con el radicado asignado y los intentos realizados con espera creciente sin datos perdidos. <br> [- Sincronización fallida](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=1088-12776): aviso de error tras los reintentos automáticos con espera creciente, borrador y evidencias conservados en el teléfono, tarjeta del borrador marcada *Envío fallido* y acción *Reintentar ahora* sin duplicar radicados (quinto criterio). |

**Descripción.** Como asegurado que reporta un siniestro en una zona con poca o ninguna señal, quiero que la aplicación conserve localmente el formulario y las evidencias y los sincronice al recuperar conexión, para no perder el reporte ni tener que diligenciarlo otra vez.

**Criterios de aceptación.**

- Cuando el dispositivo no tiene conexión, la aplicación debe guardar automáticamente el avance del formulario y las evidencias capturadas como un **Borrador local**, indicando su última actualización.
- Si la aplicación se cierra o se interrumpe durante el reporte, al abrirla de nuevo el asegurado debe poder continuar desde el último paso guardado, con los datos y evidencias ya registrados.
- Cuando se recupera la conexión, la aplicación debe iniciar la sincronización en segundo plano, sin bloquear el uso normal de la aplicación, y mostrar el estado de envío del borrador.
- Cuando el backend confirma la recepción completa, la aplicación debe conservar el número de radicado asignado, mostrar la confirmación y eliminar el estado de borrador local solo después de esa confirmación.
- Si la sincronización falla, la aplicación debe mantener el borrador, reintentar con esperas crecientes y permitir al asegurado reintentar manualmente; los reintentos no deben crear radicados duplicados.
- Los borradores y evidencias locales solo deben estar disponibles para el asegurado autenticado que los creó en ese dispositivo.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Extiende el asistente de radicación (HU-M2.2-01) y la captura de evidencia (HU-M2.1-01), ambas del sprint 2; se prueba cortando y restableciendo la conectividad en el emulador, sin depender de otra historia del sprint 3. | Cumple | Prueba autónoma: reporte iniciado sin red, cierre de la app, recuperación de red. |
| Negociable | La historia fuente fijaba Room/SQLite, WorkManager y retroceso exponencial; la ficha los reemplazó por comportamiento (borrador local, segundo plano, esperas crecientes). Es el mismo ajuste que la revisión del sprint 1 pidió a HU-W1.2-02. | Cumple | La tecnología queda en el andamiaje móvil de la base técnica (T7). |
| Valiosa | Es la capacidad de modo sin conexión que el enunciado exige al canal móvil y responde al habilitador HA-04; evita perder reportes hechos en el lugar del siniestro. | Cumple |  |
| Estimable | Guardar, continuar, sincronizar, confirmar, reintentar y aislar por usuario están definidos con su resultado; la incertidumbre está en la sincronización y no en los estados. | Cumple | 8 SP, tope de la escala, coherente con HU-W2.3-01. |
| Pequeña | No incluye la captura de evidencia (HU-M2.1-01) ni la consulta del siniestro (HU-M2.4-01); termina cuando el radicado queda confirmado y el borrador eliminado. | Cumple |  |
| Comprobable | La fila de Mockups decía "Parcial" y citaba el paso de evidencias de HU-M2.1-01, pero el prototipo tiene los tres estados propios del borrador (M13a, M13b y M13c). Sigue faltando un estado para el fallo persistente con reintento manual. | Por ajustar | Ajuste aplicado: enlaces a M13a, M13b, M13c y al estado de fallo de sincronización con reintento manual (M13d). |


## HA-L02 — Consulta ágil del estado del siniestro en la app móvil

| Campo | Detalle |
|---|---|
| ID | HA-L02 |
| Orden de implementación (Sprint 3) | 16 de 21 |
| Atributo de calidad | Latencia |
| Escenario de calidad | [EC-L02 — Consulta de estado de siniestro desde la app móvil](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/wiki/EC-L02-%E2%80%94-Consulta-%C3%A1gil-del-estado-del-siniestro) |
| HUs relacionadas | HU-M2.4-01, HU-M2.4-02 |
| Habilitador técnico | Caché de lectura del servicio de consulta de siniestros |
| Estimación | 2 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Servicio degradado: última información en caché](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-1754): aviso de información posiblemente desactualizada, casos marcados como versión en caché con su hora y acción *Reintentar ahora*. <br> [- Detalle del siniestro · línea de tiempo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-1936): la consulta normal cuya latencia se mide en el escenario. |

**Descripción.** Como asegurado autenticado en la aplicación móvil, cuando consulto la línea de tiempo de mi siniestro en operación normal, quiero ver su estado actual y etapas de inmediato, para hacer seguimiento sin depender de llamadas. La consulta debe cumplir una latencia p95 de **2 segundos o menos**.

**Criterios de aceptación.**

- La consulta de la línea de tiempo (estado actual, etapas y fechas) debe completar con una latencia p95 de 2 segundos o menos, medida de extremo a extremo en el recorrido móvil definido en EC-L02.
- Cuando el servicio de consulta supera su presupuesto de lectura hacia la fuente de datos (900 ms, valor validado en el experimento EC-L02) o esta no responde, debe entregar la última versión disponible en la caché de lectura y marcarla como potencialmente desactualizada.
- Cada respuesta proveniente de caché debe conservar la fecha y hora de la última actualización para que el cliente pueda distinguirla de una respuesta actual.
- Cuando el estado del siniestro cambia, la caché debe reflejar el cambio en un máximo de 5 minutos, sin exponer la información de un asegurado a otro.
- El cumplimiento debe comprobarse mediante una prueba de carga sobre el endpoint de consulta y una prueba instrumentada en el cliente móvil, incluyendo los casos de respuesta normal y de recuperación desde caché.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Habilita la consulta móvil (HU-M2.4-01, posición 17) y sus estados degradados (HU-M2.4-02); se valida sola con el montaje del experimento EC-L02 (servicio, fuente degradada y caché), sin la pantalla móvil. | Cumple | Va antes que su consumidora, como las HA del sprint 1. |
| Negociable | Como historia de arquitectura puede fijar la táctica (caché de lectura, corte de tiempo hacia la fuente, marca de dato desactualizado); los valores concretos siguen siendo ajustables con nueva evidencia. | Cumple |  |
| Valiosa | Responde al escenario EC-L02: el asegurado consulta su siniestro sin llamar, incluso cuando la fuente de datos está lenta o caída. | Cumple |  |
| Estimable | El mecanismo ya se construyó y midió en el experimento EC-L02 (p95 de 1.121 ms con corte de 900 ms, 500 solicitudes sin errores), así que la incertidumbre es baja. | Cumple | 2 SP coherentes con un habilitador ya desriesgado. |
| Pequeña | Se limita a la caché de lectura y su señal de desactualización; la pantalla, los estados vacíos y el modo sin conexión quedan en HU-M2.4-01 y HU-M2.4-02. | Cumple |  |
| Comprobable | El criterio 2 hablaba de "presupuesto de latencia" sin decir cuál, y la fila de Mockups decía "No aplica" aunque las HA del sprint 1 citan sus estados visibles y el prototipo tiene el estado degradado (M9c). Faltaban también las filas "HUs relacionadas" y "Prioridad (MoSCoW)" del formato de las demás HA. | Por ajustar | Ajuste aplicado: el criterio 2 fija el corte de 900 ms validado en EC-L02; enlaces a M9c y M10; filas de la ficha alineadas con HA-L01, HA-D01, HA-D02 y HA-S01. |


## HU-M2.4-01 — Consulta y seguimiento del siniestro (móvil)

| Campo | Detalle |
|---|---|
| ID | HU-M2.4-01 |
| Orden de implementación (Sprint 3) | 17 de 21 |
| Épica / feature | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo / F2.4 — Consulta del estado del siniestro |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Should |
| Mockups | [- Línea de tiempo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-1936): Etapas del siniestro, etapa actual y fechas. <br> [- Siniestro paramétrico resuelto automáticamente](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-2079): Parámetro objetivo y valor que generó el pago. <br> [- Detalle del siniestro sin conexión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=42-2213): Última versión sincronizada localmente, con indicador de última actualización. |

**Descripción.** Como cliente asegurado, quiero consultar desde la app móvil la línea de tiempo y el detalle de mi siniestro —incluyendo su estado, etapas, fechas y, cuando corresponda, los parámetros que generaron una resolución automática—, para conocer en todo momento el avance y el resultado de mi trámite sin tener que contactar a la aseguradora.

**Criterios de aceptación.**

- Cuando el cliente autenticado con un siniestro radicado ingresa a "Mis siniestros" y lo selecciona, la app debe mostrar una línea de tiempo con las etapas del siniestro, las etapas cumplidas resaltadas, la etapa actual identificada y la fecha y hora de cada una.
- Cuando el siniestro se encuentra en la etapa "en evaluación", el sistema debe mostrar la fecha de inicio de la evaluación y el tiempo estimado de resolución, si está disponible.
- Cuando un siniestro paramétrico es resuelto automáticamente por un evento externo, la línea de tiempo debe identificar la resolución como automática —distinguiéndola con un rótulo o ícono específico de un siniestro evaluado manualmente— y mostrar el parámetro objetivo y el valor que generó el pago.
- Cuando la consulta presenta información potencialmente desactualizada, la línea de tiempo debe indicarlo de forma visible e incluir la fecha y hora de su última actualización.
- Cuando el dispositivo no tiene conexión a internet, la app debe mostrar la última versión sincronizada localmente de la línea de tiempo junto con un indicador de "última actualización", distinguiendo este caso del anterior (degradación del backend con conectividad presente).

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume datos de siniestros y puede validarse con casos de prueba y respuestas simuladas, sin ejecutar el recorrido completo de radicación o pago. | Cumple | Prueba autónoma con siniestro manual, paramétrico, actualizado y potencialmente desactualizado. |
| Negociable | El criterio de modo degradado imponía una táctica de caché y un presupuesto propio de la historia de arquitectura. | Por ajustar | Ajuste aplicado: el criterio describe solo la señal visible de información potencialmente desactualizada y su hora de actualización; la táctica y la latencia se mantienen en HA-L02. |
| Valiosa | Permite al asegurado conocer el avance y resultado de su siniestro sin llamadas, incluso con información no actualizada o sin red. | Cumple | Cubre la consulta de línea de tiempo, resolución paramétrica y última versión disponible. |
| Estimable | La estimación original de 3 SP era baja para los estados normal, paramétrico, potencialmente desactualizado y sin conexión. | Por ajustar | Ajuste aplicado: estimación actualizada a 5 SP. |
| Pequeña | Se limita a presentar una línea de tiempo y sus estados; no construye la caché, el servicio de consulta ni la sincronización de los datos de origen. | Cumple | La arquitectura de lectura queda fuera del alcance funcional. |
| Comprobable | La información potencialmente desactualizada no tenía hora de referencia y mezclaba una medida de arquitectura con un resultado visual. | Por ajustar | Ajuste aplicado: se verifica indicador visible y fecha/hora de última actualización, además de los casos normal, paramétrico y sin conexión. |## HU-M3.3-01 — Notificación por cambio de etapa del siniestro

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

- Cuando un siniestro radicado pasa a la etapa "en evaluación", el cliente debe recibir una notificación push que indique dicho cambio y quedar disponible en el centro de notificaciones en un máximo de 60 segundos desde la transición.
- Cuando un siniestro es aprobado, el cliente debe recibir una notificación push indicando la aprobación y, si aplica, el monto aprobado, disponible en el centro de notificaciones en un máximo de 60 segundos desde la transición.
- Cuando se ejecuta el desembolso de la indemnización, el cliente debe recibir una notificación push confirmando el pago, con el monto y la fecha de desembolso, disponible en el centro de notificaciones en un máximo de 60 segundos desde la transición.
- Cuando la aplicación está cerrada o en segundo plano, el sistema operativo debe mostrar la notificación push igualmente, respetando los permisos otorgados, y la notificación debe quedar disponible en el centro de notificaciones al reingresar.
- Cada notificación debe indicar la etapa y la fecha y hora de la transición que la originó; al abrirla, debe llevar a la línea de tiempo actual del siniestro.

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume eventos de cambio de etapa, pero se desarrolla y prueba con eventos simulados sin depender de la ejecución completa de evaluación o pago. | Cumple | Pruebas con transiciones a En evaluación, Aprobado y Pagado. |
| Negociable | Define el resultado para el cliente y no impone proveedor de notificaciones ni mecanismo de entrega. | Cumple | El canal push y el centro de notificaciones son resultados visibles, no decisiones de infraestructura. |
| Valiosa | Mantiene informado al asegurado de forma proactiva y reduce la necesidad de consultar manualmente o llamar. | Cumple | Cada etapa relevante queda comunicada con acceso al detalle actual. |
| Estimable | Los tres eventos, el centro de notificaciones y el acceso a la línea de tiempo delimitan un alcance coherente con 3 SP. | Cumple | No incluye la evaluación ni el desembolso que producen los eventos. |
| Pequeña | Se restringe a notificar cambios de etapa; no incorpora reglas de negocio del siniestro ni cálculo de pagos. | Cumple | Las historias de evaluación y pago permanecen separadas. |
| Comprobable | Faltaban un tiempo máximo de entrega y una definición estable para una notificación histórica cuando el estado cambia nuevamente. | Por ajustar | Ajuste aplicado: máximo de 60 segundos y registro de la etapa con fecha/hora de la transición que originó cada notificación. |## HU-M3.2-01 — Alertas anticipadas de vencimiento de póliza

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

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Se prueba con pólizas activas y fechas simuladas; no requiere construir el flujo de renovación en la misma historia. | Cumple | Pruebas con pólizas en los hitos de 30, 15 y 5 días. |
| Negociable | Fija hitos y resultados de negocio sin imponer proveedor de push, tarea programada ni mecanismo de deduplicación. | Cumple | La solución técnica permanece abierta. |
| Valiosa | Da al asegurado tiempo suficiente para decidir una renovación o ajuste de cobertura antes del vencimiento. | Cumple | Las alertas anticipadas reducen el riesgo de pérdida de cobertura. |
| Estimable | Los tres hitos, la no repetición y la suspensión tras la renovación definen los escenarios necesarios. | Cumple | 3 SP son coherentes con una notificación programada y persistida. |
| Pequeña | Se limita a alertas de vencimiento; no renueva la póliza ni modifica sus condiciones. | Cumple | La renovación queda fuera de esta historia. |
| Comprobable | Los hitos temporales, la deduplicación, la renovación previa y la disponibilidad en segundo plano se pueden verificar con reloj y pólizas de prueba. | Cumple | Casos de prueba para 30, 15 y 5 días, repetición y póliza renovada. |## HU-W3.2-01 — Resumen del tablero para socios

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

- Cuando el socio accede al tablero, debe ver tarjetas de resumen con: total de cotizaciones solicitadas, total de pólizas emitidas y tasa de conversión (pólizas emitidas / cotizaciones solicitadas × 100), correspondientes al rango de fechas seleccionado; cuando no existan cotizaciones, la tasa debe mostrarse como 0 %.
- Cuando el socio cambia el rango de fechas (hoy, últimos 7 días, últimos 30 días o rango personalizado), las métricas deben actualizarse; el rango personalizado debe incluir la fecha inicial y la fecha final y no permitir una fecha inicial posterior a la final.
- Cuando el rango de fechas seleccionado no tiene datos, el sistema debe mostrar el valor "0" en las métricas, sin mostrar errores.
- Los datos mostrados deben corresponder únicamente al socio autenticado —identificado por las claims de titularidad verificadas por HA-S01—; en ningún caso se deben exponer datos de otros socios.

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Puede construirse y probarse con datos agregados de un socio de prueba, sin depender del tablero técnico ni de otros socios. | Cumple | Prueba autónoma con métricas de un único socio y distintos rangos. |
| Negociable | Define las métricas y el aislamiento de datos sin fijar base de datos, motor analítico ni implementación del tablero. | Cumple | La fórmula y los filtros son reglas observables de negocio. |
| Valiosa | Permite al socio entender el rendimiento de su integración y tomar decisiones basadas en cotizaciones, pólizas y conversión. | Cumple | Aporta valor directo al canal B2B. |
| Estimable | El rango personalizado y el caso sin cotizaciones no definían sus límites ni el resultado de la conversión. | Por ajustar | Ajuste aplicado: el rango incluye fecha inicial y final, valida su orden y la conversión es 0 % cuando no hay cotizaciones. |
| Pequeña | Solo presenta un resumen agregado por rango; no implementa el detalle técnico ni gestión de credenciales del socio. | Cumple | 3 SP son coherentes con tarjetas, filtros y estado sin datos. |
| Comprobable | La fórmula tenía una división indefinida con cero cotizaciones y el rango personalizado era ambiguo. | Por ajustar | Ajuste aplicado: criterios verificables para 0 % y para fecha inicial/final válidas. |## HU-W3.2-03 — Disponibilidad y tiempos de respuesta de la API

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

- Cuando el socio accede a la sección de desempeño técnico del tablero, debe ver el estado actual de disponibilidad de la API (operativo cuando no hay incidentes activos, degradado cuando un incidente afecta el SLO y no disponible cuando impide atender la API), el porcentaje de disponibilidad y la latencia p95 del período seleccionado.
- Cuando el estado de disponibilidad es "degradado" o "no disponible", el indicador debe resaltarse visualmente de forma diferenciada respecto al estado normal, para que el socio lo identifique de inmediato.
- Cuando el socio selecciona un período en el tablero, debe poder ver el historial de incidentes de disponibilidad ocurridos en ese período, con fecha, hora de inicio, duración y estado de resolución de cada uno.
- Cuando no se han registrado incidentes en el período seleccionado, el sistema debe mostrar un mensaje indicando que la integración operó sin interrupciones.
- Las métricas mostradas deben usar las mismas definiciones de medición y fuente de datos del SLO comprometido para la integración, de modo que lo que ve el socio sea consistente con ese SLO.

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume telemetría de la integración, pero la vista puede validarse con métricas e incidentes de prueba sin construir el recorrido de cotización. | Cumple | Prueba autónoma con datos de disponibilidad, latencia e incidentes del socio. |
| Negociable | Describe lo que el socio debe observar y no obliga una herramienta específica de monitoreo ni un proveedor de métricas. | Cumple | La fuente e instrumentación técnica quedan abiertas. |
| Valiosa | Da al socio visibilidad de degradaciones y de los incidentes que afectan su integración, reduciendo diagnósticos a ciegas. | Cumple | Alinea la información del tablero con el servicio comprometido. |
| Estimable | El tiempo promedio y los estados no tenían una definición común con el SLO, lo que dejaba incierto qué datos consumir y mostrar. | Por ajustar | Ajuste aplicado: porcentaje de disponibilidad, latencia p95 y estados definidos por incidente activo y afectación del SLO. |
| Pequeña | Se limita a una vista de estado, métricas e historial; no implementa el monitoreo ni resuelve los incidentes. | Cumple | 5 SP cubren la integración y visualización de telemetría existente. |
| Comprobable | No era posible validar de forma consistente un promedio no alineado al SLO ni el significado de cada estado. | Por ajustar | Ajuste aplicado: pruebas con incidente ausente, incidente que afecta el SLO e indisponibilidad, además de porcentaje de disponibilidad y p95 por período. |