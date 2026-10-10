# Historias de usuario
Las historias se presentan con su **orden de implementación dentro del Sprint 1** (posición X de 14), tomado del orden global de la [priorización](Priorización-Historias-de-usuario) y de la conformación de sprints. Ese campo — no la posición en esta página — indica qué se construye antes de qué: las historias de arquitectura se intercalan entre las funcionales (por ejemplo, HA-D02 va en la posición 7, entre la aceptación y el cobro que habilita).

## HU-W1.2-01 — Consentimiento explícito dentro del flujo del crédito

| Campo | Detalle |
|---|---|
| ID | HU-W1.2-01 |
| Orden de implementación (Sprint 1) | 1 de 14 |
| Épica / feature | Épica 1 Web — F1.2 — Generación de oferta personalizada de vida hipotecario |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Consentimiento dentro del flujo del crédito](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=9-169): Pantalla del Consentimiento a firmar, previó a la consulta de las fuentes externas (Open Finance, Open Data, KYC), se informa de la vigencia de la información obtenida, finalidad, responsable del tratamiento, casilla de autorización y aviso de registro. |

**Descripción.** Como cliente que solicita un crédito de vivienda con un banco aliado, quiero autorizar de forma explícita e informada la consulta de mis datos de Open Finance y Open Data, para que Solventa calcule mi oferta con mi información financiera real. El consentimiento es el primer paso del recorrido de cotización embebida y la condición legal (Ley 1581 de 2012, RN-02) para ejecutar el perfilamiento.

**Criterios de aceptación.**

- Cuando el cliente llega al paso de consentimiento, el sistema debe mostrarle de forma clara qué datos se consultarán, de qué fuentes, con qué propósito y por cuánto tiempo, antes de permitirle continuar.
- Cuando el cliente otorga el consentimiento, este debe quedar registrado con el titular, el alcance, la fecha y hora y el canal, y esa evidencia debe poder consultarse posteriormente por los canales autorizados.
- Cuando el cliente no otorga el consentimiento, el sistema no debe consultar ninguna fuente de Open Finance ni de Open Data; el recorrido continúa con la oferta basada en el perfil actuarial base.
- El registro del consentimiento debe ser inmutable: no debe poder modificarse ni eliminarse una vez creado; la revocación se registra como un evento nuevo, no como una edición.
- El cliente debe poder revocar el consentimiento en cualquier momento desde un canal autenticado que la plataforma ponga a su disposición, y la revocación debe ser efectiva en un máximo de 5 minutos.

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | La versión inicial obligaba a tener simultáneamente portal y app para revocar, aunque esos canales no hacen parte del recorrido embebido de esta historia. | Por ajustar | Ajuste aplicado: la revocación se solicita desde un canal autenticado y la evidencia queda disponible para canales autorizados; se prueba sin construir portal ni app. |
| Negociable | Define el resultado de consentimiento, negativa y revocación, sin imponer proveedor, base de datos ni mecanismo de inmutabilidad. | Cumple | La vigencia y el máximo de 5 minutos son reglas de negocio verificables. |
| Valiosa | Protege la decisión informada del cliente y habilita el perfilamiento con información financiera real de forma legal. | Cumple | La negativa conserva un recorrido alterno con perfil actuarial base. |
| Estimable | El flujo, datos de evidencia, casos de negativa y plazo de revocación están definidos y el mockup cubre el paso principal. | Cumple | Alcance coherente con 3 SP: captura, evidencia y cambio de estado del consentimiento. |
| Pequeña | No incluye el perfilamiento ni el cálculo de la oferta; se limita al ciclo de vida del consentimiento. | Cumple | Las consultas de fuentes externas se cubren en HU-W1.2-02. |
| Comprobable | Los resultados son observables: autorización o negativa, ausencia de consultas sin consentimiento, evidencia inmutable y revocación efectiva en máximo 5 minutos. | Cumple | Casos de prueba positivos, negativos y de revocación con verificación de auditoría. |

## HA-L01 — Cotización embebida rápida bajo tráfico pico

| Campo | Detalle |
|---|---|
| ID | HA-L01 |
| Orden de implementación (Sprint 1) | 2 de 14 |
| Atributo de calidad | Latencia |
| Escenario de calidad | EC-L01 — Cotización embebida en horario pico |
| HUs relacionadas | HU-W1.2-02, HU-W1.2-03 |
| Habilitador técnico | API Gateway con rate limiting y caché + consulta concurrente de las fuentes externas con presupuesto por dependencia |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Cálculo del perfil de riesgo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=12-231): Construcción del perfil mientras las fuentes se consultan en paralelo; cada fuente con su tiempo de respuesta y estado, y el aviso de qué ocurre si una fuente supera su límite de tiempo. <br> [- Oferta personalizada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=12-434): Pantalla de oferta presentada al usuario según su perfil generado. |

**Descripción.** Como cliente que origina un crédito de vivienda con el banco aliado, cuando solicito la cotización de mi seguro dentro del flujo del crédito, dado que el sistema opera con el tráfico de una campaña pico, quiero recibir mi oferta personalizada de inmediato, para continuar el trámite sin abandonar la compra. Esto debe ocurrir con un p95 menor o igual a 400 ms y un p99 menor o igual a 800 ms.

**Criterios de aceptación.**

- Cuando el sistema opera bajo carga pico, el percentil 95 del recorrido de cotización y oferta debe mantenerse en 400 ms o menos, extremo a extremo.
- Cuando el motor consulta una dependencia externa, cada llamada debe respetar un presupuesto de latencia de 120 ms o menos, con corte total de 700 ms sobre el conjunto de consultas.
- Cuando una fuente no responde dentro de su presupuesto, su consulta se cancela y el perfil se calcula con las señales que sí llegaron, marcado como parcial; el cliente no espera a la fuente lenta.
- Cuando una respuesta puede servirse desde la caché del gateway, debe servirse sin recalcular, conservando el aislamiento de datos por socio.
- Cuando la carga crece durante la campaña, el rate limiting del gateway debe proteger el p95 del recorrido sin afectar a los demás consumidores.


### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Puede construirse y probarse con stubs de las fuentes y una carga sintética, sin esperar la implementación completa de las HUs consumidoras. | Cumple | El escenario se verifica sobre el journey de cotización simulado. |
| Negociable | En una HA es válido proponer gateway, caché, paralelismo y rate limiting para responder al escenario. Los límites y la configuración pueden ajustarse mediante EXP-L01. | Cumple | La táctica queda justificada por el atributo de latencia, no impuesta a una HU. |
| Valiosa | Mantiene el recorrido de cotización durante campañas pico, evitando abandono y protegiendo la conversión en el canal del socio. | Cumple | Responde directamente a EC-L01. |
| Estimable | Alcance definido: presupuesto de dependencias, protección de tráfico, caché y validación de latencia bajo carga. | Cumple | 8 SP es consistente con una base transversal de rendimiento y con el experimento de perfilamiento. |
| Pequeña | Aunque está en el límite alto, se restringe al camino crítico de cotización bajo carga; la continuidad ante caída de fuentes se atiende en HA-D01. | Cumple | No incluye reglas de rating ni flujos de emisión. |
| Comprobable | p95 ≤ 400 ms, p99 ≤ 800 ms, 120 ms por dependencia y corte total de 700 ms son medidas objetivas. | Cumple | Prueba de carga con tráfico pico y dependencias con latencia controlada. |

