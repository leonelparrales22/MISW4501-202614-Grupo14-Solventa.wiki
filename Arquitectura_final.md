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

## Modelo de despliegue

### Descripción

El modelo de despliegue muestra dónde se ejecutan los componentes de Solventa en AWS: clientes, Amazon API Gateway, servicios de negocio en ECS Fargate, bases de datos y middleware Multi-AZ, dentro de una región con dos zonas de disponibilidad.

### Diagrama

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/e262195f-698a-43c9-96e1-3b3a660d5f49" />

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| `«device»` | Dispositivo de ejecución | Representa los dispositivos desde los que acceden los clientes o socios. |
| `«executionEnvironment»` | Entorno de ejecución | Representa ECS Fargate y los componentes que ejecutan los servicios. |
| `«managed service»` | Servicio administrado de infraestructura | Representa API Gateway, RDS, ElastiCache, S3, Secrets Manager y servicios de observabilidad. |
| `«artifact»` | Artefacto desplegado | Representa servicios, clientes y aplicaciones desplegadas. |
| Línea de comunicación etiquetada | Ruta de comunicación | Indica la conexión entre nodos y el protocolo utilizado. |
| Dos zonas de disponibilidad | Distribución Multi-AZ | Representa redundancia y continuidad ante la caída de una zona. |
| Réplica o instancia por zona | Redundancia de ejecución o datos | Evita depender de una única instancia o zona. |

### Asignación de componentes y conectores a nodos de ejecución

En el diagrama, la asignación se lee por **contención**: un «artifact» dibujado dentro de un nodo («device», «executionEnvironment» o «managed service») se ejecuta en ese nodo. Los conectores de la vista funcional se materializan como las **rutas de comunicación** etiquetadas con su protocolo. Las dos tablas siguientes hacen explícita esa asignación, componente por componente y conector por conector.

#### Componentes → nodos de ejecución

| Componente (vista funcional) | Nodo de ejecución en el despliegue | Instancias y distribución |
|---|---|---|
| Cliente web (Angular + TS) | «executionEnvironment» Navegador web, en el «device» PC del usuario | Una instancia por sesión de usuario |
| Cliente móvil (Kotlin + Compose) | «executionEnvironment» Android Runtime, en el «device» Teléfono Android | Una instancia por dispositivo |
| Integración embebida (API pública) | «device» Canal del socio B2B | Operada por cada socio en su propia infraestructura |
| API Gateway (HA-01) | «managed service» Amazon API Gateway | Regional, administrado por AWS |
| Monitor of Health | Health checks del «managed service» Application Load Balancer (subred pública, en ambas AZ) | El componente de la vista funcional se materializa en la infraestructura del balanceador; intervalo, umbral y draining quedan bajo el experimento EXP-D03 |
| Servicio de originación (Go) | «executionEnvironment» clúster ECS Fargate, subredes privadas de la VPC | 2 tareas, una por zona de disponibilidad |
| Servicio de siniestros (Go) | «executionEnvironment» clúster ECS Fargate | 2 tareas, una por zona de disponibilidad |
| Servicio de socios B2B (Go) | «executionEnvironment» clúster ECS Fargate | 2 tareas, una por zona de disponibilidad |
| Servicio de auditoría y consentimientos (Go) | «executionEnvironment» clúster ECS Fargate | 2 tareas, una por zona de disponibilidad |
| Servicio de notificaciones (Go) | «executionEnvironment» clúster ECS Fargate | 2 tareas, una por zona de disponibilidad |
| Adaptadores de integración externa (circuit breaker, HA-02) | Clúster ECS Fargate, desplegados con el servicio de originación | Acompañan a las tareas del servicio que los invoca; la llamada es HTTP interno con timeout de 700 ms |
| Mensajería de eventos (HA-05) | «managed service» Amazon SNS (tópicos por dominio) y Amazon SQS (una cola estándar por consumidor + DLQ), fuera de la VPC y accedidos por VPC endpoints | Regionales y multi-AZ por diseño (ADR-01) |
| Bases de datos por servicio | «managed service» RDS PostgreSQL Multi-AZ, cinco instancias independientes | Primaria en AZ-a, standby síncrona en AZ-b, failover automático |
| Caché de perfil de riesgo (HA-D01) | «managed service» ElastiCache Redis | `Perfil_Riesgo_Cache`, TTL de 30 días |
| Media de siniestros (HA-L02) | «managed service» Amazon S3 | Regional |
| Stubs del ecosistema externo y Toxiproxy (RT-02) | Artefactos en el ambiente de simulación, dentro de la VPC | Solo en staging, durante los experimentos |
| Gestión de secretos (RN-02) | «managed service» AWS Secrets Manager | Entrega credenciales a las tareas en el arranque |
| Observabilidad (RC-02, RC-03) | «managed service» CloudWatch + X-Ray, instrumentación con OpenTelemetry | Recibe métricas, logs y trazas de todo el clúster |
| Entrega de notificaciones push | «external service» Firebase Cloud Messaging | Fuera de AWS |

