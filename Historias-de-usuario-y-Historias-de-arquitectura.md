Grupo 14 — Solventa · 59 ítems (54 historias de usuario + 5 historias de arquitectura) · 239 SP (estimación acordada por el equipo; ancla: HU-W1.5-01 = 2 SP, escala Fibonacci).


# Historias de arquitectura — Latencia y Disponibilidad

**Propósito:** Detallar como historias de arquitectura los escenarios de calidad seleccionados en el árbol de utilidad (atributos dominantes: latencia y disponibilidad, más seguridad como atributo transversal). Cada historia narra su escenario en el formato del curso, incluye criterios de aceptación verificables, se estima en puntos de historia y se prioriza con criterios de negocio y de tecnología.

## Arquitectura — Latencia

### HA-L01: Cotización embebida rápida bajo tráfico pico

| Campo | Detalle |
|---|---|
| ID | HA-L01 |
| Nombre | Cotización embebida rápida bajo tráfico pico |
| Atributo de calidad | Latencia |
| Escenario de calidad | EC-L01 — Cotización embebida en horario pico |
| HU relacionadas | HU-W1.2-02, HU-W1.2-03 |
| Habilitador técnico | HA-01 — API Gateway con rate limiting y caché |
| Estimación | 8 SP |
| Prioridad | Must · Negocio: Alta · Tecnología: Alta |

**Descripción:** Como cliente que origina un crédito de vivienda con el banco aliado, cuando solicito la cotización de mi seguro dentro del flujo del crédito, dado que el sistema opera con el tráfico de una campaña pico, quiero recibir mi oferta personalizada de inmediato, para continuar el trámite sin abandonar la compra. Esto debe ocurrir con un p95 menor o igual a 400 ms.

**Criterios de aceptación:**

- Cuando el sistema opera bajo carga pico, el percentil 95 del journey de cotización y oferta debe mantenerse en 400 ms o menos, extremo a extremo.
- Cuando el motor consulta una dependencia externa, cada llamada debe respetar un presupuesto de latencia de 120 ms o menos, con timeout duro a 700 ms.
- Cuando una respuesta puede servirse desde la caché del gateway, debe servirse sin recalcular, conservando el aislamiento de datos por socio.
- Cuando la carga crece durante la campaña, el rate limiting del gateway debe proteger el p95 del journey sin afectar a los demás consumidores.
- El cumplimiento debe validarse con pruebas de carga (k6) contra los mocks de terceros con latencia inyectada.

### HA-L02: Consulta ágil del estado del siniestro en la app móvil

| Campo | Detalle |
|---|---|
| ID | HA-L02 |
| Nombre | Consulta ágil del estado del siniestro en la app móvil |
| Atributo de calidad | Latencia |
| Escenario de calidad | EC-L02 — Consulta de estado de siniestro desde la app móvil |
| HU relacionadas | HU-M2.4-01 |
| Habilitador técnico | Caché de lectura del servicio de consulta de siniestros |
| Estimación | 2 SP |
| Prioridad | Should · Negocio: Media · Tecnología: Media |

**Descripción:** Como asegurado autenticado en la app móvil, cuando consulto la línea de tiempo de mi siniestro, dado que el sistema opera normalmente, quiero ver el estado actual y sus etapas de inmediato, para hacer seguimiento sin depender de llamadas. Esto debe ocurrir con un p95 menor o igual a 2 segundos.

**Criterios de aceptación:**

- Cuando el asegurado abre un siniestro, la línea de tiempo (etapas, fechas y estado actual) debe cargarse con un p95 de 2 segundos o menos.
- Cuando el servicio supera su presupuesto de latencia, la app debe mostrar la última versión disponible en caché con un aviso de posible desactualización.
- Cuando el estado del siniestro cambia, la consulta debe reflejar el cambio sin un retraso mayor a unos minutos, en consistencia con la consulta del portal web (HU-W2.1-02).
- El cumplimiento debe validarse con pruebas de carga sobre el endpoint de consulta (k6) y pruebas instrumentadas en el cliente móvil (Espresso).

## Arquitectura — Disponibilidad

### HA-D01: Oferta continua ante caída de la fuente de datos externa

| Campo | Detalle |
|---|---|
| ID | HA-D01 |
| Nombre | Oferta continua ante caída de la fuente de datos externa |
| Atributo de calidad | Disponibilidad |
| Escenario de calidad | EC-D01 — Continuidad de la oferta y suscripción con fuente de datos caída |
| HU relacionadas | HU-W1.2-02, HU-W1.2-03, HU-W1.1-01 |
| Habilitador técnico | HA-02 — Circuit breaker, adaptadores de fuentes externas y caché de perfiles |
| Estimación | 8 SP |
| Prioridad | Must · Negocio: Alta · Tecnología: Alta |

**Descripción:** Como cliente que origina un crédito de vivienda, cuando solicito mi oferta personalizada, dado que el core opera normalmente pero Open Finance está caído o responde en más de 700 ms, quiero recibir de todas formas una oferta —con mi último perfil en caché o con el perfil base, advertida como provisional— para contratar mi seguro sin salir del flujo del crédito. Esto debe ocurrir en el 100 % de las solicitudes durante la falla.

**Criterios de aceptación:**

- Cuando una fuente externa de datos no responde o supera los 700 ms, el circuit breaker debe aislarla y el journey de oferta debe continuar sin error visible para el cliente.
- Cuando existe un perfil en caché del cliente con consentimiento vigente y antigüedad máxima de 30 días, la oferta debe generarse con ese perfil y quedar marcada como provisional.
- Cuando no existe perfil en caché (cliente nuevo), la oferta debe generarse con el perfil actuarial base, marcada como provisional, informándole al cliente que el servicio de personalización no está disponible y que, si no la acepta, será recotizada al restablecerse el servicio.
- Cuando el cliente acepta una oferta provisional, sus condiciones deben respetarse y la oferta no debe recotizarse.
- Cuando la fuente se restablece, las ofertas provisionales vigentes y no aceptadas deben recotizarse con el perfil de riesgo real —el precio puede mejorar o empeorar— y el cliente debe ser notificado por correo y al reingresar al flujo.
- Durante una caída simulada de la fuente (experimento con Toxiproxy sobre el mock de Open Finance), el 100 % de las solicitudes de oferta deben recibir respuesta, normal o degradada, sin perderse ninguna.

### HA-D02: Cobro de la prima sin pérdida ante caída de la pasarela de pago

| Campo | Detalle |
|---|---|
| ID | HA-D02 |
| Nombre | Cobro de la prima sin pérdida ante caída de la pasarela de pago |
| Atributo de calidad | Disponibilidad |
| Escenario de calidad | EC-D02 — Cobro de la prima con pasarela de pago caída |
| HU relacionadas | HU-W1.3-01, HU-W1.3-02, HU-W1.3-04 |
| Habilitador técnico | Adaptador de pasarela de pago + cola de reintentos idempotentes |
| Estimación | 5 SP |
| Prioridad | Must · Negocio: Alta · Tecnología: Alta |

**Descripción:** Como cliente que aceptó su oferta, cuando el sistema solicita el cobro de mi prima, dado que el core opera normalmente pero la pasarela de pago no responde, quiero que mi aceptación se conserve y el cobro se reintente de forma controlada hasta completarse o pasar a gestión manual, para obtener mi cobertura sin repetir el trámite ni pagar dos veces. Esto debe ocurrir para el 100 % de las aceptaciones, con exactamente un cobro por aceptación.

**Criterios de aceptación:**

- Cuando el cliente acepta la oferta, la aceptación debe quedar registrada y persistida antes de solicitar el cobro a la pasarela.
- Cuando la pasarela no responde, el cobro debe reintentarse con esperas crecientes (backoff) y clave de idempotencia durante una ventana de 24 horas, y el cliente debe ver el estado "pago pendiente" con la confirmación de que su aceptación está guardada.
- Cuando la ventana de reintentos vence sin un cobro exitoso, la emisión debe quedar como excepción visible en el monitoreo de emisiones (HU-W1.3-04), reanudable desde la aceptación registrada.
- La cobertura debe activarse únicamente cuando el pago está confirmado.
- El 100 % de las aceptaciones registradas durante la falla deben culminar en exactamente un cobro exitoso al restablecerse la pasarela: ninguna perdida y ninguna duplicada, validado en el experimento con fallas inyectadas sobre el mock de la pasarela.
- El mismo mecanismo de reintentos e idempotencia debe aplicar al pago de indemnizaciones de siniestros (HU-W2.2-03).

## Arquitectura — Seguridad

### HA-S01: Autenticación y autorización por roles

| Campo | Detalle |
|---|---|
| ID | HA-S01 |
| Nombre | Autenticación y autorización por roles |
| Atributo de calidad | Seguridad |
| Escenario de calidad | EC-S03 — Acceso autenticado y autorizado por rol a los canales web y móvil |
| HU relacionadas | HU-W1.1-01, HU-W1.1-02, HU-M1.1-01, HU-M1.1-02, HU-W1.4-01, HU-W4.2-02 y, en general, toda historia con un usuario autenticado del portal o de la app |
| Habilitador técnico | Proveedor de identidad administrado (Amazon Cognito User Pool) + authorizer JWT en el API Gateway + verificación de claims (rol y titularidad) en los servicios |
| Estimación | 5 SP |
| Prioridad | Must · Negocio: Alta · Tecnología: Alta |

**Descripción:** Como usuario humano de Solventa (asegurado, asesor comercial, analista de operaciones o socio comercial en el portal), cuando accedo por el portal web o la aplicación móvil, dado que la plataforma expone capacidades distintas por rol, quiero autenticarme y que el sistema reconozca mi identidad y mi rol en cada petición, para acceder únicamente a las capacidades que me corresponden y que ninguna operación de negocio quede expuesta sin identidad verificada. Esto debe cumplirse en el 100 % de las peticiones de los canales de usuarios humanos, sin añadir saltos de red al camino crítico de cotización.

**Criterios de aceptación:**

