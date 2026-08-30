# Modelos de Arquitectura

## Modelo de contexto

<img width="1205" height="811" alt="image" src="https://github.com/user-attachments/assets/8a736a37-ba3a-4997-854e-376ac6adb0d4" />

## Diagrama de Componentes

El modelo describe qué hace el sistema y cómo se reparte el trabajo entre sus componentes: los clientes web y móvil junto con los socios embebidos (LAYER 4), la entrada por el API Gateway (LAYER 3), los cinco servicios de negocio con la caché distribuida, el broker de mensajería, la capa de adaptadores y el monitor de salud (LAYER 2), y las cinco bases de datos, una por servicio (LAYER 1).

## Por qué este estilo
Elegimos **capas** ya que **la latencia** es uno de nuestros dos atributos dominantes. Al ser la capa una división lógica, no genera costo al proceso, ya que pensó en un sistema distribuido, se decidió dejar el motor de rating dentro del servicio de originación y los adaptadores quedaron como librería: así el camino crítico de la cotización solo hace tres saltos de red.

A eso se suman otros dos estilos. **Microservicios**, porque cada servicio escala y se despliega por separado, y así se puede crecer amedida que se incrementa la demanda. Y **publicador/suscriptor**, porque los flujos que no necesitan respuesta inmediata —notificaciones, auditoría y siniestro paramétrico— no deberían competir por los mismos recursos que la cotización.

<img width="100%" height="100%" alt="Diagrama en Compopnentes  -  Solventa  - Página 1 SOLVENTA" src="https://github.com/user-attachments/assets/d56031e3-1060-4bb1-8390-10b7596f1f3e" />


### Convenciones del diagrama

| Notación | Significado |
|---|---|
| Línea continua negra | Llamada síncrona |
| Línea punteada gris con `«use»` | Uso de librería en proceso — sin salto de red |
| Línea punteada naranja, con nombre del evento | Publicación o consumo de evento asíncrono |
| **Línea continua roja** | **Camino crítico de latencia** — recorrido del escenario EC-L01 |
| Línea punteada verde | Nota de táctica de arquitectura |
| `«Facade»` `«Mediator»` `«library»` | Patrón utilizado en el componente |
| Banda rotulada `LAYER n` | Capa de la arquitectura; la capa superior usa servicios de la inferior |

### Estilos de arquitectura

La solución no responde a un estilo único. Combina tres, cada uno operando sobre un aspecto distinto:

| Estilo | Alcance | Qué aporta |
|---|---|---|
| **Arquitectura en capas (Layered)** | Organización de responsabilidades | Cuatro capas donde cada una usa servicios de la inferior. Permite aplicar tácticas de forma independiente por capa. |
| **Microservicios** | Descomposición de la capa de lógica de negocio | Servicios alineados con las capacidades de negocio, con base de datos propia y despliegue independiente.|
| **Publicador/Suscriptor** | Comunicación entre servicios | Separa los procesos no urgentes (notificaciones, auditoría y siniestro paramétrico) de la operación principal para no afectar la velocidad de respuesta del sistema. |


## Organización en capas

| Capa | Responsabilidad | Componentes |
|---|---|---|
| **LAYER 4 — Clientes** | Consumo del sistema | `Cliente web (Angular)` · `Cliente móvil (Kotlin/Android)` · `Socios embebidos` |
| **LAYER 3 — Gateway** | Recepción, autenticación y enrutamiento de peticiones | `API Gateway (NGINX)` |
| **LAYER 2 — Lógica de negocio** | Capacidades de negocio y coordinación | `Servicio de originación` · `Servicio de siniestros` · `Servicio de gestión de socios B2B` · `Servicio de auditoría y consentimientos` · `Servicio de notificaciones` · `Cache distribuida (Redis)` · `Broker de mensajería (RabbitMQ)` · `Capa de adaptadores` · `Monitor of Health` |
| **LAYER 1 — Persistencia** | Almacenamiento | `BD Originación` · `BD Siniestros` · `BD Socios` · `BD Auditoría (append-only)` · `BD Notificaciones` |

El `Ecosistema externo` (Open Finance, Open Data, KYC, pasarela de pagos y firma electrónica) queda fuera de las capas por ser sistemas de terceros, no son componentes de Solventa.

# Diagrama de despliegue
## Vista de despliegue

El modelo describe dónde se ejecuta cada componente de la vista funcional: los clientes (LAYER 4), la entrada por Amazon API Gateway (LAYER 3), la lógica de negocio en un clúster ECS Fargate dentro de la VPC (LAYER 2) y la capa de datos y middleware Multi-AZ (LAYER 1), sobre una región de AWS con dos zonas de disponibilidad. La notación es UML de despliegue: nodos («device», «executionEnvironment», «managed service») y artefactos («artifact») conectados por rutas de comunicación etiquetadas con su protocolo.

<img width="1300" alt="image" src="https://github.com/user-attachments/assets/4ee115df-59b2-4cde-a496-223b8d0780fc" />

