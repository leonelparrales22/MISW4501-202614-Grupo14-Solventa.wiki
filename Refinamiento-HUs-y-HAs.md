# Historias de usuario
Las historias se presentan con su **orden de implementación dentro del Sprint 1** (posición X de 13), tomado del orden global de la [priorización](Priorización-Historias-de-usuario) y de la conformación de sprints. Ese campo — no la posición en esta página — indica qué se construye antes de qué: las historias de arquitectura se intercalan entre las funcionales (por ejemplo, HA-D02 va en la posición 7, entre la aceptación y el cobro que habilita).

## HU-W1.3-02 — Cobro de la prima y activación de la cobertura

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-02 |
| Orden de implementación (Sprint 1) | 7 de 13 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |
| Tipo | Necesaria |
| Mockups | [- Pago de la primera prima](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=14-337): Ingreso y confirmación del medio de pago dentro del flujo embebidon <br> [- Pago pendiente por falta de respuesta de la pasarela](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): Aceptación persistida, estado de pago pendiente y reintento automático. <br> [- Pago rechazado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-783): Alternativa de pago y conservación de la aceptación. <br> [- Póliza emitida y cobertura activa](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=14-556): Confirmación posterior al pago exitoso. |


**Descripción.** Como cliente, quiero pagar la prima en el mismo flujo a través de la pasarela de pago, para que mi cobertura quede activa en un máximo de 60 segundos después de la confirmación del pago.

**Criterios de aceptación.**

- Cuando la suscripción queda aprobada, el sistema debe solicitar el cobro de la prima a través de la pasarela de pago, dentro del mismo flujo.
- Cuando el pago se confirma, la cobertura debe activarse en un máximo de 60 segundos y el nuevo estado contractual debe reflejarse tanto para el equipo interno como en los canales de autoservicio del cliente.
- Cuando el pago es rechazado, la emisión debe quedar en estado de excepción visible para operaciones, sin perder la aceptación del cliente.
- Cuando la pasarela de pago no responde, el cliente debe ver el estado "Pago pendiente", su aceptación debe conservarse y el trámite debe continuar sin que tenga que iniciarlo de nuevo.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |

# Historias de arquitectura

## HA-D02 — Cobro de la prima sin pérdida ante caída de la pasarela de pago

| Campo | Detalle |
|---|---|
| ID | HA-D02 |
| Orden de implementación (Sprint 1) | 8 de 13 |
| Atributo de calidad | Disponibilidad |
| Escenario de calidad | EC-D02 — Cobro de la prima con pasarela de pago caída |
| HUs relacionadas | HU-W1.3-01, HU-W1.3-02, HU-W1.3-04 |
| Habilitador técnico | Adaptador de pasarela de pago + cola de reintentos idempotentes |
| Estimación | 5 SP |
| Tipo | Necesaria |
| Mockups |[- Pago pendiente por falta de respuesta de la pasarela](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): Comunicación al cliente, aceptación conservada y ventana de reintentos. <br> [- Monitoreo de emisiones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-2707): Visibilidad operativa de emisiones y excepciones. <br> [- Detalle de excepción](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-3141): Gestión y reanudación controlada de un paso fallido.|

**Descripción.** Como cliente que aceptó su oferta, cuando el sistema solicita el cobro de mi prima, dado que el core opera normalmente pero la pasarela de pago no responde, quiero que mi aceptación se conserve y el cobro se reintente de forma controlada hasta completarse o pasar a gestión manual, para obtener mi cobertura sin repetir el trámite ni pagar dos veces. Esto debe ocurrir para el 100 % de las aceptaciones, con exactamente un cobro por aceptación.

**Criterios de aceptación.**

- Cuando el cliente acepta la oferta, la aceptación debe quedar registrada y persistida antes de solicitar el cobro a la pasarela.
- Cuando la pasarela no responde, el cobro debe reintentarse con esperas crecientes y clave de idempotencia durante una ventana de 24 horas; el cliente debe ver el estado Pago pendiente con la confirmación de que su aceptación está guardada.
- Cuando la ventana de reintentos vence sin un cobro exitoso, la emisión debe quedar como excepción visible en el monitoreo de emisiones y debe poder reanudarse desde la aceptación registrada.
- La cobertura debe activarse únicamente cuando el pago está confirmado.
- El 100 % de las aceptaciones registradas durante la falla deben culminar en exactamente un cobro exitoso al restablecerse la pasarela: ninguna perdida y ninguna duplicada; este resultado debe validarse en un experimento con fallas inyectadas sobre el mock de la pasarela.
- El mismo mecanismo de reintentos e idempotencia debe aplicar al pago de indemnizaciones de siniestros.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: Nicolás Jaramillo |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |