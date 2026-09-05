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