## HA-D01 — Oferta continua ante caída de la fuente de datos externa

| Campo | Detalle |
|---|---|
| ID | HA-D01 |
| Orden de implementación (Sprint 1) | 3 de 14 |
| Atributo de calidad | Disponibilidad |
| Escenario de calidad | EC-D01 — Continuidad de la oferta y suscripción con fuente de datos caída |
| HUs relacionadas | HU-W1.2-02, HU-W1.2-03, HU-W1.1-01 |
| Habilitador técnico | Circuit breaker por fuente + adaptadores de fuentes externas + caché de perfiles de riesgo + perfil actuarial base |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Oferta provisional con perfil en caché](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=15-478): Open Finance caído (circuito abierto), oferta calculada con el último perfil disponible, marcada como provisional, con la fecha del perfil aplicado, la fuente no disponible y las condiciones de recotización. <br> [- Oferta provisional con perfil base](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=433-745): Cliente nuevo sin perfil previo en caché, resuelto con el perfil actuarial base y advertido en pantalla. <br> [- Aviso durante el cálculo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=12-231): Mensaje *Si una fuente no responde* que anticipa al cliente la continuidad del recorrido con el último perfil o el perfil base. |

**Descripción.** Como cliente que origina un crédito de vivienda, cuando solicito mi oferta personalizada, dado que el core opera normalmente pero Open Finance está caído o responde en más de 700 ms, quiero recibir de todas formas una oferta —con mi último perfil en caché o con el perfil base, advertida como provisional— para contratar mi seguro sin salir del flujo del crédito. Esto debe ocurrir en el 100 % de las solicitudes durante la falla.

**Criterios de aceptación.**

- Cuando una fuente externa de datos no responde o supera los 700 ms, el circuit breaker debe aislarla y el recorrido de oferta debe continuar sin error visible para el cliente.
- Cuando existe un perfil en caché del cliente con consentimiento vigente y antigüedad máxima de 30 días, la oferta debe generarse con ese perfil y quedar marcada como provisional.
- Cuando no existe perfil en caché (cliente nuevo), la oferta debe generarse con el perfil actuarial base, marcada como provisional e informando al cliente que el servicio de personalización no está disponible.
- Durante una caída simulada de la fuente, el 100 % de las solicitudes de oferta deben recibir respuesta, normal o degradada, sin perderse ninguna.

### Revisión INVEST

| Responsable de la revisión | Nombre: Maycol Avendaño |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | El circuito de tolerancia puede validarse con adaptadores y fuentes simuladas; las HUs consumidoras reciben el resultado normal o degradado mediante un contrato estable. | Cumple | Prueba autónoma: fuente indisponible o superior a 700 ms, con perfil en caché y sin caché. |
| Negociable | Circuit breaker, adaptadores, caché y perfil base son tácticas propias de una HA para responder a EC-D01; sus parámetros pueden evolucionar sin cambiar el resultado esperado. | Cumple | La respuesta de calidad se mantiene: la cotización continúa sin perder solicitudes. |
| Valiosa | Evita perder cotizaciones cuando una fuente externa falla y mantiene disponible el recorrido de venta. | Cumple | Protege el 100 % de solicitudes durante la falla, con una respuesta marcada como provisional cuando aplica. |
| Estimable | Los modos de operación, antigüedad máxima del perfil y condición de falla están delimitados. | Cumple | 8 SP cubre aislamiento, fallback y pruebas de falla, no reglas de recotización. |
| Pequeña | Los criterios incluían respetar la oferta aceptada, recotizar ofertas no aceptadas y notificar al cliente: reglas funcionales ya cubiertas por HU-W1.2-03 y ajenas al mecanismo de disponibilidad. | Por ajustar | Ajuste aplicado: HA-D01 queda acotada a aislar la fuente, usar caché o perfil base y mantener la respuesta; la recotización y notificación permanecen en HU-W1.2-03. |
| Comprobable | La falla se activa por caída o más de 700 ms; se valida perfil en caché de máximo 30 días, perfil base para cliente nuevo y 100 % de respuestas. | Cumple | Experimento con fallas inyectadas y conteo de solicitudes normal/degradada. |

## HU-W1.2-02 — Cálculo del perfil de riesgo individualizado

| Campo | Detalle |
|---|---|
| ID | HU-W1.2-02 |
| Orden de implementación (Sprint 1) | 4 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.2 — Generación de oferta personalizada de vida hipotecario |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Cálculo del perfil de riesgo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=12-231): Estado de la consulta por cada fuente (Open Finance, Open Data, KYC) durante el cálculo, dentro del flujo del crédito. <br> [- Continuidad con perfil en caché](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=15-478): El cálculo continúa con el último perfil disponible cuando una fuente falla o supera su corte; la fuente afectada queda identificada. <br> [- Perfil actuarial base para cliente nuevo](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=433-745): Caso del cliente sin perfil previo en caché, resuelto con el perfil base y advertido en pantalla. |

**Descripción.** Como cliente que origina un crédito de vivienda, quiero que mi perfil de riesgo se calcule combinando señales de mi vida financiera (Open Finance) y fuentes públicas (Open Data), para recibir un precio ajustado a mi realidad y no una tarifa estándar por edad y monto. El cálculo hace parte del recorrido de cotización embebida, cuyo presupuesto de extremo a extremo es p95 ≤ 400 ms y p99 ≤ 800 ms.

**Criterios de aceptación.**

- Cuando existe un consentimiento vigente del cliente y ya se calculó un perfil de riesgo con antigüedad máxima de 30 días, el cálculo debe resolverse con ese perfil y no debe emitirse ninguna consulta al ecosistema externo.
- Cuando no hay un perfil vigente, deben consultarse Open Finance, Open Data y KYC de forma concurrente, con un presupuesto de 120 ms por fuente y un corte total de 700 ms sobre el conjunto.
- Cuando una fuente no responde dentro de su corte o está aislada por falla, el cálculo no debe abortar: el perfil se arma con las respuestas que sí llegaron —o con el último perfil vigente o el perfil actuarial base si no llegó ninguna—, queda marcado como degradado y el flujo del crédito continúa sin error visible para el cliente.
- Cuando el perfil se calcula, debe conservarse con su vigencia de 30 días para reutilizarse en nuevas cotizaciones del mismo cliente e invalidarse cuando se recotiza.
- Cuando no existe un consentimiento vigente, el cálculo con fuentes externas no debe ejecutarse en ningún caso.
- El recorrido de cotización del que hace parte el cálculo debe cumplir su presupuesto de latencia de extremo a extremo (p95 ≤ 400 ms), verificado con una prueba de carga sobre las fuentes simuladas con latencia controlada.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
| -------------------------- | ------- |

