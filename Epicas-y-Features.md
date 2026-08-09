# WEB

## Épica 1: Originación y ciclo de vida de la póliza

**Descripción:** Permitir que asesores y equipos de operaciones gestionen —y que el cliente autogestione en la posventa— la vida completa de una póliza, desde la venta asistida y la oferta hasta la renovación o la cancelación, con una vista centralizada que refleje en tiempo real el estado contractual del asegurado, evitando inconsistencias entre el equipo interno y lo que el cliente ve en sus canales de autoservicio. 

- **F1.1 — Cotización y venta asistida por asesor** 
    - **Propósito:** Permitir que un asesor de Solventa genere cotizaciones y gestione la compra de un seguro en nombre de un cliente —por ejemplo, en casos que la suscripción automática enruta a decisión humana— apoyándose en el mismo motor de rating y perfilamiento que usan los canales embebidos. 

- **F1.2 — Generación de oferta personalizada de vida hipotecario**
    - **Propósito:** Consultar fuentes de Open Data y Open Finance para calcular el perfil de riesgo individualizado y generar la oferta dentro del flujo de originación del crédito.

- **F1.3 — Emisión de la póliza tras la aceptación de la oferta** 
    - **Propósito:** Completar la emisión de la póliza cuando el cliente acepta la oferta, generando el documento contractual, cobrando la prima, activando la cobertura y notificando al cliente, sin intervención manual redundante.

- **F1.4 — Gestión de modificaciones y endosos**
    - **Propósito:** Habilitar cambios controlados sobre una póliza vigente (beneficiarios, sumas aseguradas, datos del asegurado), dejando trazabilidad de cada endoso para auditoría posterior.

- **F1.5 — Renovación de pólizas**
    - **Propósito:** Permitir al cliente o al asesor extender la vigencia de una póliza próxima a vencer, recotizando las condiciones cuando aplique y emitiendo el certificado renovado.

- **F1.6 — Cancelaciones y reembolsos**
    - **Propósito:** Procesar la cancelación de una póliza a solicitud del cliente o por incumplimiento, calculando automáticamente el prorrateo de prima a reembolsar.

---

## Épica 2: Atención y resolución de siniestros

**Descripción:** Permitir que el asegurado gestione su siniestro en línea y que el equipo de operaciones lo priorice, evalúe y resuelva hasta el pago, con trazabilidad completa de cada caso.

- **F2.1 — Radicación y seguimiento de siniestros por el asegurado**
    - **Propósito:** Permitir al cliente reportar un siniestro desde el portal, adjuntar los soportes requeridos y consultar el estado de su trámite en cada etapa.

- **F2.2 — Priorización automática de siniestros entrantes (triage)**
    - **Propósito:** Clasificar y priorizar los siniestros entrantes según severidad, monto estimado y tiempo de respuesta comprometido, para que el equipo atienda primero los casos más urgentes y ejecute los pagos de forma manual o automática.

- **F2.3 — Asignación y seguimiento de peritos y talleres**
    - **Propósito:** Asignar el siniestro al prestador adecuado según ubicación y especialidad, y hacer seguimiento de su intervención hasta el cierre del caso.

---

## Épica 3: Gestión B2B para socios comerciales (seguro embebido)

**Descripción:** Permitir a bancos, aerolíneas, plataformas de comercio electrónico y otros aliados integrar, administrar y monitorear de forma sencilla la comercialización de seguros embebidos mediante las APIs de Solventa, con aislamiento y control por socio.

- **F3.1 — Incorporación de socios y gestión de credenciales**
    - **Propósito:** Facilitar la incorporación de nuevos aliados, administrando la generación de credenciales y tokens de acceso, la asignación de límites de consumo y el aislamiento de recursos, para garantizar un funcionamiento seguro e independiente por cada socio.

- **F3.2 — Tablero de desempeño de integraciones para socios**
    - **Propósito:** Proporcionar indicadores en tiempo real que permitan a los socios conocer el volumen de cotizaciones, las pólizas emitidas, las tasas de conversión y el desempeño de sus integraciones, incluyendo métricas de disponibilidad y tiempos de respuesta.

---

