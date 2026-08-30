# Modelos de Arquitectura
## Diagrama de Componentes

<img width="100%" height="100%" alt="svg_Diagrama en Compopnentes  -  Solventa  - Página 1 SOLVENTA" src="https://github.com/user-attachments/assets/e6baaa10-b721-4ab4-b489-4d33bd2f1ed9" />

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