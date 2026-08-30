# Experimentos de arquitectura — Semanas 4-5

Este documento consolida el diseño de los experimentos de arquitectura del equipo (Semana 4: diseño; Semana 5: cierre y evidencia). Cada experimento formula una **hipótesis de diseño** sobre un **punto de sensibilidad** real — una decisión de arquitectura sobre la que el equipo tiene incertidumbre — nunca la validación de que una herramienta o producto ya probado por la industria funciona.

Distribución del equipo (5 experimentos: 3 de Disponibilidad, 2 de Latencia):

| Experimento | Atributo | Responsable |
|---|---|---|
| EC-D01 — Circuit breaker + caché de perfil | Disponibilidad | Leonel |
| EC-D02 — Cobro idempotente con reintentos | Disponibilidad | Leonel |
| EXP-D03 — Failover de infraestructura (cómputo y base de datos) | Disponibilidad | Nicolás |
| (por definir) | Disponibilidad | Christian |
| (por definir) | Latencia | Carlos |
| (por definir) | Latencia | Maycol |

---

## Experimento EC-D01: Circuit breaker + caché de perfil de riesgo

**Historia de arquitectura relacionada:** [HA-D01 — Oferta continua ante caída de la fuente de datos externa](Historias-de-usuario-y-Historias-de-arquitectura#ha-d01-oferta-continua-ante-caída-de-la-fuente-de-datos-externa) · Escenario de calidad [EC-D01](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d01-continuidad-de-la-oferta-y-suscripción-con-fuente-de-datos-caída)

### 1. Propósito y resultado esperado

Determinar la combinación de **umbral del circuit breaker** (número de fallos/latencia que dispara la apertura) y **TTL de la caché de perfil de riesgo** (`Perfil_Riesgo_Cache`, ver [Modelo de Información](VisArquitectura#111-modelo-de-entidades-diagrama-er)) que permite que el 100 % de las solicitudes de oferta reciban respuesta (normal o degradada) durante una caída simulada de Open Finance, sin exceder el presupuesto de latencia de 700 ms por dependencia externa. Resultado esperado: una configuración de umbral + TTL respaldada por datos, documentada como decisión de arquitectura (ADR), no una suposición.

### 2. Estimación de recursos necesarios

- 1 integrante (Leonel), ~10-12 horas durante la Semana 5 para la ejecución y el análisis.
- Ambiente Docker Compose local o Test-CI con Testcontainers (ver `frameworks.md`).
- Cuenta/crédito de prueba en AWS no requerida para este experimento (se ejecuta local/CI, no contra infraestructura productiva).

### 3. Elementos de arquitectura a implementar

- Servicio de originación (stub mínimo del endpoint de cotización/oferta) con cliente HTTP hacia el adaptador de Open Finance.
- Adaptador de integración externa con circuit breaker configurable (umbral de fallos, timeout, ventana de recuperación).
- Caché de perfil de riesgo sobre Redis (TTL configurable) con lógica de fallback a "perfil actuarial base" cuando no hay entrada en caché.
- Stub de Open Finance detrás de Toxiproxy, para inyectar caída total y latencia > 700 ms de forma controlada.

### 4. Punto de sensibilidad

La decisión crítica no es *si* un circuit breaker funciona (ya probado por la industria), sino **dónde fijar su umbral y el TTL de la caché** para que la app degrade sin que el cliente perciba error, sin servir datos demasiado obsoletos, y sin que el circuit breaker "aletee" (abra/cierre repetidamente) bajo latencia intermitente. Esa combinación es la incertidumbre real del equipo.

### 5. Patrones y tácticas de arquitectura a validar

- **Circuit breaker** (táctica de detección/recuperación de fallas).
- **Caché con fallback degradado** (perfil en caché → perfil actuarial base).
- **Timeout presupuestado** (120 ms por dependencia, timeout duro a 700 ms, según el enunciado del caso).

### 6. Componentes/microservicios involucrados y comportamiento esperado

| Componente | Comportamiento esperado durante la falla |
|---|---|
| Servicio de originación | Continúa respondiendo el journey de oferta sin error visible; marca la oferta como `provisional`. |
| Adaptador de integración externa (circuit breaker) | Abre tras el umbral configurado; deja de intentar contra Open Finance hasta la ventana de recuperación; cierra al detectar recuperación. |
| Caché de perfil de riesgo (Redis) | Sirve el último perfil válido (< 30 días) o señala ausencia para caer al perfil actuarial base. |

### 7. Conectores requeridos y comportamiento esperado

- Conector HTTP síncrono `Servicio de originación → Adaptador de integración externa`, con timeout duro a 700 ms.
- Conector `Adaptador → Stub de Open Finance` vía Toxiproxy (inyección de latencia/caída).
- Conector `Servicio de originación ↔ Redis` (lectura/escritura de caché), sin timeout agresivo (falla de caché no debe bloquear el journey).

### 8. Ficha de tecnología

| Ítem | Tecnología |
|---|---|
| Lenguaje / runtime | Go (`net/http/httptest` + Testify, per `frameworks.md`) |
| Caché | Redis (ElastiCache en despliegue; contenedor Redis local en el experimento) |
| Inyección de fallos | Toxiproxy |
| Generación de carga | k6 (carga concurrente simulando el pico de EC-L01, para que el experimento sea representativo del tráfico real) |
| Orquestación del experimento | Docker Compose / Testcontainers-Go |
| Análisis de resultados | Métricas de k6 (p95/p99, % de respuestas con oferta) + logs de apertura/cierre del circuit breaker |

### 9. Distribución de actividades

| Actividad | Responsable |
|---|---|
| Implementar stub de originación + adaptador con circuit breaker | Leonel |
| Configurar Toxiproxy y guion de falla (caída total + latencia > 700 ms) | Leonel |
| Ejecutar matriz de pruebas (umbral × TTL) con k6 | Leonel |
| Documentar resultados y ADR de la configuración elegida | Leonel |

---

## Experimento EC-D02: Cobro idempotente con reintentos

**Historia de arquitectura relacionada:** [HA-D02 — Cobro de la prima sin pérdida ante caída de la pasarela de pago](Historias-de-usuario-y-Historias-de-arquitectura#ha-d02-cobro-de-la-prima-sin-pérdida-ante-caída-de-la-pasarela-de-pago) · Escenario de calidad [EC-D02](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d02-cobro-de-la-prima-con-pasarela-de-pago-caída)

### 1. Propósito y resultado esperado

Validar que la política de reintentos con backoff e idempotencia sobre `Intento_Cobro` (ver [Modelo de Información](VisArquitectura#111-modelo-de-entidades-diagrama-er)) garantiza **exactamente un cobro exitoso por aceptación** —ninguno perdido, ninguno duplicado— ante una caída de la pasarela de pago, incluyendo el caso de reintentos concurrentes (dos workers procesando la misma aceptación a la vez). Resultado esperado: la política de backoff (intervalos, número máximo de intentos dentro de la ventana de 24 h) documentada con evidencia de cero duplicados y cero pérdidas.

### 2. Estimación de recursos necesarios

- 1 integrante (Leonel), ~8-10 horas durante la Semana 5.
- Ambiente Docker Compose local o Test-CI con Testcontainers.

### 3. Elementos de arquitectura a implementar

- Tabla/entidad `Intento_Cobro` con `idempotency_key` única (constraint de unicidad a nivel de base de datos, no solo aplicativo).
- Cola de reintentos con backoff exponencial (in-process o vía RabbitMQ, a decidir en el experimento).
- Stub de pasarela de pago detrás de Toxiproxy, simulando caída total y respuestas ambiguas (timeout sin confirmar si el cobro se procesó o no — el caso más peligroso para duplicidad).

### 4. Punto de sensibilidad

La incertidumbre real no es si un mecanismo de reintentos con idempotencia "funciona" en general, sino **cómo se comporta bajo el caso ambiguo**: la pasarela no responde a tiempo pero el cobro sí se procesó del lado del proveedor. Ahí es donde un diseño ingenuo duplica el cobro. El experimento debe demostrar que la clave de idempotencia (no solo el reintento) evita la duplicación incluso en ese escenario, y que dos workers concurrentes procesando la misma aceptación no generan dos cobros.

### 5. Patrones y tácticas de arquitectura a validar

- **Idempotencia mediante clave única** (constraint de base de datos, no solo verificación aplicativa).
- **Reintentos con backoff exponencial** dentro de una ventana acotada (24 h).
- **Excepción visible** cuando la ventana vence sin éxito (pasa a gestión manual, HU-W1.3-04).

### 6. Componentes/microservicios involucrados y comportamiento esperado

| Componente | Comportamiento esperado durante la falla |
|---|---|
| Servicio de originación (módulo de cobro) | Persiste la aceptación antes de intentar el cobro; nunca pierde una aceptación aunque la pasarela esté caída. |
| Cola/worker de reintentos | Reintenta con backoff creciente; respeta la `idempotency_key`; dos ejecuciones concurrentes del mismo intento no producen dos cobros. |
| Base de datos (`Intento_Cobro`) | El constraint de unicidad sobre `idempotency_key` es la última línea de defensa contra duplicados, incluso si la lógica de aplicación falla. |

### 7. Conectores requeridos y comportamiento esperado

- Conector `Servicio de originación → Adaptador de pasarela de pago`, con `idempotency_key` propagada en cada request (si la pasarela la soporta) y con timeout que distingue "no responde" de "respondió con error".
- Conector interno `Servicio de originación ↔ Intento_Cobro` (transacción atómica: no se marca "pagado" sin confirmación explícita).

### 8. Ficha de tecnología

| Ítem | Tecnología |
|---|---|
| Lenguaje / runtime | Go (`net/http/httptest` + Testify) |
| Base de datos | PostgreSQL (constraint `UNIQUE` sobre `idempotency_key`), vía Testcontainers |
| Inyección de fallos | Toxiproxy (caída total + timeout ambiguo) |
| Generación de carga concurrente | k6 (simular dos workers/reintentos concurrentes sobre la misma aceptación) |
| Análisis de resultados | Conteo de cobros por `aceptacion_id` (debe ser siempre 1), logs de reintentos |

### 9. Distribución de actividades

| Actividad | Responsable |
|---|---|
| Modelar `Intento_Cobro` con constraint de idempotencia | Leonel |
| Implementar worker de reintentos con backoff | Leonel |
| Configurar Toxiproxy (caída total + timeout ambiguo) | Leonel |
| Ejecutar prueba de concurrencia (dos workers, misma aceptación) | Leonel |
| Documentar resultados y ADR de la política de reintentos elegida | Leonel |

## Experimento EXP-D03: Failover de infraestructura dentro del presupuesto de indisponibilidad

**Atributo de calidad:** Disponibilidad · **Responsable:** Nicolás
**Trazabilidad:** RC-02 (disponibilidad ≥ 99,9 % del core) y las medidas de [HA-D01](Historias-de-usuario-y-Historias-de-arquitectura#ha-d01-oferta-continua-ante-caída-de-la-fuente-de-datos-externa) y [HA-D02](Historias-de-usuario-y-Historias-de-arquitectura#ha-d02-cobro-de-la-prima-sin-pérdida-ante-caída-de-la-pasarela-de-pago) · [Modelo de despliegue v2.1](modelos-patrones#vista-de-despliegue)

Los experimentos EC-D01 y EC-D02 validan la disponibilidad cuando falla una **dependencia externa** (Open Finance, pasarela de pago). Este experimento cubre el flanco restante del atributo: la falla de la **propia infraestructura** — la muerte de una instancia de un servicio y el failover de su base de datos.

### 1. Propósito y resultado esperado

Determinar la configuración del plano de despliegue — intervalo y umbral de los health checks del balanceador, deregistration delay (draining) y política de reconexión del pool de conexiones en Go — con la que la ventana de error visible ante una falla de infraestructura cabe en el presupuesto de indisponibilidad de RC-02: 99,9 % mensual equivale a ~43 minutos de indisponibilidad permitidos al mes, con RTO ≤ 10 min.

**Hipótesis de diseño:** el despliegue diseñado — dos tareas Fargate por servicio repartidas en dos zonas de disponibilidad detrás del ALB, y RDS PostgreSQL Multi-AZ con failover automático — es suficiente, ajustando únicamente configuración, para que (a) la muerte súbita de una tarea bajo carga produzca una ventana de error ≤ 30 segundos, sin falsas alarmas del monitor y sin perder ninguna solicitud aceptada, y (b) un failover forzado de la base se recupere de extremo a extremo (base **y** aplicación) en ≤ 2 minutos.

**Respuesta esperada e interpretación de resultados:**

| Resultado de la medición | Interpretación y decisión |
|---|---|
| Alguna configuración cumple (a) y (b) | Hipótesis confirmada: los parámetros quedan fijados como decisión de arquitectura (ADR) y anotados en el modelo de despliegue |
| Ninguna configuración logra ventana aceptable sin falsas alarmas | La detección por monitoreo no basta: se agregan reintentos idempotentes en el borde o una tercera tarea por servicio (la falla pasa de afectar 1/2 a 1/3 del tráfico) |
| La base se recupera pero la aplicación sigue fallando minutos (pool de conexiones) | Se incorpora RDS Proxy como nuevo nodo del despliegue, o la política de reconexión del pool se documenta como decisión |
| Se pierden solicitudes en vuelo | Se extiende el patrón persistir-antes-de-confirmar de HA-D02 al borde del sistema |

Confirmada o refutada, la salida alimenta el ajuste del documento de arquitectura de la semana 6.

### 2. Estimación de recursos necesarios

- 1 integrante (Nicolás), ~10–12 horas: montaje del arnés y fase local en la semana 5; ejecución en staging y análisis en la semana 6.
- Ambiente local con Docker Compose (sin costo) para validar el guion; staging efímero en AWS con Terraform, encendido solo durante las corridas y destruido al terminar, sobre los créditos educativos.

### 3. Elementos de arquitectura a implementar

- Stub del servicio de originación en Go, con las dos interfaces que exige la detección por monitor: la **interfaz de negocio** (`POST /oferta`), que persiste una fila en PostgreSQL para que el failover de la base afecte de verdad al journey, y la **interfaz de control** (`GET /health`), sobre la cual el monitor consulta el estado de salud de cada instancia.
- ALB con target group de health checks parametrizables + servicio ECS Fargate con 2 tareas, una por AZ.
- RDS PostgreSQL Multi-AZ (instancia mínima) con failover forzable bajo demanda.
- Guion de caos e inyección de carga: cada corrida dura 10 minutos con 50 req/s constantes (k6); en el minuto 2 se mata una tarea y en el minuto 6 se fuerza el failover de la base. La ventana de error se calcula del CSV de k6 agrupando las fallas por segundo. La corrida se repite con una matriz de configuraciones: health check 5 s × umbral 2, 10 s × 2 y 30 s × 3, cruzada con dos valores de vida máxima de conexión del pool de Go.

### 4. Punto de sensibilidad

La decisión crítica no es *si* usar redundancia y Multi-AZ (ya está tomada en el modelo de despliegue): es **dónde fijar los parámetros que gobiernan la ventana de error**. Esa ventana es la suma de tiempos configurables — detección del monitor (intervalo × umbral), retiro de la tarea de la operación, reemplazo por ECS, promoción de la standby de RDS y reconexión del pool de conexiones de la aplicación. AWS documenta su parte (failover típico de 60–120 s), pero no se ha medido cómo trabajaría la integración, y existe un trade-off real: un monitor agresivo detecta rápido pero genera falsas alarmas que retiran tareas sanas — el mecanismo de protección causaría la indisponibilidad que debe evitar. Esa combinación de parámetros es la incertidumbre del equipo, y de ella depende cumplir la medida de RC-02 que sostiene a HA-D01 y HA-D02.

**Nivel de incertidumbre: alto.** El comportamiento integrado de estas configuraciones no puede derivarse de la documentación de los componentes por separado; solo la medición extremo a extremo lo resuelve.

### 5. Patrones y tácticas de arquitectura a validar

- **Detección de fallas por monitor**, en el esquema **ping/echo** (el monitor tiene la iniciativa): el componente monitor es parte de la infraestructura — los health checks del ALB consultan periódicamente la interfaz de control de cada instancia para evaluar su estado de salud. Se valida el intervalo y el umbral de detección.
- **Retiro de la operación**: la instancia que es fuente de la falla se saca de rotación (deregistration + draining) para dejar de enviarle tráfico mientras se repara o reemplaza.
- **Reintegración**: ECS lanza la tarea de reemplazo y el monitor la reincorpora a la operación solo cuando pasa los chequeos de salud. Las variantes de reintegración *a la sombra* (período de observación en ambiente controlado) y de sincronización de estado tras la reintegración no aplican: el servicio es sin estado — el estado reside en la base de datos —, por lo que la tarea nueva puede incorporarse directamente, sin período de observación ni transferencia de estado.
- **Redundancia activa entre zonas de disponibilidad** (2 instancias por servicio) y **failover** de la base primaria a la réplica síncrona (redundancia pasiva).
- La táctica de **votación** con número impar de instancias no aplica: exige poder ejecutar la misma operación en todas las instancias y comparar resultados, lo cual solo es inofensivo en cálculos puros (como el motor de rating); el flujo de oferta que este experimento reproduce **escribe en la base de datos**, y triplicar una escritura significaría registrar la operación tres veces.

### 6. Microservicios involucrados y comportamiento esperado

| Microservicio | Propósito en el experimento | Comportamiento esperado durante la falla |
|---|---|---|
| Servicio de originación (stub en Go) | Representar el journey crítico de oferta con escritura real en base de datos | La instancia sobreviviente absorbe todo el tráfico sin degradar el p95; ninguna solicitud aceptada se pierde; tras el failover de la base, el pool reconecta solo y las escrituras se reanudan sin intervención manual |
| Réplica de reemplazo (tarea nueva de ECS) | Restablecer la redundancia | Arranca, pasa los health checks y se reintegra a la operación sin generar errores durante su incorporación |

### 7. Conectores requeridos y comportamiento esperado

| Conector | Comportamiento que se prueba |
|---|---|
| ALB → tareas del servicio (HTTP con health checks) | Es el conector bajo prueba principal: detectar la instancia muerta dentro del umbral configurado, retirarla de rotación sin falsas alarmas y drenar las solicitudes en vuelo de las remociones planeadas |
| Servicio → RDS (pool de conexiones `database/sql`, TCP 5432) | Segundo conector bajo prueba: al promoverse la standby, soltar las conexiones muertas y reconectar contra la nueva primaria dentro del presupuesto, sin reinicio de la aplicación |
| k6 → ALB (HTTPS) | Carga constante y registro con marca de tiempo de cada solicitud, para medir la ventana de error con precisión de segundos |

### 8. Ficha de tecnología

| Ítem | Tecnología |
|---|---|
| Lenguaje / runtime del stub | Go (`net/http` + `database/sql`) |
| Cómputo y balanceo | ECS Fargate + Application Load Balancer |
| Base de datos | RDS PostgreSQL Multi-AZ (fase local: PostgreSQL en Docker) |
| Generación de carga | k6 (constant-arrival-rate, salida CSV) |
| Inyección de fallas | AWS CLI: `ecs stop-task` y `rds reboot-db-instance --force-failover` (fase local: `docker kill`) |
| Infraestructura del experimento | Terraform (staging efímero por corrida) |
| Observación y análisis | CloudWatch + métricas de k6 (ventana de error, p95, tasa de éxito) |

### 9. Distribución de actividades

| Actividad | Responsable |
|---|---|
| Stub en Go + ambiente local con Docker Compose y validación del guion de caos | Nicolás |
| Terraform del staging efímero (ALB + Fargate + RDS Multi-AZ) | Nicolás |
| Ejecución de la matriz de corridas (3 configuraciones de monitor × 2 de pool) con k6 | Nicolás |
| Análisis de las ventanas de error, redacción del ADR y actualización del modelo de despliegue | Nicolás |

## Experimento EC-L02: Consulta ágil del estado del siniestro en la app móvil

| Título del experimento | Consulta ágil del estado del siniestro en la app móvil (EC-L02) |
| --- | --- |
| **Propósito del experimento** | Validar que un corte duro de 900 ms hacia la fuente de datos del siniestro, con fallback a la última versión en caché (Redis) y aviso de desactualización, sostiene un p95 ≤ 2 s en el 100 % de las consultas —normal o degradada— sin comprometer la confiabilidad del aviso al usuario. |
| **Resultados esperados** | Confirmar o refutar, con evidencia de carga, que el corte de 900 ms es suficiente para sostener el p95 objetivo. Si se refuta, ajustar el umbral (o incorporar una táctica adicional) y repetir el experimento hasta reducir la incertidumbre. |
| **Recursos requeridos** | 1 integrante (Maycol), ~8-10 horas en la Semana 5. Ambiente Docker Compose local. No requiere infraestructura AWS productiva para esta fase. |
| **Elementos de arquitectura involucrados** | ASR: HA-L02 / EC-L02. Elementos: servicio de consulta de siniestros, caché de lectura (Redis), cliente móvil de prueba. Vista: vista de componentes y conectores del servicio de siniestros. Punto de sensibilidad: si el corte de 900 ms realmente sostiene el p95 bajo carga real, sin disparar avisos de desactualización de forma poco confiable. |
| **Esfuerzo estimado** | 8-10 horas hombre, Semana 5. |

## Hipótesis de diseño

| Hipótesis de diseño | Un corte duro de 900 ms hacia la fuente de datos del siniestro, con fallback a Redis y aviso de desactualización, es suficiente para que el p95 del journey de consulta se mantenga ≤ 2 s, sin generar avisos de desactualización de forma inconsistente. |
| --- | --- |
| **Punto de sensibilidad** | Si el valor de 900 ms —calculado a partir del presupuesto de latencia móvil— efectivamente sostiene el p95 bajo carga real (no solo en el cálculo teórico), y si el aviso de desactualización se activa de forma confiable exactamente cuando corresponde. |
| **Historia de arquitectura asociada** | HA-L02 — Consulta ágil del estado del siniestro en la app móvil |
| **Nivel de incertidumbre** | Medio. El valor de 900 ms está justificado por presupuesto de latencia, pero no se ha medido su comportamiento bajo carga concurrente ni la tasa real de activaciones del fallback. |

### Interpretación de resultados

| Resultado de la medición | Interpretación y decisión |
| --- | --- |
| El corte de 900 ms sostiene p95 ≤ 2 s y el aviso de desactualización se activa de forma consistente | Hipótesis confirmada: el valor queda fijado como decisión de arquitectura (ADR) |
| El p95 supera 2 s incluso con el corte de 900 ms | El corte debe bajarse (ej. 700 ms), sacrificando más frescura de datos por latencia |
| El p95 se cumple, pero el aviso de desactualización aparece con falsos positivos o falsos negativos | El corte se mantiene, pero se revisa la lógica de marcado `stale` (no el umbral en sí) |

## Estilos de arquitectura asociados

| Estilos de arquitectura asociados al experimento | Análisis (atributos de calidad que favorece y desfavorece) |
| --- | --- |
| Arquitectura orientada a servicios con caché de lectura intermedia (patrón *cache-aside*) entre el servicio de consulta y la fuente de datos del siniestro | **Favorece:** latencia (respuesta acotada aun con la fuente de datos lenta) y disponibilidad percibida (el journey nunca se bloquea indefinidamente). **Desfavorece:** consistencia (el dato mostrado puede no ser el más reciente) y facilidad de modificación (introduce un estado adicional —la caché— que hay que gestionar y depurar). |

## Tácticas de arquitectura asociadas

| Tácticas de arquitectura asociadas al experimento | Descripción |
| --- | --- |
| Caché de lectura con fallback degradado | Redis sirve la última versión válida del estado del siniestro cuando la fuente de datos no responde dentro de los 900 ms, evitando bloquear al usuario. |
| Timeout presupuestado (900 ms) | Corte de espera fijo hacia la fuente de datos del siniestro, calculado a partir del presupuesto total de latencia móvil (2 s). |
| Múltiples copias de datos | Redis mantiene una copia de lectura del estado del siniestro, independiente de la fuente de datos primaria. |

## Microservicios involucrados

| Microservicio | Propósito y comportamiento esperado | Tecnología asociada |
| --- | --- | --- |
| Servicio de consulta de siniestros | Corta la espera a su fuente de datos a los 900 ms; responde con la versión en caché marcada `stale=true` en vez de bloquear al cliente | FastAPI (Python) |
| Caché de lectura de siniestros | Sirve la última versión válida del estado del siniestro cuando existe; señala ausencia si nunca hubo una versión almacenada | Redis |
| App móvil (cliente de prueba) | Renderiza el aviso de posible desactualización cuando la respuesta llega marcada `stale=true`, sin bloquear la interacción del usuario | Cliente HTTP de prueba (simula la app) |

## Conectores involucrados

| Conector | Comportamiento deseado en el experimento | Tecnología asociada |
| --- | --- | --- |
| App móvil → Servicio de consulta de siniestros | Debe devolver respuesta (normal o degradada) con p95 ≤ 2 s, incluyendo la bandera de desactualización cuando aplica | HTTP / REST |
| Servicio de consulta → Fuente de datos del siniestro | Timeout duro fijo en 900 ms; se inyecta latencia controlada en la fuente de datos para validar el comportamiento en el punto de corte y por encima/debajo de él | Cliente/driver correspondiente a la fuente de datos |
| Servicio de consulta ↔ Redis | Sin timeout agresivo; una falla de caché no debe bloquear el journey, cae directamente al aviso de "sin datos disponibles" | Cliente Redis (lectura/escritura) |

## Tecnología asociada con el experimento

| Tecnología asociada con el experimento (desarrollo, infraestructura, almacenamiento) | Justificación |
| --- | --- |
| **Lenguajes de programación** | Python | Stack definido por el equipo para el servicio de consulta |
| **Plataforma de despliegue** | Docker Compose (local) / AWS (despliegue final) | Ambiente reproducible sin costo para el experimento; consistente con el resto del sistema en AWS |
| **Bases de datos** | Redis (caché de lectura, ElastiCache en despliegue) | Baja latencia de lectura, TTL nativo, consistente con la táctica ya usada en EC-D01 |
| **Herramientas de análisis** | k6, logs del servicio de consulta | Medición de p95/p99 y tasa de respuestas `stale=true`; contraste directo contra la hipótesis de 900 ms |
| **Librerías** | `redis-py` | Acceso a caché desde el servicio de consulta |
| **Frameworks de desarrollo** | FastAPI | Soporte nativo async, ideal para I/O concurrente hacia la fuente de datos y la caché |

## Distribución de actividades por integrante

| Integrante | Tareas a realizar | Esfuerzo estimado |
| --- | --- | --- |
| Maycol | Implementar el servicio de consulta (FastAPI) con corte fijo a 900 ms y bandera `stale` | 2,5 h |
| Maycol | Definir el mecanismo de inyección de latencia controlada sobre la fuente de datos del siniestro para las pruebas | 1,5 h |
| Maycol | Configurar Redis y la lógica de caché con TTL | 1 h |
| Maycol | Ejecutar pruebas de carga con k6 (por debajo, en, y por encima de 900 ms) y contrastar el p95 contra la hipótesis | 2 h |
| Maycol | Documentar resultados y ADR (confirmación o ajuste del corte) | 1,5 h |as de análisis** | k6, logs del servicio de consulta | Medición de p95/p99 y tasa de respuestas `stale=true`; contraste directo contra la hipótesis de 900 ms |
| **Librerías** | Cliente Redis para Python (`redis-py`) | Acceso a caché desde el servicio de consulta |
| **Frameworks de desarrollo** | FastAPI (servicio de consulta + mock del backend) | Soporte nativo async; el mismo framework sirve tanto para el servicio bajo prueba como para el mock con delay configurable, simplificando el ambiente |

## Distribución de actividades por integrante

| Integrante | Tareas a realizar | Esfuerzo estimado |
| --- | --- | --- |
| Maycol | Implementar el servicio de consulta (FastAPI) con corte fijo a 900 ms y bandera `stale` | 2,5 h |
| Maycol | Implementar el mock del backend de siniestros con latencia configurable | 1 h |
| Maycol | Configurar Redis y la lógica de caché con TTL | 1 h |
| Maycol | Ejecutar pruebas de carga con k6 (por debajo, en, y por encima de 900 ms) y contrastar el p95 contra la hipótesis | 2 h |
| Maycol | Documentar resultados y ADR (confirmación o ajuste del corte) | 1,5 h |