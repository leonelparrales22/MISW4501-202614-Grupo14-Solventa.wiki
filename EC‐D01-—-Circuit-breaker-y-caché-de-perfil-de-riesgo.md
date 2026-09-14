# Entrega 6 — Informe ejecutivo de resultados AWS

## EC-D01 — Circuit breaker y caché de perfil de riesgo

**Atributo de calidad:** Disponibilidad  
**Trazabilidad:** HA-D01 / EC-D01  
**Estado:** Validado

## Resumen ejecutivo

Se ejecutó el experimento EC-D01 en AWS para comprobar que el servicio de Originación mantenga la disponibilidad cuando Open Finance excede el presupuesto de respuesta. La combinación evaluada —timeout de 700 ms, circuit breaker con umbral de 3 fallas consecutivas, ventana de recuperación de 5 s, cierre tras 3 éxitos consecutivos y caché Redis con TTL de 24 h— sostuvo el 100 % de respuestas HTTP exitosas en todas las corridas de carga ejecutadas.

La validación cubrió la línea base, una falla determinista, la recuperación del circuito y la expiración acelerada del caché. La hipótesis queda **validada para el alcance del POC a 1 VU**. Como prueba complementaria de robustez se evaluó latencia intermitente mediante *jitter*: variación controlada de la demora de Open Finance.

## Ambiente y método

| Elemento | Configuración |
|---|---|
| Región | AWS us-east-2 |
| Cómputo | EC2 Amazon Linux 2023, t3.micro |
| Orquestación | Docker Compose |
| Componentes | Originación (Go), Redis, Open Finance stub, Toxiproxy y k6 |
| Carga oficial | 1 VU; generada dentro de la red privada de Docker |
| Inyección de falla | Toxiproxy: latencia fija de 800 ms; jitter complementario de 750 ± 250 ms |

No se expusieron los puertos de Originación ni de Toxiproxy a Internet. k6 se ejecutó dentro del mismo ambiente Docker.

### Diagrama de ejecución

```mermaid
flowchart LR
  K[k6: carga interna] --> O[Servicio de Originación]
  O --> T[Toxiproxy]
  T --> F[Stub Open Finance]
  O <--> R[(Redis)]
```

## Parámetros evaluados

| Parámetro | Valor |
|---|---:|
| Timeout hacia Open Finance | 700 ms |
| Umbral de apertura | 3 fallas consecutivas |
| Ventana de recuperación | 5 s |
| Éxitos requeridos en half-open | 3 |
| TTL operativo de perfil en Redis | 24 h |
| TTL de validación acelerada | 15 s |
| Latencia fija inyectada | 800 ms |
| Prueba complementaria: jitter | 750 ± 250 ms |

## Resultados en AWS

| Escenario | Solicitudes | Fallas HTTP | Respuesta esperada | p95 | Máximo |
|---|---:|---:|---|---:|---:|
| Línea base, 1 VU / 15 s | 5.883 | 0 % | 100 % definitivas | 1,97 ms | 211,30 ms |
| Falla inducida, 1 VU / 20 s | 6.136 | 0 % | 100 % provisionales | 1,25 ms | 702,56 ms |
| Recuperación, 1 VU / 20 s | 6.625 | 0 % | Respuesta continua durante la transición | 1,65 ms | 201,93 ms |
| Latencia intermitente (complementaria), 1 VU / 60 s | 5.697 | 0 % | 100 % modo esperado | 25,51 ms | 1,19 s |

La falla determinista se indujo con 800 ms de latencia, por encima del timeout de 700 ms. Durante ese escenario, el máximo de 702,56 ms corresponde al límite de espera más la sobrecarga mínima de red y aplicación; el p95 bajo demuestra que, una vez abierto el circuito, la mayoría de solicitudes se atendió desde el mecanismo de degradación sin repetir la espera externa.

### Gráficos de resultados

#### Latencia p95 por escenario

```mermaid
xychart-beta
    title "Latencia p95 por escenario"
    x-axis ["Base", "Falla", "Recuperación", "Jitter"]
    y-axis "milisegundos" 0 --> 30
    bar [1.97, 1.25, 1.65, 25.51]
```

El umbral de aceptación es p95 menor de 700 ms; los cuatro escenarios lo cumplieron.

#### Comportamiento del circuit breaker

```mermaid
stateDiagram-v2
    [*] --> closed
    closed --> open: 3 fallas consecutivas
    open --> half_open: espera de 5 s
    half_open --> open: falla durante la sonda
    half_open --> closed: 3 éxitos consecutivos
    open --> [*]: fallback provisional
```

**Interpretación de estados:**

- `closed`: Open Finance responde dentro del timeout; se entrega el perfil definitivo.
- `open`: después de 3 fallas consecutivas se evita invocar Open Finance y se devuelve una respuesta provisional desde caché o el perfil actuarial base.
- `half_open`: después de 5 s se permiten solicitudes de prueba; 3 éxitos consecutivos retornan a `closed`, mientras una falla devuelve a `open`.

Durante la prueba complementaria con jitter, el circuito permaneció seguro en `open` y ejecutó sondas `half_open`; no volvió a `closed` mientras la dependencia estuvo inestable.

### Evidencia 1 — Línea base

Esta captura muestra la corrida de línea base con Open Finance disponible.

<img width="816" height="328" alt="Resultados de línea base AWS" src="https://github.com/user-attachments/assets/1ca28a36-f388-49f4-9125-62eb8eafdcbf" />

