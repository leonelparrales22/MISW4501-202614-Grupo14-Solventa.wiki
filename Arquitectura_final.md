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

---
## Modelo de información

### Descripción

Modela el **dominio de datos de Solventa y su distribución entre servicios**: las entidades principales, los flujos de datos que cruzan la red entre microservicios, y las decisiones de particionamiento, replicación y consistencia que sostienen las metas de disponibilidad y latencia del proyecto. Los modelos de componentes y de despliegue ya fijan que cada servicio de negocio es dueño exclusivo de su base de datos (RDS PostgreSQL Multi-AZ) y que la comunicación entre servicios ocurre por API síncrona a través del API Gateway o por eventos asíncronos vía Amazon SNS y SQS; este modelo detalla qué datos vive en cada base, cómo fluyen entre servicios y cómo se sostienen ante fallos de zona.

El modelo fija seis decisiones de diseño:

- **Database per service.** Cada servicio (originación, siniestros, socios B2B, auditoría/consentimientos, notificaciones) tiene su propio esquema RDS PostgreSQL; ningún servicio hace join directo contra la base de otro.
- **Replicación Multi-AZ síncrona** por servicio, con failover automático de zona (RTO ≤ 10 min), para sostener la meta de disponibilidad ≥ 99,9 % mensual (RC-02) sin intervención manual.
- **Caché de perfil de riesgo en Redis**, fuera de la base transaccional, con TTL de 30 días invalidado al recotizar — habilitador directo de `HA-D01` (oferta continua cuando el ecosistema externo está caído o supera 700 ms).
- **Idempotencia de cobro** vía `idempotency_key` única por aceptación en `Intento_Cobro` — habilitador directo de `HA-D02` (exactamente un cobro exitoso por aceptación, sin duplicados).
- **Consistencia fuerte intra-servicio, eventual entre servicios**, propagada por eventos (Amazon SNS/SQS) con *outbox pattern*, consumidores idempotentes y *dead-letter queue* por cola — mitiga el riesgo **R8** (inconsistencia de datos entre componentes).
- **Particionamiento de auditoría por fecha, append-only** — sostiene el registro inmutable exigido por `HA-03` y por `EC-S01`/`EC-S02`.

### Modelo de datos (diagrama ER)

```mermaid
erDiagram
    CLIENTE ||--o{ CONSENTIMIENTO_OPEN_FINANCE : otorga
    CLIENTE ||--o{ COTIZACION : solicita
    CLIENTE ||--o| PERFIL_RIESGO_CACHE : tiene
    SOCIO_B2B ||--o{ COTIZACION : origina
    COTIZACION ||--|| OFERTA : genera
    OFERTA ||--o| ACEPTACION : "si se acepta"
    ACEPTACION ||--|{ INTENTO_COBRO : reintenta
    ACEPTACION ||--o| POLIZA : activa
    POLIZA ||--o{ ENDOSO : tiene
    POLIZA ||--o{ SINIESTRO : origina
    SINIESTRO ||--o{ ETAPA_SINIESTRO : registra
    SINIESTRO ||--o{ EVIDENCIA_SINIESTRO : documenta
    POLIZA ||--o{ REGISTRO_AUDITORIA : genera
    CONSENTIMIENTO_OPEN_FINANCE ||--o{ REGISTRO_AUDITORIA : genera

    CLIENTE {
        uuid id PK
        string documento_identidad
        string nombre
        datetime fecha_registro
    }
    CONSENTIMIENTO_OPEN_FINANCE {
        uuid id PK
        uuid cliente_id FK
        string estado "otorgado | revocado"
        datetime fecha_otorgamiento
        datetime fecha_revocacion
    }
    PERFIL_RIESGO_CACHE {
        uuid cliente_id PK
        jsonb datos_perfil
        datetime fecha_calculo
        boolean provisional "true si viene de perfil actuarial base"
        int ttl_dias "30"
    }
    SOCIO_B2B {
        uuid id PK
        string nombre
        string credenciales_hash
        string cuota_transacciones
    }
    COTIZACION {
        uuid id PK
        uuid cliente_id FK
        uuid socio_id FK "nulo si es venta asistida"
        decimal prima
        jsonb coberturas
        datetime vigencia
    }
    OFERTA {
        uuid id PK
        uuid cotizacion_id FK
        string estado "normal | provisional | recotizada"
        boolean requiere_recotizacion
    }
    ACEPTACION {
        uuid id PK
        uuid oferta_id FK
        datetime fecha_aceptacion
        string estado_cobro "pendiente | pagado | excepcion"
    }
    INTENTO_COBRO {
        uuid id PK
        uuid aceptacion_id FK
        string idempotency_key UK
        int numero_intento
        string resultado "exitoso | fallido | pendiente"
        datetime fecha_intento
    }
    POLIZA {
        uuid id PK
        uuid aceptacion_id FK
        string numero_poliza
        string estado "activa | cancelada | vencida"
    }
    ENDOSO {
        uuid id PK
        uuid poliza_id FK
        jsonb cambios
        datetime fecha
    }
    SINIESTRO {
        uuid id PK
        uuid poliza_id FK
        int prioridad
        string estado_actual
    }
    ETAPA_SINIESTRO {
        uuid id PK
        uuid siniestro_id FK
        string etapa
        datetime fecha
    }
    EVIDENCIA_SINIESTRO {
        uuid id PK
        uuid siniestro_id FK
        string s3_key
        string tipo "foto | video"
        jsonb geolocalizacion
        datetime fecha_captura
    }
    REGISTRO_AUDITORIA {
        uuid id PK
        string entidad_origen
        uuid entidad_id
        string accion
        string actor
        datetime fecha "inmutable, append-only"
    }
```

