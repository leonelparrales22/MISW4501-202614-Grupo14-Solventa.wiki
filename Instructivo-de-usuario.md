**Grupo 14 — Solventa** · Proyecto Final 2 · Instructivo de usuario (versión 3.0.0 del portal y 0.3.0 de la app).

Esta guía explica cómo usar Solventa según quién eres. Cada rol ve un menú distinto: busca tu sección y sigue los pasos. Si necesitas saber cómo está construido el producto o cómo ejecutarlo, ve a la [Documentación técnica del producto](Documentación-técnica-del-producto).

| Si eres… | Usas | Tu sección |
|---|---|---|
| Cliente de un banco o comercio aliado que quiere asegurarse | El canal embebido del aliado | [1](#1-comprar-un-seguro-desde-el-canal-del-aliado) |
| Asegurado | El portal web y la app | [2](#2-asegurado-en-el-portal) y [7](#7-asegurado-en-la-app-móvil) |
| Asesor comercial | El portal web | [3](#3-asesor-comercial) |
| Analista de operaciones | El portal web | [4](#4-analista-de-operaciones) |
| Socio comercial | El portal web | [5](#5-socio-comercial) |

## Antes de empezar

- **Entrar al portal.** Abre la dirección del portal y entra con tu correo y tu contraseña en *Iniciar sesión*. El portal te reconoce por tu rol y te muestra tu menú a la izquierda. Si tu sesión vence, te lleva de nuevo al inicio de sesión y, al entrar, vuelves a donde estabas.
- **Idioma.** El selector de la barra superior cambia entre español (Colombia) e inglés. La app usa el idioma que elijas en *Perfil → Idioma*.
- **Cuentas de prueba.** Para la demo hay una cuenta por rol. Las contraseñas las entrega el equipo y no están en ningún repositorio.

---

## 1. Comprar un seguro desde el canal del aliado

Así lo vive el cliente dentro del sitio de su banco. En el portal está como demo, en `/embebido`.

1. **Consentimiento.** Lee para qué se usarán tus datos financieros y acepta. Sin este paso no se consulta nada.
2. **Perfil de riesgo.** Solventa consulta tus datos de Finanzas Abiertas y calcula tu perfil en segundos. Si una fuente no responde, verás una oferta provisional con el último perfil guardado, para que no te quedes esperando.
3. **Oferta.** Revisa la prima, la cobertura y la vigencia, y acéptala. Si la oferta vence, puedes pedir una nueva. Algunos casos pasan a revisión de un asesor; verás el estado y te avisaremos por correo.
4. **Pago.** Paga la prima con tarjeta. Si el pago queda pendiente o lo rechazan, la pantalla te dice qué pasó y te deja intentarlo de nuevo sin cobrarte dos veces.
5. **Póliza emitida.** Ves tu número de póliza y puedes descargar el documento. También te llega por correo.

## 2. Asegurado en el portal

Tu menú: **Inicio · Mis pólizas · Mis siniestros · Mis solicitudes · Mi perfil**.

### 2.1 Tus pólizas

- **Ver tus pólizas:** *Mis pólizas* muestra cada póliza con su estado (vigente, en gracia por no pago o cancelada). Abre una para ver el detalle.
- **Renovar:** cuando tu póliza esté cerca de vencer, entra al detalle y pulsa *Renovar*. Revisa las nuevas condiciones, paga y listo.
- **Pedir un cambio** (beneficiarios, suma asegurada o datos personales): en el detalle de la póliza entra a la opción de modificar, llena lo que quieres cambiar y envía. La solicitud queda en *Mis solicitudes* con su estado: radicada, en revisión, aplicada o devuelta con observaciones.
- **Cancelar:** en el detalle de la póliza entra a la opción de cancelar. Antes de confirmar ves cuánto te reembolsamos por el tiempo que no usaste. Si prefieres no hacerlo, pulsa *Conservar mi póliza*.
- **Pago atrasado:** si una cuota no se pudo cobrar, la póliza aparece con «Pago pendiente» y te dice cuándo se vuelve a intentar el cobro y hasta cuándo sigue vigente.

### 2.2 Tus siniestros

1. Entra a *Mis siniestros* y pulsa *Reportar un siniestro*.
2. Elige la póliza y el tipo de siniestro. El portal te muestra qué soportes son obligatorios para ese tipo.
3. Cuenta qué pasó, cuándo y dónde, y si quieres, cuánto estimas la pérdida.
4. Sube los soportes (fotos y documentos, hasta 10 MB cada uno) y pulsa *Radicar*. Recibes un número de radicado (por ejemplo, SIN-2026-01655) y el comprobante en PDF.
5. En *Mis siniestros* sigues el caso: en qué etapa está, cuándo cambió por última vez y, en el detalle, la línea de tiempo con la prioridad y el prestador asignado.
6. Si el asesor te devuelve el reporte porque falta algo, verás qué te pide. Pulsa *Corregir*, ajusta lo que falta y reenvía; el caso conserva el mismo número.

## 3. Asesor comercial

Tu menú: **Inicio · Cotizaciones · Bandeja de decisión · Renovaciones · Siniestros**.

- **Cotizar para un cliente:** en *Cotizaciones* llena los datos del cliente y genera la cotización. Si un proveedor de datos no responde, la cotización sale en modo degradado y lo dice claramente.
- **Formalizar la compra:** en el resultado de la cotización pulsa *Formalizar*, registra la llamada grabada en la que el cliente aceptó y confirma. Así se emite la póliza a nombre del cliente.
- **Decidir casos en revisión:** la *Bandeja de decisión* lista las solicitudes que el sistema no aprobó solo. Abre una, revisa el perfil y decide: aprobar, ajustar la oferta o rechazar, siempre con un motivo.
- **Renovaciones:** *Renovaciones* muestra las pólizas que vencen pronto, con filtro por rango de fechas. Abre una, recotiza con los datos actuales, registra la aceptación del cliente y formaliza.
- **Revisar siniestros radicados:** en *Siniestros* abre una radicación, revisa los soportes y apruébala para que pase a evaluación. Si algo no sirve, márcalo como ilegible o pide lo que falta y devuélvela al cliente con un mensaje.

## 4. Analista de operaciones

Tu menú: **Inicio · Emisiones · Endosos · Siniestros · Asistencias · Socios · Auditoría · Consentimientos**.

### 4.1 Pólizas

- **Emisiones:** el monitoreo muestra las emisiones del día y las que quedaron en excepción (por ejemplo, un pago que no se confirmó). Abre una excepción y reinténtala con una nota.
- **Endosos:** la bandeja lista las solicitudes de modificación de los asegurados. Abre una, revisa el cambio y aplícalo, o devuélvela con observaciones. El historial de endosos de cada póliza queda en modo de solo lectura.

### 4.2 Siniestros

1. **Cola por prioridad:** *Siniestros* ordena los casos en evaluación por su nivel de prioridad (Triage 1, 2 o 3), con indicadores y filtros.
2. **Evaluar:** abre un caso y revisa el desglose: valor bruto menos deducible igual a monto aprobado. Aprueba o rechaza con motivo. Al aprobar, el pago sale solo; si falla, el caso queda como excepción de pago y puedes reintentarlo con la cuenta corregida.
3. **Asignar el prestador:** desde la evaluación pulsa *Asignar prestador*. El sistema busca los disponibles con la especialidad necesaria, del más cercano al más lejano, y te sugiere uno. Si no hay nadie cerca, amplía el radio. El prestador recibe por correo la ubicación del incidente.
4. **Seguir la intervención:** con el prestador asignado pulsa *Ver seguimiento de la intervención*. Registra cada avance que te reporte el prestador: aceptado, en desplazamiento, visita con su informe (causa, daño, costo, días y fotos), reparación autorizada y reparación ejecutada. La línea de tiempo se actualiza al instante.
5. **Cerrar el caso:** cuando el prestador termine, pulsa *Cerrar caso*, elige el resultado, confirma y cierra. El cierre deja registrado quién lo hizo y libera al prestador. Si todavía falta algún avance, el diálogo te dice cuál.

La lista de prestadores y su disponibilidad se administra en *Siniestros → Prestadores*.

### 4.3 Asistencias en sitio

1. *Asistencias* muestra las solicitudes que llegan desde la app, las más recientes primero, con su ubicación en el mapa. La bandeja se refresca sola.
2. Abre una y pulsa *Atender*. Registra qué necesita el asegurado (grúa, asistencia vial…) y el sistema sugiere el prestador más cercano con esa especialidad.
3. Si el teléfono no logró compartir su ubicación, escribe la dirección que te dicte el asegurado y pon el pin en el mapa.
4. Pulsa *Despachar* y confirma. El prestador recibe el aviso. Si el caso se resolvió por otro medio, ciérralo con su motivo.

### 4.4 Socios, auditoría y consentimientos

- **Socios:** lista los socios con su cuota diaria y su consumo. Abre uno para aprobarlo, ver sus credenciales y rotarlas. El secreto se muestra una sola vez: cópialo en ese momento.
- **Auditoría:** busca una póliza o una cotización por su identificador y ve el registro completo de cómo se decidió.
- **Consentimientos:** lista los consentimientos de Finanzas Abiertas con filtros. Abre uno para ver su detalle y, si hace falta, revócalo. La revocación queda en curso hasta que la entidad la confirma.

## 5. Socio comercial

Tu menú: **Tablero · Desempeño técnico · Credenciales**.

- **Tablero:** cuántas cotizaciones hiciste, cuántas pólizas se emitieron y tu tasa de conversión, para hoy, los últimos 7 o 30 días, o un rango a tu medida.
- **Desempeño técnico:** si la API está operativa, degradada o no disponible, su disponibilidad frente al objetivo, el tiempo de respuesta y los incidentes del periodo.
- **Credenciales:** tus llaves de integración. Al rotarlas, las anteriores siguen funcionando un tiempo para que alcances a cambiarlas en tu sistema.

## 6. Mi perfil

Todos los roles tienen *Mi perfil* con sus datos. Para salir, usa *Cerrar sesión* al final del menú.

---

## 7. Asegurado en la app móvil

La app está pensada para lo que haces en la calle. Abajo tienes cuatro pestañas: **Inicio · Pólizas · Siniestros · Perfil**. Funciona en Android 8.0 o superior.

### 7.1 Registrarte y entrar

1. En la bienvenida pulsa *Crear cuenta*.
2. Toma la foto de las dos caras de tu documento de identidad para verificarla. La app te avisa si la foto salió borrosa.
3. Crea tu contraseña y entra.

### 7.2 Tus pólizas, incluso sin señal

*Pólizas* muestra tu billetera de pólizas. Se guarda en el teléfono, así que puedes consultarla en modo avión o sin señal. Cuando una póliza esté por vencer, te llega un aviso a los 30, 15 y 5 días.

### 7.3 Reportar un siniestro desde el lugar

1. En *Siniestros* pulsa *Reportar un siniestro* y sigue el asistente paso a paso.
2. Toma las fotos con la cámara de la app: cada foto guarda la hora y la ubicación, lo que da confianza a la evidencia.
3. Si te quedas sin señal, el reporte se guarda como **borrador** en el teléfono y lo puedes retomar después. Si lo envías sin conexión, queda *Sin enviar* y sale solo cuando vuelve la señal. Si falla tres veces, verás *Envío fallido* y el botón *Reintentar ahora*. Nunca se crea un radicado duplicado.
4. Sigue el caso en *Siniestros*: la línea de tiempo muestra cada etapa. Si tu póliza es paramétrica (por ejemplo, retraso de vuelo), verás la resolución automática y el pago.

### 7.4 Pedir asistencia

Desde *Siniestros* puedes pedir asistencia en sitio. La app comparte tu ubicación y te deja llamar a la línea de atención. Si no puede ubicarte (permiso negado o sin GPS), lo dice y el analista toma tu dirección en la llamada.

### 7.5 Avisos y consentimientos

- **Notificaciones:** te llega un *push* cada vez que tu siniestro cambia de etapa, cuando se paga y cuando tu póliza está por vencer. Los avisos quedan en el centro de notificaciones y en *Perfil* decides cuáles recibir.
- **Consentimientos:** en la sección de consentimientos ves a qué entidades autorizaste a compartir tus datos y puedes revocar cualquiera, confirmando con tu huella.

---

## 8. Preguntas frecuentes

| Pregunta | Respuesta |
|---|---|
| Veo «Acceso no autorizado» | Esa pantalla es de otro rol. Vuelve a *Inicio* desde el menú |
| La oferta dice «provisional» | Una fuente de datos no respondió a tiempo. La oferta usa tu último perfil guardado y es válida |
| Mi reporte en la app dice «Sin enviar» | No había señal. Sale solo cuando vuelva; no tienes que hacer nada |
| No encuentro la opción de cancelar | Solo aparece en pólizas vigentes. Una póliza en gracia por no pago muestra primero cómo ponerse al día |
| No me llegan los avisos de la app | Revisa que la app tenga permiso de notificaciones en Android y que el tipo de aviso esté activo en *Perfil* |