| Criterio      | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
| ------------- | -------------------- | ------------------------------------------- | ---------------------------- |
| Independiente | Depende de HU-W1.2-01 y de HA-L01 / HA-D01, que se implementan antes en el sprint.  | Cumple |  |
| Negociable | Los criterios fijan tecnología: Redis, TTL de 30 días, k6, Toxiproxy. | Por ajustar | Ajuste aplicado: los criterios describen solo el comportamiento (reutilización del perfil vigente por 30 días, consultas concurrentes con presupuestos de 120 y 700 ms, prueba de carga con fuentes simuladas); la caché, la herramienta de carga y la inyección de fallos quedan en HA-L01, HA-D01 y la estrategia de pruebas. |
| Valiosa | Entrega un precio ajustado al cliente en vez de una tarifa estándar por edad y monto; sostiene la conversión de ON-01. | Cumple |  |
| Estimable | 8 SP. La incertidumbre técnica quedó resuelta con EXP-L01. | Cumple |  |
| Pequeña | El criterio 4 (registrar qué fuentes, valores, reglas y versión del motor produjeron el perfil) hace referencia a trazabilidad. | Por ajustar | Ajuste aplicado: el criterio de linaje se retiró de esta historia y se incorpora como criterio de HU-W4.1-01 (registro de auditoría, sprint 2); aquí solo queda la conservación del perfil para reutilizarlo. |
| Comprobable | Umbrales medibles: 120 ms por fuente, 700 ms total, p95 ≤ 400 ms, TTL 30 días. | Cumple |  |

## HU-W1.2-03 — Entrega de la oferta personalizada en el flujo de originación

| Campo | Detalle |
|---|---|
| ID | HU-W1.2-03 |
| Orden de implementación (Sprint 1) | 5 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.2 — Generación de oferta personalizada de vida hipotecario |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Oferta personalizada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=12-434): Prima, coberturas, condiciones, vigencia y perfil aplicado, dentro del mismo recorrido del crédito. <br> [- Oferta provisional con perfil en caché](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=15-478): Marca de modo degradado con la fecha del perfil aplicado y las condiciones de recotización. <br> [- Oferta provisional con perfil base](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=433-745): Cliente nuevo sin perfil previo, con prima estimada sobre el perfil actuarial base. <br> [- Oferta vencida](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-1002): Vigencia expirada, motivo informado y generación de una nueva oferta. |

**Descripción.** Como cliente que origina un crédito de vivienda, quiero recibir la oferta personalizada de seguro de vida hipotecario en el mismo flujo de originación del crédito, para contratar la cobertura sin salir del trámite del banco. La oferta se genera con el motor de rating y tiene una vigencia de 24 horas.

**Criterios de aceptación.**

- Cuando el perfil de riesgo está calculado, el motor de rating debe generar la oferta con prima, coberturas, condiciones y vigencia de 24 horas, y presentarla dentro del mismo recorrido de originación del socio embebido.
- Cuando la oferta se genera, debe quedar persistida ligada al perfil que la sustenta, a las reglas aplicadas y a la versión del motor de rating, de modo que el precio y la decisión puedan explicarse y auditarse después desde el registro de auditoría.
- Cuando la oferta se generó en modo degradado, debe quedar marcada como provisional distinguiendo el caso de perfil en caché (con la fecha del perfil aplicado) del caso de perfil actuarial base (cliente sin perfil previo), y esa condición debe informarse al cliente en la propia oferta.
- Cuando el cliente acepta una oferta provisional, sus condiciones se respetan y no se recotiza; cuando la fuente externa se restablece, las ofertas provisionales vigentes y no aceptadas deben recotizarse con el perfil real y el cliente debe ser notificado por correo y al reingresar al flujo.
- Cuando la vigencia de la oferta expira, la oferta no debe poder aceptarse: el sistema debe informar el motivo y ofrecer generar una nueva.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
| -------------------------- | ------- |

| Criterio      | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
| ------------- | -------------------- | ------------------------------------------- | ---------------------------- |
| Independiente | Depende solo de HU-W1.2-02, que va antes (posición 4). | Cumple |  |
| Negociable | El criterio 1 fija cómo se invoca el motor de rating ("módulo en proceso, sin salto de red"), que es una decisión de arquitectura. | Por ajustar | Ajuste aplicado: se retiró del criterio la forma de invocación del motor; la decisión de ejecutarlo en proceso queda documentada en HA-L01 y en el modelo de componentes. |
| Valiosa | Es el momento de conversión del recorrido embebido: el cliente ve prima y coberturas sin salir del banco. | Cumple |  |
| Estimable | 5 SP es coherente con los 8 SP de HU-W1.2-02. | Cumple |  |
| Pequeña | Cinco criterios claros. | Cumple |  |
| Comprobable | Vigencia de 24 horas, marca de provisional, oferta vencida. Cada criterio tiene pantalla: E3, E3b, E7. | Cumple |  |

## HU-W1.3-01 — Aceptación de la oferta y disparo de la emisión

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-01 |
| Orden de implementación (Sprint 1) | 6 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Aceptación de la oferta](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=12-434): Aceptación de condiciones y disparo de la suscripción desde la oferta vigente. <br> [- Solicitud en revisión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=15-691): Caso enrutado a decisión humana, con el estado visible para el cliente. <br> [- Oferta vencida](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-1002): Aceptación rechazada con motivo y opción de nueva oferta. <br> [- Aceptación conservada ante falla posterior](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): El trámite se reanuda desde la aceptación registrada, sin repetir el proceso. |

**Descripción.** Como cliente, quiero aceptar la oferta vigente que recibí, para que la suscripción se ejecute y la emisión de mi póliza comience de inmediato, sin trámites adicionales. La aceptación es el punto de no pérdida del recorrido: queda persistida antes de cualquier paso posterior.

**Criterios de aceptación.**