Cambios frente a la versión de la semana 2, alineando el despliegue con las decisiones de [frameworks](frameworks): el cómputo pasa de EC2 + Auto Scaling a **ECS Fargate**; la entrada pasa de NGINX a **Amazon API Gateway** (usage plans y API keys por socio, HA-01); se incorporan **ElastiCache Redis** (habilitador de HA-D01), las **dos zonas de disponibilidad explícitas** con **RDS PostgreSQL Multi-AZ** por servicio, **S3**, **Secrets Manager** y la observabilidad con **CloudWatch + X-Ray vía OpenTelemetry**; y el broker deja de estar desplegado como un nodo único — un punto único de falla incompatible con la meta de 99,9 %, pues su caída detenía a la vez los eventos de auditoría, las notificaciones y la cola de reintentos de HA-D02. La decisión ya tomada es que el broker debe ser **redundante con failover**; lo pendiente (ADR) es únicamente la forma de esa redundancia: Amazon MQ multi-AZ (par activo/standby administrado por AWS) o un clúster RabbitMQ propio con quorum queues (cada cola replicada en la mayoría de tres nodos, operados por el equipo).

### Razonamiento de la vista de despliegue: elemento, táctica y ASR

Cada elemento del modelo existe para atender un ASR concreto; la tabla siguiente hace explícito ese razonamiento, y marca con ⚗ las decisiones cuyos parámetros son todavía hipótesis de diseño y quedan bajo experimento (ver [Experimentos de arquitectura](Experimentos-de-Arquitectura)).

| Elemento del despliegue | Patrón / táctica | ASR que atiende | Razonamiento |
|---|---|---|---|
| 2 tareas Fargate por servicio, una en cada zona de disponibilidad, detrás del ALB | Redundancia activa entre AZ | RC-02 · HA-D01 · HA-D02 | La muerte de una instancia — o de una zona completa — no interrumpe el servicio: la instancia hermana sigue atendiendo. Es la táctica de recuperación más barata que cumple la meta de 99,9 % con un equipo sin operación 24/7. |
| Health checks del ALB sobre la interfaz de control de cada tarea ⚗ | Detección por monitor (ping/echo) + retiro de la operación + reintegración | RC-02 | El monitor vive en la infraestructura del balanceador y **materializa el componente `Monitor of Health` de la vista funcional**: detecta la instancia enferma, la retira de rotación con draining y la reintegra cuando el reemplazo pasa los chequeos. El intervalo y el umbral son un punto de sensibilidad: los fija el experimento **EXP-D03**. |
| RDS PostgreSQL Multi-AZ (primaria + réplica síncrona, failover automático) ⚗ | Redundancia pasiva + failover | RC-02 (RTO ≤ 10 min) | La réplica síncrona garantiza cero pérdida de datos confirmados y el failover no requiere intervención manual. La duración real de la recuperación extremo a extremo (base + reconexión de la aplicación) se mide en **EXP-D03**. |
| Un RDS por servicio (5 bases independientes) | Database per service (aislamiento de fallas y de cambios) | RC-02 · EC-FM01 · EC-FM02 | Una base saturada o caída afecta a un solo servicio, no al sistema; cada servicio evoluciona su esquema sin arriesgar a los demás. Trade-off asumido: no hay joins ni transacciones entre servicios — la consistencia entre ellos es eventual, por eventos (riesgo R8, mitigado con el broker y el outbox). |
| ElastiCache Redis con `Perfil_Riesgo_Cache` (TTL 30 días) | Caché con fallback degradado (cache-aside) | HA-D01 · HA-L01 | Permite responder la oferta con el último perfil válido cuando Open Finance está caído o lento (degradación elegante en vez de error), y evita recalcular perfiles en el camino crítico de latencia. El TTL equilibra frescura del dato contra resiliencia: un perfil de más de 30 días deja de ser confiable para cotizar. |
| Amazon API Gateway con usage plans y API keys por socio | Rate limiting + caché + aislamiento por consumidor | HA-01 · HA-L01 · EC-E01/EC-E03 | La cuota por socio impide que la campaña de un socio degrade el p95 de los demás; la caché del gateway descarga al motor en respuestas repetibles. Se prefiere el servicio administrado sobre un NGINX propio por la misma razón operativa que guía toda la vista (RN-01). |
| Broker de mensajería (RabbitMQ) + patrón outbox en los publicadores + consumidores idempotentes | Publicación-suscripción asíncrona + cola de absorción + entrega sin pérdida | HA-D02 · HA-05 · EC-E02 | Desacopla los flujos no interactivos (auditoría, notificaciones): un consumidor caído significa retraso, no pérdida; los picos se encolan con contrapresión. El outbox convierte una caída del broker en espera. Decisión pendiente (ADR): Amazon MQ multi-AZ vs. clúster propio. |
| Cómputo en ECS Fargate (sin servidores administrados) | Remoción de la administración de infraestructura | RN-01 | Cinco personas part-time no pueden operar flotas de máquinas ni un clúster de Kubernetes; Fargate reemplaza tareas muertas automáticamente (reintegración) y escala a cero en los ambientes efímeros, cuidando los créditos. Coherente con la decisión de [frameworks](frameworks). |
| Ambiente de simulación: stubs de Open Finance/KYC/pasarela + Toxiproxy en staging | Sustituto de dependencias + inyección controlada de fallas | RT-02 · habilita los experimentos de disponibilidad | Las integraciones reales no están disponibles (RT-02); los stubs las imitan por contrato y Toxiproxy inyecta latencia y caídas bajo demanda. Sin este ambiente los experimentos de disponibilidad no serían reproducibles. |
| CloudWatch + X-Ray vía OpenTelemetry | Monitoreo y trazabilidad de extremo a extremo | RC-02 · RC-03 · evidencia de experimentos | No se puede prometer 99,9 % sin medirlo: aquí viven las métricas con las que se calculan las ventanas de error de los experimentos y se vigilarán los SLOs en operación. OTel evita el amarre al proveedor de observabilidad. |
| AWS Secrets Manager | Gestión centralizada de credenciales | RN-02 · seguridad transversal | Las credenciales de socios y bases se entregan a los contenedores en el arranque; nunca viven en el código ni en el repositorio. |
| S3 para media de siniestros | Separación de objetos pesados del almacén relacional | HA-L02 · costo | Fotos y videos geoetiquetados no degradan a la base transaccional ni sus respaldos; se sirven directo desde el almacén de objetos. |