- Para cada ruta de usuario humano, registrada en el catálogo de la API, el API Gateway debe validar firma y vigencia del JWT con el authorizer del proveedor de identidad antes de llegar a los servicios; una petición sin token, con token inválido o vencido debe responder 401.
- Cuando un token válido llega a un servicio, las claims de usuario y rol deben utilizarse para autorizar por rol y titularidad; una petición con rol insuficiente o sobre un recurso ajeno debe responder 403 y no ejecutar la operación de negocio.
- Los usuarios internos y los usuarios del portal del socio deben aprovisionarse mediante una función administrativa con su grupo asignado; ningún usuario puede autoasignarse ni cambiar su propio rol.
- Cuando un token expira, se revoca o el usuario cierra sesión, una petición posterior debe requerir una nueva autenticación y no debe conservar acceso con las claims anteriores.
- Las integraciones máquina a máquina de los socios deben autenticarse con credenciales de API y usage plans del gateway, sin pasar por el proveedor de identidad de usuarios humanos; ambos mecanismos deben permanecer separados.

---


# Historias de usuario


## Web — Épica 1 · F1.1: Cotización y venta asistida por asesor

**Propósito de la feature:** Permitir que un asesor de Solventa genere cotizaciones y gestione la compra de un seguro en nombre de un cliente —por ejemplo, en casos que la suscripción automática enruta a decisión humana— apoyándose en el mismo motor de rating y perfilamiento que usan los canales embebidos.

### HU-W1.1-01: Generación de cotización asistida por asesor

| Campo | Detalle |
|---|---|
| ID | HU-W1.1-01 |
| Nombre | Generación de cotización asistida por asesor |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.1 — Cotización y venta asistida por asesor |
| Estimación | 5 SP |

**Descripción:** Como asesor de Solventa, quiero registrar los datos de un cliente y generarle una cotización usando el mismo motor de rating y perfilamiento de los canales embebidos, para ofrecerle en una venta asistida un precio tan personalizado como el de cualquier otro canal.

**Criterios de aceptación:**

- Cuando el asesor registra los datos mínimos requeridos del cliente y solicita la cotización, el sistema debe calcular la prima y las coberturas con el motor de rating y perfilamiento (el mismo de los canales embebidos) y mostrárselas al asesor.
- Cuando el cliente ya existe en el sistema, el asesor debe poder recuperarlo (por ejemplo, por su documento de identidad) sin volver a digitar sus datos.
- Cuando falta un dato obligatorio o un dato tiene formato inválido, el sistema debe señalar el campo con el error y no debe generar la cotización.
- Cuando la cotización se genera, debe quedar guardada con su identificador y su vigencia, y debe poder consultarse después para formalizar la compra.
- Cuando las fuentes externas del motor no están disponibles, la cotización debe generarse en modo degradado con el último perfil disponible en caché, y el sistema debe informárselo al asesor.

### HU-W1.1-02: Bandeja de solicitudes enrutadas a decisión humana

| Campo | Detalle |
|---|---|
| ID | HU-W1.1-02 |
| Nombre | Bandeja de solicitudes enrutadas a decisión humana |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.1 — Cotización y venta asistida por asesor |
| Estimación | 5 SP |

**Descripción:** Como asesor de Solventa, quiero consultar en una bandeja las solicitudes que la suscripción automática enruta a decisión humana y registrar mi decisión (aceptar, ajustar o rechazar el riesgo), para destrabar las ventas que el motor no resuelve por sí solo.

**Criterios de aceptación:**

- Cuando la suscripción automática enruta una solicitud a decisión humana, la solicitud debe aparecer en la bandeja con los datos del solicitante, la oferta implicada y el motivo del enrutamiento.
- Cuando el asesor abre un caso, debe poder registrar una de tres decisiones: aceptar, ajustar o rechazar el riesgo; al ajustar o rechazar, las observaciones deben ser obligatorias.
- Cuando el asesor registra la decisión, el flujo de origen debe continuar automáticamente según lo decidido (por ejemplo, la emisión si el riesgo fue aceptado) y el caso debe salir de la lista de pendientes.
- Cada decisión debe quedar registrada con el asesor que la tomó, la fecha y el motivo, de modo que pueda auditarse posteriormente.
- La bandeja debe poder filtrarse por estado (pendiente / decidido) y ordenarse por fecha de llegada de la solicitud.

### HU-W1.1-03: Formalización de la compra en nombre del cliente

| Campo | Detalle |
|---|---|
| ID | HU-W1.1-03 |
| Nombre | Formalización de la compra en nombre del cliente |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.1 — Cotización y venta asistida por asesor |
| Estimación | 3 SP |

**Descripción:** Como asesor de Solventa, quiero formalizar la compra del seguro en nombre del cliente a partir de una cotización vigente, para iniciar la emisión de la póliza sin que el cliente tenga que repetir el proceso en otro canal.

**Criterios de aceptación:**

- Cuando el asesor selecciona una cotización vigente del cliente, debe poder confirmar los datos y las condiciones ofertadas y formalizar la compra en nombre del cliente.
- Cuando la cotización está vencida, el sistema no debe permitir formalizar la compra y debe ofrecer generar una nueva cotización.
- Cuando la compra se formaliza, debe dispararse el flujo de emisión (F1.3) sin pasos manuales adicionales.
- La formalización debe quedar registrada con el asesor que la realizó, la fecha y la cotización de origen.

## Web — Épica 1 · F1.2: Generación de oferta personalizada de vida hipotecario

**Propósito de la feature:** Consultar fuentes de Open Data y Open Finance para calcular el perfil de riesgo individualizado y generar la oferta dentro del flujo de originación del crédito.

### HU-W1.2-01: Consentimiento explícito dentro del flujo del crédito

| Campo | Detalle |
|---|---|
| ID | HU-W1.2-01 |
| Nombre | Consentimiento explícito dentro del flujo del crédito |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.2 — Generación de oferta personalizada de vida hipotecario |
| Estimación | 3 SP |

**Descripción:** Como cliente que origina un crédito de vivienda con un banco aliado, quiero autorizar de forma explícita e informada la consulta de mis datos de Open Finance y Open Data, para que Solventa calcule mi oferta con mi información financiera real.

**Criterios de aceptación:**

- Cuando el cliente llega al paso de consentimiento, el sistema debe mostrarle de forma clara qué datos se consultarán, de qué fuentes y con qué propósito, antes de permitirle continuar.
- Cuando el cliente otorga el consentimiento, este debe quedar registrado con el titular, el alcance, la fecha y hora y el canal, y esa evidencia debe poder consultarse posteriormente.
- Cuando el cliente no otorga el consentimiento, el sistema no debe consultar ninguna fuente de Open Finance ni de Open Data.
- El registro del consentimiento debe ser inmutable: no debe poder modificarse ni eliminarse una vez creado.

### HU-W1.2-02: Cálculo del perfil de riesgo individualizado

| Campo | Detalle |
|---|---|
| ID | HU-W1.2-02 |
| Nombre | Cálculo del perfil de riesgo individualizado |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.2 — Generación de oferta personalizada de vida hipotecario |
| Estimación | 8 SP |

**Descripción:** Como cliente que origina un crédito de vivienda, quiero que mi perfil de riesgo se calcule combinando señales de mi vida financiera (Open Finance) y fuentes públicas (Open Data), para recibir un precio ajustado a mi realidad y no una tarifa estándar por edad y monto.

**Criterios de aceptación:**

- Cuando existe un consentimiento vigente del cliente, el sistema debe consultar las fuentes de Open Finance y Open Data a través de la capa de adaptadores y calcular el perfil de riesgo individualizado.
- Cuando el perfil se calcula, deben quedar registrados los datos y las reglas utilizadas (linaje del cálculo), de modo que el resultado pueda reconstruirse posteriormente.
- Cuando una fuente externa falla o supera el umbral de latencia definido, el cálculo debe continuar con el último perfil estimado disponible en caché, sin interrumpir el flujo del crédito.
- Cuando no existe un consentimiento vigente, el cálculo con fuentes externas no debe ejecutarse en ningún caso.

### HU-W1.2-03: Entrega de la oferta personalizada en el flujo de originación

| Campo | Detalle |
|---|---|
| ID | HU-W1.2-03 |
| Nombre | Entrega de la oferta personalizada en el flujo de originación |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.2 — Generación de oferta personalizada de vida hipotecario |
| Estimación | 5 SP |

**Descripción:** Como cliente que origina un crédito de vivienda, quiero recibir la oferta personalizada de seguro de vida hipotecario en el mismo flujo de originación del crédito, para contratar la cobertura sin salir del trámite del banco.

**Criterios de aceptación:**

- Cuando el perfil de riesgo está calculado, el sistema debe generar la oferta (prima, coberturas, condiciones y vigencia) y presentarla dentro del mismo recorrido de originación del crédito.
- La oferta debe quedar ligada al perfil y a las reglas que la sustentan, de modo que pueda explicarse y auditarse después.
- Cuando la oferta se generó en modo degradado (con perfil de caché), el sistema debe dejar registrada esa condición.
- Cuando la vigencia de la oferta expira, la oferta no debe poder aceptarse y el sistema debe requerir generarla de nuevo.

## Web — Épica 1 · F1.3: Emisión de la póliza tras la aceptación de la oferta

**Propósito de la feature:** Completar la emisión de la póliza cuando el cliente acepta la oferta, generando el documento contractual, cobrando la prima, activando la cobertura y notificando al cliente, sin intervención manual redundante.

### HU-W1.3-01: Aceptación de la oferta y disparo de la emisión

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-01 |
| Nombre | Aceptación de la oferta y disparo de la emisión |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |

**Descripción:** Como cliente, quiero aceptar la oferta vigente que recibí, para que la suscripción se ejecute y la emisión de mi póliza comience de inmediato, sin trámites adicionales.

**Criterios de aceptación:**

- Cuando el cliente acepta una oferta vigente, el sistema debe registrar la aceptación (oferta, fecha y hora, canal) y ejecutar la suscripción automática.
- Cuando la suscripción automática acepta el riesgo, el flujo de emisión debe iniciar de inmediato, sin intervención manual.
- Cuando la suscripción enruta el caso a decisión humana, este debe llegar a la bandeja del asesor (HU-W1.1-02) y el cliente debe ver su solicitud en estado de revisión.
- Cuando la oferta está vencida, la aceptación debe rechazarse informándole al cliente el motivo.
- La aceptación registrada no debe perderse ante fallas de dependencias posteriores: el flujo debe poder reanudarse desde ese punto.

### HU-W1.3-02: Cobro de la prima y activación de la cobertura

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-02 |
| Nombre | Cobro de la prima y activación de la cobertura |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |

**Descripción:** Como cliente, quiero pagar la prima en el mismo flujo a través de la pasarela de pago, para que mi cobertura quede activa inmediatamente después del pago.

