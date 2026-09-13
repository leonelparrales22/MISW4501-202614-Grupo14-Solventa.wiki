# EC-D02 — Cobro idempotente con reintentos: análisis de resultados

**Atributo:** Disponibilidad · **Responsable:** Leonel · **Trazabilidad:** [HA-D02](Historias-de-usuario-y-Historias-de-arquitectura#ha-d02-cobro-de-la-prima-sin-pérdida-ante-caída-de-la-pasarela-de-pago), escenario de calidad [EC-D02](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d02-cobro-de-la-prima-con-pasarela-de-pago-caída) · **Evidencia completa:** repositorio en branch `Experimento2_cobroIdempotenteReintentos`, carpeta `experimentos/exp-d02-cobro-idempotente-reintentos/` (`resultados/raw/`).

## 1. Qué se quería probar

El diseño del experimento ([Experimentos-de-Arquitectura_final.md](Experimentos-de-Arquitectura_final#experimento-ec-d02-cobro-idempotente-con-reintentos)) plantea que una `idempotency_key` con constraint `UNIQUE` a nivel de base de datos, combinada con reintentos con backoff exponencial acotados a una ventana de 24h, basta para garantizar **exactamente un cobro exitoso por aceptación** —ninguno perdido, ninguno duplicado— ante una caída de la pasarela de pago, incluyendo el caso más peligroso: una **respuesta ambigua** (la pasarela no responde a tiempo pero el cobro sí se procesó del lado del proveedor) y **dos workers concurrentes** procesando la misma aceptación a la vez.

El punto de sensibilidad explícito del diseño no es si "un mecanismo de reintentos con idempotencia funciona en general", sino cómo se comporta bajo el caso ambiguo y bajo concurrencia real entre workers — algo que no se puede derivar de la documentación de la idempotencia o del backoff por separado.

| Fila de la tabla de interpretación del diseño | Qué mide |
|---|---|
| Cero duplicados y cero pérdidas, incluido el caso ambiguo y el concurrente | Hipótesis confirmada |
| Duplicado en el escenario de respuesta ambigua | La clave de idempotencia sola no basta |
| Dos workers concurrentes generan dos cobros | El constraint de unicidad no bloquea la carrera |
| Ventana de 24h vencida en proporción relevante | Ajustar backoff o ampliar ventana |

## 2. Cómo se ejecutó

- **Set de pruebas.** Un servicio de originación en Go (`cmd/originacion`) con `POST /aceptaciones`, `POST /procesar-cobro/{id}`, `GET /cobros/{id}` y `GET /health`; persistencia en PostgreSQL real (`internal/store`, tabla `intento_cobro` con `idempotency_key UNIQUE`, ver `db/schema.sql`); un cliente hacia la pasarela que distingue explícitamente error ambiguo de rechazo explícito (`internal/pasarela`); un orquestador del journey de cobro (`internal/cobro`) y un worker de reintentos en background (`internal/reintentos`); y un stub de pasarela de pago (`stub-pasarela`) detrás de **Toxiproxy**, que inyecta caída total o respuesta ambigua de forma controlada (`scripts/toxiproxy.sh down|ambiguo|up`).
- **El stub de pasarela distingue dos métricas**, clave para interpretar el escenario ambiguo sin confundir un reintento de red con una duplicidad real: `conteos` (requests de red recibidos por `idempotency_key`, normal que sea > 1 tras un reintento) y `cargos_reales` (cobros procesados como *nuevos*; con `SOPORTA_IDEMPOTENCIA=true`, el comportamiento por defecto que simula un proveedor real que respeta la clave, nunca debería superar 1 por clave).
- **Ambiente.** Docker Compose local (sin costo) para desarrollar, probar y correr los 4 escenarios; una instancia EC2 mínima solo para la sesión de grabación del vídeo, siguiendo el mismo criterio que EC-D01.
- **Pruebas unitarias e integración.** `go test ./...`, incluyendo pruebas de integración con **Testcontainers-Go** (PostgreSQL real efímero, per `frameworks.md`) que validan el constraint `UNIQUE` bajo concurrencia real de 20 goroutines — no solo con fakes en memoria.
- **Prueba de concurrencia dirigida.** En vez de k6 (sus VUs no garantizan simultaneidad de microsegundos), un runner en Go (`scripts/concurrencia`) dispara 20 goroutines contra `POST /procesar-cobro/{misma_aceptacion}`, arrancando todas al mismo tiempo con una barrera de canal, y compara el estado final en la base de datos propia contra el conteo real del lado de la pasarela. Repetido 10 veces (`scripts/repetir-concurrencia.sh`) para descartar ruido de una sola muestra.
- **Escenarios cualitativos.** `scripts/run-escenarios.sh {normal|caida|ambiguo|ventana}`: cuatro corridas, una por fila de la tabla de interpretación (salvo la de concurrencia, que se mide aparte).

## 3. Resultados

### 3.1 Hallazgo clave: el diseño ingenuo sí duplicó un cobro real

Se probó primero el diseño **tal como lo plantea la hipótesis original**, sin ningún paso de "reclamo" antes de llamar la pasarela: leer el intento → si no confirmado, llamar la pasarela → escribir el resultado. Al crear una aceptación con la pasarela en modo ambiguo y disparar un único `POST /procesar-cobro` manual, `GET /debug/cobros` del stub ya mostraba **2 llamadas reales** para la misma `idempotency_key` — **antes de correr siquiera el escenario de concurrencia deliberado**. La causa: el worker de reintentos en background queda elegible para procesar cualquier intento "pendiente" desde el instante en que se crea, y compitió de forma genuina (no sintética) con el disparo manual. Transcript completo en `resultados/raw/diseno-ingenuo-evidencia-duplicado-real.txt`.

Esto confirma directamente la fila 3 de la tabla de interpretación: el `UNIQUE` de `idempotency_key` no basta solo para evitar una llamada real duplicada a la pasarela bajo una condición de carrera.

### 3.2 Corrección aplicada: claim atómico (ADR-01)

Se agregó `Store.ReclamarPendiente`: un `UPDATE` condicional de una sola sentencia (`WHERE estado = 'pendiente'`) que transiciona el intento a un estado intermedio `en_proceso` antes de llamar la pasarela. PostgreSQL serializa esa escritura a nivel de fila: de dos llamadores concurrentes, solo uno gana la transición; el otro recibe cero filas afectadas y se retira **sin llamar la pasarela**. Se prefirió este *compare-and-swap* de una sola sentencia sobre un `SELECT ... FOR UPDATE` mantenido durante toda la llamada de red, para no dejar la fila bloqueada mientras se espera una respuesta potencialmente lenta del proveedor.

### 3.3 Escenarios cualitativos (post-corrección)

| Escenario | Estado final | Intentos | Resultado |
|---|---|---|---|
| Normal (baseline) | confirmado | 0 | — |
| Caída total | confirmado | 2 | recuperado automáticamente por el worker, sin pérdida |
| Respuesta ambigua | confirmado | 2 | recuperado con la misma `idempotency_key` |
| Ventana de reintentos vencida (8 s de prueba) | fallido | 6 | excepción visible, no quedó atascado en "pendiente" |

### 3.4 Duplicidad real en el escenario ambiguo

| idempotency_key | Requests recibidos (red) | Cargos reales procesados | ¿Duplicado real? |
|---|---|---|---|
| cobro-d2a83e3f-... | 3 | **1** | no |

### 3.5 Concurrencia dirigida — 10 repeticiones, 20 goroutines cada una

| Repetición | Filas confirmadas en BD | Requests al gateway | Cargos reales | ¿Duplicado? |
|---|---|---|---|---|
| 1–10 | 1 | **1** | 1 | no (las 10) |

**0 de 10 repeticiones mostraron duplicidad real.** El claim atómico es más fuerte que "evitar cobrar dos veces": de las 20 goroutines que compiten por la misma aceptación, exactamente una gana el reclamo y las 19 restantes se retiran **sin siquiera llamar la pasarela** (`requests_al_gateway = 1`, no solo `cargos_reales = 1`).

### 3.6 Contrafáctico: ¿y si la pasarela real no soportara idempotencia?

La corrección de ADR-01 resuelve la concurrencia **dentro de nuestro sistema**, pero el caso ambiguo depende de una premisa externa. Se corrió el mismo stub con `SOPORTA_IDEMPOTENCIA=false` (`resultados/raw/contrafactico_pasarela_sin_idempotencia.json`): 2 requests con la misma clave produjeron **2 cargos reales** — la duplicidad que la fila 2 de la tabla de interpretación anticipa si esa dependencia externa no se cumple.

## 4. Análisis frente a los ASR

- **Cero pérdidas.** Se cumplió en los 4 escenarios: la aceptación siempre se persiste antes de intentar el cobro, y ninguna quedó sin resolver (incluso la que agotó la ventana terminó en `fallido`, un estado terminal explícito, no en un limbo).
- **Exactamente un cobro exitoso (cero duplicados) bajo concurrencia real dentro del sistema.** Confirmado: 0/10 repeticiones con duplicado real, y el claim atómico evita incluso el intento redundante de red, no solo el cobro redundante.
- **Exactamente un cobro exitoso bajo respuesta ambigua.** Confirmado, **condicionado** a que la pasarela real soporte idempotency keys — premisa verificada explícitamente con el contrafáctico (3.6), no asumida ciegamente.
- **Ventana de 24h.** No se pudo validar con la duración real de 24h dentro de una corrida de prueba (limitación esperable, igual que el TTL en EC-D01); se validó el mecanismo con una ventana acortada a 8s, confirmando que el estado converge a `fallido` sin quedar atascado.

## 5. Decisiones de diseño

**Confirmadas.** Persistir la aceptación antes de intentar el cobro; `idempotency_key` determinística por aceptación (nunca aleatoria por intento); reintentos con backoff exponencial acotados a una ventana configurable.

**Corregidas.**
1. **Se refuta la hipótesis original tal como estaba planteada** (`UNIQUE` + backoff, sin más coordinación): permitió una llamada real duplicada a la pasarela bajo una condición de carrera genuina entre el disparo síncrono del journey y el worker de reintentos en background — no hizo falta ni el escenario de concurrencia deliberado para observarlo.
2. **Se agrega el claim atómico `ReclamarPendiente`** (ADR-01) como paso obligatorio antes de llamar la pasarela: un `UPDATE` condicional que solo un llamador concurrente puede ganar. Con esta corrección, la hipótesis queda **confirmada** (0/10 duplicados reales en concurrencia dirigida).
3. **Se documenta como dependencia externa explícita**, no como parte de la garantía propia del sistema, que el caso ambiguo solo queda resuelto si la pasarela real soporta idempotency keys.

## 6. Ajustes al documento de arquitectura

1. El componente "Servicio de originación (módulo de cobro)" debe implementar un paso de **reclamo atómico** (`UPDATE` condicional sobre el estado del intento) antes de invocar el adaptador de la pasarela de pago — no basta con el constraint `UNIQUE` de `Intento_Cobro` por sí solo, tal como se documentó originalmente.
2. Se agrega al conector `Servicio de originación → Adaptador de pasarela de pago` un requisito explícito de verificación: **confirmar contractualmente con el proveedor real de pagos que soporta idempotency keys** antes de construcción (Etapa 2). Si no se puede confirmar, se debe implementar la alternativa ya prevista en el diseño original (fila 2 de la tabla de interpretación): verificación de estado contra la pasarela antes de reintentar, en vez de un reintento ciego.
3. Se deja pendiente, como extensión de este experimento, una corrida con ventana de 24h real (o al menos de varias horas) para validar el comportamiento del worker de reintentos a esa escala, análogo a la limitación de TTL documentada en EC-D01.

## 7. ADR-01: claim atómico antes del intento de cobro

| Parámetro | Valor | Evidencia |
|---|---|---|
| Mecanismo de coordinación entre llamadores concurrentes | `UPDATE intento_cobro SET estado='en_proceso' WHERE aceptacion_id=$1 AND estado='pendiente'` (claim atómico de una sola sentencia) | 0/10 duplicados reales en concurrencia dirigida (20 goroutines simultáneas por repetición), incluso a nivel de request al gateway, no solo de cargo confirmado |
| Alternativa considerada y descartada | `SELECT ... FOR UPDATE` mantenido durante la llamada de red a la pasarela | Descartada por dejar la fila bloqueada durante una llamada de red potencialmente lenta; el `UPDATE` condicional logra la misma garantía sin ese costo |
| `idempotency_key` | Determinística: `"cobro-" + aceptacion_id`, nunca aleatoria por intento | Premisa verificada en pruebas de integración contra Postgres real (`TestCrearIntentoPendiente_EsIdempotente`, `TestCrearIntentoPendiente_ConcurrenciaReal`) |
| Ventana de reintentos | 24 h (configurable, `RETRY_WINDOW_SECONDS`) | Mecanismo de vencimiento validado con ventana acortada a 8s: converge a `fallido`, no queda atascado en `pendiente` |
| Dependencia externa: idempotencia en la pasarela real | Debe confirmarse contractualmente con el proveedor antes de construcción | Contrafáctico con `SOPORTA_IDEMPOTENCIA=false`: sin esa garantía del proveedor, la respuesta ambigua sí produce un cargo real duplicado (2/2) |

**Consecuencias.** Dentro del propio sistema, ningún par de llamadores concurrentes (dos workers, o el disparo síncrono del journey compitiendo con el worker de reintentos) puede producir dos cobros reales para la misma aceptación — la garantía no depende de que la ventana entre leer y escribir sea corta, sino de que PostgreSQL serializa la transición de estado. La garantía completa del ASR (incluido el caso de respuesta ambigua) queda condicionada a una dependencia externa documentada explícitamente: que la pasarela de pago real soporte idempotency keys, algo que debe verificarse antes de la construcción y no darse por sentado.
