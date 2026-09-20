# Historias de usuario

## HU-W1.3-02 — Cobro de la prima y activación de la cobertura

| Campo | Detalle |
|---|---|
| ID | HU-W1.3-02 |
| Épica / feature | Épica 1 Web — Originación y ciclo de vida de la póliza / F1.3 — Emisión de la póliza tras la aceptación de la oferta |
| Estimación | 5 SP |
| Prioridad | Must |
| Tipo | Necesaria |

**Descripción.** Como cliente, quiero pagar la prima en el mismo flujo a través de la pasarela de pago, para que mi cobertura quede activa inmediatamente después del pago.

**Criterios de aceptación.**

- Cuando la suscripción queda aprobada, el sistema debe solicitar el cobro de la prima a través de la pasarela de pago, dentro del mismo flujo.
- Cuando el pago se confirma, la cobertura debe activarse y el nuevo estado contractual debe reflejarse tanto para el equipo interno como en los canales de autoservicio del cliente.
- Cuando el pago es rechazado, la emisión debe quedar en estado de excepción visible para operaciones, sin perder la aceptación del cliente.
- Cuando la pasarela de pago no responde, el cobro debe reintentarse de forma controlada y la emisión debe quedar diferida como excepción, sin afectar el resto de la plataforma.

**Mockups relacionados en Figma.**

- [E4 · Pago de la primera prima](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=14-337): ingreso y confirmación del medio de pago dentro del flujo embebido.
- [E4b · Pago pendiente por falta de respuesta de la pasarela](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): aceptación persistida, estado de pago pendiente y reintento automático.
- [E4c · Pago rechazado](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-783): alternativa de pago y conservación de la aceptación.
- [E5 · Póliza emitida y cobertura activa](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=14-556): confirmación posterior al pago exitoso.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: ____________________ |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Completa |  |  |  |
| Consistente |  |  |  |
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
| Atributo de calidad | Disponibilidad |
| Escenario de calidad | EC-D02 — Cobro de la prima con pasarela de pago caída |
| HUs relacionadas | HU-W1.3-01, HU-W1.3-02, HU-W1.3-04 |
| Habilitador técnico | Adaptador de pasarela de pago + cola de reintentos idempotentes |
| Estimación | 5 SP |
| Prioridad | Must · Negocio: Alta · Tecnología: Alta |
| Tipo | Necesaria |

**Descripción.** Como cliente que aceptó su oferta, cuando el sistema solicita el cobro de mi prima, dado que el core opera normalmente pero la pasarela de pago no responde, quiero que mi aceptación se conserve y el cobro se reintente de forma controlada hasta completarse o pasar a gestión manual, para obtener mi cobertura sin repetir el trámite ni pagar dos veces. Esto debe ocurrir para el 100 % de las aceptaciones, con exactamente un cobro por aceptación.

**Criterios de aceptación.**

- Cuando el cliente acepta la oferta, la aceptación debe quedar registrada y persistida antes de solicitar el cobro a la pasarela.
- Cuando la pasarela no responde, el cobro debe reintentarse con esperas crecientes y clave de idempotencia durante una ventana de 24 horas; el cliente debe ver el estado Pago pendiente con la confirmación de que su aceptación está guardada.
- Cuando la ventana de reintentos vence sin un cobro exitoso, la emisión debe quedar como excepción visible en el monitoreo de emisiones y debe poder reanudarse desde la aceptación registrada.
- La cobertura debe activarse únicamente cuando el pago está confirmado.
- El 100 % de las aceptaciones registradas durante la falla deben culminar en exactamente un cobro exitoso al restablecerse la pasarela: ninguna perdida y ninguna duplicada; este resultado debe validarse en un experimento con fallas inyectadas sobre el mock de la pasarela.
- El mismo mecanismo de reintentos e idempotencia debe aplicar al pago de indemnizaciones de siniestros.

**Mockups relacionados en Figma.**

- [E4b · Pago pendiente por falta de respuesta de la pasarela](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=16-578): comunicación al cliente, aceptación conservada y ventana de reintentos.
- [O1 · Monitoreo de emisiones](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-2707): visibilidad operativa de emisiones y excepciones.
- [O1b · Detalle de excepción](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas?node-id=31-3141): gestión y reanudación controlada de un paso fallido.

### Revisión por pares — INVEST y rúbrica del curso

| Responsable de la revisión | Nombre: ____________________ |
|---|---|

| Criterio | Feedback del revisor | Resultado: Cumple / No cumple / Por ajustar | Evidencia o ajuste propuesto |
|---|---|---|---|
| Completa |  |  |  |
| Consistente |  |  |  |
| Independiente |  |  |  |
| Negociable |  |  |  |
| Valiosa |  |  |  |
| Estimable |  |  |  |
| Pequeña |  |  |  |
| Comprobable |  |  |  |