**Criterios de aceptación:**

- Cuando la suscripción queda aprobada, el sistema debe solicitar el cobro de la prima a través de la pasarela de pago, dentro del mismo flujo.
- Cuando el pago se confirma, la cobertura debe activarse de inmediato y el nuevo estado contractual debe reflejarse tanto para el equipo interno como en los canales de autoservicio del cliente.
- Cuando el pago es rechazado, la emisión debe quedar en estado de excepción visible para operaciones (HU-W1.3-04), sin perder la aceptación del cliente.
- Cuando la pasarela de pago no responde, el cobro debe reintentarse de forma controlada y la emisión debe quedar diferida como excepción, sin afectar el resto de la plataforma.

### HU-W1.3-03: Documento contractual y notificación de emisión

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-03 |
| Nombre | Documento contractual y notificación de emisión |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 3 SP |

**Descripción:** Como asegurado, quiero recibir el documento contractual de mi póliza y la confirmación de su emisión, para tener evidencia formal e inmediata de mi cobertura.

**Criterios de aceptación:**

- Cuando la cobertura se activa, el sistema debe generar el documento contractual de la póliza con sus condiciones.
- Cuando el documento se genera, el cliente debe recibir la notificación de la emisión con acceso al documento.
- El documento debe quedar asociado a la póliza y disponible para consulta posterior, tanto del asegurado como del equipo interno.
- Cuando no se presentan excepciones, el recorrido completo (aceptación → cobro → activación → documento → notificación) debe completarse sin ninguna intervención manual.

### HU-W1.3-04: Monitoreo de emisiones y gestión de excepciones

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-04 |
| Nombre | Monitoreo de emisiones y gestión de excepciones |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |

**Descripción:** Como analista de operaciones, quiero consultar en una vista centralizada el estado de las emisiones en curso y sus excepciones (por ejemplo, pago rechazado o dependencia externa caída), para intervenir únicamente cuando el flujo automático no pudo completarse.

**Criterios de aceptación:**

- Cuando el analista accede a la vista, debe ver las emisiones en curso con su estado actual (aceptada, en cobro, activa, notificada, en excepción) reflejado en tiempo real.
- Cuando una emisión falla (pago rechazado, dependencia externa caída), debe aparecer como excepción con el motivo de la falla.
- Cuando el analista lo indica, el sistema debe permitir reintentar el paso fallido o gestionar el caso manualmente, y la acción debe quedar registrada con su autor y fecha.
- La vista debe permitir filtrar por estado y por rango de fechas; cuando no hay emisiones en el filtro, debe mostrarse vacía sin errores.
- Las emisiones que fluyen sin excepciones no deben requerir ninguna acción del analista.

## Web — Épica 1 · F1.4: Gestión de modificaciones y endosos

**Propósito de la feature:** Habilitar cambios controlados sobre una póliza vigente (beneficiarios, sumas aseguradas, datos del asegurado), dejando trazabilidad de cada endoso para auditoría posterior.

### HU-W1.4-01: Solicitud de modificación por el asegurado (autogestión)

| Campo | Detalle |
|---|---|
| ID | HU-W1.4-01 |
| Nombre | Solicitud de modificación por el asegurado (autogestión) |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.4 — Gestión de modificaciones y endosos |
| Estimación | 3 SP |

**Descripción:** Como asegurado, quiero solicitar en línea cambios sobre mi póliza vigente (beneficiarios, sumas aseguradas o mis datos personales), para mantener mi cobertura al día sin depender de un asesor.

**Criterios de aceptación:**

- Cuando el asegurado autenticado entra a su póliza vigente, debe poder seleccionar el tipo de cambio (beneficiarios, sumas aseguradas o datos personales) y capturar la información nueva.
- Cuando el asegurado radica la solicitud, debe recibir la confirmación con su identificador y poder consultar su estado (radicada, en revisión, aplicada o rechazada).
- Cuando la información capturada es inválida o está incompleta, el sistema debe señalarlo antes de permitir radicar la solicitud.
- Solo el titular autenticado de la póliza debe poder solicitar cambios sobre ella; en ningún caso debe poder hacerlo sobre pólizas de otros asegurados.

### HU-W1.4-02: Aplicación controlada del endoso

| Campo | Detalle |
|---|---|
| ID | HU-W1.4-02 |
| Nombre | Aplicación controlada del endoso |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.4 — Gestión de modificaciones y endosos |
| Estimación | 5 SP |

**Descripción:** Como analista de operaciones, quiero revisar y aplicar endosos sobre una póliza vigente con las validaciones de negocio correspondientes, para que cada cambio quede controlado y el nuevo estado contractual se refleje de inmediato en todos los canales.

**Criterios de aceptación:**

- Cuando llega una solicitud de modificación, el analista debe poder revisarla con la información del cambio solicitado y de la póliza afectada.
- Cuando el analista aplica el endoso, deben ejecutarse las validaciones de negocio correspondientes; si alguna falla, el endoso no debe aplicarse y el motivo debe quedar registrado.
- Cuando el endoso se aplica, el nuevo estado contractual debe reflejarse de inmediato en todos los canales (equipo interno y autoservicio del cliente), sin inconsistencias entre ellos.
- Cada endoso aplicado debe quedar registrado con su autor, la fecha y el detalle del cambio (valor anterior y valor nuevo).
- Cuando el analista decide (aplicar o rechazar), el asegurado debe ver el estado actualizado de su solicitud.

### HU-W1.4-03: Historial de endosos para auditoría

| Campo | Detalle |
|---|---|
| ID | HU-W1.4-03 |
| Nombre | Historial de endosos para auditoría |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.4 — Gestión de modificaciones y endosos |
| Estimación | 2 SP |

**Descripción:** Como analista de operaciones, quiero consultar el historial completo de endosos de una póliza (qué cambió, quién lo hizo y cuándo), para sustentar auditorías posteriores sin reconstrucciones manuales.

**Criterios de aceptación:**

- Cuando el analista consulta una póliza, debe poder ver la línea de tiempo completa de sus endosos en orden cronológico.
- Cada entrada del historial debe mostrar qué cambió (valor anterior y valor nuevo), quién realizó el cambio y cuándo.
- El historial debe ser de solo lectura: sus entradas no deben poder editarse ni eliminarse.
- El historial debe incluir el 100 % de los endosos aplicados a la póliza; cuando la póliza no tiene endosos, debe mostrarse vacío sin errores.

## Web — Épica 1 · F1.5: Renovación de pólizas

**Propósito de la feature:** Permitir al cliente o al asesor extender la vigencia de una póliza próxima a vencer, recotizando las condiciones cuando aplique y emitiendo el certificado renovado.

### HU-W1.5-01: Consulta de pólizas próximas a vencer

| Campo | Detalle |
|---|---|
| ID | HU-W1.5-01 |
| Nombre | Consulta de pólizas próximas a vencer |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.5 — Renovación de pólizas |
| Estimación | 2 SP |

**Descripción:** Como asesor de Solventa, quiero consultar las pólizas próximas a vencer, para gestionar a tiempo su renovación con los clientes.

**Criterios de aceptación:**

- Cuando el asesor accede al listado, debe ver las pólizas próximas a vencer con su fecha de vencimiento y su estado.
- El asesor debe poder filtrar el listado por rango de fechas de vencimiento.
- Cuando no hay pólizas en el rango seleccionado, el listado debe mostrarse vacío sin errores.
- Desde el listado, el asesor debe poder iniciar la renovación asistida de una póliza (HU-W1.5-03).

### HU-W1.5-02: Renovación en línea por el asegurado

| Campo | Detalle |
|---|---|
| ID | HU-W1.5-02 |
| Nombre | Renovación en línea por el asegurado |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.5 — Renovación de pólizas |
| Estimación | 3 SP |

**Descripción:** Como asegurado, quiero renovar desde el portal mi póliza próxima a vencer, aceptando las condiciones recotizadas cuando apliquen, para extender mi cobertura sin interrupciones.

**Criterios de aceptación:**

- Cuando el asegurado entra a su póliza próxima a vencer, debe ver las condiciones de la renovación (recotizadas cuando aplique) antes de aceptarla.
- Cuando el asegurado acepta, deben ejecutarse el cobro y la emisión del certificado renovado reutilizando el flujo de emisión (F1.3), y la vigencia debe extenderse sin interrupción de la cobertura.
- Cuando la póliza no está dentro de la ventana de renovación, la opción de renovar no debe estar disponible.
- Cuando el pago falla, la renovación debe quedar como excepción visible para operaciones, sin perder la solicitud del asegurado.

### HU-W1.5-03: Renovación asistida con recotización

| Campo | Detalle |
|---|---|
| ID | HU-W1.5-03 |
| Nombre | Renovación asistida con recotización |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.5 — Renovación de pólizas |
| Estimación | 3 SP |

**Descripción:** Como asesor de Solventa, quiero recotizar las condiciones de una póliza próxima a vencer y formalizar su renovación en nombre del cliente, registrando la aceptación que él me dio, para conservar su cobertura con condiciones actualizadas.

**Criterios de aceptación:**

- Cuando el asesor selecciona una póliza próxima a vencer, debe poder recotizar sus condiciones con el motor de rating y ver las condiciones resultantes.
- Cuando el cliente manifiesta su acuerdo, el asesor debe registrar esa aceptación (fecha y medio por el que el cliente la dio) antes de poder formalizar la renovación.
- Cuando el asesor formaliza la renovación, deben dispararse el cobro y la emisión del certificado renovado reutilizando el flujo de emisión (F1.3).
- La renovación debe quedar registrada con el asesor que la gestionó, la fecha, la aceptación del cliente y las condiciones aplicadas.
- Cuando la recotización opera en modo degradado (fuentes externas no disponibles), debe usarse el último perfil disponible en caché y el sistema debe informárselo al asesor.

## Web — Épica 1 · F1.6: Cancelaciones y reembolsos

**Propósito de la feature:** Procesar la cancelación de una póliza a solicitud del cliente o por incumplimiento, calculando automáticamente el prorrateo de prima a reembolsar.

### HU-W1.6-01: Cancelación de póliza con reembolso prorrateado

| Campo | Detalle |
|---|---|
| ID | HU-W1.6-01 |
| Nombre | Cancelación de póliza con reembolso prorrateado |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.6 — Cancelaciones y reembolsos |
| Estimación | 3 SP |