## Épica 4: Analítica, cumplimiento y trazabilidad

**Descripción:** Proveer a actuaría, cumplimiento y la alta dirección la visibilidad y la evidencia necesarias para sustentar cada decisión de negocio ante el regulador, los reaseguradores y los propios clientes.

- **F4.1 — Auditoría de decisiones de suscripción y pricing**
    - **Propósito:** Reconstruir, para cualquier póliza, qué datos y reglas llevaron a un precio o a una decisión de aceptación o rechazo del riesgo.

- **F4.2 — Gestión de consentimientos de Open Finance (cumplimiento)**
    - **Propósito:** Visualizar, auditar y revocar los consentimientos de datos financieros otorgados por los clientes, cumpliendo el plazo de revocación efectiva exigido.

# MÓVIL

## Épica 1: Identidad y autoservicio del asegurado en movilidad

**Descripción:** Permitir al asegurado registrarse, verificar su identidad, consultar sus coberturas y administrar sus consentimientos desde su dispositivo móvil, garantizando el acceso en cualquier lugar mediante biometría y capacidades sin conexión.

- **F1.1 — Identidad digital del asegurado con biometría**
    - **Propósito:** Validar la identidad del cliente en el registro mediante reconocimiento facial o huella con prueba de vida (KYC), y permitirle el acceso posterior con la biometría del dispositivo, evitando la suplantación de identidades.

- **F1.2 — Billetera de pólizas con consulta sin conexión**
    - **Propósito:** Permitir la lectura de certificados, coberturas y credenciales sin conexión a internet, sincronizando los datos automáticamente al recuperar señal.

- **F1.3 — Gestión del consentimiento de Open Finance desde el dispositivo**
    - **Propósito:** Permitir que el cliente otorgue o revoque, desde su móvil, el acceso a sus datos financieros usados para pricing y suscripción, con evidencia auditable del consentimiento.

---

## Épica 2: Reporte y seguimiento de siniestros en campo

**Descripción:** Aprovechar las capacidades del dispositivo móvil para que el cliente reporte un siniestro en el momento y lugar donde ocurre, con evidencia de calidad suficiente para acelerar la evaluación, y pueda seguir su caso sin tener que llamar o esperar.

- **F2.1 — Captura de evidencia con cámara (fotos y video geoetiquetados)**
    - **Propósito:** Permitir que el cliente documente el siniestro con fotos o video georreferenciados en el momento del hecho, agilizando la evaluación posterior.

- **F2.2 — Reporte guiado del siniestro paso a paso**
    - **Propósito:** Conducir al cliente a través de un formulario adaptativo según el tipo de siniestro, reduciendo errores u omisiones en la información reportada.

- **F2.3 — Solicitud de asistencia con prestadores cercanos**
    - **Propósito:** Ubicar talleres o prestadores cercanos al cliente mediante geolocalización y permitirle solicitar asistencia en sitio directamente desde la aplicación.

- **F2.4 — Consulta del estado del siniestro**
    - **Propósito:** Mostrar al cliente la línea de tiempo de su siniestro —radicado, en evaluación, aprobado, pagado—, incluida la resolución automática de los siniestros paramétricos, sin necesidad de llamar.

---

## Épica 3: Notificaciones y experiencia proactiva

**Descripción:** Mantener al cliente informado de forma proactiva sobre los eventos relevantes de su relación con Solventa —pagos automáticos, vencimientos y avances de sus trámites—, reforzando su confianza en la compañía.

- **F3.1 — Notificación push del pago paramétrico automático**
    - **Propósito:** Avisar al cliente de inmediato cuando un evento externo (retraso de vuelo, evento climático) dispara el pago automático de su siniestro paramétrico.

- **F3.2 — Alertas de vencimiento y renovación próxima**
    - **Propósito:** Recordar al cliente con anticipación que su póliza está por vencer, dándole tiempo para decidir si renueva o modifica su cobertura.

- **F3.3 — Notificación de cambio de estado del siniestro**
    - **Propósito:** Informar al cliente cada vez que su siniestro avanza de etapa (evaluado, aprobado, pagado), reduciendo la incertidumbre del proceso.