#### Conectores → rutas de comunicación

| Conector (vista funcional) | Ruta en el despliegue (protocolo) | Extremos | Naturaleza |
|---|---|---|---|
| Acceso de clientes y socios | HTTPS/TLS | Navegador, Android y canal del socio → Amazon API Gateway | Síncrona, petición-respuesta |
| Enrutamiento interno de la API | VPC Link hacia el ALB y de ahí HTTP a las tareas | API Gateway → ALB → servicios en Fargate | Síncrona |
| Invocación de adaptadores | HTTP interno, timeout de 700 ms | Servicio de originación → adaptadores | Síncrona, protegida por circuit breaker |
| Integración con el ecosistema externo | HTTPS (en staging, a través de Toxiproxy) | Adaptadores → stubs de Open Finance, KYC y pasarela | Síncrona, con degradación elegante |
| Persistencia | TCP 5432 | Cada servicio → su propia base RDS | Síncrona, ACID dentro de cada servicio |
| Lectura y escritura de caché | TCP 6379, patrón cache-aside (HA-D01) | Servicio de originación → ElastiCache Redis | Síncrona, con fallback degradado |
| Publicación de eventos | HTTPS (SDK de AWS), con outbox en el emisor | Originación y siniestros → tópicos SNS | Asíncrona |
| Distribución de eventos | Suscripción fan-out configurada entre SNS y SQS | Tópicos SNS → colas SQS de auditoría y notificaciones | Asíncrona, una copia del evento por cola |
| Consumo de eventos | Long polling, con DLQ por cola | Colas SQS → servicios de auditoría y notificaciones | Asíncrona, consumidores idempotentes |
| Envío de push | HTTPS | Servicio de notificaciones → FCM → teléfono del asegurado | Asíncrona |
| Carga de evidencia de siniestros | HTTPS | Servicio de siniestros → S3 | Síncrona |
| Entrega de credenciales | API de Secrets Manager, en el arranque de cada tarea | Secrets Manager → tareas Fargate | Fuera del camino de las peticiones |
| Telemetría | OpenTelemetry | Servicios → CloudWatch + X-Ray | Fuera del camino de las peticiones |


## Modelo de contexto

### Descripción

El modelo de contexto muestra a Solventa como una aseguradora digital y sus principales relaciones con clientes, socios de distribución, proveedores de datos, proveedores de identidad y pagos, reaseguradoras y entidades regulatorias.

### Diagrama

<img width="1205" height="811" alt="Modelo de contexto de Solventa" src="https://github.com/user-attachments/assets/8a736a37-ba3a-4997-854e-376ac6adb0d4" />

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Contenedor central | Sistema de Solventa | Representa la plataforma de seguros digitales. |
| Actor o sistema externo | Entidad que interactúa con Solventa | Representa clientes, socios, proveedores, reaseguradoras y reguladores. |
| Línea con flecha | Relación o intercambio de información | Indica la dirección de la interacción con Solventa. |
| Etiqueta de relación | Propósito de la interacción | Describe datos, solicitudes o servicios intercambiados. |


## Decisiones arquitectónicas

Esta sección centraliza las decisiones aplicadas a los modelos. Los modelos individuales solo muestran su aplicación mediante las convenciones y los elementos visuales correspondientes.

### Estilos arquitectónicos

| Estilo | Decisión adoptada | Justificación | ASRs relacionados |
|---|---|---|---|
| **Layer-N** | Organizar la solución en N1 Persistencia, N2 Lógica de negocio, N3 Gateway y N4 Clientes. | Separa responsabilidades y permite razonar sobre el camino crítico de las solicitudes. | Latencia, modificabilidad, integración. |
| **Microservicios acotados** | Dividir la lógica de negocio por capacidades, con persistencia y despliegue independientes. | Permite escalar y desplegar de forma selectiva sin convertir cada operación en un servicio independiente. | Escalabilidad, disponibilidad, modificabilidad. |
| **Publicador/Suscriptor** | Usar eventos para auditoría, notificaciones y otros procesos no interactivos. | Desacopla temporalmente a productores y consumidores y absorbe picos de trabajo. | Disponibilidad, escalabilidad, integración. |

### Tácticas arquitectónicas

| Atributo | Táctica | Elemento que la implementa | ASR relacionado |
|---|---|---|---|
| Latencia | Introducir concurrencia | Orquestador de cotización y consultas paralelas a fuentes externas. | HA-L01 · EC-L01 |
| Latencia | Múltiples copias de datos | ElastiCache Redis. | HA-L01 · HA-D01 |
| Latencia | Múltiples copias de componentes | Varias instancias de cada servicio. | HA-L01 · EC-E03 |
| Latencia | Reducir overhead | Adaptadores implementados como librerías o componentes en proceso cuando corresponde. | HA-L01 |
| Disponibilidad | Monitorización | Monitor of Health, health checks, CloudWatch y OpenTelemetry. | HA-D01 · HA-D02 |
| Disponibilidad | Redundancia activa | Dos tareas Fargate por servicio, distribuidas entre zonas de disponibilidad. | HA-D01 · HA-D02 |
| Disponibilidad | Retiro de operación | Circuit Breaker, health checks y draining de instancias enfermas. | HA-D01 |
| Disponibilidad | Idempotencia | Clave única para la aceptación y los intentos de cobro. | HA-D02 |
| Disponibilidad | Failover | RDS PostgreSQL Multi-AZ con réplica síncrona y promoción automática. | HA-D01 · HA-D02 |

