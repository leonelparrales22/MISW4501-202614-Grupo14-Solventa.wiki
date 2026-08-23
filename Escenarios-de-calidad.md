### 1. Latencia

---

#### EC-L01: Cotización embebida en horario pico

| **ID:** EC-L01 | **Latencia** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Socio comercial integrado vía API | El socio envía una solicitud de cotización de seguro en nombre de un cliente durante una campaña de alto tráfico. | Motor de cotización y rating de Solventa | En operación normal con carga de tráfico pico (campaña activa del socio). |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema calcula la prima y las coberturas usando el motor de rating y perfilamiento, y devuelve la cotización al socio con el precio personalizado. | | La cotización se entrega en menos de 1 segundo. | |

> **HU base:** HU-W1.1-01 — Generación de cotización asistida por asesor

---

#### EC-L02: Consulta de estado de siniestro desde la app móvil

| **ID:** EC-L02 | **Latencia** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Asegurado autenticado en la app móvil | El cliente selecciona un siniestro radicado para consultar su línea de tiempo y estado actual. | Servicio de consulta de siniestros (backend) | En operación normal, con conexión a internet disponible en el dispositivo. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema retorna la línea de tiempo del siniestro con todas sus etapas, fechas y estado actual. Si el servicio supera el presupuesto de latencia, la app muestra la última versión en caché con aviso de posible desactualización. | | El estado del siniestro se muestra en menos de 2 segundos. | |

> **HU base:** HU-M2.4-01 — Consulta y seguimiento del siniestro

---

### 2. Escalabilidad

---

#### EC-E01: Alta de nuevos socios sin degradación del servicio

| **ID:** EC-E01 | **Escalabilidad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Administrador de Solventa | Se registran múltiples socios comerciales nuevos en un período corto, pasando de 5 a 50 socios activos. | Módulo de incorporación de socios y gestión de credenciales | En operación normal, sin campaña de tráfico activa. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema genera las credenciales únicas con cuotas y recursos aislados para cada socio nuevo, sin afectar el rendimiento ni el aislamiento de los socios ya activos. | | Se deben poder incorporar hasta 50 socios sin que el tiempo de respuesta de los socios ya activos aumente. | |

> **HU base:** HU-W3.1-01 — Generación de credenciales para socio nuevo

---

#### EC-E02: Pico masivo de radicación de siniestros por evento climático

| **ID:** EC-E02 | **Escalabilidad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Asegurados con pólizas paramétricas activas | Un evento climático masivo dispara simultáneamente la radicación de siniestros y el procesamiento de pagos paramétricos automáticos. | Motor de triage, servicio de pagos paramétricos y sistema de notificaciones | Ambiente de alta concurrencia: volumen de siniestros muy superior al tráfico normal. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema recibe, clasifica automáticamente por prioridad y encola los siniestros sin pérdida de información. Los pagos paramétricos automáticos se procesan con contrapresión controlada y los clientes reciben la notificación push correspondiente. | | Se debe poder pasar de procesar 100 siniestros por minuto a 1.000 siniestros por minuto en el mismo intervalo de tiempo, sin pérdida de información. | |

> **HU base:** HU-W2.2-01 — Cálculo automático de prioridad del siniestro · HU-M3.1-01 — Notificación push del pago paramétrico automático

---
#### EC-E03: Pico de tráfico por campaña comercial de un socio
| **ID:** EC-E03 | **Escalabilidad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Socio de distribución | Un socio lanza una promoción comercial y el tráfico de cotización crece 100× de forma súbita. |Servicio de gestion de socios B2B | En operación normal; los demás socios activos continúan operando con su tráfico habitual. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema balancea la carga entre múltiples instancias del servicio  | | Escalar de 500 a 50.000 cotizaciones por minuto, conservando el p95 objetivo y con autoescalado activo en ≤ 60 segundos. | |
> **HU base:** HU-W3.1-01 — Generación de credenciales para socio nuevo
---
#### EC-E04: Pico de perfilamiento y ofertas por cierre de mes de originación hipotecaria
| **ID:** EC-E04 | **Escalabilidad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Bancos aliados originando créditos de vivienda | Se presenta un pico de cierres de crédito de varios bancos aliados de forma simultánea. | Servicio de originacion | En operación normal, horario de cierre de mes; las fuentes externas de Open Data/Open Finance responden dentro de rangos normales. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema escala horizontalmente el componente de perfilamiento y oferta para atender las solicitudes concurrentes sin degradar el tráfico en línea de otros procesos. | | Procesar al menos 20.000 perfilamientos y ofertas de vida hipotecaria por hora, sin degradar el tráfico en línea. | |
> **HU base:** HU-W1.2-02 — Cálculo del perfil de riesgo individualizado · HU-W1.2-03 — Entrega de la oferta personalizada en el flujo de originación
---