**Descripción:** Como cliente con una póliza activa, quiero solicitar la cancelación de mi póliza, para que el sistema calcule automáticamente el prorrateo de la prima no consumida y procese mi reembolso.

**Criterios de aceptación:**

- Cuando el cliente solicita la cancelación de una póliza activa, el sistema debe calcular el prorrateo de la prima según el tiempo de cobertura no utilizado y mostrar el monto a reembolsar antes de confirmar.
- Cuando el cliente confirma la cancelación, la póliza debe cambiar a estado "Cancelada" y el reembolso debe quedar registrado con su monto, fecha y método de pago asociado.

### HU-W1.6-02: Cancelación de póliza por incumplimiento de pago

| Campo | Detalle |
|---|---|
| ID | HU-W1.6-02 |
| Nombre | Cancelación de póliza por incumplimiento de pago |
| Épica | Épica 1 Web — Originación y ciclo de vida de la póliza |
| Feature | F1.6 — Cancelaciones y reembolsos |
| Estimación | 3 SP |

**Descripción:** Como asesor de solventa, quiero que una póliza se cancele automáticamente cuando el cliente incumple el pago de la prima, para dejar de asumir riesgo sobre una cobertura no pagada.

**Criterios de aceptación:**

- Cuando se supera el plazo de gracia sin pago, el sistema debe cancelar la póliza automáticamente.
- Cuando la cancelación es por incumplimiento, el sistema no debe generar reembolso y debe notificar al cliente el motivo.

## Web — Épica 2 · F2.1: Radicación y seguimiento de siniestros por el asegurado

**Propósito de la feature:** Permitir al cliente reportar un siniestro desde el portal, adjuntar los soportes requeridos y consultar el estado de su trámite en cada etapa.

### HU-W2.1-01: Radicación de siniestro con soportes

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-01 |
| Nombre | Radicación de siniestro con soportes |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 3 SP |

**Descripción:** Como cliente con una póliza activa, quiero radicar un siniestro adjuntando los soportes requeridos, para que el caso quede creado con estado "Activo".

**Criterios de aceptación:**

- Cuando el cliente radica un siniestro sobre una póliza activa y adjunta los soportes exigidos, el caso debe crearse con estado "Activo".
- Cuando faltan soportes obligatorios, el sistema debe impedir el envío y señalar cuáles faltan.

### HU-W2.1-02: Consulta de estado del siniestro por el cliente

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-02 |
| Nombre | Consulta de estado del siniestro por el cliente |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 2 SP |

**Descripción:** Como cliente, quiero consultar el estado de mi siniestro en cada etapa, para no depender de llamadas telefónicas.

**Criterios de aceptación:**

- Cuando el cliente consulta un siniestro radicado, debe ver el estado actual y la fecha del último cambio.
- Cuando el estado cambia, el cambio debe quedar reflejado en el portal sin un retraso mayor a unos minutos.

### HU-W2.1-03: Intervención del asesor en la aprobación de la radicación

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-03 |
| Nombre | Intervención del asesor en la aprobación de la radicación |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 3 SP |

**Descripción:** Como asesor de siniestros, quiero revisar una radicación entrante y aprobarla o devolverla al cliente indicando qué falta, para asegurar que solo se radiquen casos con información completa y válida.

**Criterios de aceptación:**

- Cuando el asesor abre una radicación pendiente de revisión, debe ver los datos reportados y los soportes adjuntos, para poder tomar una decisión.
- Cuando el asesor aprueba la radicación, el caso debe pasar a estado "En evaluación" y entrar a la cola de triage.
- Cuando el asesor devuelve la radicación, debe registrar el motivo y los soportes faltantes, y el caso debe pasar a estado "Devuelto al cliente".

### HU-W2.1-04: Edición de la radicación devuelta por el cliente

| Campo | Detalle |
|---|---|
| ID | HU-W2.1-04 |
| Nombre | Edición de la radicación devuelta por el cliente |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.1 — Radicación y seguimiento de siniestros por el asegurado |
| Estimación | 3 SP |

**Descripción:** Como cliente, quiero corregir y completar una radicación que fue devuelta, para subsanar lo que falta sin tener que reportar el siniestro desde cero.

**Criterios de aceptación:**

- Cuando el cliente abre un siniestro en estado "Devuelto al cliente", debe ver el motivo de la devolución, poder editar los datos y adjuntar los soportes faltantes conservando la información ya diligenciada.
- Cuando el cliente reenvía la radicación corregida, el caso debe volver a estado "Activo" para revisión del asesor.
- Cada edición debe quedar registrada con su fecha y autor, para efectos de trazabilidad.

## Web — Épica 2 · F2.2: Priorización automática de siniestros entrantes (triage)

**Propósito de la feature:** Clasificar y priorizar los siniestros entrantes según severidad, monto estimado y tiempo de respuesta comprometido, para que el equipo atienda primero los casos más urgentes y ejecute los pagos de forma manual o automática.

### HU-W2.2-01: Cálculo automático de prioridad del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-W2.2-01 |
| Nombre | Cálculo automático de prioridad del siniestro |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.2 — Priorización automática de siniestros entrantes (triage) |
| Estimación | 8 SP |

**Descripción:** Como analista de operaciones, quiero que cada siniestro entrante reciba automáticamente un nivel de prioridad según severidad y monto estimado, para atender primero los casos clasificados como Triage 1.

**Criterios de aceptación:**

- Cuando un siniestro es radicado, el sistema debe calcular su nivel de prioridad (Triage 1, 2 o 3) según las reglas de severidad y monto estimado, sin intervención manual.
- Cuando cambia información relevante del caso, el nivel de prioridad debe recalcularse.

### HU-W2.2-02: Reordenamiento de cola de trabajo según prioridad

| Campo | Detalle |
|---|---|
| ID | HU-W2.2-02 |
| Nombre | Reordenamiento de cola de trabajo según prioridad |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.2 — Priorización automática de siniestros entrantes (triage) |
| Estimación | 2 SP |

**Descripción:** Como analista de operaciones, quiero ver la cola de siniestros ordenada por prioridad, para atender primero los casos más urgentes.

**Criterios de aceptación:**

- Cuando el equipo evaluador consulta la cola, los casos con Triage 1 deben aparecer primero, ordenados por tiempo de radicación.
- Cuando un caso cambia de prioridad, su posición en la cola debe actualizarse.

### HU-W2.2-03: Evaluación, aprobación y pago del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-W2.2-03 |
| Nombre | Evaluación, aprobación y pago del siniestro |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.2 — Priorización automática de siniestros entrantes (triage) |
| Estimación | 5 SP |

**Descripción:** Como analista de operaciones, quiero evaluar un siniestro de la cola de trabajo y registrar su aprobación o rechazo, ejecutando el pago de la indemnización cuando corresponda, para resolver el caso hasta el pago como lo promete el proceso de atención.

**Criterios de aceptación:**

- Cuando el analista abre un siniestro de la cola, debe ver la información del caso, sus soportes y, si existe, el resultado de la intervención del prestador, para tomar la decisión.
- Cuando el analista aprueba el siniestro, debe registrar el monto aprobado y el sistema debe ejecutar el pago de la indemnización a través de la pasarela de pagos, cambiando el caso a estado "Pagado".
- Cuando el analista rechaza el siniestro, debe registrar el motivo y el caso debe cambiar a estado "Rechazado", notificando al cliente.
- Cuando el pago falla, el caso debe quedar en estado de excepción con el motivo, sin perder la aprobación registrada, y debe poder reintentarse.
- Cada decisión (aprobación o rechazo) debe quedar registrada con su autor, fecha, monto y motivo, para auditoría posterior.

## Web — Épica 2 · F2.3: Asignación y seguimiento de peritos y talleres

**Propósito de la feature:** Asignar el siniestro al prestador adecuado según ubicación y especialidad, y hacer seguimiento de su intervención hasta el cierre del caso.

### HU-W2.3-01: Asignación de prestador más cercano

| Campo | Detalle |
|---|---|
| ID | HU-W2.3-01 |
| Nombre | Asignación de prestador más cercano |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.3 — Asignación y seguimiento de peritos y talleres |
| Estimación | 8 SP |

**Descripción:** Como analista de operaciones, quiero que un siniestro que requiere perito se asigne al prestador más cercano, para que intervenga en el caso y se pueda dar solución oportuna.

**Criterios de aceptación:**

- Cuando se radica un siniestro que requiere evaluación en sitio, el sistema debe capturar y almacenar las coordenadas geográficas del incidente.
- Cuando no se logran capturar las coordenadas, el sistema debe permitir registrar la dirección del incidente como alternativa.
- Cuando el sistema busca prestadores, debe calcular la distancia entre las coordenadas del incidente y las de cada prestador disponible.
- Cuando hay varios prestadores disponibles con la especialidad requerida, el sistema debe asignar el que esté a menor distancia del incidente.
- Cuando no hay prestadores disponibles dentro del radio inicial de búsqueda, el sistema debe ampliar el radio y repetir la búsqueda.
- Cuando se realiza la asignación, el prestador debe recibir el caso con las coordenadas del incidente para poder desplazarse al sitio.

### HU-W2.3-02: Seguimiento y cierre del caso tras intervención

| Campo | Detalle |
|---|---|
| ID | HU-W2.3-02 |
| Nombre | Seguimiento y cierre del caso tras intervención |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.3 — Asignación y seguimiento de peritos y talleres |
| Estimación | 3 SP |

**Descripción:** Como analista de operaciones, quiero hacer seguimiento a la intervención del prestador hasta el cierre del caso, para asegurar que el siniestro se resuelva completamente.

**Criterios de aceptación:**

- Cuando el prestador actualiza el estado de su intervención, el caso debe reflejar ese avance.
- Cuando la intervención finaliza, el caso debe poder cerrarse dejando registro del resultado.

### HU-W2.3-03: Atención de solicitudes de asistencia entrantes

| Campo | Detalle |
|---|---|
| ID | HU-W2.3-03 |
| Nombre | Atención de solicitudes de asistencia entrantes |
| Épica | Épica 2 Web — Atención y resolución de siniestros |
| Feature | F2.3 — Asignación y seguimiento de peritos y talleres |
| Estimación | 3 SP |

**Descripción:** Como analista de operaciones, quiero ver las solicitudes de asistencia entrantes con la ubicación del asegurado en el mapa y despachar al prestador más cercano que me sugiere el sistema, para resolver la solicitud mientras atiendo la llamada.

**Criterios de aceptación:**