La salida de k6 reporta 5.883 solicitudes, `http_req_failed: 0.00%`, `checks: 100.00%` y p95 de `1,97 ms`. La marca aprobada en `matches expected response mode` confirma que las respuestas fueron definitivas, sin degradación.

### Evidencia 2 — Falla inducida

Esta captura muestra la ejecución con 800 ms de latencia inyectada mediante Toxiproxy.

<img width="838" height="367" alt="Resultados de falla inducida AWS" src="https://github.com/user-attachments/assets/bd4a804b-6fb7-4a04-ad64-10b8f4f82723" />

La salida reporta 6.136 solicitudes, `http_req_failed: 0.00%`, `checks: 100.00%` y p95 de `1,25 ms`. La validación aprobada de `matches expected response mode` confirma que, durante la falla inducida, las respuestas se entregaron en modo provisional.

### Evidencia 3 — Recuperación del circuito

Esta captura muestra la recuperación después de retirar la falla.

<img width="816" height="456" alt="Resultados y logs de recuperación AWS" src="https://github.com/user-attachments/assets/0d9da33b-e885-4d94-8a17-4c72b032d2f1" />

k6 registra 6.625 solicitudes, `http_req_failed: 0.00%`, `checks: 100.00%` y p95 de `1,65 ms`. Los logs visibles muestran `open → half_open`, dos éxitos parciales y `half_open → closed successes=3`; por ello se evidencia que el circuito no se cerró con un único éxito.

### Evidencia 4 — Latencia intermitente

Esta prueba complementaria introdujo *jitter* —variación de latencia entre aproximadamente 500 y 1.000 ms— y mantuvo 5.697 respuestas HTTP exitosas. El p95 fue 25,51 ms y el máximo puntual fue 1,19 s.

#### Secuencia observada bajo jitter

```mermaid
flowchart LR
  C[closed] -->|3 timeouts| O[open]
  O -->|respuesta provisional| F[caché o perfil actuarial]
  O -->|espera de 5 s| H[half_open]
  H -->|falla de sonda| O
```

La flecha de `half_open` a `open` representa el ciclo que se repitió mientras la dependencia permaneció inestable; el circuito no volvió a `closed`.

### Evidencia 5 — Expiración acelerada de TTL

Con TTL temporal de 15 s y Open Finance deshabilitado se verificó la secuencia:

```json
{"source":"open_finance","provisional":false}
{"source":"cache","provisional":true}
{"source":"actuarial_base","provisional":true}
```

Esto valida la mecánica de expiración y la degradación segura. Al finalizar se restauraron el proxy y el TTL operativo de 24 h.

## Evidencia de recuperación

Tras retirar el tóxico de Toxiproxy, el registro de Originación confirmó la recuperación gradual:

- open → half_open
- half_open_success count=1 target=3
- half_open_success count=2 target=3
- half_open → closed successes=3

Esto verifica que el circuito no se cierra por un único éxito aislado.

## Análisis frente al ASR

- **Disponibilidad:** cumplido para el alcance probado. Las 24.341 solicitudes de las cuatro corridas ejecutadas devolvieron HTTP 200.
- **Degradación controlada:** cumplida. Con Open Finance lento o indisponible, las respuestas se marcaron como provisionales, usando caché o perfil actuarial base.
- **Presupuesto de dependencia:** cumplido según el umbral de aceptación p95 menor de 700 ms. El mayor p95 observado fue 25,51 ms.
- **Recuperación:** cumplida. El circuito pasó de abierto a half-open y a cerrado únicamente después de tres éxitos consecutivos.
- **Jitter (prueba complementaria):** bajo una latencia variable de 750 ± 250 ms el circuito no cerró prematuramente ni osciló entre cerrado y abierto; permaneció degradado mientras la dependencia siguió inestable.
- **TTL de caché:** cumplido funcionalmente. La prueba acelerada de 15 s confirmó lectura desde caché antes de expirar y perfil actuarial base después. El TTL operativo de 24 h fue restaurado al cierre.

## Hallazgo de capacidad

Se realizó una exploración con 10 VUs que no se acepta como resultado funcional del experimento: el host t3.micro presentó timeouts internos de Redis y Open Finance. La prueba de 1 VU fue estable y se usó como carga controlada oficial. Para repetir el experimento con mayor concurrencia se requiere aumentar la capacidad de cómputo y usar un cliente Redis con pool de conexiones.

## Decisiones de diseño

**Validadas para el POC:**

1. Mantener la cadena de degradación: Open Finance → Redis → perfil actuarial base.
2. Mantener el timeout duro de 700 ms para la dependencia externa.
3. Mantener el circuit breaker con umbral 3, ventana de 5 s y tres éxitos consecutivos en half-open.
4. Mantener el TTL de 24 h, con expiración probada de forma acelerada.
5. Marcar explícitamente la respuesta degradada como provisional.

## Conclusión

EC-D01 demuestra en AWS que el servicio conserva disponibilidad ante una degradación de Open Finance superior al timeout configurado, se recupera de forma controlada, se mantiene seguro ante latencia intermitente y expira correctamente el perfil cacheado hacia un perfil actuarial base. Por tanto, la hipótesis de diseño queda validada para el alcance del POC: el circuit breaker y la caché Redis preservan la disponibilidad del servicio de Originación ante la degradación de Open Finance, bajo una carga de 1 VU.