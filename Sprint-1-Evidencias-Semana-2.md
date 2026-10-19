**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 1, semana 2** (12 – 18 oct 2026) · Cierre del Sprint 1 · Corte de datos: domingo 18 oct 2026, 21:30 (GMT-5).

Fuentes: [Product Backlog](https://github.com/users/leonelparrales22/projects/3) (campos `Sprint` y `Estimate`), [Gestión del Proyecto](https://github.com/users/leonelparrales22/projects/5), las fechas de *merge* de los pull requests y los artefactos de cobertura de las corridas de GitHub Actions de los tres repositorios. Puntos de historia y valor de negocio según el [plan de trabajo por sprints](Plan-de-trabajo-por-sprints). Semana 1: [evidencias de la semana 1](Sprint-1-Evidencias-Semana-1).

| Indicador | Planeado semana 2 | Real semana 2 | Acumulado Sprint 1 |
|---|---|---|---|
| Puntos de historia terminados | 38 SP | **34 SP** (8 ítems) | **76 / 76 SP** (14 ítems) |
| Valor de negocio entregado (de 100) | 21,1 | **19,1** | **42,3 / 42,3** |
| SP restantes del alcance comprometido (221) | — | **145 SP** | 34,4 % del alcance entregado |

Un ítem cuenta como terminado cuando su PR está integrado en `develop` con el pipeline en verde (*Definition of Done* del [AGENTS.md](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/AGENTS.md)). Cuando una historia tiene PRs en varios repositorios, la fecha es la del último PR que completa el flujo.

---

## 1. Ítems terminados en la semana 2

Los 6 ítems de la semana 1 no se repiten aquí (ver la [semana 1](Sprint-1-Evidencias-Semana-1)). En la semana 2 se terminaron los 8 ítems restantes del sprint:

| # | ID | Historia | SP | Valor | Responsable | Terminado | Evidencia |
|---|---|---|---|---|---|---|---|
| 1 | HU-W1.1-01 | Cotización asistida por asesor | 5 | 2,8 | Leonel Parrales | 16-oct | [backend #193](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/193) · [web #15](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/15) · ajuste visual [web #29](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/29) |
| 2 | HU-W1.3-03 | Documento contractual y notificación | 3 | 1,7 | Leonel Parrales · Maycol Avendaño | 16-oct | [backend #194](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/194) · [web #16](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/16) |
| 3 | HU-M1.1-02 | Autenticación con biometría del dispositivo | 3 | 1,7 | Carlos Ríos | 17-oct | [mobile #14](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/14) · [mobile #15](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/15) |
| 4 | HA-D02 | Cobro de la prima sin pérdida ante caída de la pasarela | 5 | 2,8 | Nicolás Jaramillo | 17-oct | [backend #196](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/196) · [web #18](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/18) · despliegue en AWS [#203](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/203) |
| 5 | HU-W1.1-02 | Bandeja de solicitudes a decisión humana | 5 | 2,8 | Nicolás Jaramillo | 17-oct | [backend #197](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/197) · [web #19](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/19) |
| 6 | HU-W1.2-01 | Consentimiento en el flujo del crédito | 3 | 1,7 | Cristhian Contreras | 18-oct | [backend #200](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/200) · [web #20](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/20) |
| 7 | HU-W1.3-02 | Cobro de la prima y activación de la cobertura | 5 | 2,8 | Carlos Ríos | 18-oct | [backend #201](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/201) · [web #21](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/21) |
| 8 | HU-W1.2-03 | Oferta personalizada en el flujo de originación | 5 | 2,8 | Cristhian Contreras | 18-oct | [backend #202](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/202) · [web #28](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/28) |
| | | **Total semana 2** | **34** | **19,1** | | | |

---

## 2. Sprint burndown

SP restantes del sprint 1 al cierre de cada día. Serie 1 = **ideal** (76 → 0 en 14 días, 5,43 SP/día); serie 2 = **real**. Los días 05 a 11 de octubre son los ya publicados en la semana 1.

```mermaid
xychart-beta
    title "Sprint 1 · Burndown (SP restantes)"
    x-axis ["Inicio", "05-oct", "06-oct", "07-oct", "08-oct", "09-oct", "10-oct", "11-oct", "12-oct", "13-oct", "14-oct", "15-oct", "16-oct", "17-oct", "18-oct"]
    y-axis "Puntos de historia" 0 --> 80
    line [76, 70.6, 65.1, 59.7, 54.3, 48.9, 43.4, 38.0, 32.6, 27.1, 21.7, 16.3, 10.9, 5.4, 0]
    line [76, 76, 76, 76, 76, 76, 60, 34, 34, 34, 34, 34, 26, 13, 0]
```

| Día | Inicio | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ideal | 76 | 70,6 | 65,1 | 59,7 | 54,3 | 48,9 | 43,4 | 38,0 | 32,6 | 27,1 | 21,7 | 16,3 | 10,9 | 5,4 | 0 |
| Real | 76 | 76 | 76 | 76 | 76 | 76 | 60 | 34 | 34 | 34 | 34 | 34 | 26 | 13 | 0 |

**Lectura.** La curva real cerró el 11 de octubre por debajo de la ideal (34 contra 38), pero del 12 al 15 de octubre no se integró ninguna historia y quedó plana en 34 SP, por encima de la ideal (16,3 el 15). El 16 de octubre se integraron HU-W1.1-01 y HU-W1.3-03 (8 SP), el 17 se cerraron 13 SP y el 18, otros 13 SP, con lo que la curva llegó a 0 el último día del sprint y alcanzó la línea ideal. La entrega quedó concentrada en los últimos tres días. El riesgo que dejó la semana 1, la cadena cobro → emisión (HA-D02, HU-W1.3-02 y HU-W1.3-03), se resolvió: los tres ítems están terminados.

---

## 3. Gráfica de velocidad

SP planeados contra SP terminados por semana (línea = planeado, barras = terminado).

```mermaid
xychart-beta
    title "Velocidad · Sprint 1"
    x-axis ["Semana 1", "Semana 2"]
    y-axis "Puntos de historia" 0 --> 45
    bar [42, 34]
    line [38, 38]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Semana 1 | 38 SP | 42 SP | 111 % |
| Semana 2 | 38 SP | 34 SP | 89 % |
| **Sprint 1** | **76 SP** | **76 SP** | **100 %** |

**Lectura.** La velocidad del sprint fue de **38 SP por semana**. La semana 1 adelantó 4 SP sobre lo planeado y la semana 2 los devolvió, así que el sprint cerró exactamente en lo comprometido. Es la referencia para el sprint 2: sus 73 SP en dos semanas exigen 36,5 SP por semana, un 96 % de la velocidad observada.

---

## 4. Gráfica de valor

Valor de negocio acumulado (sobre 100 del proyecto; el sprint 1 aporta 42,3). Serie 1 = **planeado** (42,3 repartido en 14 días); serie 2 = **real**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 1"
    x-axis ["Inicio", "05-oct", "06-oct", "07-oct", "08-oct", "09-oct", "10-oct", "11-oct", "12-oct", "13-oct", "14-oct", "15-oct", "16-oct", "17-oct", "18-oct"]
    y-axis "Valor (de 100)" 0 --> 45
    line [0, 3.0, 6.0, 9.1, 12.1, 15.1, 18.1, 21.2, 24.2, 27.2, 30.2, 33.2, 36.3, 39.3, 42.3]
    line [0, 0, 0, 0, 0, 0, 8.8, 23.2, 23.2, 23.2, 23.2, 23.2, 27.7, 35.0, 42.3]
```

| Valor entregado | Semana 1 | Semana 2 | Sprint 1 |
|---|---|---|---|
| Ítems | 6 | 8 | 14 |
| Valor | 23,2 | 19,1 | **42,3 / 100** |
| Del valor del sprint | 55 % | 45 % | 100 % |

Valor por día de la semana 2: 16-oct **+4,5** (HU-W1.1-01 y HU-W1.3-03), 17-oct **+7,3** (HU-M1.1-02, HA-D02 y HU-W1.1-02) y 18-oct **+7,3** (HU-W1.2-01, HU-W1.3-02 y HU-W1.2-03).

---

## 5. Release burndown

SP restantes del alcance comprometido: las historias **Must** y **Should** de la priorización (**221 SP · 51 ítems**; las 8 Could quedan fuera). El alcance no cambió desde el [plan de trabajo](Plan-de-trabajo-por-sprints): 76 + 73 + 72 = 221 SP. Horizonte de 7 semanas (sprint 1: semanas 1–2, sprint 2: semanas 3–4, sprint 3: semanas 5–7). Serie 1 = **ideal** (221 → 0, 31,6 SP/semana); serie 2 = **real** hasta la semana 2 y **proyección** desde la semana 3 con la velocidad observada de 38 SP/semana.

```mermaid
xychart-beta
    title "Release burndown (SP restantes del alcance)"
    x-axis ["Inicio", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 189.4, 157.9, 126.3, 94.7, 63.1, 31.6, 0]
    line [221, 179, 145, 107, 69, 31, 0, 0]
```

| Semana | Inicio | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 221 | 189,4 | 157,9 | 126,3 | 94,7 | 63,1 | 31,6 | 0 |
| Real | 221 | 179 | 145 | — | — | — | — | — |
| *Proyección (38 SP/semana)* | | | | *107* | *69* | *31* | *0* | *0* |

**Lectura.** Al cierre del sprint 1 quedan **145 SP**, 12,9 SP por debajo de la línea ideal (157,9). Al ritmo de 38 SP por semana el alcance se agotaría hacia la semana 6, una semana antes del cierre previsto.

---

## 6. Cobertura de código

Cobertura de pruebas unitarias en `develop` al cierre de cada día (GMT-5), tomada de los artefactos `cobertura-unitarias` de GitHub Actions en web y móvil. En el backend el artefacto aún no se publicaba, así que la serie se reconstruyó corriendo `go test -coverprofile` sobre el último commit de `develop` de cada día. Meta del proyecto: **≥ 70 %**.

| Repositorio | Métrica | Herramienta |
|---|---|---|
| Backend (Go) | Sentencias, total de `pkg` y los cinco servicios | `go test -coverprofile` |
| Web (Angular) | Líneas, de `lcov.info` | Vitest |
| Móvil (Kotlin) | Líneas, del reporte Kover | Kover |

```mermaid
xychart-beta
    title "Cobertura en develop (%)"
    x-axis ["11-oct", "12-oct", "13-oct", "14-oct", "15-oct", "16-oct", "17-oct", "18-oct"]
    y-axis "Cobertura (%)" 60 --> 100
    line [70, 70, 70, 70, 70, 70, 70, 70]
    line [93.1, 93.1, 93.1, 93.1, 93.1, 93.3, 94.1, 93.0]
    line [98.0, 98.0, 98.0, 98.0, 98.0, 98.4, 98.7, 96.9]
    line [87.7, 87.7, 87.7, 87.7, 87.7, 82.5, 80.3, 80.3]
```

Series: 1 = umbral 70 %, 2 = backend, 3 = web, 4 = móvil. El eje empieza en 60 %.

| Día (cierre) | Backend (sentencias) | Web (líneas) | Móvil (líneas) |
|---|---|---|---|
| 10-oct | 74,2 % | 100 % (44 líneas) | sin datos (reporte vacío) |
| 11-oct | 93,1 % | 98,0 % | 87,7 % |
| 12 a 15-oct | 93,1 % | 98,0 % | 87,7 % |
| 16-oct | 93,3 % | 98,4 % | 82,5 % |
| 17-oct | 94,1 % | 98,7 % | 80,3 % |
| **18-oct (cierre)** | **93,0 %** | **96,9 %** | **80,3 %** |

Entre el 5 y el 9 de octubre no hay código que medir: el backend solo tenía el primer commit, sin archivos Go, y web y móvil tuvieron su primera corrida de CI el 10 de octubre.

### Detalle al cierre del sprint (18-oct)

| Componente | Cobertura | Detalle |
|---|---|---|
| Backend · `origination` | 93,8 % (3 064 de 3 267 sentencias) | Servicio con la mayor parte del código |
| Backend · `audit` | 84,3 % | |
| Backend · `pkg` | 98,1 % | |
| Backend · `claims`, `partners`, `notifications` | 0 % | Solo tienen su `main` de arranque (11 sentencias cada uno); aún sin historias |
| **Backend · total** | **93,0 %** (3 957 de 4 255 sentencias) | |
| Web | 96,9 % de líneas | 91,6 % de ramas · 95,7 % de funciones |
| Móvil | 80,3 % de líneas | 70,1 % de ramas · 84,7 % de instrucciones |

**Lectura.** Los tres repositorios cumplen la meta de 70 % al cierre. El punto a vigilar en el sprint 2 es el móvil: la cobertura de líneas bajó de 87,7 % a 80,3 % mientras la base medida creció de 114 a 356 líneas, y la de ramas está justo en 70,1 %. Si sigue cayendo con las historias del sprint 2 (cámara geoetiquetada, push, billetera offline), la compuerta de Kover puede empezar a fallar.

---

## 7. Retrospectiva

Retrospectiva del Sprint 1 con el formato **Estrella de mar** (*Keep doing · More of · Less of · Start · Stop*). 
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/38288fb3-95bc-4f8f-869b-2672f9b6725b" />



### 7.1 Resumen

- El sprint cerró con **76 de 76 SP** y **42,3 de 42,3** de valor, a una velocidad de 38 SP por semana.
- La entrega quedó concentrada al final: **39 de los 76 SP (51 %)** se cerraron en los dos domingos del sprint y del 12 al 15 de octubre no se integró ninguna historia.
- El hueco de proceso más claro es la revisión de PRs: solo **4 de 19** PRs de historias de la semana 2 tienen una aprobación formal de otro integrante. La cobertura cumple el 70 % en los tres repositorios, con el móvil como punto a vigilar.

### 7.2 Seguimiento de los compromisos de la semana 1

| Compromiso o riesgo de la semana 1 | Estado al cierre del sprint |
|---|---|
| Ningún PR se integra sin al menos una aprobación | **Parcial:** 4 de 19 PRs de historias de la semana 2 (backend 2 de 7, web 2 de 8, móvil 0 de 4) |
| Despliegue continuo del backend | **Hecho:** `main` se despliega a `production-demo` con aprobación manual ([#206](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/206)) |
| Despliegue continuo de la web | **Hecho, después del corte:** el PR [#30](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/30) publica el portal en `staging` con CloudFront y se integró el 18-oct a las 21:42 |
| Riesgo: la cadena cobro → emisión es secuencial (HA-D02, HU-W1.3-02 y HU-W1.3-03) | **Resuelto:** los tres ítems están terminados |

### 7.3 Acciones para el sprint 2

El sprint 2 va del 19 de octubre al 1 de noviembre. Las acciones salen de las notas del equipo en el tablero.

| Acción | Origen en el tablero | Métrica de éxito | Fecha |
|---|---|---|---|
| Reunirse el primer día hábil de la semana para asignar historias y actividades | Start | El 100 % de las historias de la semana tiene responsable ese día | Lunes 19 y lunes 26 de octubre |
| Exigir la aprobación de otro integrante antes de integrar un PR, apoyada en revisión con IA | Start · Less of | El 100 % de los PRs de historias con al menos una aprobación (semana 2 del sprint 1: 21 %) | Desde el 19 de octubre; se mide al cierre de cada semana |
| Repartir el cierre de historias a lo largo del sprint | Stop · Less of | Ningún día concentra más del 30 % de los SP del sprint y no hay más de 2 días seguidos sin integrar una historia (sprint 1: 34 % en un solo domingo y 4 días seguidos sin integrar) | Se mide al cierre de cada semana |
| Mantener la cobertura del móvil | More of | Líneas por encima de 80 % y ramas por encima de 70 % (hoy 80,3 % y 70,1 %) | Al cierre del sprint 2 |
| Usar la misma versión del linter en local y en el CI | Start | `make lint` local sin avisos con la versión del CI (`golangci-lint` v2.1.6) y la versión indicada en el README del backend | Hasta el 25 de octubre |

### 7.4 Lecciones técnicas

- **Publicar las métricas desde el primer PR.** El backend no publicaba su cobertura y hubo que reconstruirla corriendo las pruebas sobre el último commit de cada día. Con el PR [#208](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/208) ya la publica como web y móvil.
- **Fijar las versiones de las herramientas.** Con una versión del linter más nueva que la del CI aparecieron 5 avisos de `gosec` que el CI no reporta, y con la versión del CI pero otra versión de Go el análisis falló. Lo que cuenta es el resultado con las versiones del CI.
- **Acordar una métrica de cobertura común.** El backend mide sentencias y la web y el móvil miden líneas, así que las cifras no son directamente comparables.