- Cuando llega una solicitud de asistencia desde la aplicación móvil, debe aparecer de inmediato en la bandeja de solicitudes entrantes con la ubicación del asegurado, su póliza y la hora de la solicitud.
- Cuando el analista abre la solicitud, el sistema debe mostrarle el prestador más cercano sugerido, calculado con el mismo mecanismo de asignación por distancia y especialidad (HU-W2.3-01).
- Cuando el analista confirma el despacho, el prestador debe recibir el caso con las coordenadas del asegurado y la solicitud debe cambiar a estado "Despachada".
- Cuando el analista resuelve la solicitud por otro medio (por ejemplo, durante la llamada), debe poder cerrarla registrando el motivo de la resolución.
- Cada solicitud atendida debe quedar registrada con el analista, la hora de atención y el prestador despachado, para trazabilidad.

## Web — Épica 3 · F3.1: Incorporación de socios y gestión de credenciales

**Propósito de la feature:** Facilitar la incorporación de nuevos aliados, administrando la generación de credenciales y tokens de acceso, la asignación de límites de consumo y el aislamiento de recursos, para garantizar un funcionamiento seguro e independiente por cada socio.

### HU-W3.1-01: Generación de credenciales para socio nuevo

| Campo | Detalle |
|---|---|
| ID | HU-W3.1-01 |
| Nombre | Generación de credenciales para socio nuevo |
| Épica | Épica 3 Web — Gestión B2B para socios comerciales |
| Feature | F3.1 — Incorporación de socios y gestión de credenciales |
| Estimación | 5 SP |

**Descripción:** Como socio comercial nuevo aprobado, quiero que se generen mis credenciales de acceso, para operar con una cuota de transacciones y un aislamiento de recursos propios que no dependan de otros socios.

**Criterios de aceptación:**

- Cuando un socio es aprobado, el sistema debe generar credenciales únicas con una cuota de transacciones asignada y recursos aislados de los demás socios.
- Cuando el socio excede su cuota asignada, sus peticiones deben limitarse sin afectar el consumo de los demás socios activos.

### HU-W3.1-02: Gestión del ciclo de vida de credenciales y baja del socio

| Campo | Detalle |
|---|---|
| ID | HU-W3.1-02 |
| Nombre | Gestión del ciclo de vida de credenciales y baja del socio |
| Épica | Épica 3 Web — Gestión B2B para socios comerciales |
| Feature | F3.1 — Incorporación de socios y gestión de credenciales |
| Estimación | 3 SP |

**Descripción:** Como analista de Operaciones, quiero terminar el acuerdo comercial con un socio —ya sea por solicitud del propio socio o por decisión de Solventa, para cerrar la relación de forma ordenada sin afectar a los demás socios ni a las pólizas ya emitidas por ese canal.

**Criterios de aceptación:**

- Cuando un socio solicita terminar el acuerdo, el administrador debe poder registrar la baja indicando la fecha efectiva.
- Cuando Solventa detecta un mal uso de la API por parte de un socio, el administrador debe poder terminar el acuerdo de forma inmediata.
- Cuando se termina un acuerdo, el sistema debe registrar el motivo —solicitud del socio o decisión de Solventa— junto con la fecha.
- Cuando se termina un acuerdo, las credenciales del socio deben quedar inhabilitadas y su acceso a la API debe cortarse.
- Cuando se corta el acceso de un socio, los demás socios activos no deben verse afectados.
- Cuando un socio queda dado de baja, las pólizas ya emitidas por ese canal deben permanecer vigentes y gestionables por Solventa.

## Web — Épica 3 · F3.2: Tablero de desempeño de integraciones para socios

**Propósito de la feature:** Proporcionar indicadores en tiempo real que permitan a los socios conocer el volumen de cotizaciones, las pólizas emitidas, las tasas de conversión y el desempeño de sus integraciones, incluyendo métricas de disponibilidad y tiempos de respuesta.

### HU-W3.2-01: Ver resumen de volumen de cotizaciones y pólizas emitidas

| Campo | Detalle |
|---|---|
| ID | HU-W3.2-01 |
| Nombre | Ver resumen de volumen de cotizaciones y pólizas emitidas |
| Épica | Épica 3 Web — Gestión B2B para socios comerciales |
| Feature | F3.2 — Tablero de desempeño de integraciones para socios |
| Estimación | 3 SP |

**Descripción:** Como socio comercial de Solventa, quisiera ver en el tablero un resumen con el volumen de cotizaciones solicitadas y las pólizas emitidas en un rango de tiempo seleccionable, para conocer el rendimiento agregado de mi integración con Solventa y tomar decisiones de negocio basadas en datos reales.

**Criterios de aceptación:**

- Cuando el socio accede al tablero, debe ver tarjetas de resumen con: total de cotizaciones solicitadas, total de pólizas emitidas y tasa de conversión (pólizas / cotizaciones × 100), correspondientes al rango de fechas seleccionado.
- Cuando el socio cambia el rango de fechas (opciones: hoy, últimos 7 días, últimos 30 días, rango personalizado), las métricas deben actualizarse.
- Cuando el rango de fechas seleccionado no tiene datos, el sistema debe mostrar el valor "0" en las métricas, sin mostrar errores.
- Los datos mostrados deben corresponder únicamente al socio autenticado; en ningún caso se deben exponer datos de otros socios.

### HU-W3.2-02: Ver cotizaciones y pólizas emitidas por producto de seguro

| Campo | Detalle |
|---|---|
| ID | HU-W3.2-02 |
| Nombre | Ver cotizaciones y pólizas emitidas por producto de seguro |
| Épica | Épica 3 Web — Gestión B2B para socios comerciales |
| Feature | F3.2 — Tablero de desempeño de integraciones para socios |
| Estimación | 2 SP |

**Descripción:** Como socio comercial de Solventa, quisiera ver cuántas cotizaciones y pólizas emitidas se han generado por cada tipo de producto de seguro activo en mi integración, para identificar cuáles productos tienen mayor aceptación en mi canal y enfocar mis esfuerzos comerciales.

**Criterios de aceptación:**

- Cuando el socio accede a la sección de detalle por producto del tablero, debe ver una tabla con el número de cotizaciones y el número de pólizas emitidas por cada producto de seguro activo en su integración.
- Cuando un producto no tiene cotizaciones en el período seleccionado, ambos valores deben mostrarse como "Sin datos" y no como "0", para evitar interpretaciones erróneas.
- Los productos deben ordenarse de mayor a menor número de pólizas emitidas de forma predeterminada, con opción de reordenar por nombre.
- Los datos deben respetar el mismo rango de fechas seleccionado en el resumen general (HU-W3.2-01).

### HU-W3.2-03: Monitorear disponibilidad y tiempos de respuesta de la integración

| Campo | Detalle |
|---|---|
| ID | HU-W3.2-03 |
| Nombre | Monitorear disponibilidad y tiempos de respuesta de la integración |
| Épica | Épica 3 Web — Gestión B2B para socios comerciales |
| Feature | F3.2 — Tablero de desempeño de integraciones para socios |
| Estimación | 5 SP |

**Descripción:** Como socio comercial de Solventa, quisiera ver el estado de disponibilidad y los tiempos de respuesta de la API que utilizo en mi integración, para identificar si mi canal está operando con normalidad o si existe alguna degradación que deba reportar a Solventa.

**Criterios de aceptación:**

- Cuando el socio accede a la sección de desempeño técnico del tablero, debe ver el estado actual de disponibilidad de la API (operativo / degradado / no disponible) y el tiempo de respuesta promedio del período seleccionado.
- Cuando el estado de disponibilidad es "degradado" o "no disponible", el indicador debe resaltarse visualmente de forma diferenciada respecto al estado normal, para que el socio lo identifique de inmediato.
- Cuando el socio selecciona un período en el tablero, debe poder ver el historial de incidentes de disponibilidad ocurridos en ese período, con fecha, hora de inicio y estado de resolución de cada uno.
- Cuando no se han registrado incidentes en el período seleccionado, el sistema debe mostrar un mensaje indicando que la integración operó sin interrupciones.

## Web — Épica 4 · F4.1: Auditoría de decisiones de suscripción y pricing

**Propósito de la feature:** Reconstruir, para cualquier póliza, qué datos y reglas llevaron a un precio o a una decisión de aceptación o rechazo del riesgo.

### HU-W4.1-01: Buscar y consultar el registro de auditoría de una póliza

| Campo | Detalle |
|---|---|
| ID | HU-W4.1-01 |
| Nombre | Buscar y consultar el registro de auditoría de una póliza |
| Épica | Épica 4 Web — Analítica, cumplimiento y trazabilidad |
| Feature | F4.1 — Auditoría de decisiones de suscripción y pricing |
| Estimación | 5 SP |

**Descripción:** Como analista de operaciones, quisiera buscar una póliza por su identificador y consultar el registro completo de auditoría de su proceso de suscripción, para reconstruir con exactitud qué datos de entrada y qué reglas de rating determinaron el precio y la decisión de aceptación o rechazo del riesgo.

**Criterios de aceptación:**

- Cuando el usuario ingresa un identificador de póliza válido y realiza la búsqueda, el sistema debe mostrar el registro de auditoría correspondiente.
- Cuando el usuario ingresa un identificador de póliza que no existe en el sistema, debe mostrarse un mensaje claro indicando que no se encontraron resultados, sin exponer información interna del sistema.
- El registro de auditoría debe incluir, como mínimo: fecha y hora de la solicitud de suscripción (con zona horaria), versión del motor de rating utilizado, lista de fuentes de datos consultadas (Open Finance, Open Data, KYC) con el valor devuelto por cada fuente, reglas de rating aplicadas con su orden de ejecución y el valor de salida de cada regla, prima calculada y decisión final (aceptado / rechazado / diferido con motivo).
- El registro de auditoría debe ser de solo lectura; el sistema no debe permitir modificación de ningún campo.

### HU-W4.1-02: Exportar el registro de auditoría de una decisión de suscripción

| Campo | Detalle |
|---|---|
| ID | HU-W4.1-02 |
| Nombre | Exportar el registro de auditoría de una decisión de suscripción |
| Épica | Épica 4 Web — Analítica, cumplimiento y trazabilidad |
| Feature | F4.1 — Auditoría de decisiones de suscripción y pricing |
| Estimación | 2 SP |