### 3. Disponibilidad

---
#### EC-D01: Continuidad de la oferta y suscripción con fuente de datos caída
| **ID:** EC-D01 | **Disponibilidad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Cliente que origina un crédito de vivienda en el canal embebido | Solicita su oferta personalizada (con consentimiento vigente) y se dispara el cálculo del perfil de riesgo. | Servicio de perfilamiento + adaptadores de fuentes externas + caché de perfiles | Operación normal del core con Open Finance caído o respondiendo en más de 700 ms. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El circuit breaker aísla la fuente; el perfil se resuelve con el último perfil en caché válido o, si no existe (cliente nuevo), con el perfil actuarial base. La oferta se genera marcada como provisional, advirtiéndole al cliente que el servicio de personalización no está disponible; si contrata con ella, esas condiciones se respetan. Al restablecerse la fuente, las ofertas provisionales vigentes no aceptadas se recotizan (el precio puede mejorar o empeorar) y se le notifica al cliente. | | El 100 % de las solicitudes durante la falla reciben oferta (normal o degradada), sin perderse ninguna. | |
> **HU base:** HU-W1.2-02 — Cálculo del perfil de riesgo individualizado · HU-W1.2-03 — Entrega de la oferta personalizada en el flujo de originación · HU-W1.3-01 — Aceptación de la oferta y disparo de la emisión *(+ criterio nuevo de recotización en HU-W1.2-03)*
---
#### EC-D02: Cobro de la prima con pasarela de pago caída
| **ID:** EC-D02 | **Disponibilidad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Cliente que aceptó su oferta vigente (suscripción aprobada) | El sistema solicita a la pasarela el cobro de la prima para activar la cobertura. | Servicio de emisión y cobros + adaptador de pasarela + cola de reintentos/excepciones | Operación normal del core con la pasarela de pago caída o sin responder. |
| **Respuesta** | | **Medida de la Respuesta** | |
| La aceptación queda persistida antes del cobro. El cobro se reintenta de forma controlada e idempotente (backoff) dentro de una ventana de 24 horas, informándole al cliente que su pago está pendiente y su aceptación guardada. Si la ventana vence, la emisión queda diferida como excepción visible para operaciones, reanudable desde la aceptación. La cobertura solo se activa con el pago confirmado. | | El 100 % de las aceptaciones culminan en exactamente un cobro exitoso (ninguna perdida, ninguna duplicada). | |
> **HU base:** HU-W1.3-01 — Aceptación de la oferta y disparo de la emisión · HU-W1.3-02 — Cobro de la prima y activación de la cobertura · HU-W1.3-04 — Monitoreo de emisiones y gestión de excepciones 
---
---

### 4. Seguridad

---

#### EC-S01: Revocación de consentimiento de Open Finance

| **ID:** EC-S01 | **Seguridad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Responsable de cumplimiento de Solventa (o el propio cliente desde la app móvil) | Se solicita la revocación del consentimiento de Open Finance de un cliente activo. | Portal web de cumplimiento y módulo de gestión de consentimientos | En operación normal, con las entidades financieras autorizadas disponibles. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema solicita confirmación explícita, ejecuta la revocación en todas las entidades financieras autorizadas, actualiza el estado del consentimiento a "Revocado" y registra el evento de revocación (quién, cuándo, alcance) de forma inmutable para auditoría. | | La revocación queda registrada de forma auditable e inmutable antes de que el responsable de cumplimiento reciba la confirmación en pantalla. | |

> **HU base:** HU-W4.2-02 — Revocar un consentimiento de Open Finance desde el portal · HU-M1.3-02 — Consulta y revocación efectiva del consentimiento en movilidad

---

#### EC-S02: Intento de exportación de registro de auditoría sin autorización

