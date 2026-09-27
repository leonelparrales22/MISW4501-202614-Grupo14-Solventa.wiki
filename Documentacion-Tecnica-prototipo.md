# Documentación técnica del prototipo web y móvil

**Grupo 14 — Solventa** · Complementa el prototipo navegable entregado en la semana 7 y la guía de usuario. Describe cómo está construido el prototipo, cómo se ejecuta y en qué entornos deberán correr las dos aplicaciones que se construirán en el Proyecto Final 2 a partir de él.

## 1. Qué es el prototipo y dónde está

| Aspecto | Detalle |
|---|---|
| Herramienta | Figma (archivo de diseño con prototipo interactivo) |
| Archivo | [Solventa — Prototipo S7 — Pantallas](https://www.figma.com/design/ZBPl5l9oXTPlfiOHrzCM2M/Solventa-%25E2%2580%2594-Prototipo-S7-%25E2%2580%2594-Pantallas) |
| Páginas | `00 · Componentes` (fundamentos y biblioteca), `01 · Web portal` (canal embebido y portal por rol), `02 · Móvil` (app del asegurado), `03 · Usabilidad` (evidencias de internacionalización y accesibilidad) |
| Alcance | Todas las historias Must, Should de la [priorización](Priorización-Historias-de-usuario) tienen al menos una pantalla; las historias de arquitectura se evidencian en sus estados degradados (oferta provisional, pago pendiente, consulta en caché) |
| Trazabilidad | Cada historia detallada en las páginas de refinamiento ([Sprint 1](Refinamiento-HUs-y-HAs), [Sprints 2 y 3](Refinamiento-HUs-y-HAs-Sprint-2-y-3)) enlaza sus pantallas por identificador de nodo (`node-id`), de modo que el enlace abre el frame exacto |

## 2. Cómo se construyó

### 2.1 Fundamentos (página `00 · Componentes`)

- **Variables de diseño** en la colección `Solventa`: 25 colores (marca, texto, borde, fondo y semánticos de éxito, advertencia, error e información), 8 espacios (4 a 64 px) y 4 radios, en un modo *Claro*. Todos los componentes y contenedores están vinculados a estas variables, según la [guía de estilo](Guía_estilo_Solventa).
- **Tipografía**: 10 estilos de texto (títulos h1 a h3, subtítulo, cuerpo base, medio y pequeño, etiqueta, monto grande y monto medio) y un estilo de sombra para elevación.
- **Iconografía**: 75 íconos de la familia Lucide como componentes `icono/<nombre>`.
- **Biblioteca de componentes** con variantes y propiedades: Botón (tipo primario, secundario y terciario; estados; tamaños), Campo (texto y selector; estados), Estado (insignia por tono), Aviso, Casilla, Interruptor, Paso de flujo, Ítem de barra lateral, Navegación inferior móvil, Logotipo, Barra superior web, Barra de estado móvil, Estado vacío, Tarjeta y Hoja inferior (estas dos con ranura de contenido).

### 2.2 Convenciones de las pantallas

- **Web**: frames de 1440 px de ancho sobre una retícula de 12 columnas; el alto crece con el contenido (mínimo 900 px) para que ninguna vista quede cortada. Cada rol del portal (asegurado, asesor comercial, operaciones, socio comercial) tiene su sección, su inicio y su barra lateral con cierre de sesión. El canal embebido se presenta como una demo dentro del mismo portal, con la barra del banco aliado y un indicador de pasos.
- **Móvil**: frames de 390 px de ancho (mínimo 844 px de alto), barra de estado y navegación inferior con las pestañas Inicio, Pólizas, Siniestros y Perfil. Las hojas inferiores, la cámara y los diálogos del sistema operativo se representan como frames propios.
- **Variantes de estado**: los estados que las historias exigen (vacío, sin conexión, error, degradado, confirmación, modal) son frames separados con el sufijo *b*, *c*, etc., para que el prototipo navegable los recorra.
- **Jerarquía de acciones**: a lo sumo un botón primario por vista; las acciones alternativas usan el botón secundario y el terciario se reserva para enlaces de apoyo.
- **Nombres**: capas, componentes y textos en español neutro; los frames se identifican con un código (E para el canal embebido, P/A/S/O/B para el portal según el rol, M para móvil, U para usabilidad) seguido del nombre de la pantalla.

### 2.3 Prototipo interactivo

| Página | Punto de inicio | Recorrido principal |
|---|---|---|
| `01 · Web portal` | P0 (inicio de sesión del portal) y E1 (canal embebido, demo en el sitio del aliado) | *Entrar* abre el inicio del asegurado; desde P0 se llega a los demás roles; el botón *Ver demo del canal embebido* abre E1 y la demo recorre consentimiento, cálculo del perfil (avanza sola a los 2,5 s), oferta, pago y póliza emitida, con sus estados degradados |
| `02 · Móvil` | M0 (bienvenida) | Registro KYC o inicio de sesión con biometría, inicio, billetera, consentimientos, siniestros, asistencia, notificaciones y perfil; la barra inferior lleva a cualquier pestaña |

Reglas de enlace: todo botón, ítem de barra lateral, pestaña inferior, tarjeta de lista y flecha de volver está conectado; las flechas de volver móviles usan la acción *Volver*, los cierres regresan a la pantalla base y los diálogos vuelven a la pantalla que los abrió. Transiciones: disolver 0,2 s en web y desplazamiento lateral 0,3 s en móvil (desde abajo para hojas inferiores y cámara). Los estados degradados se alcanzan desde la pantalla normal por un control identificable (por ejemplo, el ícono de actualizar de la billetera abre el estado sin conexión).

### 2.4 Condiciones de usabilidad implementadas

| Condición | Evidencia en el prototipo |
|---|---|
| Internacionalización | Selector de idioma en el inicio de sesión, la bienvenida móvil y el perfil; frames espejo en inglés (oferta embebida U1, detalle del siniestro U2 y M19b) con moneda, fechas y textos de longitud distinta |
| Localización | Moneda en pesos colombianos con separadores locales, fechas en formato DD/MM/AAAA y horas en 24 h; en inglés, formato de Estados Unidos |
| Accesibilidad | Frame U3 con la escala de texto del sistema al 130 % sin recortes; contraste de la paleta según la guía de estilo; estados no comunicados solo por color (insignias con texto); áreas táctiles de 48 px en móvil |


## 3. Entornos objetivo de las aplicaciones (Proyecto Final 2)

El prototipo representa dos aplicaciones distintas que se construirán con el stack definido en [frameworks y ambientes](frameworks). Estos son los entornos en los que deberán ejecutarse.

### 3.1 Aplicación web (portal y canal embebido)

| Aspecto | Definición |
|---|---|
| Tecnología | Angular (componentes standalone y Signals) sobre TypeScript; internacionalización con Transloco y formatos regionales con la API `Intl` del navegador |
| Navegadores soportados | Las dos versiones más recientes de Google Chrome, Microsoft Edge, Mozilla Firefox y Apple Safari en escritorio, que es la política de soporte de Angular. Chrome es el navegador de referencia para las pruebas de extremo a extremo con Playwright |
| Resolución | Diseño de referencia 1440 × 900 px; el back-office está pensado para escritorio con un ancho mínimo de 1280 px. No se contempla una versión web para teléfonos porque el asegurado usa la aplicación móvil nativa |
| Requisitos del cliente | JavaScript habilitado, conexión HTTPS y cookies de sesión; el inicio de sesión se hace contra el proveedor de identidad de la plataforma (HA-S01) |
| Canal embebido | Se ejecuta dentro del sitio web del banco aliado con los mismos requisitos de navegador; el socio se autentica con credenciales de API en el API Gateway (HU-W3.1-01) |
| Sistemas operativos | Cualquiera que soporte los navegadores anteriores (Windows 10 u 11, macOS y Linux) |

### 3.2 Aplicación móvil (asegurado)

| Aspecto | Definición |
|---|---|
| Tecnología | Android nativo en Kotlin con Jetpack Compose; Hilt, Retrofit/OkHttp, Room, WorkManager, AndroidX Biometric, CameraX y Firebase Cloud Messaging |
| Versión mínima de Android | Android 8.0 (API 26). Desde esta versión existen los canales de notificación que exige el centro de notificaciones y los límites de ejecución en segundo plano que respeta la sincronización con WorkManager; las librerías del stack (Compose, CameraX, Biometric, Room) soportan esta versión y cubre la gran mayoría del parque Android activo |
| Versión objetivo | Android 15 (API 35), nivel requerido por Google Play para publicar aplicaciones nuevas en 2026; se compila con el SDK más reciente disponible |
| Hardware requerido | Cámara trasera y GPS (captura de evidencia geoetiquetada, HU-M2.1-01; asistencia en sitio, HU-M2.3-01). Sensor biométrico (huella o rostro) opcional: si no existe o no está configurado, la app ofrece usuario y contraseña (HU-M1.1-02) |
| Permisos en tiempo de ejecución | Cámara, ubicación precisa, notificaciones (Android 13 o superior) y uso de biometría; cada uno se solicita en el momento en que se necesita, con la explicación de su uso |
| Servicios del dispositivo | Servicios de Google Play para las notificaciones push; almacenamiento local cifrado para la billetera de pólizas y las colas de sincronización sin conexión (HA-04) |
| Conectividad | La app funciona con conexión intermitente: la billetera, la consulta de consentimientos y los borradores de siniestro se leen desde la copia local y se sincronizan al recuperar la red |
| Pantalla de referencia | 390 × 844 px (teléfono de 6,1 pulgadas); la interfaz se adapta a otros tamaños con Compose y soporta la escala de texto del sistema hasta el 130 % |
| Idiomas | Español (predeterminado) e inglés, seleccionables por aplicación sin cambiar el idioma del sistema |
| Distribución | Paquete firmado (APK o AAB) generado por el pipeline de integración continua desde la rama principal; instalación directa en los dispositivos de prueba y en los emuladores de Android Studio de la matriz de dispositivos |
| Fuera de alcance | iOS. El enunciado admite una aplicación nativa o híbrida; el equipo optó por Android nativo para explotar cámara, GPS y biometría con las librerías oficiales de la plataforma |

### 3.3 Servicios de los que dependen ambas aplicaciones

Las dos aplicaciones consumen los servicios de la plataforma a través del API Gateway, desplegados en contenedores sobre ECS Fargate en AWS, con PostgreSQL Multi-AZ, Redis, SNS/SQS, S3 y el proveedor de identidad administrado, tal como se describe en el [modelo de despliegue](Arquitectura_final). Para desarrollo y pruebas existen los cuatro ambientes definidos en [frameworks y ambientes](frameworks): local (Docker Compose con simuladores de las fuentes externas), test/CI (efímero por ejecución), staging (para experimentos, encendido solo durante su ventana) y producción demo.