**Descripción:** Como analista de operaciones, quisiera exportar el registro de auditoría de una decisión de suscripción en formato JSON, para adjuntarlo como evidencia en procesos regulatorios, consultas de reaseguradoras o revisiones internas de calidad.

**Criterios de aceptación:**

- Cuando el usuario visualiza el registro de auditoría de una póliza, debe disponer de un botón "Exportar" que le permita descargar el registro en formato JSON.
- Cuando el usuario selecciona exportar en JSON, el sistema debe entregar el archivo con la estructura de datos completa del registro, incluyendo todos los campos internos, compatible con el esquema publicado en la documentación de la API de auditoría.
- Cada operación de exportación debe quedar registrada en el log de acceso del sistema (quién exportó, qué póliza, en qué formato y en qué momento).
- El sistema no debe permitir exportar registros de pólizas que el usuario no tenga permiso para consultar.

## Web — Épica 4 · F4.2: Gestión de consentimientos de Open Finance (cumplimiento)

**Propósito de la feature:** Visualizar, auditar y revocar los consentimientos de datos financieros otorgados por los clientes, cumpliendo el plazo de revocación efectiva exigido.

### HU-W4.2-01: Consultar el listado de consentimientos de Open Finance de los clientes

| Campo | Detalle |
|---|---|
| ID | HU-W4.2-01 |
| Nombre | Consultar el listado de consentimientos de Open Finance de los clientes |
| Épica | Épica 4 Web — Analítica, cumplimiento y trazabilidad |
| Feature | F4.2 — Gestión de consentimientos de Open Finance (cumplimiento) |
| Estimación | 3 SP |

**Descripción:** Como analista de operaciones, quisiera consultar el listado de todos los consentimientos de Open Finance otorgados por los clientes, filtrando por estado (activo, revocado, vencido) y por fecha de otorgamiento, para tener visibilidad completa del universo de consentimientos vigentes y poder auditar el cumplimiento de la normativa de Finanzas Abiertas.

**Criterios de aceptación:**

- Cuando el usuario de cumplimiento accede a la pantalla de gestión de consentimientos, debe ver una tabla paginada con: identificador del cliente, fecha y hora de otorgamiento del consentimiento, fecha de vencimiento, estado actual (activo / revocado / vencido) y alcance del consentimiento (qué datos financieros fueron autorizados).
- Cuando el usuario aplica el filtro por estado, la tabla debe actualizarse mostrando únicamente los registros que coincidan con el estado seleccionado.
- Cuando el usuario aplica un filtro de rango de fechas de otorgamiento, la tabla debe mostrar únicamente los consentimientos otorgados en ese período.
- Cuando el usuario selecciona un registro de la tabla, debe poder ver el detalle completo del consentimiento: datos del cliente, historial de estados con timestamps, entidades financieras autorizadas y alcance detallado.
- La tabla debe estar paginada para que el usuario pueda navegar por todos los registros disponibles sin perder el contexto del filtro aplicado.

### HU-W4.2-02: Revocar un consentimiento de Open Finance desde el portal de cumplimiento

| Campo | Detalle |
|---|---|
| ID | HU-W4.2-02 |
| Nombre | Revocar un consentimiento de Open Finance desde el portal de cumplimiento |
| Épica | Épica 4 Web — Analítica, cumplimiento y trazabilidad |
| Feature | F4.2 — Gestión de consentimientos de Open Finance (cumplimiento) |
| Estimación | 5 SP |

**Descripción:** Como analista de operaciones, quisiera revocar el consentimiento de Open Finance de un cliente específico desde el portal web, para garantizar el cumplimiento inmediato de una solicitud de revocación del cliente o de una orden regulatoria, dentro del plazo máximo de 5 minutos exigido por la normativa de Finanzas Abiertas.

**Criterios de aceptación:**

- Cuando el usuario de cumplimiento selecciona un consentimiento activo y elige la opción "Revocar", el sistema debe solicitar confirmación explícita de la acción antes de ejecutarla, mostrando el nombre del cliente y el alcance del consentimiento que se revocará.
- Cuando el usuario confirma la revocación, el sistema debe enviar la solicitud de revocación a todas las entidades financieras autorizadas y actualizar el estado del consentimiento en el portal a "Revocado" una vez que la revocación haya sido procesada.
- Cuando la revocación no puede completarse para alguna entidad financiera dentro del plazo de 5 minutos, el sistema debe mostrar una alerta al usuario indicando qué entidades no procesaron la revocación, y debe permitir reintentarla de forma manual.
- El sistema no debe permitir revocar consentimientos que ya se encuentren en estado "Revocado" o "Vencido"; en ese caso debe mostrar un mensaje informativo.
- Solo los usuarios con el rol de "Responsable de cumplimiento" o superior deben tener acceso a la acción de revocación. Mobile

## Móvil — Épica 1 · F1.1: Identidad digital del asegurado con biometría

**Propósito de la feature:** Validar la identidad del cliente en el registro mediante reconocimiento facial o huella con prueba de vida (KYC), y permitirle el acceso posterior con la biometría del dispositivo, evitando la suplantación de identidades.

### HU-M1.1-01: Registrarse en Solventa con verificación de identidad biométrica (KYC)

| Campo | Detalle |
|---|---|
| ID | HU-M1.1-01 |
| Nombre | Registrarse en Solventa con verificación de identidad biométrica (KYC) |
| Épica | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad |
| Feature | F1.1 — Identidad digital del asegurado con biometría |
| Estimación | 8 SP |

**Descripción:** Como nuevo asegurado de Solventa, quisiera registrarme en la aplicación móvil mediante la captura de mi documento de identidad, para verificar mi identidad de forma segura durante el proceso de onboarding y acceder a todos los servicios de la plataforma sin necesidad de desplazarme a una oficina.

**Criterios de aceptación:**

- Cuando el usuario inicia el proceso de registro, la aplicación debe guiarlo paso a paso: captura del documento de identidad (frente y reverso) y confirmación de datos personales extraídos del documento.
- Cuando la verificación KYC es exitosa, el sistema debe activar la cuenta del usuario y redirigirlo automáticamente a la pantalla de inicio de la aplicación.
- Cuando la verificación KYC falla (documento no legible, identidad no verificada, persona en listas restrictivas), el sistema debe informar al usuario del resultado sin revelar el motivo técnico exacto, y ofrecer la opción de contactar al soporte.
- El proceso de captura debe funcionar correctamente en condiciones de iluminación baja, con instrucciones en pantalla para mejorar las condiciones si la calidad de imagen es insuficiente.

### HU-M1.1-02: Autenticarse en la aplicación móvil usando la biometría del dispositivo

| Campo | Detalle |
|---|---|
| ID | HU-M1.1-02 |
| Nombre | Autenticarse en la aplicación móvil usando la biometría del dispositivo |
| Épica | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad |
| Feature | F1.1 — Identidad digital del asegurado con biometría |
| Estimación | 3 SP |

**Descripción:** Como asegurado de Solventa registrado en la aplicación móvil, quisiera iniciar sesión usando la huella dactilar, para acceder de forma rápida y segura sin necesidad de ingresar mi contraseña cada vez.

**Criterios de aceptación:**

- Cuando el usuario abre la aplicación y tiene la biometría del dispositivo habilitada para Solventa, la pantalla de inicio debe mostrar automáticamente el prompt de autenticación biométrica del sistema operativo (Touch ID o equivalente Android).
- Cuando la autenticación biométrica es exitosa, el usuario debe quedar autenticado y ver la pantalla de inicio de la aplicación.
- Cuando la autenticación biométrica falla (huella no reconocida), el sistema debe permitir hasta 3 intentos antes de presentar la opción de autenticarse con contraseña.
- Cuando el dispositivo no tiene biometría configurada o el usuario no ha habilitado la biometría para Solventa, la aplicación debe presentar directamente el formulario de usuario y contraseña.
- El tiempo de expiración de la sesión debe ser de 5 minutos; al cumplirse, el sistema debe solicitar una nueva autenticación.

## Móvil — Épica 1 · F1.2: Billetera de pólizas con consulta sin conexión

**Propósito de la feature:** Permitir la lectura de certificados, coberturas y credenciales sin conexión a internet, sincronizando los datos automáticamente al recuperar señal.

### HU-M1.2-01: Consultar mis pólizas activas y sus coberturas sin conexión a internet

| Campo | Detalle |
|---|---|
| ID | HU-M1.2-01 |
| Nombre | Consultar mis pólizas activas y sus coberturas sin conexión a internet |
| Épica | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad |
| Feature | F1.2 — Billetera de pólizas con consulta sin conexión |
| Estimación | 5 SP |

**Descripción:** Como asegurado de Solventa, quisiera consultar el listado de mis pólizas activas y el detalle de las coberturas de cada una desde mi teléfono sin necesidad de conexión a internet, para poder acceder a esta información en el momento de necesitarla —por ejemplo, al presentar un siniestro en un lugar sin señal— sin depender de la disponibilidad de la red.

**Criterios de aceptación:**

- Cuando el asegurado accede a la sección "Mis pólizas" sin conexión a internet, la aplicación debe mostrar las pólizas y coberturas que fueron sincronizadas durante la última sesión con conexión, indicando claramente la fecha y hora de la última sincronización.
- Cuando el usuario selecciona una póliza en modo sin conexión, debe poder ver: número de póliza, tipo de seguro, vigencia (fecha de inicio y fin), coberturas incluidas con sus montos asegurados, y datos del asegurado principal.
- Cuando el dispositivo recupera conexión a internet mientras la aplicación está en uso, la sincronización de datos debe iniciarse automáticamente en segundo plano sin interrumpir la experiencia del usuario; al completarse, debe actualizarse el indicador de "Última sincronización".
- Cuando la sincronización automática detecta cambios en alguna póliza (modificaciones, renovaciones, cancelaciones), la aplicación debe mostrar una notificación dentro de la app informando al usuario sobre los cambios.

### HU-M1.2-02: Visualizar y compartir el certificado digital de una póliza desde la billetera

| Campo | Detalle |
|---|---|
| ID | HU-M1.2-02 |
| Nombre | Visualizar y compartir el certificado digital de una póliza desde la billetera |
| Épica | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad |
| Feature | F1.2 — Billetera de pólizas con consulta sin conexión |
| Estimación | 3 SP |

**Descripción:** Como asegurado de Solventa, quisiera visualizar el certificado digital de vigencia de cada una de mis pólizas desde la aplicación móvil y poder compartirlo o presentarlo en pantalla sin conexión a internet, para acreditar ante terceros (autoridades, arrendadores, médicos, talleres) que cuento con la cobertura vigente en el momento requerido.