| **ID:** EC-S02 | **Seguridad** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario autenticado sin rol de cumplimiento | Intenta exportar el registro de auditoría de una póliza a la cual no tiene permisos de acceso. | Módulo de auditoría de decisiones de suscripción | En operación normal, con el sistema atendiendo consultas de auditoría. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema bloquea la solicitud, devuelve un error de autorización al usuario y registra el intento de acceso no autorizado en el log de seguridad, sin exponer ningún dato de la póliza. | | El acceso no autorizado es bloqueado de inmediato y el intento queda registrado en el log de seguridad. | |

> **HU base:** HU-W4.1-02 — Exportar el registro de auditoría de una decisión de suscripción

---

### 5. Facilidad de modificación

---

#### EC-FM01: Cambio en las reglas del motor de rating sin redespliegue completo

| **ID:** EC-FM01 | **Facilidad de modificación** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de actuaría de Solventa | Actuaría ajusta la fórmula de cálculo de prima para un ramo existente (por ejemplo, cambio en los factores de riesgo de vida hipotecario). | Componente de motor de rating y suscripción | En operación normal, con el sistema en producción atendiendo cotizaciones activas. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El cambio en las reglas de rating se aplica de forma aislada en el componente correspondiente, sin afectar los demás módulos del sistema. El registro de auditoría refleja la versión del motor utilizado en cada decisión, permitiendo reconstruir el linaje del cálculo antes y después del cambio. | | El cambio en las reglas de rating se puede realizar en menos de 8 horas/hombre. | |

> **HU base:** HU-W4.1-01 — Buscar y consultar el registro de auditoría de una póliza

---

#### EC-FM02: Nueva funcionalidad en la app móvil sin ruptura de la API web ni de socios

| **ID:** EC-FM02 | **Facilidad de modificación** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo de Solventa | Se agrega una nueva capacidad a la app móvil (por ejemplo, la sincronización offline de borradores de siniestros) que requiere un nuevo contrato de API en el backend. | API del backend y clientes web y móvil de Solventa | En operación normal, con el cliente web y socios integrados consumiendo la API existente. |
| **Respuesta** | | **Medida de la Respuesta** | |
| La nueva capacidad se despliega en el backend mediante versionado de la API, de forma que el cliente móvil consume la nueva versión y el cliente web y los socios continúan operando con la versión anterior sin necesidad de actualización. | | La nueva funcionalidad móvil queda disponible sin requerir actualización del cliente web, en menos de 16 horas/hombre. | |

> **HU base:** HU-M2.2-02 — Persistencia local de borrador y sincronización offline de siniestros

---

### 6. Facilidad de integración

---

#### EC-FI01: Alta de un nuevo socio embebido con contratos estándar

| **ID:** EC-FI01 | **Facilidad de integración** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Nuevo socio comercial (p. ej. un retailer o banco aliado) | El socio solicita integrarse a la plataforma de Solventa para ofrecer seguros embebidos a través de su propio canal. | Módulo de incorporación de socios, API de cotización y emisión | En operación normal, sin cambios pendientes en el núcleo del sistema. |
| **Respuesta** | | **Medida de la Respuesta** | |
| El sistema genera las credenciales del nuevo socio, le asigna una cuota de transacciones y recursos aislados, y le entrega la documentación de la API estándar, sin requerir modificaciones en el núcleo de la plataforma. El socio puede realizar su primera cotización exitosa usando las credenciales generadas. | | Un nuevo socio queda integrado y operativo en menos de 5 días hábiles. | |

> **HU base:** HU-W3.1-01 — Generación de credenciales para socio nuevo

---

#### EC-FI02: Conexión de una nueva fuente de Open Data/Open Finance mediante adaptador

| **ID:** EC-FI02 | **Facilidad de integración** | **Versión** | 1 |
|---|---|---|---|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo de Solventa | Se incorpora una nueva fuente de datos financieros (un agregador de Open Finance o una fuente pública de Open Data) para enriquecer el cálculo del perfil de riesgo. | Capa de adaptadores de fuentes externas y motor de perfilamiento | En operación normal, con el motor de perfilamiento atendiendo solicitudes de cotización en producción. |
| **Respuesta** | | **Medida de la Respuesta** | |
| La nueva fuente se conecta detrás de un adaptador estándar que expone la misma interfaz que las fuentes existentes. El motor de perfilamiento consume el nuevo dato sin cambios en su lógica interna. El consentimiento del cliente se verifica antes de consultar la nueva fuente. | | La nueva fuente de Open Finance queda conectada al motor de perfilamiento en menos de 3 días hábiles. | |

> **HU base:** HU-W1.2-02 — Cálculo del perfil de riesgo individualizado

---