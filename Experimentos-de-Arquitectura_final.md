# Experimentos de arquitectura — Semanas 4-5

Este documento consolida el diseño de los experimentos de arquitectura del equipo (Semana 4: diseño; Semana 5: cierre y evidencia). Cada experimento formula una **hipótesis de diseño** sobre un **punto de sensibilidad** real — una decisión de arquitectura sobre la que el equipo tiene incertidumbre — nunca la validación de que una herramienta o producto ya probado por la industria funciona.

Distribución del equipo (5 experimentos: 3 de Disponibilidad, 2 de Latencia):

| Experimento | Atributo | Responsable |
|---|---|---|
| EC-D01 — Circuit breaker + caché de perfil | Disponibilidad | Leonel |
| EC-D02 — Cobro idempotente con reintentos | Disponibilidad | Leonel |
| EXP-D03 — Failover de infraestructura (cómputo y base de datos) | Disponibilidad | Nicolás |
| EXP-L01: Cuántas fuentes externas caben en el tiempo de respuesta de la cotización) | Latencia | Carlos |
| EC-L02: Consulta ágil del estado del siniestro en la app móvil | Latencia | Maycol |

---
## Experimento EC-D01: Circuit breaker + caché de perfil de riesgo

**Historia de arquitectura relacionada:** [HA-D01 — Oferta continua ante caída de la fuente de datos externa](Historias-de-usuario-y-Historias-de-arquitectura#ha-d01-oferta-continua-ante-caída-de-la-fuente-de-datos-externa) · Escenario de calidad [EC-D01](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d01-continuidad-de-la-oferta-y-suscripción-con-fuente-de-datos-caída)

### 1. Propósito y resultado esperado

Determinar la combinación de **umbral del circuit breaker** (número de fallos/latencia que dispara la apertura) y **TTL de la caché de perfil de riesgo** (`Perfil_Riesgo_Cache`, ver [Modelo de Información](VisArquitectura#111-modelo-de-entidades-diagrama-er)) que permite que el 100 % de las solicitudes de oferta reciban respuesta (normal o degradada) durante una caída simulada de Open Finance, sin exceder el presupuesto de latencia de 700 ms por dependencia externa. Resultado esperado: una configuración de umbral + TTL respaldada por datos, documentada como decisión de arquitectura (ADR), no una suposición.

**Hipótesis de diseño:** la combinación de un circuit breaker con umbral configurable y una caché de perfil de riesgo con TTL acotado es suficiente, ajustando únicamente esos dos parámetros, para que el 100 % de las solicitudes de oferta reciban respuesta (normal o degradada) durante una caída simulada de Open Finance, sin exceder el presupuesto de 700 ms y sin que el circuit breaker abra/cierre repetidamente ("aletee") bajo latencia intermitente.

**Respuesta esperada e interpretación de resultados:**

| Resultado de la medición | Interpretación y decisión |
|---|---|
| Existe una combinación umbral + TTL que cumple el 100 % de respuesta sin aleteo | Hipótesis confirmada: la configuración queda fijada como decisión de arquitectura (ADR) en el adaptador de integración |
| Ninguna combinación evita el aleteo bajo latencia intermitente | El umbral simple no basta: se agrega un estado *half-open* con conteo de éxitos consecutivos antes de cerrar el circuito |
| El circuit breaker abre a tiempo, pero la caché sirve datos demasiado obsoletos | Se reduce el TTL o se agrega a la respuesta degradada un indicador explícito de "dato no actualizado" |
| El 100 % de respuesta se logra, pero se excede el presupuesto de 700 ms | Se revisa el timeout duro del conector, priorizando servir desde caché antes de esperar la apertura del circuito |

Confirmada o refutada, la salida queda documentada como ADR y alimenta el ajuste del documento de arquitectura de la Semana 6.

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

**Nivel de incertidumbre: alto.** El punto de equilibrio entre umbral y TTL depende del comportamiento bajo carga real e intermitencia, no se puede derivar solo de la documentación del circuit breaker o de la caché por separado.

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

**Hipótesis de diseño:** la clave de idempotencia con constraint único a nivel de base de datos, combinada con reintentos con backoff exponencial acotados a una ventana de 24 h, es suficiente para garantizar exactamente un cobro exitoso por aceptación —sin duplicados y sin pérdidas— incluso ante una respuesta ambigua de la pasarela de pago y ante dos workers procesando la misma aceptación de forma concurrente.

**Respuesta esperada e interpretación de resultados:**

| Resultado de la medición | Interpretación y decisión |
|---|---|
| Cero duplicados y cero pérdidas en todos los escenarios, incluido el ambiguo y el concurrente | Hipótesis confirmada: la política de backoff e idempotencia queda fijada como decisión de arquitectura (ADR) |
| Se genera un cobro duplicado en el escenario de respuesta ambigua | La clave de idempotencia no basta por sí sola: se agrega una verificación de estado contra la pasarela antes de reintentar, en lugar de un reintento ciego |
| Dos workers concurrentes generan dos cobros para la misma aceptación | El constraint de unicidad no bloquea correctamente la carrera: se revisa el nivel de aislamiento de la transacción o se agrega un lock explícito sobre `aceptacion_id` |
| La ventana de 24 h vence sin éxito en una proporción relevante de los casos | Se ajustan los intervalos de backoff o se amplía la ventana, documentando el trade-off frente a la gestión manual (HU-W1.3-04) |

Confirmada o refutada, la salida queda documentada como ADR y alimenta el ajuste del documento de arquitectura de la Semana 6.

### 2. Estimación de recursos necesarios

- 1 integrante (Leonel), ~8-10 horas durante la Semana 5.
- Ambiente Docker Compose local o Test-CI con Testcontainers.

### 3. Elementos de arquitectura a implementar

- Tabla/entidad `Intento_Cobro` con `idempotency_key` única (constraint de unicidad a nivel de base de datos, no solo aplicativo).
- Cola de reintentos con backoff exponencial (in-process o vía Amazon SQS con *delay* y *visibility timeout*, a decidir en el experimento).
- Stub de pasarela de pago detrás de Toxiproxy, simulando caída total y respuestas ambiguas (timeout sin confirmar si el cobro se procesó o no — el caso más peligroso para duplicidad).

### 4. Punto de sensibilidad

La incertidumbre real no es si un mecanismo de reintentos con idempotencia "funciona" en general, sino **cómo se comporta bajo el caso ambiguo**: la pasarela no responde a tiempo pero el cobro sí se procesó del lado del proveedor. Ahí es donde un diseño ingenuo duplica el cobro. El experimento debe demostrar que la clave de idempotencia (no solo el reintento) evita la duplicación incluso en ese escenario, y que dos workers concurrentes procesando la misma aceptación no generan dos cobros.

**Nivel de incertidumbre: alto.** El comportamiento ante el caso ambiguo y la concurrencia entre workers no se puede derivar de la documentación de la idempotencia o del backoff por separado; solo la prueba de concurrencia dirigida lo resuelve.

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

---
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





## Experimento EXP-L01: Cuántas fuentes externas caben en el tiempo de respuesta de la cotización
Determinar **cuántas fuentes externas puede consultar en paralelo** el Orquestador de cotización sin superar `p95 ≤ 400 ms` / `p99 ≤ 800 ms`, y confirmar si el presupuesto de `120 ms` por dependencia es el adecuado o debe bajarse.

El resultado es una curva de p95/p99 frente al número de fuentes consultadas, que identifica el punto donde la latencia deja de comportarse de forma plana y empieza a degradarse. Se espera que el costo total tienda al de la fuente más lenta —y no a la suma de todas— hasta cierto número de fuentes, y que a partir de ahí pesen la contención de conexiones y el trabajo de agregación.

**Hipótesis de diseño:** el diseño actual —abanico concurrente con `context` y *deadline* propagado, corte de 120 ms por dependencia, corte total de 700 ms y Cache-Aside sobre `Perfil_Riesgo_Cache`— es suficiente, **sin agregar componentes nuevos**, para que (a) el perfilamiento con las tres fuentes previstas se resuelva en `p95 ≤ 400 ms` y `p99 ≤ 800 ms` con la caché vacía, y (b) el vencimiento de una dependencia se resuelva con perfil parcial sin dejar conexiones abiertas ni trabajo abandonado.

**Respuesta esperada e interpretación de resultados:**

| Resultado de la medición | Interpretación y decisión |
|---|---|
| Se cumplen (a) y (b) con las tres fuentes previstas | Hipótesis confirmada: el número de fuentes y el corte de 120 ms quedan fijados como decisión de arquitectura (ADR) y anotados en el modelo de componentes, que se conserva sin cambios |
| El p95 se sostiene hasta N fuentes y por encima de N se degrada de forma no lineal | Confirmada parcialmente: N queda como límite de diseño. Las fuentes excedentes salen del recorrido en línea y se precalculan por lotes — aparece un componente de precálculo en el modelo y el `Servicio de perfilamiento` pasa a leer datos ya preparados |
| El p95 supera 400 ms incluso con dos fuentes | Refutada: el costo no está en la concurrencia. Se atribuye la latencia por tramo con las trazas y se baja el corte por dependencia por debajo de 120 ms antes de repetir la medición |
| El p95 cumple pero el p99 supera 800 ms | Cola larga: el abanico funciona, pero la fuente más lenta arrastra el percentil alto. Se incorpora petición redundante por encima de un umbral (*hedging*) y se vuelve a medir |
| Se cumple (a), pero al vencer el *deadline* quedan conexiones abiertas o trabajo en curso | (b) refutada: el percentil cumple pero el diseño no es sostenible bajo carga. Se revisa la propagación de la cancelación del `context` y se repite la corrida sostenida antes de fijar cualquier parámetro |
| La tasa de aciertos de caché mueve el percentil más que el número de fuentes | El punto de sensibilidad se desplaza: la decisión crítica pasa a ser el TTL y la política de calentamiento de la caché, y el experimento se replantea sobre esa variable |


### 2. Estimación de recursos necesarios

El arnés del experimento se construye en la **Semana 4** y la matriz de corridas se ejecuta en la **Semana 5**. La estimación incorpora la curva de aprendizaje de k6 y Toxiproxy, herramientas no utilizadas previamente por el equipo.

| Actividad | Construcción | Aprendizaje | Total |
|---|---|---|---|
| **Semana 4 — construcción del arnés** | | | |
| Orquestador con abanico concurrente y `context` con *deadline* (Go) | 4 h | — | 4 h |
| Stubs propios de las fuentes externas (Go) | 2 h | — | 2 h |
| Docker Compose + Toxiproxy con perfiles de latencia por fuente | 1,5 h | 2 h | 3,5 h |
| Instrumentación de trazas por tramo (OpenTelemetry) | 1,5 h | 1 h | 2,5 h |
| *Subtotal Semana 4* | *9 h* | *3 h* | ***12 h*** |
| **Semana 5 — medición y análisis** | | | |
| Guiones de carga en k6 y parametrización de la matriz | 2 h | 2 h | 4 h |
| Ejecución de la matriz de corridas y verificación de la cancelación | 2 h | — | 2 h |
| Análisis de resultados y redacción del ADR | 1 h | — | 1 h |
| *Subtotal Semana 5* | *5 h* | *2 h* | ***7 h*** |
| **Total** | **14 h** | **5 h** | **19 h** |

- 1 integrante (Carlos), a lo largo de las Semanas 4 y 5.
- Ambiente local con Docker Compose.
- No se requieren créditos de AWS: la ejecución es local/CI.
- La estimación asume familiaridad previa con Go y OpenTelemetry.

### 3. Elementos de arquitectura a implementar

El experimento implementa la siguiente porción del diseño, distinguiendo lo construido en código de lo simulado:

**Se construye con código real (Go):**

| Elemento | Qué se implementa |
|---|---|
| `Orquestador de cotización` | Abanico concurrente con *goroutines* y `context` con *deadline* propagado; cancelación de las llamadas pendientes al vencer el corte |
| `Servicio de perfilamiento` | Agregación de las señales recibidas; resuelve con lo disponible cuando una fuente no llega a tiempo (táctica de degradación) |
| `Capa de adaptadores` | Librería en proceso con *timeout* configurable por dependencia (`120 ms`) |
| `Cache distribuida (Redis)` | Cache-Aside sobre perfiles ya calculados, para medir el efecto de la tasa de aciertos sobre el percentil |

**Se simula:**

| Elemento | Cómo |
|---|---|
| Ecosistema externo (Open Finance, Open Data, KYC) | Stubs propios en Go detrás de Toxiproxy, con latencia configurable por fuente |
| `Motor de rating` | Devuelve un valor fijo; no es el objeto del experimento y su costo se descuenta del análisis |

**Queda fuera del alcance:** `API Gateway`, autenticación, persistencia en PostgreSQL, `Broker de mensajería`, clientes web y móvil. Ninguno interviene en la decisión que se está evaluando.

### 4. Punto de sensibilidad

La ventaja del acceso concurrente frente al secuencial no es objeto del experimento. La incertidumbre está en **cuántas fuentes admite el recorrido dentro de los 400 ms** y en si el presupuesto de 120 ms por dependencia es el correcto.

De la respuesta depende el diseño:

- **Si las fuentes previstas caben en el presupuesto**, el perfil se arma completo durante la cotización y el modelo de componentes se conserva sin cambios.
- **Si no caben**, las fuentes excedentes salen del recorrido en línea y se precalculan por lotes: se incorpora un componente de precálculo y el `Servicio de perfilamiento` pasa a leer datos ya preparados en lugar de emitir consultas en vivo.

Si el resultado no es favorable, se ajusta la decisión de diseño y se repite la medición según la tabla de interpretación de la sección 1.

#### Matriz de corridas

| Variable | Valores |
|---|---|
| Número de fuentes en paralelo | 3 · 5 · 7 · 9 |
| Perfil de latencia inyectada por fuente | Normal (p50 60 ms / p95 200 ms) · Degradado (p50 150 ms / p95 600 ms) |
| Tasa de aciertos de caché | 0 % · 60 % |
| Carga | Escalón de 500 a 5.000 cotizaciones/min |

**Criterio de aceptación:** `p95 ≤ 400 ms` y `p99 ≤ 800 ms` con perfil de latencia normal y caché al 0 % —el caso más desfavorable realista—.

**Qué se mide en cada corrida:** p95 y p99 del endpoint · latencia por tramo (trazas) · número de cancelaciones efectivas al vencer el *deadline* · conexiones abiertas al terminar la corrida · porcentaje de perfiles resueltos de forma parcial.

### 5. Patrones y tácticas de arquitectura a validar

- **Scatter-Gather** (abanico concurrente con agregación de resultados).
- **Cache-Aside** (perfiles ya calculados servidos sin recalcular).
- **Introducción de concurrencia** (táctica de manejo de recursos).
- **Múltiples copias de datos** (táctica de manejo de recursos, vía caché).
- **Limitar tiempo de ejecución** (táctica de acceso a los recursos: *timeout* duro con cancelación propagada).
- **Degradación** (táctica de recuperación: resolver con las fuentes que sí respondieron).

### 6. Componentes/microservicios involucrados y comportamiento esperado

| Componente | Comportamiento esperado durante el experimento |
|---|---|
| `Orquestador de cotización` | Lanza las N consultas de forma concurrente, agrega los resultados y responde dentro de los 400 ms; al vencer el *deadline* cancela las llamadas pendientes |
| `Servicio de perfilamiento` | Combina las señales recibidas; si alguna fuente no llegó a tiempo, resuelve con las disponibles en lugar de fallar |
| `Capa de adaptadores` (librería) | Aplica el *timeout* de 120 ms por dependencia. Al ser invocación en proceso, su sobrecosto debe resultar despreciable frente al de red |
| `Cache distribuida (Redis)` | Sirve perfiles ya calculados. Se espera una tasa de aciertos creciente bajo carga repetida y acceso de un dígito en milisegundos |
| Stubs de fuentes externas | Responden con latencia fija y configurable por fuente, para que cada corrida sea repetible |

### 7. Conectores requeridos, comportamiento esperado y tecnología

| Conector | Tecnología | Comportamiento esperado |
|---|---|---|
| `Orquestador` → `Servicio de perfilamiento` · `Motor de rating` | Llamada en proceso (Go, mismo binario) | Sin serialización ni red; su costo debe ser despreciable en el desglose por tramo |
| `Servicio de perfilamiento` → `Capa de adaptadores` («use») | Interfaz de Go, enlace en proceso | Sin salto de red; es donde se aplica el corte por dependencia |
| `Capa de adaptadores` → Stubs de fuentes externas | HTTP sobre `net/http`, atravesando Toxiproxy | **Es el conector bajo estudio.** Cancelación efectiva al vencer el corte, sin trabajo abandonado consumiendo conexiones |
| `Servicio de perfilamiento` ↔ `Cache distribuida` | Protocolo Redis (`go-redis`) | Lectura y escritura de perfiles; una falla de caché no debe bloquear el recorrido |

### 8. Ficha de tecnología

| Ítem | Tecnología |
|---|---|
| Lenguaje / runtime | Go (*goroutines* + `context` para el abanico y la propagación de *deadline*) |
| Caché | Redis (contenedor local en el experimento; ElastiCache en despliegue) |
| Inyección de latencia | Toxiproxy (latencia configurable por fuente, para variar el escenario de forma controlada) |
| Generación de carga | k6 (entrega percentiles directamente, sin post-proceso) |
| Orquestación del ambiente | Docker Compose |
| Trazas | OpenTelemetry, para atribuir la latencia a cada tramo y no solo al total |
| Análisis de resultados | Percentiles de k6 por número de fuentes · trazas por tramo · conteo de cancelaciones efectivas · conexiones abiertas al cierre |

### 9. Distribución de actividades

Los cinco experimentos del proyecto están repartidos por integrante. Las actividades de EXP-L01 corresponden a Carlos.

| Actividad | Responsable | Esfuerzo |
|---|---|---|
| Implementar el orquestador con abanico concurrente y `context` con *deadline* | Carlos | 4 h |
| Construir los stubs propios de las fuentes externas en Go | Carlos | 2 h |
| Montar Docker Compose y configurar Toxiproxy con los perfiles de latencia | Carlos | 3,5 h |
| Escribir los guiones de k6 y ejecutar la matriz de corridas | Carlos | 4 h |
| Instrumentar las trazas por tramo con OpenTelemetry | Carlos | 2,5 h |
| Verificar que la cancelación por *timeout* libera recursos y no deja trabajo abandonado | Carlos | incluido |
| Documentar la curva, el punto de quiebre y el ADR del límite de diseño | Carlos | 3 h |
| | **Total** | **19 h** |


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
| **Nivel de incertidumbre** | Alta |

### Interpretación de resultados

| Resultado de la medición | Interpretación y decisión |
| --- | --- |
| El corte de 900 ms sostiene p95 ≤ 2 s y el aviso de desactualización se activa de forma consistente | Hipótesis confirmada: el valor queda fijado como decisión de arquitectura (ADR) |
| El p95 supera 2 s incluso con el corte de 900 ms | El corte debe bajarse (ej. 700 ms), sacrificando más frescura de datos por latencia |
| El p95 se cumple, pero el aviso de desactualización aparece con falsos positivos o falsos negativos | El corte se mantiene, pero se revisa la lógica de marcado `stale` (no el umbral en sí) |

## Estilos de arquitectura asociados

| Estilos de arquitectura asociados al experimento | Análisis (atributos de calidad que favorece y desfavorece) |
| --- | --- |
| Estilo microservicios con caché de lectura intermedia (patrón *cache-aside*) entre el servicio de consulta y la fuente de datos del siniestro | **Favorece:** latencia (respuesta acotada aun con la fuente de datos lenta) y disponibilidad percibida (el journey nunca se bloquea indefinidamente). **Desfavorece:** consistencia (el dato mostrado puede no ser el más reciente) y facilidad de modificación (introduce un estado adicional —la caché— que hay que gestionar y depurar). |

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
| Servicio de consulta de Siniestros → Fuente de datos del siniestro | Timeout duro fijo en 900 ms; se inyecta latencia controlada en la fuente de datos para validar el comportamiento en el punto de corte y por encima/debajo de él | Cliente/driver correspondiente a la fuente de datos |
| Servicio de consulta de Siniestros ↔ Redis | Sin timeout agresivo; una falla de caché no debe bloquear el journey, cae directamente al aviso de "sin datos disponibles" | Cliente Redis (lectura/escritura) |

## Tecnología asociada con el experimento

| Tecnología asociada con el experimento (desarrollo, infraestructura, almacenamiento) | Justificación |
| --- | --- |
| **Lenguajes de programación** | Python | Stack definido por el equipo para el servicio de consulta |
| **Plataforma de despliegue** | Docker Compose (local) / AWS (despliegue final) | Ambiente reproducible sin costo para el experimento; consistente con el resto del sistema en AWS |
| **Bases de datos** | Redis (caché de lectura, ElastiCache en despliegue) | Baja latencia de lectura, TTL nativo, consistente con la táctica ya usada en EC-D01 |
| **Herramientas de análisis** | Jmeter, logs del servicio de consulta | Medición de p95/p99 y tasa de respuestas `stale=true`; contraste directo contra la hipótesis de 900 ms |
| **Librerías** | `redis-py` | Acceso a caché desde el servicio de consulta |
| **Frameworks de desarrollo** | FastAPI | Soporte nativo async, ideal para I/O concurrente hacia la fuente de datos y la caché |

## Distribución de actividades por integrante

| Integrante | Tareas a realizar | Esfuerzo estimado |
| --- | --- | --- |
| Maycol | Implementar el servicio de consulta (FastAPI) con corte fijo a 900 ms y bandera `stale` | 3,5 h |
| Maycol | Configurar Redis y la lógica de caché con TTL | 1 h |
| Maycol | Ejecutar pruebas con JMeter y contrastar el p95 contra la hipótesis | 2 h |
| Maycol | Documentar resultados y ADR (confirmación o ajuste del corte) | 1,5 h |