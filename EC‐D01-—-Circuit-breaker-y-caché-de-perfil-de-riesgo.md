# Entrega 6 — Informe ejecutivo de resultados AWS

## EC-D01 — Circuit breaker y caché de perfil de riesgo

**Atributo de calidad:** Disponibilidad  
**Trazabilidad:** HA-D01 / EC-D01  
**Estado:** Parcialmente validado en AWS

## Resumen ejecutivo

Se ejecutó el experimento EC-D01 en AWS para comprobar que el servicio de Originación mantenga la disponibilidad cuando Open Finance excede el presupuesto de respuesta. La combinación evaluada —timeout de 700 ms, circuit breaker con umbral de 3 fallas consecutivas, ventana de recuperación de 5 s, cierre tras 3 éxitos consecutivos y caché Redis con TTL de 24 h— sostuvo el 100 % de respuestas HTTP exitosas en todos los escenarios oficiales.

La degradación controlada respondió siempre como oferta provisional y el circuito se recuperó de forma verificable. La hipótesis queda **parcialmente confirmada**: se validaron disponibilidad y recuperación; quedan pendientes una prueba específica de latencia intermitente para medir aleteo y una prueba de larga duración para validar el TTL.

## Ambiente y método

| Elemento | Configuración |
|---|---|
| Región | AWS us-east-2 |
| Cómputo | EC2 Amazon Linux 2023, t3.micro |
| Orquestación | Docker Compose |
| Componentes | Originación (Go), Redis, Open Finance stub, Toxiproxy y k6 |
| Carga oficial | 1 VU; generada dentro de la red privada de Docker |
| Inyección de falla | Toxiproxy, latencia downstream fija de 800 ms |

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
| TTL de perfil en Redis | 24 h |
| Latencia inyectada | 800 ms |

## Resultados oficiales en AWS

| Escenario | Solicitudes | Fallas HTTP | Respuesta esperada | p95 | Máximo |
|---|---:|---:|---|---:|---:|
| Línea base, 1 VU / 15 s | 5.883 | 0 % | 100 % definitivas | 1,97 ms | 211,30 ms |
| Falla inducida, 1 VU / 20 s | 6.136 | 0 % | 100 % provisionales | 1,25 ms | 702,56 ms |
| Recuperación, 1 VU / 20 s | 6.625 | 0 % | Respuesta continua durante la transición | 1,65 ms | 201,93 ms |

La falla se indujo con 800 ms de latencia, por encima del timeout de 700 ms. Durante ese escenario, el máximo de 702,56 ms corresponde al límite de espera más la sobrecarga mínima de red y aplicación; el p95 bajo demuestra que, una vez abierto el circuito, la mayoría de solicitudes se atendió desde el mecanismo de degradación sin repetir la espera externa.

### Evidencias visuales por adjuntar

Adjuntar las siguientes capturas directamente en esta sección. Cada una debe conservar la salida completa de k6 y, cuando aplique, el registro de Originación.

#### Evidencia 1 — Línea base AWS

_Pendiente: captura de k6 con 1 VU, 5.883 solicitudes, 0 % de fallas HTTP y 100 % de respuestas definitivas._

#### Evidencia 2 — Falla inducida

_Pendiente: captura de k6 con latencia inyectada de 800 ms, 6.136 solicitudes, 0 % de fallas HTTP, 100 % de respuestas provisionales y máximo de 702,56 ms._

#### Evidencia 3 — Recuperación del circuito

_Pendiente: captura de k6 y logs con la transición open → half_open → closed después de tres éxitos consecutivos._

## Evidencia de recuperación

Tras retirar el tóxico de Toxiproxy, el registro de Originación confirmó la recuperación gradual:

- open → half_open
- half_open_success count=1 target=3
- half_open_success count=2 target=3
- half_open → closed successes=3

Esto verifica que el circuito no se cierra por un único éxito aislado.

## Análisis frente al ASR

- **Disponibilidad:** cumplido para el alcance probado. Las 18.644 solicitudes de las tres corridas oficiales devolvieron HTTP 200.
- **Degradación controlada:** cumplida. Con Open Finance lento, el 100 % de respuestas se marcó como provisional, usando caché o perfil actuarial base.
- **Presupuesto de dependencia:** cumplido a nivel del timeout configurado. El límite externo fue 700 ms; el máximo observado en el endpoint fue 702,56 ms por sobrecarga de ejecución.
- **Recuperación:** cumplida. El circuito pasó de abierto a half-open y a cerrado únicamente después de tres éxitos consecutivos.
- **Aleteo bajo latencia intermitente:** pendiente. Esta ejecución usó latencia fija de 800 ms; no permite concluir sobre oscilaciones bajo intermitencia.
- **TTL de caché:** pendiente. Una ejecución de segundos no permite evaluar un TTL de 24 h ni la obsolescencia del dato.

## Hallazgo de capacidad

Se realizó una exploración con 10 VUs que no se acepta como resultado funcional del experimento: el host t3.micro presentó timeouts internos de Redis y Open Finance. La prueba de 1 VU fue estable y se usó como carga controlada oficial. Para repetir el experimento con mayor concurrencia se requiere aumentar la capacidad de cómputo y usar un cliente Redis con pool de conexiones.

## Decisiones de diseño

**Validadas para el POC:**

1. Mantener la cadena de degradación: Open Finance → Redis → perfil actuarial base.
2. Mantener el timeout duro de 700 ms para la dependencia externa.
3. Mantener el circuit breaker con umbral 3, ventana de 5 s y tres éxitos consecutivos en half-open.
4. Marcar explícitamente la respuesta degradada como provisional.

**A corregir o revisar antes de escalar:**

1. Sustituir el acceso Redis por un cliente con pool de conexiones.
2. Evaluar cache-aside para lectura previa en operación normal; actualmente la caché opera principalmente como respaldo ante falla.
3. Ejecutar una prueba de latencia intermitente y una prueba sostenida para validar, respectivamente, el aleteo y el TTL.
4. Para cargas mayores a 1 VU en este arnés, usar una instancia con más capacidad que t3.micro.

## Conclusión

EC-D01 demuestra en AWS que el servicio conserva disponibilidad ante una degradación de Open Finance superior al timeout configurado y recupera el circuito de forma controlada. El POC queda aprobado para el objetivo de continuidad de oferta; las pruebas pendientes se registran como endurecimiento previo a una adopción con mayor carga.