**Criterios de aceptación:**

- Cuando el asegurado selecciona una póliza en la billetera, debe poder acceder a su certificado digital de vigencia, el cual debe mostrar: número de póliza, nombre del asegurado, tipo de cobertura, período de vigencia, nombre de Solventa como aseguradora emisora.
- Cuando el asegurado accede al certificado sin conexión a internet, el sistema debe mostrar el certificado sincronizado localmente.
- Cuando el asegurado quiere compartir el certificado, debe poder enviarlo como archivo PDF a través de las opciones de compartir nativas del sistema operativo (correo, WhatsApp, etc.).

## Móvil — Épica 1 · F1.3: Gestión del consentimiento de Open Finance desde el dispositivo

**Propósito de la feature:** Permitir que el cliente consulte y revoque desde su dispositivo móvil sus consentimientos de Open Finance de manera clara, segura y trazable. La revocación debe realizarse con autenticación biométrica y cumpliendo con los principios establecidos por Habeas Data.

### HU-M1.3-01: Consulta de consentimientos de Open Finance en movilidad

| Campo | Detalle |
|---|---|
| ID | HU-M1.3-01 |
| Nombre | Consulta de consentimientos de Open Finance en movilidad |
| Épica | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad |
| Feature | F1.3 — Gestión del consentimiento de Open Finance desde el dispositivo |
| Estimación | 5 SP |

**Descripción:** Como cliente asegurado de Solventa, quiero consultar desde la aplicación los consentimientos de Open Finance que tengo registrados, para conocer las entidades autorizadas, el alcance, la vigencia y el estado de cada autorización.

**Criterios de aceptación:**

- Al ingresar a la sección "Privacidad y Consentimientos", la aplicación debe mostrar los consentimientos registrados, indicando como mínimo el banco o entidad financiera, la fecha de otorgamiento, la vigencia y el estado actual.
- Al seleccionar un consentimiento, la aplicación debe mostrar su detalle: entidad autorizada, datos o alcance autorizado, finalidad, fecha y hora de otorgamiento, vigencia y estado actual.
- Los consentimientos en estado "Revocado" o "Vencido" deben poder consultarse como historial, claramente diferenciados de los consentimientos activos.
- La consulta debe presentar la información registrada sin permitir modificar el alcance ni el estado del consentimiento desde esa vista.

### HU-M1.3-02: Revocación efectiva del consentimiento en movilidad

| Campo | Detalle |
|---|---|
| ID | HU-M1.3-02 |
| Nombre | Revocación efectiva del consentimiento en movilidad |
| Épica | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad |
| Feature | F1.3 — Gestión del consentimiento de Open Finance desde el dispositivo |
| Estimación | 5 SP |

**Descripción:** Como cliente asegurado de Solventa, quiero revocar desde la aplicación un consentimiento activo de Open Finance, para ejercer mi derecho de Habeas Data y detener el acceso a mis fuentes de información cuando así lo decida.

**Criterios de aceptación:**

- Al seleccionar un consentimiento activo y la opción "Revocar consentimiento", la aplicación debe solicitar una confirmación explícita mediante la autenticación disponible en el dispositivo.
- Una vez confirmada la revocación, el estado del consentimiento debe cambiar a "Revocado" en un tiempo máximo de 5 segundos y el backend debe ser notificado para detener cualquier consulta futura a las fuentes autorizadas.
- Si el dispositivo no tiene conexión a internet, la solicitud de revocación debe almacenarse en una cola local y enviarse automáticamente con prioridad alta cuando se restablezca la conexión.
- Cada revocación debe generar un comprobante digital que pueda ser descargado por el usuario y que incluya la fecha y hora exactas en que finalizó la autorización.

## Móvil — Épica 2 · F2.1: Captura de evidencia con cámara (fotos y video geoetiquetados)

**Propósito de la feature:** Permitir que el cliente documente el siniestro con fotos o video georreferenciados en el momento del hecho, agilizando la evaluación posterior.

### HU-M2.1-01: Captura de evidencia multimedia con geoetiquetado y marca de tiempo

| Campo | Detalle |
|---|---|
| ID | HU-M2.1-01 |
| Nombre | Captura de evidencia multimedia con geoetiquetado y marca de tiempo |
| Épica | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo |
| Feature | F2.1 — Captura de evidencia con cámara (fotos y video geoetiquetados) |
| Estimación | 5 SP |

**Descripción:** Como asegurado que se encuentra en el lugar donde ocurrió un siniestro, quiero tomar fotografías y videos cortos directamente desde la aplicación, incluyendo la ubicación GPS y la fecha y hora de la captura, para enviar evidencia confiable que respalde mi reclamación y facilite su evaluación.

**Criterios de aceptación:**

- Al iniciar la captura de evidencia, la aplicación debe solicitar los permisos necesarios para acceder a la cámara y a la ubicación precisa del dispositivo.
- Al tomar una fotografía o un video de máximo 30 segundos, el sistema debe incluir en los metadatos EXIF la latitud, longitud, altitud, fecha y hora en UTC y un hash que permita verificar la integridad de la evidencia.
- Cuando el tipo de siniestro requiera evidencia tomada directamente en el lugar de los hechos, la aplicación no debe permitir seleccionar fotografías o videos existentes desde la galería del dispositivo.
- Si la precisión del GPS es superior a 50 metros, la aplicación debe informar al usuario antes de realizar la captura para evitar registrar una ubicación poco confiable.
- Las fotografías y videos deben comprimirse en segundo plano antes de ser enviados, con el objetivo de reducir el consumo de datos móviles.

## Móvil — Épica 2 · F2.2: Reporte guiado del siniestro paso a paso

**Propósito de la feature:** Conducir al cliente a través de un formulario adaptativo según el tipo de siniestro, reduciendo errores u omisiones en la información reportada.

### HU-M2.2-01: Asistente guiado adaptativo para radicación de siniestros

| Campo | Detalle |
|---|---|
| ID | HU-M2.2-01 |
| Nombre | Asistente guiado adaptativo para radicación de siniestros |
| Épica | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo |
| Feature | F2.2 — Reporte guiado del siniestro paso a paso |
| Estimación | 3 SP |

**Descripción:** Como asegurado que necesita reportar un siniestro, quiero contar con un formulario que me guíe paso a paso y que se adapte al tipo de póliza y al incidente ocurrido, para ingresar toda la información necesaria sin omitir datos importantes y poder generar correctamente mi radicado.

**Criterios de aceptación:**

- Al iniciar el reporte, la aplicación debe mostrar las etapas correspondientes al proceso: Identificación → Hechos → Evidencias → Declaración.
- Cuando el usuario ingrese información en un campo que condicione el flujo, las siguientes preguntas deben ajustarse automáticamente de acuerdo con la categoría del incidente.
- Si falta un campo obligatorio o no se ha adjuntado la evidencia mínima requerida, el botón para avanzar debe permanecer deshabilitado y mostrar claramente qué información falta.
- Al completar todas las etapas y confirmar la declaración bajo gravedad de juramento, el sistema debe generar un código único de radicado y mostrar un resumen completo del caso.
- La aplicación debe mostrar una barra de progreso que permita al usuario conocer en qué etapa del proceso se encuentra y cuánto le falta para finalizar.

### HU-M2.2-02: Persistencia local de borrador y sincronización offline de siniestros

| Campo | Detalle |
|---|---|
| ID | HU-M2.2-02 |
| Nombre | Persistencia local de borrador y sincronización offline de siniestros |
| Épica | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo |
| Feature | F2.2 — Reporte guiado del siniestro paso a paso |
| Estimación | 8 SP |

**Descripción:** Como asegurado que reporta un siniestro en una zona con poca o ninguna cobertura celular, quiero que la aplicación guarde localmente la información y las evidencias capturadas y las envíe automáticamente cuando vuelva a tener conexión, para no perder mi información ni tener que repetir todo el proceso.

**Criterios de aceptación:**

- Cuando la aplicación detecte que no existe conexión a internet, debe guardar automáticamente el estado del formulario y las evidencias en la base de datos local del dispositivo, utilizando mecanismos como Room/SQLite.
- Si la aplicación se cierra inesperadamente durante el reporte, al abrirla nuevamente debe ofrecer al usuario la posibilidad de continuar desde el punto exacto en el que quedó.
- Cuando se restablezca la conexión, un servicio en segundo plano mediante WorkManager debe sincronizar automáticamente la información con el backend sin bloquear el uso normal de la aplicación.
- Una vez completada correctamente la sincronización, la aplicación debe mostrar una notificación confirmando que el siniestro fue registrado e indicar el número de radicado asignado.
- Si la sincronización falla debido a un error del servidor, el sistema debe realizar nuevos intentos utilizando una estrategia de retroceso exponencial (Exponential Backoff).

## Móvil — Épica 2 · F2.3: Solicitud de asistencia con prestadores cercanos

**Propósito de la feature:** Permitir que el cliente pueda encontrar talleres, grúas, peritos u otros prestadores autorizados cerca de su ubicación y solicitar asistencia directamente desde la aplicación. El objetivo es facilitar la atención en sitio y reducir el tiempo de respuesta ante un siniestro.

### HU-M2.3-01: Solicitud de asistencia con envío de geolocalización y llamada inmediata al asesor

| Campo | Detalle |
|---|---|
| ID | HU-M2.3-01 |
| Nombre | Solicitud de asistencia con envío de geolocalización y llamada inmediata al asesor |
| Épica | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo |
| Feature | F2.3 — Solicitud de asistencia con prestadores cercanos |
| Estimación | 2 SP |

**Descripción:** Como asegurado que sufre un percance o siniestro en sitio, quiero presionar el botón de asistencia para que la aplicación envíe automáticamente mis coordenadas GPS a Solventa e inicie de inmediato una llamada telefónica con un asesor, para recibir atención asistida por voz mientras el operador consulta mi ubicación en la plataforma web y gestiona el envío del prestador correspondiente.

**Criterios de aceptación:**

