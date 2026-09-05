## Modelo de flujo de control

### Descripción

Modela la **secuencia de invocaciones del proceso de cotización para un perfilamiento en línea**: El orden de los mensajes entre componentes, los intervalos durante los cuales cada uno tiene el control, los puntos de bifurcación del flujo y las restricciones temporales que gobiernan cada tramo.

El modelo fija cuatro decisiones de diseño:

- **La caché se consulta antes que cualquier fuente externa.** Si `Perfil_Riesgo_Cache` tiene un perfil vigente para ese cliente, el perfilamiento se resuelve con ese valor y el recorrido no emite ninguna consulta al ecosistema externo.
- **El acceso a las fuentes externas es concurrente**, bajo un presupuesto de 120 ms por dependencia y un corte total de 700 ms sobre el conjunto.
- **Que una dependencia venza su corte no aborta el recorrido.** El perfil se arma con las respuestas que sí llegaron dentro del plazo.
- **Las invocaciones entre Orquestador, perfilamiento y rating no cruzan la red** (marcadas `0 ms de red`), de modo que el presupuesto de latencia se consume íntegramente en el gateway, la caché y las llamadas al ecosistema externo.

Objetivo del escenario de calidad: **p95 ≤ 400 ms · p99 ≤ 800 ms**.

### Diagrama

<img width="100%" height="100%" alt="Blank diagram - Page 1" src="https://github.com/user-attachments/assets/75b3ad94-3dce-4c69-aabd-c1ca05a64f5d" />


### Secuencia

1. `Socio embebido → API Gateway → Orquestador de cotización` — entrada y enrutamiento de la solicitud.
2. `Orquestador → Servicio de perfilamiento` — invocación en proceso.
3. `Servicio de perfilamiento → Perfil_Riesgo_Cache` — consulta previa. El flujo bifurca en el fragmento `alt`.
4. **Rama `existe caché`:** `Perfil_Riesgo_Cache` retorna el perfil vigente (TTL 30 días) y el perfilamiento concluye sin acceso al ecosistema externo.
5. **Rama `no existe caché`:** `Servicio de perfilamiento → Capa de adaptadores`, con deadline de 700 ms sobre el conjunto. Dentro del fragmento `par`, la Capa de adaptadores emite las tres consultas de forma simultánea, con corte de 120 ms cada una. Open Finance y Open Data responden dentro de su corte; KYC vence el suyo y se representa como mensaje perdido.
6. La Capa de adaptadores retorna el subconjunto obtenido. El Servicio de perfilamiento agrega las respuestas disponibles y persiste el perfil resultante en caché.
7. `Orquestador → Motor de rating` — cálculo de prima y coberturas, en proceso.
8. Retorno de la oferta al socio a través del gateway.

### Convenciones utilizadas

| Notación | Significado | Aplicación en el modelo |
| --- | --- | --- |
| Barra gris sobre la línea de vida | Barra de activación | Intervalo en que el componente retiene el control. |
| Flecha continua / flecha punteada | Llamada síncrona / retorno | El emisor bloquea hasta recibir respuesta. |
| Flecha terminada en `X` | Mensaje perdido | La dependencia venció su corte; la espera se cancela. |
| Marco `alt` | Bifurcación excluyente | Ramas `existe caché` **o** `no existe caché`. |
| Marco `par` | Ejecución concurrente | Las tres consultas se emiten simultáneamente. |
| Flecha que retorna al mismo componente | Auto-mensaje | Procesamiento interno sin invocación externa. |
| Nota amarilla | Táctica de arquitectura | Ubica la táctica en el tramo donde se aplica. |
| Recuadro naranja `Ecosistema externo` | Sistemas de terceros | Componentes cuyo tiempo de respuesta Solventa no controla. |
| `0 ms de red` | Invocación en el mismo proceso | Sin serialización ni salto de red. |
| `120 ms` · `700 ms` · `p95 ≤ 400 ms` | Restricciones temporales | Presupuesto por dependencia, corte del conjunto y meta del escenario. |

### Tácticas visibles

| Táctica | Dónde se ve | ASR |
| --- | --- | --- |
| Introducir concurrencia | Fragmento `par` | HA-L01 |
| Limitar tiempo de ejecución | Cortes de 120 ms y 700 ms; mensaje perdido de KYC | HA-L01 · HA-D01 |
| Múltiples copias de datos | Rama `existe caché` | HA-L01 · HA-D01 |
| Degradación | Auto-mensaje `resolver con lo disponible` | HA-D01 |
| Reducir overhead | Invocaciones marcadas `0 ms de red` | HA-L01 |