### Flujo de datos entre servicios

```mermaid
flowchart LR
    subgraph SVC_ORIG["Servicio de originación"]
        SO[API originación]
        DBO[(RDS · Cliente, Cotización,<br/>Oferta, Aceptación, Intento_Cobro, Póliza)]
        CACHE[(ElastiCache Redis<br/>Perfil_Riesgo_Cache, TTL 30 días)]
        SO --> DBO
        SO <--> CACHE
    end

    subgraph SVC_SIN["Servicio de siniestros"]
        SS[API siniestros]
        DBS[(RDS · Siniestro, Etapa_Siniestro)]
        CACHE_SIN[(ElastiCache Redis<br/>Caché de lectura de siniestros)]
        S3EVID[(S3 · Evidencia de siniestros)]
        SS --> DBS
        SS <--> CACHE_SIN
        SS --> S3EVID
    end

    subgraph SVC_B2B["Servicio de gestión de socios B2B"]
        SB[API socios B2B]
        DBB[(RDS · Socio_B2B)]
        SB --> DBB
    end

    subgraph SVC_AUD["Servicio de auditoría y consentimientos"]
        SA[API auditoría]
        DBA[(RDS · Registro_Auditoria particionado por fecha,<br/>Consentimiento_Open_Finance)]
        SA --> DBA
    end

    subgraph SVC_NOT["Servicio de notificaciones"]
        SN[API notificaciones]
        DBN[(RDS · estado de envíos)]
        SN --> DBN
    end

    GW[API Gateway] --> SO
    GW --> SS
    GW --> SB
    GW --> SA

    SO -- eventos: PolizaEmitida,<br/>CobroRealizado --> BROKER[(Amazon SNS / SQS)]
    SS -- eventos: SiniestroAprobado --> BROKER
    BROKER --> SA
    BROKER --> SN

    SO -- IntegracionExterna --> ADAPT[Capa de adaptadores]
    ADAPT -- circuit breaker --> STUBS[Ecosistema externo: Open Finance,<br/>Open Data, KYC, pagos y firma]
```

### Estructuras de datos y estrategia de replicación

