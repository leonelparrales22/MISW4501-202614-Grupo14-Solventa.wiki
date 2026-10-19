## Decisiones arquitectónicas

Esta sección centraliza las decisiones de arquitectura aplicadas a los modelos con base en todos los diagrama de diseño de detalle. Esta misma informacion se encuentra detallada en la descripcion de cada modelo. 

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
| Disponibilidad | Monitorización | Monitor of Health materializado en los health checks del ALB: chequeo superficial cada 5 s, timeout 3 s, umbral unhealthy 2 (ADR-02); CloudWatch y OpenTelemetry. | HA-D01 · HA-D02 |
| Disponibilidad | Redundancia activa | Dos tareas Fargate por servicio, distribuidas entre zonas de disponibilidad; tres en el servicio de originación por ser el camino crítico de cotización (ADR-02). | HA-D01 · HA-D02 |
| Disponibilidad | Retiro de operación | Circuit Breaker, health checks y draining de instancias enfermas con deregistration delay de 30 s; validado en EXP-D03 sin errores durante un retiro planeado. | HA-D01 |
| Disponibilidad | Idempotencia | Clave única para la aceptación y los intentos de cobro. | HA-D02 |
| Disponibilidad | Failover | RDS PostgreSQL Multi-AZ con réplica síncrona y promoción automática; recuperación de extremo a extremo medida en 21 a 32 s (EXP-D03). | HA-D01 · HA-D02 |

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
| Cómputo | ECS Fargate, con dos tareas por servicio y una por zona de disponibilidad, tres en el servicio de originación, y autoescalado por CPU del servicio con target tracking al 60 % y reacción ≤ 60 s. | Permite redundancia sin administrar servidores ni un clúster de Kubernetes, considerando el equipo y el presupuesto disponibles. El autoescalado es prerrequisito del monitor de salud: EXP-D03 mostró que bajo saturación sostenida de CPU cualquier configuración del health check produce falsos positivos y una tormenta de reemplazos. | HA-D01 · HA-D02 · RN-01 · EC-E03 |
| Red | Servicios en subredes privadas con NAT Gateway por AZ y gateway endpoint de S3. | Las tareas necesitan salida hacia ECR, Secrets Manager, CloudWatch, Firebase y los proveedores externos; sin ella, la tarea de reemplazo no puede arrancar y la redundancia deja de ser real tras la primera falla (EXP-D03). | HA-D01 · HA-D02 |
| Entrada | Amazon API Gateway tipo REST, con VPC Link V2 hacia un Application Load Balancer interno en subredes privadas. | Centraliza el acceso de clientes y socios y permite aplicar políticas específicas por consumidor (API keys y usage plans). El ALB interno evita una segunda puerta de entrada que salte esas políticas. Timeout de integración de 5 s en las rutas de cotización, porque la ventana de error visible es la detección del monitor más el timeout del cliente (ADR-02). | HA-L01 · EC-E01 · EC-E03 |
| Frontend web | Build estático de Angular en un bucket S3 privado, publicado por HTTPS con CloudFront, que reenvía `/api/*` al API Gateway. | Permite mostrar todo el sistema desplegado en AWS sin servidores que operar y evita el bloqueo por CORS al compartir un único origen. Ver [[ADR · Hosting del Frontend en AWS\|ADR-Hosting-del-Frontend-en-AWS]]. | — |
| Persistencia | RDS PostgreSQL Multi-AZ y una base independiente por servicio, sin RDS Proxy. | Aísla fallos y cambios; la réplica síncrona permite recuperar el servicio sin perder datos confirmados. EXP-D03 midió una recuperación de extremo a extremo de 21 a 32 s y un retardo de reconexión del pool de 0 s, por lo que un intermediario de conexiones no aporta. | HA-D01 · HA-D02 · EC-FM01 · EC-FM02 |
| Caché | ElastiCache Redis con `Perfil_Riesgo_Cache` y TTL de 30 días. | Evita recalcular perfiles y soporta el camino de cotización definido para las dependencias externas. | HA-L01 · HA-D01 |
| Mensajería | Amazon SNS (tópicos por dominio) + Amazon SQS (una cola estándar por consumidor, con DLQ), fuera de la VPC y accedidos por VPC endpoints. | Desacopla auditoría, notificaciones y procesos no interactivos sin un broker que operar: ambos servicios son regionales y multi-AZ por diseño, con pago por uso. La entrega es at-least-once y sin orden estricto, lo que se cubre con outbox en los publicadores, consumidores idempotentes y DLQ por cola. Decisión cerrada en el ADR-01, que reemplaza la opción Amazon MQ / RabbitMQ. | HA-D02 · HA-05 · EC-E02 · RN-01 |
| Integraciones | Stubs de Open Finance, Open Data, KYC, pagos y firma, con Toxiproxy en staging. | Permite reproducir fallas y variaciones de proveedores que no están dentro del alcance real del proyecto. | RT-02 · HA-D01 · HA-D02 |
| Observabilidad | CloudWatch, X-Ray mediante OpenTelemetry y health checks. | Permite medir disponibilidad, latencia, errores y recuperación, además de aportar evidencia para los experimentos. | RC-02 · RC-03 |
| Seguridad operacional | AWS Secrets Manager. | Evita almacenar credenciales de socios y bases de datos en el código o el repositorio. | RN-02 |
| Archivos de siniestros | S3 para fotos y videos. | Separa objetos pesados del almacenamiento transaccional y evita degradar las bases de datos. | HA-L02 |

Los parámetros del plano de despliegue que gobiernan el failover de infraestructura quedaron fijados por el experimento EXP-D03 en el ADR-02: health check del ALB, deregistration delay, idle timeout, política del pool de conexiones, timeout de integración de API Gateway, autoescalado y número de tareas por servicio. Los demás experimentos actualizan esta sección a medida que cierran.