- Al presionar el botón "Solicitar Asistencia", la aplicación debe validar si el servicio de localización (GPS) y los permisos de ubicación están activos en el dispositivo.
- Si el GPS o los permisos de ubicación están desactivados, la aplicación debe mostrar de inmediato un diálogo del sistema solicitando al usuario encender el GPS o conceder los permisos correspondientes.
- Una vez obtenida la ubicación precisa, la aplicación debe despachar inmediatamente una petición POST al backend de Solventa enviando el identificador de la póliza, la fecha y hora UTC, y las coordenadas geográficas (latitud, longitud y precisión).
- En ese mismo instante, la aplicación debe disparar la llamada telefónica hacia la línea de atención de Solventa utilizando el marcador nativo del dispositivo.
- Si el usuario rechaza encender el GPS o el dispositivo no logra obtener señal de satélite, la aplicación debe proceder igualmente con el disparo de la llamada telefónica para no bloquear la atención de la emergencia.

## Móvil — Épica 2 · F2.4: Consulta del estado del siniestro

**Propósito de la feature:** Mostrar al cliente la línea de tiempo de su siniestro —radicado, en evaluación, aprobado, pagado—, incluida la resolución automática de los siniestros paramétricos, sin necesidad de llamar.

### HU-M2.4-01: Consulta y seguimiento del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-M2.4-01 |
| Nombre | Consulta y seguimiento del siniestro |
| Épica | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo |
| Feature | F2.4 — Consulta del estado del siniestro |
| Estimación | 3 SP |

**Descripción:** Como cliente asegurado, quiero consultar desde la app móvil la línea de tiempo y el detalle de mi siniestro, incluyendo su estado, etapas, fechas y, cuando corresponda, los parámetros que generaron una resolución automática, para conocer en todo momento el avance y resultado de mi trámite sin tener que contactar a la aseguradora.

**Criterios de aceptación:**

- Cuando el cliente autenticado con un siniestro radicado ingresa a "Mis siniestros" y lo selecciona, la app debe mostrar una línea de tiempo con las etapas del siniestro, las etapas cumplidas resaltadas, la etapa actual identificada y la fecha y hora de cada una.
- Cuando el siniestro se encuentra en la etapa "en evaluación", el sistema debe mostrar la fecha de inicio de la evaluación y el tiempo estimado de resolución, si está disponible.
- Cuando un siniestro paramétrico es resuelto automáticamente por un evento externo, la línea de tiempo debe identificar la resolución como automática y mostrar el parámetro objetivo y el valor que generó el pago.
- Cuando se consulta un siniestro paramétrico resuelto automáticamente, el sistema debe distinguir claramente este flujo de un siniestro evaluado manualmente mediante un rótulo o ícono específico.
- Cuando el cliente consulta el siniestro sin conexión a internet, la app debe mostrar la última versión sincronizada de la línea de tiempo junto con un indicador de "última actualización".

### HU-M2.4-02: Manejo de estados vacíos y de degradación en la consulta

| Campo | Detalle |
|---|---|
| ID | HU-M2.4-02 |
| Nombre | Manejo de estados vacíos y de degradación en la consulta |
| Épica | Épica 2 Móvil — Reporte y seguimiento de siniestros en campo |
| Feature | F2.4 — Consulta del estado del siniestro |
| Estimación | 2 SP |

**Descripción:** Como cliente asegurado, quiero recibir un mensaje claro cuando no tengo siniestros radicados o cuando el servicio de consulta no está disponible temporalmente, para entender la situación sin confundirla con un error de la aplicación.

**Criterios de aceptación:**

- Cuando el cliente no tiene siniestros radicados, la app debe mostrar un mensaje indicando que no hay siniestros activos y un acceso directo para radicar uno.
- Cuando el servicio de consulta supera el presupuesto de latencia definido o falla, la app debe mostrar la última información disponible en caché junto con un aviso de que podría no estar actualizada.

## Móvil — Épica 3 · F3.1: Notificación push del pago paramétrico automático

**Propósito de la feature:** Avisar al cliente de inmediato cuando un evento externo (retraso de vuelo, evento climático) dispara el pago automático de su siniestro paramétrico.

### HU-M3.1-01: Notificación push del pago paramétrico automático

| Campo | Detalle |
|---|---|
| ID | HU-M3.1-01 |
| Nombre | Notificación push del pago paramétrico automático |
| Épica | Épica 3 Móvil — Notificaciones y experiencia proactiva |
| Feature | F3.1 — Notificación push del pago paramétrico automático |
| Estimación | 5 SP |

**Descripción:** Como cliente asegurado con una cobertura paramétrica, quiero recibir una notificación cuando se ejecute automáticamente el pago de mi siniestro, con la información relevante del evento y acceso directo al detalle del pago, para enterarme oportunamente de lo ocurrido y consultar la información sin tener que buscarla manualmente en la aplicación.

**Criterios de aceptación:**

- Cuando un evento externo supera el umbral configurado y se ejecuta el pago automático, el cliente debe recibir una notificación push en un tiempo menor o igual a 60 segundos desde la confirmación del pago, la cual debe permanecer disponible en el centro de notificaciones de la app.
- Cuando la notificación es generada por un pago paramétrico automático, esta debe incluir el monto pagado, la moneda y una referencia breve al evento que originó el pago, permitiendo al cliente identificar qué ocurrió sin necesidad de ingresar a la aplicación.
- Cuando la aplicación está cerrada o en segundo plano, el sistema operativo debe mostrar la notificación push igualmente, respetando los permisos de notificación otorgados.
- Cuando el usuario selecciona la notificación push, la aplicación debe abrir directamente el detalle del siniestro o pago correspondiente, sin requerir pasos intermedios de navegación.
- Cuando el usuario no ha otorgado permisos de notificaciones push, el sistema debe registrar el evento y mostrarlo en el centro de notificaciones dentro de la app en su próximo ingreso.

## Móvil — Épica 3 · F3.2: Alertas de vencimiento y renovación próxima

**Propósito de la feature:** Recordar al cliente con anticipación que su póliza está por vencer, dándole tiempo para decidir si renueva o modifica su cobertura.

### HU-M3.2-01: Alertas anticipadas de vencimiento de póliza

| Campo | Detalle |
|---|---|
| ID | HU-M3.2-01 |
| Nombre | Alertas anticipadas de vencimiento de póliza |
| Épica | Épica 3 Móvil — Notificaciones y experiencia proactiva |
| Feature | F3.2 — Alertas de vencimiento y renovación próxima |
| Estimación | 3 SP |

**Descripción:** Como cliente asegurado, quiero recibir alertas con anticipación (30, 15 y 5 días antes) de que mi póliza está por vencer, para tener tiempo suficiente para decidir si la renuevo o modifico mi cobertura.

**Criterios de aceptación:**

- Cuando una póliza activa llega a 30, 15 o 5 días antes de su vencimiento, el sistema debe enviar una notificación push y un mensaje en el centro de notificaciones indicando la fecha exacta de vencimiento.
- Cuando ya se notificó un hito de vencimiento, el sistema no debe repetir esa alerta al llegar nuevamente a la misma fecha.
- Cuando el cliente ya renovó su póliza antes del vencimiento, el sistema no debe enviar nuevas alertas de vencimiento para esa póliza.

### HU-M3.2-02: Acceso directo a la renovación desde la alerta

| Campo | Detalle |
|---|---|
| ID | HU-M3.2-02 |
| Nombre | Acceso directo a la renovación desde la alerta |
| Épica | Épica 3 Móvil — Notificaciones y experiencia proactiva |
| Feature | F3.2 — Alertas de vencimiento y renovación próxima |
| Estimación | 2 SP |

**Descripción:** Como cliente asegurado, quiero poder tocar la alerta de vencimiento y acceder directamente a la opción de renovar o modificar mi póliza, para actuar rápido sin tener que buscar manualmente la opción en la app.

**Criterios de aceptación:**

- Cuando el usuario toca una notificación de vencimiento próximo, la app debe llevarlo directamente a la pantalla de renovación de esa póliza con los datos precargados.
- Cuando el usuario toca una alerta de una póliza que ya venció, el sistema debe informar que la póliza está vencida y ofrecer las opciones disponibles (recotización o contacto con un asesor).

## Móvil — Épica 3 · F3.3: Notificación de cambio de estado del siniestro

**Propósito de la feature:** Informar al cliente cada vez que su siniestro avanza de etapa (evaluado, aprobado, pagado), reduciendo la incertidumbre del proceso.

### HU-M3.3-01: Notificación por cada cambio de etapa del siniestro

| Campo | Detalle |
|---|---|
| ID | HU-M3.3-01 |
| Nombre | Notificación por cada cambio de etapa del siniestro |
| Épica | Épica 3 Móvil — Notificaciones y experiencia proactiva |
| Feature | F3.3 — Notificación de cambio de estado del siniestro |
| Estimación | 3 SP |

**Descripción:** Como cliente asegurado con un siniestro en curso, quiero recibir una notificación cada vez que mi siniestro avance de etapa (evaluado, aprobado, pagado), para mantenerme informado sin tener que revisar manualmente el estado ni llamar a la aseguradora.

**Criterios de aceptación:**

- Cuando un siniestro radicado pasa a la etapa "en evaluación", el cliente debe recibir una notificación push indicando dicho cambio.
- Cuando un siniestro es aprobado, el cliente debe recibir una notificación push indicando la aprobación y, si aplica, el monto aprobado.
- Cuando se ejecuta el desembolso de la indemnización, el cliente debe recibir una notificación push confirmando el pago, con el monto y la fecha de desembolso.
- La etapa comunicada en la notificación debe coincidir siempre con la etapa mostrada en la línea de tiempo del siniestro (F2.4), sin desincronización.

### HU-M3.3-02: Indicación de acción pendiente en el cambio de estado

| Campo | Detalle |
|---|---|
| ID | HU-M3.3-02 |
| Nombre | Indicación de acción pendiente en el cambio de estado |
| Épica | Épica 3 Móvil — Notificaciones y experiencia proactiva |
| Feature | F3.3 — Notificación de cambio de estado del siniestro |
| Estimación | 2 SP |

**Descripción:** Como cliente asegurado, quiero que la notificación de cambio de estado me indique si hay una acción pendiente de mi parte (por ejemplo, adjuntar un soporte), para saber exactamente qué debo hacer para no retrasar mi propio trámite.

**Criterios de aceptación:**

- Cuando el estado del siniestro cambia a "pendiente de información" por solicitud de un soporte adicional, la notificación debe indicar explícitamente qué documento o dato se requiere y enlazar al formulario de carga.
- Cuando el siniestro avanza de etapa sin requerir ninguna acción del cliente, el mensaje no debe incluir llamados a la acción y sólo debe informar el avance.