- Cuando el cliente acepta una oferta vigente, la aceptación debe registrarse y quedar persistida (oferta, fecha y hora, canal) antes de invocar cualquier dependencia posterior; es el punto de no pérdida del recorrido.
- Cuando la suscripción automática acepta el riesgo, el flujo de emisión debe iniciar de inmediato, sin intervención manual.
- Cuando la suscripción enruta el caso a decisión humana, la solicitud debe quedar disponible en la bandeja del asesor (HU-W1.1-02) con los datos del solicitante, la oferta implicada y el motivo del enrutamiento, y el cliente debe ver su solicitud en estado de revisión dentro del mismo flujo.
- Cuando la oferta está vencida, la aceptación debe rechazarse informándole al cliente el motivo y ofreciendo generar una nueva oferta.
- Cuando falla una dependencia posterior o la propia plataforma después de registrada la aceptación, la aceptación no debe perderse y el trámite debe poder reanudarse desde ella sin que el cliente repita el proceso.

### Revisión INVEST

| Responsable de la revisión | Nombre: Carlos Rios |
| -------------------------- | ------- |

| Criterio      | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
| ------------- | -------------------- | ------------------------------------------- | ---------------------------- |
| Independiente | El criterio 1 exige generar la clave de idempotencia del cobro, que es el mecanismo de HA-D02, y HA-D02 que se implementará después (posición 8). | Por ajustar | Ajuste aplicado: el criterio 1 se limita a registrar y persistir la aceptación; la clave de idempotencia que gobierna el cobro la introduce HA-D02 (posición 7 del sprint), que la exige en su segundo criterio. No se cambió el orden del sprint. |
| Negociable | El criterio 5 describe cómo debe estar montada la base de datos (réplica en otra zona de AWS que toma el control si la principal falla) y cuánto tarda en recuperarse (21 a 32 segundos, medido en el experimento EXP-D03). Eso es una decisión de infraestructura, no un comportamiento que el cliente pueda pedir o negociar. | Por ajustar | Ajuste aplicado: el criterio 5 conserva solo el comportamiento visible (la aceptación no se pierde y el trámite se reanuda desde ella); la réplica Multi-AZ y el tiempo de recuperación quedan en la decisión de infraestructura ADR-02 y en el experimento EXP-D03. |
| Valiosa | Es el punto de no pérdida del pipeline. | Cumple |  |
| Estimable | 5 SP. | Cumple |  |
| Pequeña | El nivel de esfuerzo es razonable. | Cumple |  |
| Comprobable | Persistir antes de invocar dependencias, rechazar la oferta vencida, reanudar tras la falla. | Cumple |  |





## HA-D02 — Cobro de la prima sin pérdida ante caída de la pasarela de pago

| Campo | Detalle |
|---|---|
| ID | HA-D02 |
| Orden de implementación (Sprint 1) | 7 de 14 |
| Atributo de calidad | Disponibilidad |
| Escenario de calidad | EC-D02 — Cobro de la prima con pasarela de pago caída |
| HUs relacionadas | HU-W1.3-01, HU-W1.3-02, HU-W1.3-04 |
| Habilitador técnico | Adaptador de pasarela de pago + cola de reintentos idempotentes |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Pago pendiente por falta de respuesta de la pasarela](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): Comunicación al cliente, aceptación conservada y ventana de reintentos. <br> [- Monitoreo de emisiones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-2707): Visibilidad operativa de emisiones y excepciones. <br> [- Detalle de excepción](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-3141): Gestión y reanudación controlada de un paso fallido. |

**Descripción.** Como cliente que aceptó su oferta, cuando el sistema solicita el cobro de mi prima, dado que el core opera normalmente pero la pasarela de pago no responde, quiero que mi aceptación se conserve y el cobro se reintente de forma controlada hasta completarse o pasar a gestión manual, para obtener mi cobertura sin repetir el trámite ni pagar dos veces. Esto debe ocurrir para el 100 % de las aceptaciones, con exactamente un cobro por aceptación.

**Criterios de aceptación.**

- Cuando el cliente acepta la oferta, la aceptación debe quedar registrada y persistida antes de solicitar el cobro a la pasarela.
- Cuando la pasarela no responde, el cobro debe reintentarse con esperas crecientes y clave de idempotencia durante una ventana de 24 horas; el cliente debe ver el estado Pago pendiente con la confirmación de que su aceptación está guardada.
- Cuando la ventana de reintentos vence sin un cobro exitoso, la emisión debe quedar como excepción visible en el monitoreo de emisiones y debe poder reanudarse desde la aceptación registrada.
- La cobertura debe activarse únicamente cuando el pago está confirmado.
- El 100 % de las aceptaciones registradas durante la falla deben culminar en exactamente un cobro exitoso al restablecerse la pasarela: ninguna perdida y ninguna duplicada; este resultado debe validarse en un experimento con fallas inyectadas sobre el mock de la pasarela.
- El mecanismo de reintentos e idempotencia debe diseñarse de forma reutilizable para el pago de indemnizaciones de siniestros; su adopción se verifica al implementar la evaluación y pago del siniestro (HU-W2.2-03).

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Es habilitadora de HU-W1.3-01/02 por definición, pero se desarrolla y prueba de forma aislada con el mock de la pasarela y fallas inyectadas, sin esperar a las historias funcionales. | Cumple | El propio quinto criterio define un experimento autónomo de verificación. |
| Negociable | Fija la táctica (esperas crecientes, clave de idempotencia, ventana de 24 h) — más prescriptiva que una HU funcional, pero es lo esperable en una historia de arquitectura que responde a EC-D02; los parámetros (ventana, backoff, umbral de paso a gestión manual) siguen siendo negociables. | Cumple |  |
| Valiosa | "Ninguna aceptación perdida y ningún cobro duplicado" protege el ingreso y la confianza del cliente; soporta RC-02 y la medida de respuesta de EC-D02. | Cumple |  |
| Estimable | Alcance acotado (adaptador de pasarela + cola de reintentos + validación con fallas); la mecánica ya se validó en el experimento de cobro idempotente, lo que reduce la incertidumbre de los 5 SP. | Cumple | Página del experimento EC-D02 en la wiki. |
| Pequeña | El criterio sobre las indemnizaciones de siniestros extendía el alcance a un flujo que no existe en el sprint 1: la evaluación y pago del siniestro (HU-W2.2-03) llega en el sprint 2, así que no podía cerrarse dentro de esta historia. | Por ajustar | Ajuste aplicado: el criterio quedó como restricción de diseño (mecanismo reutilizable) que se verifica al implementar HU-W2.2-03. |
| Comprobable | Los criterios centrales son medibles y binarios (100 % de aceptaciones → exactamente un cobro; cobertura activa solo con pago confirmado) y el método de verificación está definido (fallas inyectadas sobre el mock). | Cumple | Métrica de respuesta de EC-D02. |

## HU-W1.3-02 — Cobro de la prima y activación de la cobertura

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-02 |
| Orden de implementación (Sprint 1) | 8 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Pago de la primera prima](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=14-337): Ingreso y confirmación del medio de pago dentro del flujo embebido. <br> [- Pago pendiente por falta de respuesta de la pasarela](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): Aceptación persistida, estado de pago pendiente y reintento automático. <br> [- Pago rechazado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-783): Alternativa de pago y conservación de la aceptación. <br> [- Póliza emitida y cobertura activa](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=14-556): Confirmación posterior al pago exitoso. |

