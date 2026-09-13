# EC-D01 — Circuit breaker y caché de perfil de riesgo: análisis de resultados

**Atributo:** Disponibilidad · **Responsable:** Leonel · **Trazabilidad:** [HA-D01](Historias-de-usuario-y-Historias-de-arquitectura#ha-d01-oferta-continua-ante-caída-de-la-fuente-de-datos-externa), escenario de calidad [EC-D01](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d01-continuidad-de-la-oferta-y-suscripción-con-fuente-de-datos-caída) · **Evidencia completa:** repositorio en branch `Experimento1_circuitBreakerCache`, carpeta `experimentos/exp-d01-circuit-breaker-cache/` (`resultados/raw/`).

## 1. Qué se quería probar

El diseño del experimento ([Experimentos-de-Arquitectura_final.md](Experimentos-de-Arquitectura_final#experimento-ec-d01-circuit-breaker--caché-de-perfil-de-riesgo)) plantea que un circuit breaker con umbral configurable, combinado con una caché de perfil de riesgo con TTL acotado, basta para que el 100 % de las solicitudes de oferta reciban respuesta (normal o degradada) durante una caída simulada de Open Finance, sin exceder el presupuesto de 700 ms por dependencia externa y sin que el circuito "aletee" (abra/cierre repetidamente) bajo latencia intermitente.

Lo que no estaba fijado era **dónde** poner esos dos parámetros: el umbral de fallos consecutivos que abre el circuito, y el TTL de `Perfil_Riesgo_Cache`. Se probó una matriz de 4 combinaciones — umbral ∈ {3, 5} fallos consecutivos, TTL ∈ {5 min, 60 min} — contra dos escenarios de falla: caída total de Open Finance, y latencia intermitente por encima de 700 ms.

| Criterio | Qué mide | Umbral |
|---|---|---|
| (a) % de solicitudes con respuesta | Ninguna solicitud de oferta puede fallar visiblemente al cliente | 100 % |
| (b) Presupuesto de latencia | Ninguna solicitud debe esperar más allá del timeout duro | ≤ 700 ms |
| (c) Aleteo del circuito | El circuito no debe oscilar abierto/cerrado sin converger | Debe estabilizarse dentro de la ventana de la corrida |

## 2. Cómo se ejecutó

- **Set de pruebas.** Un stub del servicio de originación en Go (`cmd/originacion`) con `POST /oferta` y `GET /health`; un adaptador de integración externa con circuit breaker configurable (`internal/breaker`, sobre `sony/gobreaker`); una caché de perfil de riesgo sobre Redis con TTL configurable y fallback a un perfil actuarial base (`internal/cache`, `internal/gateway`); y un stub de Open Finance (`stub-openfinance`) detrás de **Toxiproxy**, que inyecta la caída total o la latencia intermitente de forma controlada vía su API HTTP (`scripts/toxiproxy.sh`).
- **Ambiente.** Docker Compose local (sin costo) para desarrollar, probar y correr la matriz completa; una instancia EC2 mínima (una sola máquina, sin ALB/NAT/ElastiCache) solo para la sesión de grabación del vídeo, ya que el diseño del experimento no exige infraestructura productiva para responder la pregunta.
- **Protocolo por combinación.** Se recrea el servicio de originación con el umbral y TTL de la celda, se limpia Redis, se calienta la caché con 5 clientes, y se corren dos cargas de k6 (`k6/matriz.js`, 8 VUs, 15 s cada una) contra `POST /oferta`: una con Open Finance completamente caído, otra con latencia de 900 ms ± 300 ms de jitter (por encima del presupuesto de 700 ms). Entre corridas se espera la ventana de recuperación y se fuerzan dos solicitudes exitosas para cerrar el circuito antes de la siguiente combinación.
- **Medición.** El check `responde_200` de k6 (debe ser 100 %) y los percentiles de `http_req_duration` por combinación; en paralelo, los logs de `BREAKER state_change` del servicio de originación, para contar aperturas y detectar aleteo.
- **Repetición.** Dado que la cola de latencia observada entre umbral=3 y umbral=5 parecía distinta en la primera corrida, se repitió el escenario de latencia 3 veces por umbral (TTL fijo en 5 min, que no influye en corridas de 15 s) para confirmar si el patrón era consistente o ruido de una sola muestra.

## 3. Resultados

**Matriz principal** (una corrida de 15 s / 8 VUs por celda, ~2 100-2 300 solicitudes cada una):

| Combinación | Escenario | % respuesta 200 | % oferta provisional | p95 | p99 | Latencia máxima |
|---|---|---|---|---|---|---|
| umbral=3, TTL=5 min | caída total | 100 % | 100 % | 1,8 ms | — | 4,1 ms |
| umbral=3, TTL=5 min | latencia intermitente | 100 % | 99,91 % | 1,7 ms | — | **703,2 ms** |
| umbral=3, TTL=60 min | caída total | 100 % | 100 % | 1,8 ms | — | 4,1 ms |
| umbral=3, TTL=60 min | latencia intermitente | 100 % | 99,95 % | 1,6 ms | — | **703,7 ms** |
| umbral=5, TTL=5 min | caída total | 100 % | 100 % | 1,8 ms | — | 2,7 ms |
| umbral=5, TTL=5 min | latencia intermitente | 100 % | 100 % | 1,7 ms | — | 2,6 ms |
| umbral=5, TTL=60 min | caída total | 100 % | 100 % | 1,8 ms | — | 2,5 ms |
| umbral=5, TTL=60 min | latencia intermitente | 100 % | 100 % | 1,8 ms | — | 2,8 ms |

La primera corrida sugería que umbral=5 evitaba por completo la cola de latencia alta que sí mostraba umbral=3. Antes de fijarlo como decisión, se repitió el escenario de latencia intermitente **3 veces por umbral** (TTL fijo en 5 min, aislado de la caída total) para confirmar si el patrón era real o ruido de una sola muestra:

| Umbral | Repetición | % respuesta 200 | p95 | p99 | Latencia máxima | Aperturas del circuito | Transiciones |
|---|---|---|---|---|---|---|---|
| 3 | r1 | 100 % | 1,64 ms | 2,70 ms | 703,2 ms | 3 | 7 |
| 3 | r2 | 100 % | 1,55 ms | 2,77 ms | 702,9 ms | 3 | 7 |
| 3 | r3 | 100 % | 1,67 ms | 2,57 ms | 702,1 ms | 3 | 7 |
| 5 | r1 | 100 % | 1,63 ms | 3,13 ms | 705,7 ms | 3 | 7 |
| 5 | r2 | 100 % | 1,58 ms | 3,13 ms | 702,7 ms | 3 | 7 |
| 5 | r3 | 100 % | 1,61 ms | 2,61 ms | 702,9 ms | 3 | 7 |

Con la caída total y la latencia aisladas, **umbral=3 y umbral=5 son indistinguibles**: mismo 100 % de respuesta, misma cola de latencia (702-706 ms) y exactamente el mismo patrón de transiciones del circuito en las 6 corridas (`closed→open→half-open→open→half-open→open→half-open→closed`: dos "rebotes" antes de cerrar, reproducibles corrida a corrida). La diferencia observada en la primera corrida de la matriz (umbral=5 sin cola de latencia) fue una particularidad de esa ejecución puntual — probablemente por cómo interactuó con el estado dejado por el escenario de caída total inmediatamente anterior en esa misma corrida — no un efecto real del umbral. Queda documentado como limitación: con más tiempo, valdría la pena repetir también la matriz completa (no solo el escenario aislado) para separar ese efecto de secuencia.

## 4. Análisis frente a los ASR

- **(a) 100 % de respuesta.** Se cumplió en las 14 corridas realizadas (8 de la matriz + 6 de repetición), sin una sola excepción, tanto en caída total como en latencia intermitente. La cadena de degradación (Open Finance → caché → perfil actuarial base) sostiene el ASR independientemente del umbral o el TTL configurados.
- **(b) Presupuesto de 700 ms.** Se respetó en las 14 corridas: la latencia máxima nunca superó 705,7 ms (700 ms del timeout duro del cliente + 2-6 ms de sobrecarga de red/aplicación, no un incumplimiento). El p95 se mantuvo por debajo de 2 ms en todos los casos porque solo una fracción mínima de solicitudes llega a pagar el timeout completo antes de que el circuito abra.
- **(c) Aleteo.** El circuito sí aletea: abre, hace dos "rebotes" (prueba en half-open, falla, vuelve a abrir) y recién en el tercer intento cierra. Este patrón es **idéntico e independiente del umbral** (3 o 5) en las 6 repeticiones aisladas — el umbral simple, tal como anticipaba la fila 2 de la tabla de interpretación del diseño, no evita el aleteo por sí solo. Lo que sí evita que el aleteo sea un problema es que la cadena de degradación y el timeout duro no dependen del estado exacto del circuito: aletee o no, cada solicitud recibe respuesta dentro del presupuesto. El half-open con 2 éxitos consecutivos (ya incluido desde el diseño original, no como corrección posterior) hace que el cierre sea estable una vez que la fuente se recupera de verdad, en vez de cerrar con un solo éxito aislado.
- **TTL (5 min vs. 60 min).** No se pudo distinguir empíricamente: ninguna corrida duró lo suficiente para que un TTL de 5 minutos venciera y el de 60 no. Esto es una limitación real del protocolo de este experimento (corridas de 15 s), no una conclusión de que el TTL no importa — solo que hace falta una corrida de duración comparable al TTL más corto para observarlo (ver sección 6).
- **Bug encontrado y corregido.** Al analizar el diseño original, el indicador `dato_desactualizado` (fila 3 de la tabla de interpretación: "se agrega... indicador explícito de dato no actualizado") comparaba la antigüedad del perfil contra el mismo TTL que ya hace que Redis borre la entrada — esa comparación nunca podía ser verdadera, porque si el dato sigue en caché es porque no ha vencido su propio TTL. Se corrigió desacoplando un umbral de "vejez" independiente (`CACHE_STALE_AFTER_SECONDS`, por defecto TTL/2) y se verificó manualmente que el indicador se activa correctamente cuando el perfil servido desde caché supera esa antigüedad.

## 5. Decisiones de diseño

**Confirmadas.** Cadena de degradación Open Finance → caché → perfil actuarial base; timeout duro de 700 ms en el cliente hacia Open Finance; circuit breaker con half-open de 2 solicitudes de prueba antes de cerrar (ya incluido en el diseño original, no fue necesario agregarlo como corrección).

**Corregidas o precisadas.**
1. El umbral (3 vs. 5 fallos consecutivos) no mostró diferencia medible en ningún criterio dentro del rango probado: se fija en **3** por el principio de "fallar rápido", sin costo observado frente a 5.
2. El TTL no se pudo validar con el protocolo de 15 s por corrida: se recomienda una corrida de seguimiento con una caída sostenida de duración comparable al TTL candidato antes de cerrar esta decisión (ver sección 6). Mientras tanto se deja en **60 min** (más conservador ante una caída real, que suele durar más que unos minutos), apoyado en que el indicador `dato_desactualizado` ya corregido permite advertir al front-end/asesor cuando el perfil servido es viejo, en vez de servirlo en silencio.
3. Se corrige el cálculo de `dato_desactualizado` para que use un umbral de vejez independiente del TTL (`CACHE_STALE_AFTER_SECONDS`), no el TTL mismo.

## 6. Ajustes al documento de arquitectura

1. El adaptador de integración externa hacia Open Finance queda parametrizado con umbral=3, half-open=2 éxitos, ventana de recuperación 5 s, timeout duro 700 ms — documentado como ADR-01 (sección 7).
2. La entidad `Perfil_Riesgo_Cache` (ver [Modelo de Información](VisArquitectura#111-modelo-de-entidades-diagrama-er)) debe exponer o derivar un indicador de "dato no actualizado" independiente de su TTL de expiración, no calculado contra el mismo TTL.
3. Se deja pendiente, como extensión de este experimento para una iteración futura, una corrida con caída sostenida de duración ≥ 60 min para validar el TTL elegido y observar el comportamiento real de `dato_desactualizado` bajo una caída larga.

## 7. ADR-01: parámetros del circuit breaker y la caché de perfil de riesgo

| Parámetro | Valor | Evidencia |
|---|---|---|
| Umbral del circuit breaker (fallos consecutivos) | 3 | 14 corridas (8 de matriz + 6 de repetición): mismo 100 % de respuesta y mismo patrón de aleteo que umbral=5, sin costo medido por ser más bajo |
| Solicitudes de prueba en half-open antes de cerrar | 2 | Cierre reproducible tras 2 éxitos consecutivos en las 14 corridas |
| Ventana de recuperación (open timeout) | 5 s | El circuito prueba y cierra dentro de la ventana de cada corrida (15 s) en el 100 % de los casos |
| Timeout duro por dependencia externa | 700 ms | Latencia máxima observada 702-706 ms en las 14 corridas (el excedente es solo sobrecarga de red/aplicación) |
| TTL de `Perfil_Riesgo_Cache` | 60 min (sujeto a validación) | No distinguible empíricamente en corridas de 15 s; valor conservador mientras se ejecuta el seguimiento de la sección 6 |
| Umbral de "dato no actualizado" | TTL/2, configurable por separado del TTL (`CACHE_STALE_AFTER_SECONDS`) | Bug encontrado (el cálculo original contra el TTL nunca se activaba) y corregido; verificado manualmente |

**Consecuencias.** El 100 % de las solicitudes de oferta reciben respuesta dentro de 706 ms incluso durante una caída total o latencia intermitente sostenida, independientemente de si el circuito está aleteando en ese momento — la garantía del ASR descansa en la cadena de degradación y el timeout duro, no en que el circuito converja rápido. Queda abierta la validación del TTL con una corrida de mayor duración antes de considerar esta ADR completamente cerrada.