| Decisión | Detalle | Motivación |
|---|---|---|
| **Database per service** | Cada servicio (originación, siniestros, socios B2B, auditoría/consentimientos, notificaciones) tiene su propio esquema RDS PostgreSQL; ningún servicio hace join directo contra la base de otro. | Aísla fallos y permite escalar/desplegar cada servicio de forma independiente (facilidad de modificación, `EC-FM01`/`EC-FM02`). |
| **Replicación Multi-AZ** | RDS PostgreSQL Multi-AZ con réplica síncrona por servicio; failover automático de zona (RTO ≤ 10 min según la meta de disponibilidad del enunciado). | Sostiene la meta de disponibilidad ≥ 99,9 % mensual (`RC-02`) sin intervención manual ante caída de una zona. |
| **Caché de perfil de riesgo (Redis)** | `Perfil_Riesgo_Cache` vive en ElastiCache Redis, no en la base transaccional; TTL de 30 días, invalidado al recotizar. Se incorpora como refinamiento del servicio de originación, sin existir como componente explícito en el Modelo de Componentes. | Habilitador directo de **`HA-D01`**: permite responder con oferta provisional cuando Open Finance está caído o supera 700 ms, sin degradar la base transaccional. |
| **Idempotencia de cobro** | `Intento_Cobro` tiene una `idempotency_key` única por aceptación; los reintentos con backoff insertan un nuevo intento pero nunca duplican el cobro confirmado. | Habilitador directo de **`HA-D02`**: garantiza exactamente un cobro exitoso por aceptación, sin pérdidas ni duplicados. |
| **Consistencia fuerte intra-servicio, eventual entre servicios** | Dentro de cada base, transacciones ACID. Entre servicios, propagación por eventos vía Amazon SNS y SQS, con *outbox pattern* en el servicio emisor para no perder eventos si la publicación falla, consumidores idempotentes y *dead-letter queue* por cola para los eventos que no se logran procesar. | Mitiga el riesgo **R8** (inconsistencia de datos entre componentes). |
| **Particionamiento de auditoría** | `Registro_Auditoria` particionado por fecha (*append-only*); no se permite update ni delete. | Sostiene el registro inmutable exigido por **`HA-03`** y por `EC-S01`/`EC-S02`, sin degradar el performance de escritura al crecer el histórico. |
| **Caché de lectura de siniestros (Redis)** | El servicio de siniestros expone una caché de lectura en ElastiCache Redis con corte duro de 900 ms hacia la fuente de datos; ante timeout, responde con la última versión válida marcada `stale=true` en lugar de bloquear al cliente. | Habilitador directo de **`EC-L02`** (consulta ágil del estado del siniestro en la app móvil): sostiene p95 ≤ 2 s sin comprometer la confiabilidad del aviso de desactualización. |
| **Evidencia de siniestros en S3** | `EVIDENCIA_SINIESTRO` guarda solo la referencia (`s3_key`, tipo, geolocalización) del objeto; el binario (foto/video geoetiquetado) vive en S3, no en la base relacional. | Separa objetos pesados del almacén transaccional para no degradar la base ni sus respaldos; habilita **`HA-L02`** (siniestros en campo con evidencia fotográfica desde la app móvil). |

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Rectángulo con lista de atributos | Entidad | Cada tabla del modelo relacional (`Cliente`, `Cotización`, `Póliza`, `Siniestro`, `Registro_Auditoria`, etc.). |
| Línea con notación de pata de gallo | Cardinalidad de la relación | P. ej. un `Cliente` tiene muchas `Cotización`. |
| Etiqueta sobre la línea de relación | Nombre/naturaleza del vínculo | Describe qué representa la relación entre dos entidades. |
| Línea continua negra entre servicios | Comunicación síncrona | Llamada API a través del API Gateway. |
| Línea punteada naranja con nombre de evento | Comunicación asíncrona | Evento publicado/consumido vía Amazon SNS y SQS. |
| Cilindro | Base de datos propia del servicio | Persistencia relacional (RDS PostgreSQL Multi-AZ). |
| Rectángulo `Redis` | Caché distribuida | Perfil de riesgo y estado de siniestro, fuera de la base transaccional. |
| Icono de almacenamiento de objetos | Bucket S3 | Evidencia de siniestros (fotos/video), referenciada por `s3_key` desde `EVIDENCIA_SINIESTRO`. |
| Anotación `append-only` | Registro inmutable | `Registro_Auditoria` no admite actualización ni borrado. |

### Tácticas visibles

| Táctica | Dónde se ve | ASR |
|---|---|---|
| Múltiples copias de datos | Caché de perfil de riesgo (Redis) | `HA-D01` · `HA-L01` |
| Múltiples copias de datos | Caché de lectura de siniestros (Redis) | `HA-L02` · `EC-L02` |
| Reintento con idempotencia | `idempotency_key` en `Intento_Cobro` | `HA-D02` |
| Replicación activa-pasiva | RDS PostgreSQL Multi-AZ por servicio | `HA-D01` · `HA-D02` · `RC-02` |
| Mensajería con reintento y outbox | Eventos vía SNS/SQS con *outbox pattern* y *dead-letter queue* | Mitiga **R8** |
| Registro inmutable | Particionamiento *append-only* de `Registro_Auditoria` | `HA-03` · `EC-S01` · `EC-S02` |

## Modelo de concurrencia

### Descripción

El modelo de concurrencia representa cómo Solventa procesa solicitudes de forma síncrona y asíncrona. Detalla el paralelismo utilizado durante la cotización, los workers que procesan casos y eventos, la comunicación mediante Amazon SNS y Amazon SQS, la protección de integraciones externas con Circuit Breaker y la persistencia independiente de cada servicio.