**Descripción.** Como cliente, quiero pagar la prima en el mismo flujo a través de la pasarela de pago, para que mi cobertura quede activa en un máximo de 60 segundos después de la confirmación del pago.

**Criterios de aceptación.**

- Cuando la suscripción queda aprobada, el sistema debe solicitar el cobro de la prima a través de la pasarela de pago, dentro del mismo flujo.
- Cuando el pago se confirma, la cobertura debe activarse en un máximo de 60 segundos y el nuevo estado contractual debe reflejarse para el equipo interno y exponerse en la consulta de estado de la póliza, de la que se sirven los canales de autoservicio del cliente; este criterio se verifica sobre esa consulta y el portal del asegurado (la billetera móvil la consumirá al implementarse HU-M1.2-01).
- Cuando el pago es rechazado, la emisión debe quedar en estado de excepción visible para operaciones, sin perder la aceptación del cliente.
- Cuando la pasarela de pago no responde, el cliente debe ver el estado "Pago pendiente", su aceptación debe conservarse y el trámite debe continuar sin que tenga que iniciarlo de nuevo; la mecánica de reintentos e idempotencia que lo hace posible es la definida en HA-D02.

### Revisión INVEST

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Depende de HU-W1.3-01 (la aceptación registrada es su entrada) y de HA-D02, pero la dependencia es secuencial y está declarada en el orden de implementación del sprint; dentro del sprint se construye y prueba con una aceptación como precondición. | Cumple | Frontera con HA-D02 hecha explícita: el criterio de pasarela sin respuesta describe solo el comportamiento visible y referencia la mecánica de reintentos de HA-D02. |
| Negociable | Describe el qué (cobro, activación ≤ 60 s, estados de excepción) sin imponer la solución técnica; el medio de pago y la pantalla quedan abiertos. | Cumple | Los mockups ilustran el flujo sin fijar implementación. |
| Valiosa | Cierra la venta: sin cobro no hay cobertura activa. Aporta directo a ON-01 y a los recorridos 1, 2 y 5 del enunciado. | Cumple | Es el penúltimo eslabón del recorrido insignia de originación. |
| Estimable | Alcance claro con el mock de pasarela ya definido en la estrategia de pruebas; 5 SP es coherente frente al ancla (HU-W1.5-01 = 2 SP). | Cumple | Comparable con HU-W1.3-01, también de 5 SP y de complejidad similar. |
| Pequeña | Cabe en el sprint; si hubiera que partirla, cobro y reflejo del estado contractual serían las mitades naturales, pero a 5 SP no es necesario. | Cumple |  |
| Comprobable | Tres de los cuatro criterios se verifican de forma directa (confirmación → activación ≤ 60 s; rechazo → excepción visible; sin respuesta → "Pago pendiente"). El segundo pedía reflejar el estado "en los canales de autoservicio del cliente", pero la billetera móvil (HU-M1.2-01) llega en el sprint 2. | Por ajustar | Ajuste aplicado: el criterio precisa que el estado se verifica sobre la consulta de estado de la póliza y el portal del asegurado, sin depender de la billetera móvil. |

## HU-W1.3-03 — Documento contractual y notificación de emisión

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-03 |
| Orden de implementación (Sprint 1) | 9 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | Pendiente — el único frame de este paso del journey ("Póliza emitida y cobertura activa", node-id=14-556) ya está citado por HU-W1.3-02 y no distingue un estado propio para el documento contractual o la notificación; falta un estado dedicado en el prototipo. |

**Descripción.** Como asegurado, quiero recibir el documento contractual de mi póliza y la confirmación de su emisión en un máximo de 60 segundos después de activarse mi cobertura, para tener evidencia formal e inmediata de mi seguro sin tener que solicitarla. Este paso cierra, sin intervención manual, el recorrido completo de originación.

**Criterios de aceptación.**

- Cuando se recibe el evento de cobertura activada, el servicio de emisión debe generar el documento contractual con sus condiciones, coberturas, prima y vigencia, sin intervención manual y en un máximo de 60 segundos desde esa activación.
- Cuando el documento se genera, debe almacenarse en un repositorio documental seguro y quedar asociado de forma permanente a la póliza, disponible para consulta posterior del asegurado y del equipo interno autorizado.
- Cuando el documento queda disponible, el asegurado debe recibir una notificación de emisión por su canal de contacto configurado, con un enlace seguro al documento.
- El evento de generación y envío debe registrar la fecha y hora, la versión del documento y el resultado de la entrega, de modo que la emisión pueda reconstruirse y demostrarse ante una reclamación o una revisión regulatoria.
- Cuando no se presentan excepciones, el recorrido desde la activación de la cobertura hasta la disponibilidad del documento y la notificación debe completarse sin intervención manual.

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | La activación de cobertura es una precondición del negocio, pero la historia puede desarrollarse y probarse publicando ese evento desde un fixture; no requiere ejecutar el flujo de cobro completo. | Cumple | Prueba autónoma: evento de cobertura activada produce documento y notificación. |
| Negociable | La versión original imponía S3 y canales concretos. Para una HU importa conservar, consultar y notificar; la tecnología de repositorio y la selección del canal quedan como decisión de implementación. | Por ajustar | Ajuste aplicado: repositorio documental seguro y canal de contacto configurado. |
| Valiosa | Entrega evidencia contractual inmediata al asegurado, reduce solicitudes manuales y respalda trazabilidad frente a reclamaciones y revisiones regulatorias. | Cumple | La descripción enlaza el valor para el asegurado y el criterio de auditoría conserva la evidencia. |
| Estimable | Con el evento de activación, los campos mínimos del documento y el resultado esperado definidos, el equipo puede estimar el generador, persistencia y entrega sin depender de una pantalla móvil. | Cumple | Alcance de 3 SP acotado a generar, almacenar, exponer y notificar. |
| Pequeña | No incluye cobro, activación, renovación ni construcción de la billetera móvil; se limita a la salida documental posterior a una activación. | Cumple | La integración se prueba con un evento simulado. |
| Comprobable | El plazo ahora es objetivo y los resultados son observables: documento asociado, enlace seguro, notificación registrada y auditoría. Sigue faltando el mockup dedicado exigido por la rúbrica. | Por ajustar | Ajuste aplicado: máximo de 60 segundos. Pendiente: añadir en Figma un estado propio de documento disponible y notificación enviada. |

## HA-S01 — Autenticación y autorización por roles