### Patrones arquitectónicos

| Patrón | Elemento que lo implementa | Propósito | ASR relacionado |
|---|---|---|---|
| **API Gateway** | Amazon API Gateway | Centralizar la entrada, autenticación, enrutamiento y control por socio. | HA-L01 · EC-FI01 |
| **Adaptador / Ports and Adapters** | Capa de adaptadores | Aislar el modelo interno de los contratos de proveedores externos. | HA-D01 · EC-FI02 |
| **Publisher–Subscriber** | Amazon SNS (tópicos por dominio) + Amazon SQS (una cola por consumidor) | Distribuir eventos sin acoplar productores y consumidores; el fan-out de SNS entrega cada evento a la cola de cada suscriptor. | HA-D02 · EC-E02 |
| **Cache-Aside** | ElastiCache Redis | Reutilizar información calculada y acelerar lecturas. | HA-L01 · HA-D01 |
| **Circuit Breaker** | Capa de adaptadores | Retirar temporalmente una dependencia externa que falla. | HA-D01 |
| **Database per Service** | Una base de datos por servicio | Aislar datos, fallos y cambios de esquema. | EC-FM01 · EC-FM02 |
| **Transactional Outbox** | Servicios publicadores | Persistir el evento junto con la operación de negocio antes de publicarlo. | HA-D02 · EC-E02 |
| **Consumidor idempotente** | Auditoría y cobros | Evitar efectos duplicados ante reentregas o reintentos. | HA-D02 |
| **Dead Letter Queue** | Una DLQ por cola SQS | Aislar los mensajes que agotan sus reintentos sin bloquear la cola ni perder el evento. | HA-D02 · EC-E02 |
| **Health Check API** | Servicios de negocio | Exponer una interfaz de control para que la infraestructura evalúe la salud de cada instancia. | HA-D01 |

### Decisiones de despliegue y relación con los ASRs

| Elemento | Decisión | Razonamiento | ASRs relacionados |
|---|---|---|---|
| Cómputo | ECS Fargate, con dos tareas por servicio y una por zona de disponibilidad. | Permite redundancia sin administrar servidores ni un clúster de Kubernetes, considerando el equipo y el presupuesto disponibles. | HA-D01 · HA-D02 · RN-01 |
| Entrada | Amazon API Gateway. | Centraliza el acceso de clientes y socios y permite aplicar políticas específicas por consumidor. | HA-L01 · EC-E01 · EC-E03 |
| Persistencia | RDS PostgreSQL Multi-AZ y una base independiente por servicio. | Aísla fallos y cambios; la réplica síncrona permite recuperar el servicio sin perder datos confirmados. | HA-D01 · HA-D02 · EC-FM01 · EC-FM02 |
| Caché | ElastiCache Redis con `Perfil_Riesgo_Cache` y TTL de 30 días. | Evita recalcular perfiles y soporta el camino de cotización definido para las dependencias externas. | HA-L01 · HA-D01 |
| Mensajería | Amazon SNS (tópicos por dominio) + Amazon SQS (una cola estándar por consumidor, con DLQ), fuera de la VPC y accedidos por VPC endpoints. | Desacopla auditoría, notificaciones y procesos no interactivos sin un broker que operar: ambos servicios son regionales y multi-AZ por diseño, con pago por uso. La entrega es at-least-once y sin orden estricto, lo que se cubre con outbox en los publicadores, consumidores idempotentes y DLQ por cola. Decisión cerrada en el ADR-01, que reemplaza la opción Amazon MQ / RabbitMQ. | HA-D02 · HA-05 · EC-E02 · RN-01 |
| Integraciones | Stubs de Open Finance, Open Data, KYC, pagos y firma, con Toxiproxy en staging. | Permite reproducir fallas y variaciones de proveedores que no están dentro del alcance real del proyecto. | RT-02 · HA-D01 · HA-D02 |
| Observabilidad | CloudWatch, X-Ray mediante OpenTelemetry y health checks. | Permite medir disponibilidad, latencia, errores y recuperación, además de aportar evidencia para los experimentos. | RC-02 · RC-03 |
| Seguridad operacional | AWS Secrets Manager. | Evita almacenar credenciales de socios y bases de datos en el código o el repositorio. | RN-02 |
| Archivos de siniestros | S3 para fotos y videos. | Separa objetos pesados del almacenamiento transaccional y evita degradar las bases de datos. | HA-L02 |

Los elementos cuyos parámetros todavía deben validarse mediante experimentos se marcarán posteriormente en la documentación de experimentos. El resultado de esos experimentos podrá modificar las decisiones y actualizar esta sección.
