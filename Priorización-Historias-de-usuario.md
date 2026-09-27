# Priorización de historias de usuario y de arquitectura

**Grupo 14 — Solventa** · 59 ítems (54 historias de usuario + 5 historias de arquitectura) · **239 SP** (estimación acordada por el equipo; ancla: HU-W1.5-01 = 2 SP, escala Fibonacci).

**Método:** MoSCoW con orden de importancia dentro de cada nivel (el **#** es el orden global). Las historias de arquitectura se ubican como habilitadores: cada una va antes de las historias funcionales que dependen de ella. La misma regla aplica entre historias funcionales: cuando una historia es prerrequisito de otra (un listado de entrada o el productor de los datos que la otra consume), va antes que ella y su prioridad hereda la criticidad de la historia que habilita.

| # | ID | Historia | SP | Prioridad |
|---|----|----------|----|-----------|
| 1 | HU-W1.2-01 | Consentimiento en el flujo del crédito | 3 | Must |
| 2 | **HA-L01** | **Cotización embebida rápida bajo tráfico pico** | 8 | Must |
| 3 | **HA-D01** | **Oferta continua ante caída de la fuente de datos externa** | 8 | Must |
| 4 | HU-W1.2-02 | Cálculo del perfil de riesgo individualizado | 8 | Must |
| 5 | HU-W1.2-03 | Oferta personalizada en el flujo de originación | 5 | Must |
| 6 | HU-W1.3-01 | Aceptación de la oferta y disparo de la emisión | 5 | Must |
| 7 | **HA-D02** | **Cobro de la prima sin pérdida ante caída de la pasarela de pago** | 5 | Must |
| 8 | HU-W1.3-02 | Cobro de la prima y activación de la cobertura | 5 | Must |
| 9 | HU-W1.3-03 | Documento contractual y notificación | 3 | Must |
| 10 | **HA-S01** | **Autenticación y autorización por roles** | 5 | Must |
| 11 | HU-W1.1-01 | Cotización asistida por asesor | 5 | Must |
| 12 | HU-W1.1-02 | Bandeja de solicitudes a decisión humana | 5 | Must |
| 13 | HU-M1.1-01 | Registro con verificación de identidad (KYC) | 8 | Must |
| 14 | HU-M1.1-02 | Autenticación con biometría del dispositivo | 3 | Must |
| 15 | HU-M1.3-01 | Consulta de consentimientos en movilidad | 5 | Must |
| 16 | HU-M1.3-02 | Revocación efectiva del consentimiento en movilidad | 5 | Must |
| 17 | HU-W4.2-01 | Listado de consentimientos (cumplimiento) | 3 | Must |
| 18 | HU-W4.2-02 | Revocación de consentimiento desde el portal (≤ 5 min) | 5 | Must |
| 19 | HU-W2.1-01 | Radicación de siniestro con soportes | 3 | Must |
| 20 | HU-W2.2-01 | Cálculo automático de prioridad (triage) | 8 | Must |
| 21 | HU-W2.2-03 | Evaluación, aprobación y pago del siniestro | 5 | Must |
| 22 | HU-M2.1-01 | Captura de evidencia con geoetiquetado | 5 | Must |
| 23 | HU-M2.2-01 | Asistente guiado de radicación | 3 | Must |
| 24 | HU-M3.1-01 | Push del pago paramétrico automático | 5 | Must |
| 25 | HU-W3.1-01 | Generación de credenciales para socio nuevo | 5 | Must |
| 26 | HU-M1.2-01 | Billetera de pólizas con consulta offline | 5 | Must |
| 27 | HU-W4.1-01 | Consulta del registro de auditoría | 5 | Must |
| 28 | HU-W1.3-04 | Monitoreo de emisiones y excepciones | 5 | Should |
| 29 | HU-W1.1-03 | Formalización de la compra por el asesor | 3 | Should |
| 30 | HU-W1.5-02 | Renovación en línea por el asegurado | 3 | Should |
| 31 | HU-W1.5-01 | Consulta de pólizas próximas a vencer | 2 | Should |
| 32 | HU-W1.5-03 | Renovación asistida con recotización | 3 | Should |
| 33 | HU-W1.4-01 | Solicitud de modificación (autogestión) | 3 | Should |
| 34 | HU-W1.4-02 | Aplicación controlada del endoso | 5 | Should |
| 35 | HU-W1.6-01 | Cancelación con reembolso prorrateado | 3 | Should |
| 36 | HU-W1.6-02 | Cancelación automática por impago | 3 | Should |
| 37 | HU-W2.1-02 | Consulta de estado del siniestro | 2 | Should |
| 38 | HU-W2.1-03 | Intervención del asesor en la aprobación | 3 | Should |
| 39 | HU-W2.1-04 | Edición de la radicación devuelta | 3 | Should |
| 40 | HU-W2.2-02 | Cola de trabajo ordenada por prioridad | 2 | Should |
| 41 | HU-W2.3-01 | Asignación de prestador más cercano | 8 | Should |
| 42 | HU-M2.3-01 | Solicitud de asistencia (GPS + llamada) | 2 | Should |
| 43 | HU-W2.3-03 | Atención de solicitudes de asistencia entrantes | 3 | Should |
| 44 | HU-W2.3-02 | Seguimiento y cierre del caso | 3 | Should |
| 45 | HU-M2.2-02 | Borrador local y sincronización offline | 8 | Should |
| 46 | **HA-L02** | **Consulta ágil del estado del siniestro en la app móvil** | 2 | Should |
| 47 | HU-M2.4-01 | Consulta y seguimiento del siniestro (móvil) | 3 | Should |
| 48 | HU-M3.3-01 | Notificación por cambio de etapa | 3 | Should |
| 49 | HU-M3.2-01 | Alertas de vencimiento de póliza | 3 | Should |
| 50 | HU-W3.2-01 | Resumen del tablero para socios | 3 | Should |
| 51 | HU-W3.2-03 | Disponibilidad y tiempos de respuesta de la API | 5 | Should |
| 52 | HU-W1.4-03 | Historial de endosos para auditoría | 2 | Could |
| 53 | HU-M1.2-02 | Certificado digital: visualizar y compartir | 3 | Could |
| 54 | HU-M2.4-02 | Estados vacíos y degradación en la consulta | 2 | Could |
| 55 | HU-M3.2-02 | Acceso directo a la renovación desde la alerta | 2 | Could |
| 56 | HU-M3.3-02 | Indicación de acción pendiente | 2 | Could |
| 57 | HU-W3.2-02 | Cotizaciones y pólizas por producto | 2 | Could |
| 58 | HU-W4.1-02 | Exportación del registro de auditoría (JSON) | 2 | Could |
| 59 | HU-W3.1-02 | Ciclo de vida de credenciales y baja del socio | 3 | Could |

**Resumen:** Must 27 ítems · 138 SP — Should 24 · 83 SP — Could 8 · 18 SP. **Total: 239 SP.**

## Fundamento de la priorización

1. **Recorridos extremo a extremo del enunciado.** El caso insignia de seguro de vida hipotecario (consentimiento → perfilamiento → oferta → aceptación → cobro → emisión) encabeza la lista porque los recorridos 1, 2 y 5 del proyecto y el objetivo ON-01 (cotización + emisión < 5 min, conversión ≥ 15 %) dependen por completo de esa cadena.
2. **Obligaciones regulatorias no negociables.** Consentimiento explícito y revocación efectiva ≤ 5 minutos (RN-02 / Habeas Data) son Must en ambos canales aunque no "vendan": sin ellas el perfilamiento con Open Finance es ilegal (Art. 8 y 9 de la Ley 1581 de 2012). Igual la trazabilidad de las decisiones (RC-03): el registro de auditoría debe existir desde la primera póliza emitida. Por esa misma razón el listado de consentimientos (HU-W4.2-01) es Must: la revocación desde el portal se ejecuta desde el detalle de un consentimiento, al que se llega por el listado, así que hereda la criticidad de HU-W4.2-02.
3. **Objetivos de negocio.** ON-02 (5 socios B2B integrados) sube el alta de socios con aislamiento; el recorrido 4 del enunciado (siniestro paramétrico automático) sube el push del pago paramétrico; el recorrido 3 (siniestros) exige radicación y triage en el núcleo.
4. **Capacidades diferenciadoras del móvil.** Como se exige que el móvil explote las capacidades del hardware: biometría/KYC, billetera offline, cámara geoetiquetada y push son Must porque sin ellas el canal móvil no cumple su propósito diferencial.
5. **Dependencias técnicas.** Los habilitadores van antes que sus consumidores: la emisión (F1.3) antes que renovación y cancelación que la reutilizan; el triage antes que la cola priorizada; el resumen del tablero antes que sus desgloses; la infraestructura de push antes que las demás notificaciones; el listado de pólizas próximas a vencer antes que la renovación asistida que se inicia desde él (por eso HU-W1.5-01 sube a Should); y la solicitud de asistencia móvil antes que la bandeja web que atiende esas solicitudes (HU-M2.3-01 antes que HU-W2.3-03).
6. **Historias de arquitectura como habilitadores.** Las historias de arquitectura de los atributos dominantes (latencia y disponibilidad) y del atributo transversal de seguridad se insertan con la misma regla de dependencias: HA-L01 (gateway, caché y presupuestos de latencia) y HA-D01 (circuit breaker, adaptadores y caché de perfiles) van antes del cálculo del perfil que corre sobre ellas; HA-D02 (reintentos idempotentes de pago) va antes del cobro de la prima que la necesita; HA-S01 (autenticación y autorización por roles sobre un proveedor de identidad administrado) va antes de la venta asistida y del acceso móvil, sus primeros consumidores: toda historia que exige un usuario autenticado del portal o de la app depende de ella, mientras que el canal embebido no la requiere porque los socios autentican con credenciales de API directamente en el gateway (HU-W3.1-01); HA-L02 (caché de lectura de siniestros) va antes de la consulta móvil que la consume. Su prioridad MoSCoW hereda la criticidad de las historias funcionales que habilitan.
7. **Should y Could.** Should completa la promesa de cada feature sin bloquear el núcleo (posventa, monitoreo, seguimiento de siniestros, tableros). Could son consultas, variantes y exportaciones que pueden llegar al final sin poner en riesgo recorridos.