| Campo | Detalle |
|---|---|
| ID | HA-S01 |
| Orden de implementación (Sprint 1) | 10 de 14 |
| Atributo de calidad | Seguridad |
| Escenario de calidad | EC-S03 — Acceso autenticado y autorizado por rol a los canales web y móvil |
| HUs relacionadas | HU-W1.1-01, HU-W1.1-02, HU-M1.1-01, HU-M1.1-02, HU-W1.4-01, HU-W4.2-02 y, en general, toda historia con un usuario autenticado del portal o de la app |
| Habilitador técnico | Proveedor de identidad administrado (Amazon Cognito User Pool) + authorizer JWT en el API Gateway + verificación de claims (rol y titularidad) en los servicios |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Inicio de sesión del portal](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=17-174): Autenticación con correo y contraseña para los cuatro roles humanos del portal. <br> [- Inicio de sesión con biometría](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=13-250): Desbloqueo local de la sesión móvil con la biometría del dispositivo. <br> [- Inicio de sesión con contraseña (móvil)](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=23-489): Alternativa cuando la biometría no está disponible. <br> [- Sesión expirada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=23-631): Cierre automático por inactividad y nueva autenticación. <br> [- Inicio del asegurado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=69-5915): La autorización se evidencia en la navegación por rol — cada rol (asegurado, asesor, operaciones, socio) accede únicamente a sus módulos, con inicios y menús propios y cierre de sesión en todos. |

**Descripción.** Como usuario humano de Solventa (asegurado, asesor comercial, analista de operaciones o socio comercial en el portal), cuando accedo por el portal web o la aplicación móvil, dado que la plataforma expone capacidades distintas por rol, quiero autenticarme y que el sistema reconozca mi identidad y mi rol en cada petición, para acceder únicamente a las capacidades que me corresponden y que ninguna operación de negocio quede expuesta sin identidad verificada. Esto debe cumplirse en el 100 % de las peticiones de los canales humanos, sin añadir saltos de red al camino crítico de cotización.

**Criterios de aceptación.**

- Para cada ruta humana registrada en el catálogo de la API, el API Gateway debe validar firma y vigencia del JWT con el authorizer del proveedor de identidad antes de llegar a los servicios; una petición sin token, con token inválido o vencido debe responder 401.
- Cuando un token válido llega a un servicio, las claims de usuario y rol deben utilizarse para autorizar por rol y titularidad; una petición con rol insuficiente o sobre un recurso ajeno debe responder 403 y no ejecutar la operación de negocio.
- Los usuarios internos y los usuarios del portal del socio deben aprovisionarse mediante una función administrativa con su grupo asignado; ningún usuario puede autoasignarse ni cambiar su propio rol.
- Cuando un token expira, se revoca o el usuario cierra sesión, una petición posterior debe requerir una nueva autenticación y no debe conservar acceso con las claims anteriores.
- Las integraciones máquina a máquina de los socios deben autenticarse con credenciales de API y usage plans del gateway, sin pasar por el proveedor de identidad de usuarios humanos; ambos mecanismos deben permanecer separados.

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | La versión original incluía registro KYC, desbloqueo biométrico y tiempo de inactividad móvil, que son comportamientos de HU-M1.1-01 y HU-M1.1-02. Eso impedía cerrar la base de seguridad sin esperar funcionalidades posteriores. | Por ajustar | Ajuste aplicado: HA-S01 conserva autenticación, autorización y aprovisionamiento; KYC, biometría y UX móvil quedan en sus HUs consumidoras. |
| Negociable | Una HA puede proponer la táctica de proveedor de identidad, JWT y authorizer para responder al escenario de seguridad. Aún son negociables la configuración, políticas de grupos y detalles de aprovisionamiento. | Cumple | El proveedor administrado y el gateway son decisiones arquitectónicas, no una imposición sobre la UX de los canales. |
| Valiosa | Evita operaciones humanas sin identidad verificada, impide accesos por rol o titularidad indebidos y habilita con seguridad los recorridos de portal y app. | Cumple | Responde a EC-S03 y protege las HUs consumidoras. |
| Estimable | La mezcla de registro KYC, biometría, expiración móvil y autorización ampliaba el alcance más allá de 5 SP. Con el alcance acotado, el equipo puede estimar authorizer, claims, grupos y pruebas de acceso. | Por ajustar | Ajuste aplicado: se retiraron dependencias funcionales móviles; 5 SP queda reservado para la base transversal de autenticación y autorización. |
| Pequeña | La historia inicial cubría varios flujos de producto futuros. El corte actual termina en la plataforma de identidad y el control de acceso; las experiencias KYC y biométrica se implementan después como historias independientes. | Por ajustar | Ajuste aplicado: criterios reducidos a rutas humanas, roles, titularidad, aprovisionamiento y separación máquina a máquina. |
| Comprobable | Los criterios ahora definen resultados binarios y observables: 401 para credenciales ausentes, inválidas, vencidas o revocadas; 403 para rol o titularidad insuficientes; y acceso separado para integraciones. | Cumple | Pruebas automatizadas contra el catálogo de rutas humanas con JWT y credenciales de API de prueba. |

## HU-W1.1-01 — Generación de cotización asistida por asesor

| Campo | Detalle |
|---|---|
| ID | HU-W1.1-01 |
| Orden de implementación (Sprint 1) | 11 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.1 — Cotización y venta asistida por asesor |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Datos del cliente](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=26-1509): Registro o recuperación de los datos del cliente antes de cotizar. <br> [- Cotización asistida · Resultado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=26-2176): Prima, coberturas y vigencia calculadas con el motor de rating. <br> [- Resultado en modo degradado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=27-1916): Cotización generada con el último perfil en caché cuando las fuentes externas no responden. <br> [- Cotización vencida](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=29-2213): Vigencia expirada; no se puede formalizar y se ofrece generar una nueva. |

**Descripción.** Como asesor de Solventa, quiero registrar los datos de un cliente y generar su cotización con el mismo motor de rating y perfilamiento de los canales embebidos, para ofrecerle en una venta asistida un precio tan personalizado como el de cualquier otro canal, sin recurrir a una tarifa estándar por edad y monto.

**Criterios de aceptación.**

- Cuando el asesor registra los datos mínimos requeridos del cliente y solicita la cotización, el sistema debe calcular la prima y las coberturas con el motor de rating y perfilamiento —el mismo que usan los canales embebidos— y mostrárselas al asesor dentro del portal.
- Cuando el cliente ya existe en el sistema, el asesor debe poder recuperarlo (por ejemplo, por su documento de identidad) sin volver a digitar sus datos.
- Cuando falta un dato obligatorio o un dato tiene un formato inválido, el sistema debe señalar el campo con el error específico y no debe generar la cotización.
- Cuando la cotización se genera, debe quedar persistida con su identificador y su vigencia de 24 horas, de modo que pueda consultarse después para formalizar la compra (HU-W1.1-03).
- Cuando las fuentes externas del motor no están disponibles, la cotización debe generarse en modo degradado con el último perfil disponible en caché —o el perfil actuarial base si el cliente no tiene perfil previo— y el sistema debe informárselo al asesor en la propia pantalla de resultado.
- Cuando la vigencia de la cotización expira, el asesor no debe poder formalizarla: el sistema debe informar el motivo y ofrecer generar una nueva.