**Cómo leer la tabla junto a los modelos.** Los elementos marcados con ⚗ son decisiones tomadas cuyos **parámetros** siguen siendo hipótesis de diseño: la arquitectura declara *qué* táctica se usa y el experimento [EXP-D03](Experimentos-de-Arquitectura) determina *con qué valores* cumple la medida del ASR (intervalo y umbral del monitor, draining y reconexión del pool de conexiones). Si el experimento refuta su hipótesis, el elemento correspondiente de esta vista cambia — más instancias, RDS Proxy, reintentos en el borde — y la tabla se actualiza con la decisión corregida.


## Tácticas de arquitectura aplicadas

### Desempeño (latencia)

| Familia | Táctica | Componente que la implementa |
|---|---|---|
| Manejo de recursos | Introducir concurrencia | `Orquestador de cotización` — invoca las fuentes externas en paralelo |
| | Múltiples copias de datos | `Cache distribuida (Redis)` |
| | Múltiples copias de componente | Cada servicio replicable de forma independiente |
| Acceso a los recursos | Limitar respuesta a eventos | `API Gateway` — cuotas y *rate limiting* por socio |
| | Limitar tiempo de ejecución | `Servicio de perfilamiento` — corte duro por *timeout* |
| | Reducir overhead | `Capa de adaptadores` — invocación en proceso, sin salto de red |

### Disponibilidad

| Categoría | Táctica | Componente |
|---|---|---|
| Detección de fallas | Timeout · detección de excepciones | `Capa de adaptadores` — hacia proveedores externos |
| | Monitor (*heartbeat*) | `Monitor of Health` — hacia servicios propios |
| Recuperación | Degradación | `Servicio de perfilamiento` — perfil en caché o perfil actuarial base |
| | Reintento | `Broker de mensajería` — reentrega de eventos |
| | Redundancia activa | Múltiples instancias por servicio |
| Prevención | Retiro del servicio | Circuito abierto en `Capa de adaptadores` |
| | Transacciones | `Servicio de originación` — aceptación persistida antes del cobro |
| Recuperación | Failover (redundancia pasiva) | `RDS PostgreSQL Multi-AZ` — réplica síncrona en la segunda zona de disponibilidad, con promoción automática |
| Recuperación | Retiro de la operación y reintegración | `ALB` + `ECS Fargate` — la instancia enferma se drena y sale de rotación; el reemplazo se reincorpora al pasar los health checks |

---

## Patrones de diseño

### Patrones de arquitectura

| Patrón | Componente | Qué resuelve |
|---|---|---|
| **API Gateway** | `API Gateway (NGINX)` | Punto único de entrada con enrutamiento, TLS y control de cuotas |
| **Adaptador (Ports & Adapters)** | `Capa de adaptadores` | Aísla el modelo interno del formato particular de cada proveedor |
| **Publicador/Suscriptor** | `Broker de mensajería` | Distribuye hechos de negocio sin acoplar productores con consumidores |
| **Cache-Aside** | `Cache distribuida (Redis)` | Sirve resultados ya calculados sin recalcularlos |
| **Circuit Breaker** | `Capa de adaptadores` | Deja de invocar una fuente que falla en lugar de esperar el *timeout* en cada solicitud |
| **Database per Service** | LAYER 1 | Aísla la persistencia de cada servicio |
| **Transactional Outbox** | Servicios publicadores (`originación`, `siniestros`) | Persiste el evento en la misma transacción del negocio y lo publica después: una caída del broker se convierte en retraso, nunca en pérdida |
| **Consumidor idempotente** | `Servicio de auditoría` · `Intento_Cobro` | Clave única por evento u operación: la reentrega "al menos una vez" del broker no produce efectos dobles |
| **Health Check API** | Todos los servicios (`GET /health`) | Interfaz de control separada de la de negocio, sobre la cual el monitor evalúa la salud de cada instancia |