---
## Modelo de componentes

### Descripción

Describe la **descomposición funcional de Solventa**: los componentes que la conforman, su agrupación en capas, los estereotipos de patrón que estructuran a cada uno y el conector que une a cada par.

El modelo fija cinco decisiones de diseño:

- **Las capas son una separación lógica de responsabilidades.** Cada capa usa la inmediatamente inferior y nunca al revés. La regla gobierna la dependencia entre componentes, no su distribución en procesos.
- **`Capa de adaptadores` es una librería enlazada en proceso** dentro de los servicios que la consumen, marcada con el estereotipo `«library»`. Aísla el modelo interno del formato particular de cada proveedor externo.
- **`Motor de rating` es un módulo de `Servicio de originación`**, con frontera propia dentro del componente compuesto. Las reglas actuariales quedan aisladas de emisión, endosos y cobros.
- **Cada servicio tiene base de datos propia.** Ningún conector va de un servicio a la base de datos de otro. `BD Auditoría` opera en modo *append-only*.
- **`Monitor of Health` está en LAYER 3**, por encima de los servicios que sondea. El conector `consulta de estado de salud` va de LAYER 3 a LAYER 2, en el mismo sentido que la regla de dependencia entre capas.

### Diagrama

<img width="100%" height="100%" alt="Diagrama en Compopnentes  -  Solventa  - Página 1 SOLVENTA (2)" src="https://github.com/user-attachments/assets/e6413290-adf7-4b8e-86b6-2ccf9c09ec8c" />



### Organización en capas

| Capa | Responsabilidad | Componentes |
|---|---|---|
| **LAYER 4 — Clientes** | Consumo del sistema | `Cliente web (Angular)` · `Cliente móvil (Kotlin/Android)` · `Socios embebidos` |
| **LAYER 3 — Gateway** | Recepción, enrutamiento y supervisión | `API Gateway «Facade»` · `Monitor of Health` |
| **LAYER 2 — Lógica de negocio** | Capacidades de negocio y mecanismos de soporte | `Servicio de originación «Facade»` (con `Orquestador de cotización`, `Servicio de perfilamiento` y `Motor de rating`) · `Servicio de siniestros` · `Servicio de gestión de socios B2B` · `Servicio de auditoría y consentimientos` · `Servicio de notificaciones` · `Cache distribuida (Redis)` · `Broker de mensajería (RabbitMQ) «Mediator»` · `Capa de adaptadores «library»` |
| **LAYER 1 — Persistencia** | Almacenamiento | `BD Originación` · `BD Siniestros` · `BD Socios` · `BD Auditoría (append-only)` · `BD Notificaciones` |

El `Ecosistema externo` queda fuera de las capas por tratarse de sistemas de terceros, no de componentes de Solventa.

### Conectores y qué transporta cada uno