### Revisión INVEST

| Responsable de la revisión | Nombre: Cristhian Contreras |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Usa la capacidad transversal de rating y perfilamiento, pero puede desarrollarse y verificarse con su contrato y datos de prueba, sin ejecutar el journey embebido completo. | Cumple | Prueba autónoma desde el portal del asesor con cliente nuevo, existente y fuentes simuladas. |
| Negociable | Define resultados para el asesor —cotización, validación, recuperación y estados— sin fijar proveedor, base de datos ni mecanismo de caché. | Cumple | El uso del mismo motor protege la coherencia de precio sin imponer su implementación. |
| Valiosa | Permite una venta asistida con precio personalizado y evita que el asesor recurra a una tarifa estándar. | Cumple | Aporta valor al canal comercial y mantiene paridad con el canal embebido. |
| Estimable | Las entradas, excepciones, vigencia y estados degradados están descritos y cuentan con pantallas de referencia. | Cumple | 5 SP se acota a capturar o recuperar datos y generar una cotización asistida. |
| Pequeña | No formaliza la compra, cobra ni emite la póliza; termina al dejar la cotización vigente disponible para el siguiente paso. | Cumple | La formalización se realiza en HU-W1.1-03. |
| Comprobable | Cada criterio tiene un resultado observable: cotización generada, cliente recuperado, error por campo inválido, vigencia de 24 horas y mensajes de degradación o vencimiento. | Cumple | Mockups de datos, resultado, modo degradado y cotización vencida. |

## HU-W1.1-02 — Bandeja de solicitudes enrutadas a decisión humana

| Campo | Detalle |
|---|---|
| ID | HU-W1.1-02 |
| Orden de implementación (Sprint 1) | 12 de 14 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.1 — Cotización y venta asistida por asesor |
| Estimación | 5 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Solicitud en revisión](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=15-691): Estado visible para el cliente cuando la suscripción automática remite su solicitud a una decisión humana. El prototipo aún requiere un frame específico de la bandeja del asesor con filtros y las acciones de decisión. |

**Descripción.** Como asesor de Solventa, quiero consultar en una bandeja las solicitudes que la suscripción automática enruta a decisión humana y registrar mi decisión —aceptar, ajustar o rechazar el riesgo—, para destrabar las ventas que el motor no resuelve por sí solo.

**Criterios de aceptación.**

- Cuando la suscripción automática enruta una solicitud a decisión humana, la solicitud debe aparecer en la bandeja con los datos del solicitante, la oferta implicada, el motivo del enrutamiento, la fecha de llegada y el estado pendiente.
- Cuando el asesor abre un caso pendiente, debe poder registrar una de tres decisiones: aceptar, ajustar o rechazar el riesgo. Al ajustar o rechazar, las observaciones deben ser obligatorias.
- Cuando el asesor registra una decisión, el flujo de origen debe continuar automáticamente según el tipo: la aceptación permite continuar con la emisión (HU-W1.3-01); el ajuste genera una nueva oferta con las condiciones definidas por el asesor, que el cliente debe aceptar por el mismo flujo de aceptación de la oferta; el rechazo notifica al cliente que el riesgo no fue aceptado y cierra el caso. En los tres casos, el caso debe salir de la lista de pendientes y quedar en estado decidido.
- Cada decisión debe quedar registrada con el asesor que la tomó, la fecha y hora, el tipo de decisión y las observaciones o motivo, de modo que pueda auditarse posteriormente.
- La bandeja debe poder filtrarse por estado (pendiente o decidido) y ordenar las solicitudes por fecha de llegada.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Consume los casos que enruta la suscripción automática (HU-W1.3-01), pero puede desarrollarse y probarse con casos de enrutamiento simulados, sin ejecutar el flujo de suscripción completo. | Cumple | Prueba autónoma: bandeja poblada con fixtures de casos enrutados. |
| Negociable | Describe el resultado (bandeja, tres tipos de decisión, auditoría, filtro y orden) sin fijar tecnología ni diseño de pantalla. | Cumple | Los mockups ilustran el estado del cliente, no la implementación de la bandeja. |
| Valiosa | Destraba las ventas que el motor automático no resuelve por sí solo, protegiendo la conversión (ON-01) en los casos enrutados a decisión humana. | Cumple |  |
| Estimable | El criterio original solo definía el resultado de "aceptar", dejando sin especificar qué ocurre con "ajustar" y "rechazar", lo que impedía estimar esas dos rutas con la misma certeza. | Por ajustar | Ajuste aplicado: el criterio 3 ahora define el resultado de las tres decisiones. |
| Pequeña | Con el ajuste, la historia no crece: el ajuste reutiliza el flujo de aceptación de la oferta y el rechazo solo notifica y cierra el caso, sin construir un motor de recotización nuevo. | Cumple | El ajuste reutiliza HU-W1.3-01 en vez de abrir un flujo propio. |
| Comprobable | Antes del ajuste, la ruta de "ajustar"/"rechazar" no tenía un resultado verificable. Además, el mockup dedicado de la bandeja (con filtros y acciones) sigue pendiente en el prototipo, según lo señala la propia fila de Mockups. | Por ajustar | Ajuste aplicado al criterio 3. Pendiente de diseño: frame de la bandeja del asesor con filtros y acciones de decisión. |

## HU-M1.1-01 — Registrarse en Solventa con verificación de identidad biométrica (KYC)

| Campo | Detalle |
|---|---|
| ID | HU-M1.1-01 |
| Orden de implementación (Sprint 1) | 13 de 14 |
| Épica / feature | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad / F1.1 — Identidad digital del asegurado con biometría |
| Estimación | 8 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [M1a · Captura del frente](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=18-227) · [M1b · Captura del reverso](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=18-324) · [M1c · Confirmación de los datos extraídos](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=18-412) · [M1d · Verificación exitosa](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=22-373) · [M1e · Verificación no superada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=22-440) · [M1f · Iluminación insuficiente](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=22-520) · [M1g · Verificando identidad](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=1242-3278) · [M1h · La verificación tarda · aviso por notificación](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%E2%80%94-Prototipo-S7-%E2%80%94-Pantallas?node-id=1242-3304). Son ocho pantallas que cubren los seis criterios de aceptación;. |

**Descripción.** Como nuevo asegurado de Solventa, quiero registrarme en la aplicación móvil mediante la captura de mi documento de identidad, para verificar mi identidad de forma segura durante el proceso de onboarding y acceder a los servicios de la plataforma sin desplazarme a una oficina.