El modelo se organiza mediante el estilo de N-Niveles: N4 Clientes, N3 Gateway, N2 Lógica de negocio y N1 Persistencia. El ecosistema externo se muestra fuera de estos niveles porque corresponde a proveedores y sistemas con los que Solventa se integra.

<img width="100%" height="100%" alt="modelo-concurrencia" src="https://github.com/user-attachments/assets/7b84ec00-5324-4959-8c20-f00742ee76d8" />

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Contenedor azul `N4 · Clientes` | Nivel de clientes | Agrupa el cliente web, el cliente móvil y los socios embebidos. |
| Contenedor naranja `N3 · Gateway` | Nivel de entrada | Agrupa el API Gateway y el punto de supervisión de salud. |
| Contenedor verde `N2 · Lógica de negocio` | Nivel de procesamiento | Agrupa los servicios de Originación, Siniestros, Socios, Auditoría y Notificaciones, además de adaptadores, Redis y mensajería. |
| Contenedor morado `N1 · Persistencia` | Nivel de almacenamiento | Agrupa las bases de datos aisladas de cada servicio. |
| Contenedor rosado `Ecosistema externo` | Sistemas de terceros | Representa Open Finance, Open Data, KYC, la pasarela de pagos y la firma electrónica. |
| Contenedor con borde verde | Frontera de un servicio o capacidad de negocio | Delimita los servicios de Originación, Siniestros, Socios, Auditoría y Notificaciones. |
| Rectángulo blanco | API, coordinador o adaptador | Representa puntos de entrada, el orquestador de cotización, los adaptadores externos y otros componentes de coordinación. |
| Rectángulo verde claro | Proceso o worker activo | Representa tareas que ejecutan trabajo concurrente, como Rating, Perfilamiento, Triage, Auditoría y Notificaciones. |
| Marco discontinuo `Ejecución concurrente` | Grupo de tareas paralelas | Delimita las tareas de Rating y Perfilamiento ejecutadas mediante Fork-Join durante la cotización. |
| Etiquetas `Fork` y `Join` | Inicio y sincronización del paralelismo | `Fork` divide la cotización en tareas paralelas y `Join` espera su consolidación antes de continuar con la emisión. |
| Rectángulo turquesa `Redis` | Caché y mecanismo de coordinación | Soporta lecturas rápidas, claves de idempotencia y locks asociados al proceso de cobro. |
| Rectángulo amarillo `AWS SNS` | Tópico de publicación de eventos | Recibe eventos de negocio, como `PolizaEmitida`, `CobroConfirmado` y `SiniestroAprobado`, y los distribuye a sus suscriptores. |
| Rectángulo amarillo `AWS SQS` | Cola de mensajes por consumidor | Desacopla el procesamiento de Auditoría y Notificaciones mediante colas independientes. |
| Etiqueta `Long Polling / ACK` | Consumo y confirmación de mensajes | Indica que los workers consultan las colas y confirman los mensajes procesados. |
| Rectángulo rojo claro `Circuit Breaker` | Protección de integraciones externas | Aísla temporalmente los fallos de los proveedores antes de que afecten al servicio de negocio. |
| Cilindro morado | Base de datos del servicio | Representa la persistencia propia de Originación, Siniestros, Auditoría, Notificaciones y Socios. |
| Línea continua negra con flecha | Comunicación síncrona | Representa llamadas entre clientes, gateway, APIs, procesos, adaptadores y bases de datos. |
| Línea discontinua roja con flecha | Comunicación asíncrona | Representa la publicación y el consumo de eventos mediante SNS y SQS. |
| Línea azul discontinua con puntos | Monitorización | Representa los health checks periódicos realizados por Health Monitor sobre las APIs. |
| Línea etiquetada `HTTPS` | Integración mediante protocolo web seguro | Representa la comunicación de los adaptadores con los proveedores externos. |
| Etiqueta `Commit`, `Bulk Insert` o `Persistencia de Estado` | Operación de almacenamiento | Identifica la acción realizada sobre la base de datos correspondiente. |
| Etiqueta `Append-only` | Registro de auditoría inmutable | Indica que los registros de auditoría se agregan sin actualizarse ni eliminarse. |
| Etiqueta `Consumidor idempotente` | Procesamiento tolerante a duplicados | Indica que Auditoría y Notificaciones pueden procesar nuevamente un evento sin generar efectos incorrectos. |