| Conector | Etiqueta en el diagrama | Qué transporta |
|---|---|---|
| `Cliente web` → `API Gateway` | `solicitudes del portal` | Operación de negocio, siniestros, gestión B2B y analítica. |
| `Cliente móvil` → `API Gateway` | `solicitudes de la app` | Autoservicio del asegurado, billetera y reporte de siniestros. |
| `Socios embebidos` → `API Gateway` | `solicitudes de cotización` | **Camino crítico.** Cotización embebida desde el canal del aliado. |
| `API Gateway` → `Servicio de originación` | `cotización, emisión, cobro` | **Camino crítico.** Ciclo de vida de la póliza. |
| `API Gateway` → `Servicio de siniestros` | `radicación y consulta` | Alta y seguimiento del siniestro. |
| `API Gateway` → `Servicio de socios B2B` | `gestión de socios` | Alta de socios y credenciales. |
| `API Gateway` → `Servicio de auditoría` | `consulta de trazabilidad` | Decisiones de suscripción y consentimientos. |
| `Monitor of Health` → LAYER 2 | `consulta de estado de salud` | Sondeo periódico de la interfaz de control de cada servicio. |
| `Servicio de perfilamiento` → `Cache distribuida` | `lectura/escritura de perfil` | **Camino crítico.** Perfil de riesgo ya calculado. |
| `Servicio de siniestros` → `Cache distribuida` | `lectura de estado` | Última versión conocida del estado del siniestro. |
| `Servicio de perfilamiento` → `Capa de adaptadores` | `«use»` | Invocación en proceso, sin salto de red. |
| `Servicio de siniestros` → `Capa de adaptadores` | `«use»` | Invocación en proceso, sin salto de red. |
| `Capa de adaptadores` → `Ecosistema externo` | `consulta a proveedores` | **Camino crítico.** Señales de Open Finance, Open Data, KYC, pagos y firma. |
| Cada servicio → su base de datos | `persistencia` | Escritura y lectura del estado propio del servicio. |
| `Servicio de originación` → `Broker` | `PolizaEmitida` · `CobroRealizado` | Hechos de negocio publicados tras confirmar la operación. |
| `Servicio de siniestros` → `Broker` | `SiniestroAprobado` | Hecho que dispara notificación y pago paramétrico. |
| `Broker` → `Auditoría` · `Notificaciones` | `(consume)` | Suscripción a los hechos publicados. |

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Recuadro con icono de componente y puertos laterales | Componente UML | Unidad de software con interfaces propias. |
| Recuadro anidado dentro de otro | Componente compuesto | `Servicio de originación` contiene tres módulos que comparten proceso. |
| Cilindro | Base de datos | Persistencia propia de cada servicio. |
| Componente en verde | Mecanismo de supervisión | Distingue al `Monitor of Health` de los servicios de negocio. |
| Línea continua negra | Llamada síncrona | El emisor bloquea hasta recibir la respuesta. |
| Línea punteada gris con `«use»` | Uso de una librería en proceso | Invocación sin serialización ni salto de red. |
| Línea punteada naranja con nombre de evento | Publicación o consumo asíncrono | Hecho de negocio; el productor no conoce a sus consumidores. |
| **Línea continua roja** | **Camino crítico de latencia** | Recorrido del perfilamiento en línea: `p95 ≤ 400 ms · p99 ≤ 800 ms`. |
| Línea punteada verde | Nota de táctica arquitectónica | Relaciona una táctica con un componente o recorrido. |
| Nota gris con `Táctica:` y `Mecanismo:` | Táctica y su implementación | Nombra la táctica de Bass y el mecanismo concreto que la materializa. |
| `«Facade»`, `«Mediator»`, `«library»` | Patrón o tipo de componente | Identifica el patrón aplicado o el uso de una librería. |
| Anotación `append-only` | Registro inmutable | `BD Auditoría` no admite actualización ni borrado. |
| Banda `LAYER n` | Capa de la arquitectura | Organización en cuatro capas; la superior usa servicios de la inferior. |
| Ecosistema externo fuera de las capas | Sistema de terceros | Open Finance, Open Data, KYC, pagos y firma electrónica. |

### Estereotipos y patrones

| Estereotipo | Componente | Qué resuelve | Costo asumido |
|---|---|---|---|
| `«Facade»` | `API Gateway` · `Servicio de originación` | Interfaz simplificada de un subsistema complejo: el consumidor no conoce la estructura interna. | Oculta el origen de las fallas; se mitiga con trazas distribuidas. |
| `«Mediator»` | `Broker de mensajería` | Impide la comunicación directa entre servicios y convierte una malla de dependencias en una estrella. | Dificulta la depuración; se mitiga con correlación de eventos. |
| `«library»` | `Capa de adaptadores` | Aísla el modelo interno del formato de cada proveedor, sin costo de red. | El cambio de la librería obliga a redesplegar los servicios que la enlazan. |

### Tácticas visibles

| Táctica | Dónde se ve | ASR |
|---|---|---|
| Limitar respuesta a eventos | Nota sobre `API Gateway` — cuotas y *rate limiting* por socio | HA-L01 |
| Introducir concurrencia | Nota sobre `Servicio de originación` — consultas externas en paralelo | HA-L01 |
| Limitar tiempo de ejecución y degradación | Nota sobre `Servicio de perfilamiento` — corte duro y resolución parcial | HA-L01 · HA-D01 |
| Múltiples copias de datos | Nota sobre `Cache distribuida` | HA-L01 · HA-L02 · HA-D01 |
| Reducir overhead | Conectores `«use»` hacia `Capa de adaptadores` | HA-L01 |
| Monitor | `Monitor of Health` → interfaz de salud de LAYER 2 | HA-D01 |
| Reintento | `Broker de mensajería` — reentrega de eventos en cola | HA-D02 |