**Criterios de aceptación.**

- Cuando el usuario inicia el registro, la aplicación debe guiarlo paso a paso para capturar el frente y el reverso de su documento de identidad y confirmar los datos personales extraídos del documento antes de enviarlos a verificación.
- Cuando la verificación KYC es exitosa, el sistema debe activar la cuenta del usuario y redirigirlo automáticamente a la pantalla de inicio de la aplicación.
- Cuando la verificación falla porque el documento no es legible, la identidad no puede verificarse o la persona figura en listas restrictivas, el sistema debe informar que no fue posible completar el registro sin revelar el motivo técnico exacto y debe ofrecer un canal de soporte.
- Cuando la calidad de la imagen es insuficiente por condiciones de iluminación baja u otra causa observable, la aplicación debe indicarlo durante la captura e instruir al usuario para mejorar las condiciones antes de continuar.
- Mientras la verificación no sea exitosa, la cuenta no debe quedar activa ni permitir el acceso a los servicios autenticados de la aplicación.
- Mientras la verificación KYC está en proceso, la aplicación debe mostrar un estado de "Verificando identidad" sin bloquear al usuario indefinidamente; si supera 30 segundos sin resultado, debe informarle que recibirá el resultado por notificación en lugar de mantenerlo en espera.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Es el primer paso del onboarding móvil; no depende de otra HU del sprint y puede probarse de forma aislada con un proveedor KYC simulado. | Cumple | Prueba autónoma con respuestas simuladas de éxito, fallo y calidad insuficiente. |
| Negociable | Define el resultado esperado por caso (éxito, fallo sin revelar el motivo técnico, calidad insuficiente) sin fijar el proveedor de verificación ni el algoritmo de extracción de datos. | Cumple | El proveedor KYC queda como decisión de implementación. |
| Valiosa | Permite el onboarding remoto sin acudir a una oficina y es prerrequisito de HA-S01 (aprovisionamiento del usuario en el user pool) y del resto de servicios autenticados de la app. | Cumple | HA-S01 referencia explícitamente HU-M1.1-01 como su disparador de aprovisionamiento. |
| Estimable | Con los estados de éxito, fallo (documento ilegible, identidad no verificable, lista restrictiva) y calidad de imagen ya definidos, el equipo puede estimar captura, extracción y verificación. | Cumple | 8 SP es comparable a HU-W1.2-02, de complejidad de integración similar. |
| Pequeña | No cubre configuración de biometría de acceso ni inicio de sesión posterior; termina al activar la cuenta, dejando el inicio de sesión biométrico para HU-M1.1-02. | Cumple |  |
| Comprobable | La verificación KYC contra un proveedor externo no es instantánea, y la versión original no definía qué ve el usuario mientras espera el resultado, dejando ese tramo sin criterio verificable. Además, sigue pendiente el mockup dedicado del onboarding, como ya lo señala la propia fila de Mockups. | Por ajustar | Ajuste aplicado: nuevo criterio de estado "Verificando identidad" con tope de 30 segundos. Pendiente de diseño: frames de captura, confirmación y resultado de la verificación. |

## HU-M1.1-02 — Autenticarse en la aplicación móvil usando la biometría del dispositivo

| Campo | Detalle |
|---|---|
| ID | HU-M1.1-02 |
| Orden de implementación (Sprint 1) | 14 de 14 |
| Épica / feature | Épica 1 Móvil — Identidad y autoservicio del asegurado en movilidad / F1.1 — Identidad digital del asegurado con biometría |
| Estimación | 3 SP |
| Prioridad (MoSCoW) | Must |
| Mockups | [- Inicio de sesión con biometría](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=13-250): Desbloqueo de la sesión mediante la biometría del dispositivo. <br> [- Inicio de sesión con contraseña](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=23-489): Alternativa cuando la biometría no está habilitada o no puede validarse. <br> [- Sesión expirada](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=23-631): Solicitud de una nueva autenticación después de cinco minutos de inactividad. |

**Descripción.** Como asegurado de Solventa registrado en la aplicación móvil, quiero iniciar sesión usando la huella dactilar o la biometría disponible en mi dispositivo, para acceder de forma rápida y segura sin ingresar mi contraseña cada vez.

**Criterios de aceptación.**

- Cuando el usuario abre la aplicación y tiene habilitada para Solventa la biometría configurada en su dispositivo, la pantalla de inicio debe mostrar automáticamente el prompt de autenticación biométrica del sistema operativo.
- Cuando la autenticación biométrica es exitosa, la aplicación debe desbloquear localmente la sesión guardada —sin una nueva solicitud de autenticación completa contra el proveedor de identidad, según el mecanismo definido en HA-S01— y el usuario debe ver la pantalla de inicio.
- Cuando la autenticación biométrica falla, el sistema debe permitir hasta tres intentos antes de presentar la opción de autenticarse con usuario y contraseña.
- Cuando el dispositivo no tiene biometría configurada o el usuario no la ha habilitado para Solventa, la aplicación debe presentar directamente el formulario de usuario y contraseña.
- Cuando transcurren cinco minutos de inactividad de la sesión, la aplicación debe solicitar una nueva autenticación antes de permitir el acceso a sus servicios.

### Revisión INVEST

| Responsable de la revisión | Nombre: Leonel Parrales |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente | Requiere una cuenta ya registrada (HU-M1.1-01) y biometría habilitada, pero el inicio de sesión en sí se prueba con una cuenta fixture y respuestas simuladas del prompt biométrico del sistema operativo. | Cumple | Prueba autónoma con `BiometricPrompt`/CameraX simulados. |
| Negociable | Define el comportamiento por caso (biometría habilitada, fallida, no configurada, sesión expirada) sin fijar el API biométrico del dispositivo. | Cumple |  |
| Valiosa | Acceso rápido y seguro sin reingresar la contraseña en cada sesión; es el mecanismo de "desbloqueo local" que referencia HA-S01. | Cumple |  |
| Estimable | Alcance acotado a un flujo de login con estados conocidos; 3 SP es coherente frente al ancla (HU-W1.5-01 = 2 SP) dada la integración con el API biométrico nativo. | Cumple |  |
| Pequeña | No cubre registro, KYC (HU-M1.1-01) ni la administración de qué dispositivos quedan vinculados; se limita al inicio de sesión. | Cumple |  |
| Comprobable | La versión original no distinguía si el éxito biométrico dispara una reautenticación completa contra el proveedor de identidad o solo desbloquea localmente los tokens ya emitidos, lo cual cambia qué debía observarse en la prueba (tráfico de red o no) y era inconsistente con la descripción de HA-S01. | Por ajustar | Ajuste aplicado: el criterio de éxito ahora especifica el desbloqueo local de la sesión guardada, alineado con HA-S01. |
