# Modelos de arquitectura

Este documento reúne los modelos arquitectónicos de Solventa y las decisiones que los sustentan. Cada modelo utiliza la misma estructura: descripción, diagrama y convenciones utilizadas. Las decisiones de estilos, tácticas y patrones se documentan una sola vez en la sección final.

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

## Modelo de componentes

### Descripción

El modelo de componentes describe cómo se distribuyen las responsabilidades internas de Solventa entre clientes, gateway, servicios de negocio, adaptadores, mecanismos de soporte y bases de datos independientes por servicio.

### Diagrama


<img width="100%" height="100%" alt="Diagrama en Compopnentes  -  Solventa  - Página 1 SOLVENTA (3)" src="https://github.com/user-attachments/assets/3a403cb8-6b3a-4782-90ed-468d208ca941" />

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Línea continua negra | Llamada síncrona | Comunicación inmediata entre componentes. |
| Línea punteada gris con `«use»` | Uso de una librería en proceso | Invocación sin salto de red. |
| Línea punteada naranja con nombre de evento | Publicación o consumo asíncrono | Comunicación mediante eventos de negocio. |
| Línea continua roja | Camino crítico de latencia | Recorrido del escenario EC-L01. |
| Línea punteada verde | Nota de táctica arquitectónica | Relaciona una táctica con un componente o recorrido. |
| `«Facade»`, `«Mediator»`, `«library»` | Patrón o tipo de componente | Identifica el patrón aplicado o el uso de una librería. |
| Banda `LAYER n` | Nivel de la arquitectura | Indica la organización en cuatro niveles y la dirección de dependencia. |
| Ecosistema externo fuera de las capas | Sistema de terceros | Representa Open Finance, Open Data, KYC, pagos y firma electrónica. |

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

## Modelo de concurrencia

### Descripción

El modelo de concurrencia representa los procesos activos de Solventa y sus interacciones síncronas y asíncronas. Complementa el modelo de componentes al mostrar el procesamiento paralelo del perfilamiento, la ejecución concurrente de los servicios, el procesamiento de eventos mediante Amazon SNS y SQS y la separación entre procesos de negocio y persistencia.

### Diagrama

<img width="100%" height="100%" alt="Captura de pantalla 2026-09-20 a la(s) 12 00 54 p m" src="https://github.com/user-attachments/assets/a161e0ac-f1c3-48d5-8228-d4c16c989ef4" />

### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Contenedor azul `N4 · Clientes` | Nivel de clientes | Cliente web, cliente móvil y socios embebidos. |
| Contenedor naranja `N3 · Gateway` | Nivel de entrada | API Gateway y enrutamiento de solicitudes. |
| Contenedor verde `N2 · Lógica de negocio` | Nivel de procesamiento | Servicios, procesos concurrentes, adaptadores, caché, monitor y mensajería. |
| Contenedor morado `N1 · Persistencia` | Nivel de almacenamiento | Bases de datos propias de cada servicio. |
| Contenedor rosado `Ecosistema externo` | Sistemas de terceros | Open Finance, Open Data, KYC, pagos y firma electrónica. |
| Rectángulo blanco | API, adaptador o coordinador | Elementos de entrada y coordinación de los servicios. |
| Rectángulo verde claro | Proceso concurrente o unidad activa | Perfilamiento, triage, emisión, cobro, auditoría y notificaciones. |
| Rectángulo amarillo `SNS / SQS` | Conector de mensajería administrado (tópicos SNS y colas SQS) | Comunicación asíncrona basada en eventos, con fan-out a una cola por consumidor. |
| Rectángulo azul verdoso `Redis` | Caché distribuida | Lecturas rápidas y reutilización de información calculada. |
| Rectángulo rojo claro `Circuit Breaker` | Mecanismo de protección | Aísla dependencias externas que presentan fallas. |
| Línea continua negra con flecha | Comunicación síncrona | Llamadas entre APIs, procesos y bases de datos. |
| Línea punteada roja con flecha | Comunicación asíncrona | Publicación de eventos en SNS y consumo desde colas SQS. |
| Línea continua amarilla con flecha | Integración externa | Comunicación entre adaptadores y proveedores externos. |
| Línea punteada azul con flecha | Caché o monitorización | Lecturas rápidas y supervisión de componentes. |
| Etiqueta `×N` | Múltiples instancias | Redundancia y procesamiento concurrente del servicio. |
| Etiqueta `append-only` | Registro inmutable | Histórico de auditoría sin actualización ni eliminación. |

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
