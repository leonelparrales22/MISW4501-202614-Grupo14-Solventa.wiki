**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 3, semana 1** (2 – 8 nov 2026) · Corte de datos: domingo 8 nov 2026, 21:30 (GMT-5).

Esta página reúne la evidencia de la primera semana del Sprint 3, que va del 2 al 22 de noviembre (tres semanas). Sigue el orden de los criterios de la entrega y cada cifra lleva un enlace para comprobarla en GitHub. Continúa las evidencias del Sprint 2 ([semana 3](Sprint-2-Evidencias-Semana-3) y [semana 4](Sprint-2-Evidencias-Semana-4)). Los puntos y el valor de negocio de cada historia salen del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

## La semana en cifras

| | Planeado | Logrado |
|---|---|---|
| Puntos de historia terminados | 24 (un tercio de los 72 del sprint) | **15**: 4 de las 21 historias |
| Puntos pendientes para las semanas 6 y 7 | 48 | **57**: 17 historias |
| Valor de negocio entregado (el proyecto completo vale 100) | 6,7 | **4,3**; el proyecto acumula **84,3** |
| PRs integrados | — | **11** |
| Pruebas automáticas en verde | — | **5 534**: 3 153 en backend, 1 689 + 172 en web y 520 en móvil |
| Cobertura | ≥ 70 % | **88,3 %** backend · **97,8 %** web · **82,2 %** móvil |

Una historia está terminada cuando todos sus cambios (backend, portal o app) están integrados en `develop` y pasaron las verificaciones automáticas, como dice el [AGENTS.md](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/AGENTS.md).

| Criterio de la entrega | Sección |
|---|---|
| Integración y despliegue continuo | 1.1 |
| Sprint Backlog y asignación por integrante | 1.2 |
| Commits y pull requests | 1.3 |
| Flujo de trabajo y versionamiento | 1.4 |
| Ejecución de pruebas | 1.5 |
| Revisión por pares y revisión automática (opcionales) | 1.6 y 1.7 |
| Burndown, velocity y value chart | 2 |
| Tablero del proyecto | 3 |
| Seguimiento de la retrospectiva y plan | 4 |
| Video con evidencias | 5 |

---

## 1. Ambiente de trabajo DevOps

### 1.1 Integración y despliegue continuo

Los tres repositorios mantienen los flujos de GitHub Actions del Sprint 2. Cada PR se revisa, se compila y se prueba, y no se integra si algo falla. Esta semana **todas las ejecuciones de integración continua sobre `develop` terminaron en verde**.

| Repositorio | Qué se verifica en cada cambio | Cómo se publica | Evidencia |
|---|---|---|---|
| Backend | Estilo y errores frecuentes (golangci-lint), compilación y 3 153 pruebas, con la cobertura por módulo en el resumen | Publica la imagen de cada servicio y la despliega en staging cuando el código llega a `main` | [Verificación ✅](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/42548610406) · [despliegue de la 2.0.1](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/41391655888) |
| Portal web | Estilo, compilación, 1 689 pruebas unitarias y 172 recorridos de usuario en el navegador con verificación de accesibilidad | Publica el portal en staging (CloudFront) desde `main` | [Verificación ✅](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/42548598140) |
| App móvil | Estilo, compilación y 520 pruebas; falla si la cobertura baja de 70 % | Publica el APK como versión de GitHub al marcar un tag `v*` | [Verificación ✅](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/42531014613) · [APK v0.2.1](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/releases/tag/v0.2.1) |

**Qué pasó esta semana con el despliegue.**

- **La versión 2.0.1 abrió la semana.** Es la corrección que salió del ensayo de la demo del Sprint 2. Entró a `main` en la madrugada del 2-nov ([backend #254](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/254), [portal #55](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/55) y app [v0.2.1](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/releases/tag/v0.2.1)).
- **El despliegue del backend publicó las imágenes de los 13 servicios, pero no aplicó nada.** Staging estaba apagado para ahorrar presupuesto, así que el flujo saltó el *plan* y el *apply* de Terraform con un aviso, como está diseñado. Staging se vuelve a encender para la demo del cierre.
- **El Sprint 3 todavía no tiene versión en `main`.** Las cuatro historias terminadas están en `develop` y saldrán juntas en la 3.0.0 al cierre del sprint.
- **Maycol probó un ajuste del despliegue del portal** en la rama `feature/test-pipeline-cd` ([portal #56](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/56) integrado y [#57](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/57) abierto). Esa ejecución sobre `develop` se canceló y no dejó nada en rojo.

### 1.2 Sprint Backlog y asignación por integrante

El Sprint 3 completa la posventa (renovaciones, endosos y cancelaciones), construye la asistencia de punta a punta, entrega la experiencia móvil de siniestros y suma las notificaciones y el tablero de socios. Son **21 historias *Should* y 72 puntos** en tres semanas. Es el sprint con menos puntos por semana (24, frente a 37 de los anteriores), para dejar tiempo a la integración final y a la demo.

**Historias terminadas esta semana**

| # | Historia | Puntos | Valor | Responsable | Terminada | Evidencia (PRs) |
|---|---|---|---|---|---|---|
| 38 | HU-W2.1-03 · Intervención del asesor en la aprobación de la radicación | 3 | 0,8 | Carlos Ríos | 7-nov | [backend #255](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/255) · [portal #58](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/58) |
| 41 | HU-W2.3-01 · Asignación del prestador más cercano | 8 | 2,3 | Cristhian Contreras | 8-nov | [backend #256](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/256) · [portal #59](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/59) |
| 46 | HA-L02 · Consulta ágil del estado del siniestro en la app móvil | 2 | 0,6 | Leonel Parrales | 8-nov | [backend #257](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/257) · [app #47](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/47) |
| 40 | HU-W2.2-02 · Cola de trabajo ordenada por prioridad | 2 | 0,6 | Carlos Ríos | 8-nov | [backend #258](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/258) · [portal #60](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/60) |

Las cuatro forman una cadena del núcleo de siniestros. El asesor revisa la radicación y deja el historial de estados (HU-W2.1-03). Sobre ese historial, la app muestra la línea de tiempo del caso y sigue respondiendo aunque la base de datos se ponga lenta (HA-L02). La cola ordena por prioridad los casos en evaluación (HU-W2.2-02), y el siniestro se asigna al prestador más cercano (HU-W2.3-01).

**Reparto del sprint al corte**

| Integrante | Historias asignadas | Puntos | Terminados | En curso o listas |
|---|---|---|---|---|
| Carlos Ríos | HU-W2.1-03, HU-W2.2-02, HU-W2.1-02, HU-W1.6-02 y HU-W2.1-04 | 13 | **5** | — |
| Cristhian Contreras | HU-W2.3-01, HU-M2.3-01 y HU-W2.3-03 | 13 | **8** | HU-M2.3-01 y HU-W2.3-03 (5), listas para empezar |
| Leonel Parrales | HA-L02, HU-M2.4-01, HU-M3.3-01, HU-M3.2-01, HU-W3.2-01 y HU-W3.2-03 | 19 | **2** | HU-M2.4-01 y HU-M3.3-01 (6), en curso |
| Maycol Avendaño | — | 0 | — | Ajuste del despliegue del portal (sin puntos) |
| Nicolás Jaramillo | — | 0 | — | — |
| Sin responsable | HU-W1.5-01, HU-W1.5-03, HU-W1.4-01, HU-W1.4-02, HU-W1.6-01, HU-W2.3-02 y HU-M2.2-02 | 27 | — | — |
| **Total** | **21** | **72** | **15** | |

**Lo que hay que corregir ya.** Siete historias (27 puntos) siguen sin responsable, entre ellas la más grande del sprint: el borrador local con sincronización sin conexión (HU-M2.2-02, 8 puntos). Maycol y Nicolás todavía no tienen historias del Sprint 3. La retrospectiva del Sprint 2 pedía asignar todo el primer día, así que esto es lo primero del lunes 9 (sección 4).

### 1.3 Commits y pull requests

Esta semana se integraron **11 PRs**, 9 de ellos de historias. Ninguno entró con verificaciones fallidas. Cada número abre en GitHub la lista de esos PRs:

| Integrante | Backend | Portal web | App móvil | Total |
|---|---|---|---|---|
| Carlos Ríos | [3][c-b] | [3][c-w] | 0 | **6** |
| Cristhian Contreras | [1][cr-b] | [1][cr-w] | 0 | **2** |
| Leonel Parrales | [1][l-b] | 0 | [1][l-m] | **2** |
| Maycol Avendaño | 0 | [1][m-w] | 0 | **1** |
| Nicolás Jaramillo | 0 | 0 | 0 | **0** |
| **Total** | **5** | **5** | **1** | **11** |

**Títulos.** Los 9 PRs de historias siguen Conventional Commits con el código de la historia, por ejemplo `feat(claims): asignación del prestador más cercano (HU-W2.3-01)`. Los dos de *release* usan `release: 2.0.1`. El único fuera de la convención es [portal #56](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/56) («cambio en login»). En total son **10 de 11** (en el Sprint 2 eran 23 de 27).

**Descripciones.** Los PRs de historias usan la plantilla del repositorio: historia y pantallas del prototipo, qué cambia, cómo se verificó y qué revisar. Dos ejemplos:

- [Backend #256 (HU-W2.3-01)](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/256): Cristhian suma el cálculo de distancia, la política de asignación, la semilla de prestadores y un recorrido completo en contenedores (`tests/e2e/hu-w2.3`).
- [Backend #257 (HA-L02)](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/257): explica la decisión de arquitectura (900 ms de espera a la base y, después, la última lectura guardada en Redis, aislada por usuario) y enlaza la prueba de carga con fallas inyectadas que la respalda.

### 1.4 Flujo de trabajo y versionamiento

El equipo sigue trabajando con **GitFlow**: rama de la historia → PR a `develop` → PR de *release* a `main` al cerrar el sprint.

**1. Ramas usadas**

| Tipo de rama | PRs | Ejemplo |
|---|---|---|
| ✅ `feature/` con el código de la historia | 9 | `feature/HU-W2.2-02-cola-prioridad` |
| ✅ `release/` al cerrar el Sprint 2 | 2 | `release/2.0.1` |
| `feature/` sin código, en una tarea de *pipeline* | 1 | `feature/test-pipeline-cd` |

**2. Historias en dos repositorios.** Las cuatro usan la misma rama en los dos repositorios, y en ninguna el cliente tuvo que esperar al backend: las dos partes entraron el mismo día, casi siempre con minutos de diferencia.

| Historia | Misma rama | Backend | Portal o app |
|---|---|---|---|
| HU-W2.1-03 | ✅ | [#255](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/255) · 7-nov 20:01 | portal [#58](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/58) · 20:01 |
| HU-W2.3-01 | ✅ | [#256](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/256) · 8-nov 13:20 | portal [#59](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/59) · 13:20 |
| HA-L02 | ✅ | [#257](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/257) · 8-nov 19:26 | app [#47](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/47) · 21:14 |
| HU-W2.2-02 | ✅ | [#258](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/258) · 8-nov 21:01 | portal [#60](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/60) · 21:01 |

**3. Dependencias entre historias.** Se integraron en el orden que piden:

```mermaid
flowchart LR
    A["HU-W2.1-03<br/>Revisión del asesor e historial<br/>backend PR 255 · 7-nov"] -- "su historial alimenta" --> B["HA-L02<br/>Línea de tiempo en la app<br/>backend PR 257 · 8-nov"]
    A -- "deja los casos en evaluación para" --> C["HU-W2.2-02<br/>Cola por prioridad<br/>backend PR 258 · 8-nov"]
    D["HU-W2.3-01<br/>Prestador más cercano<br/>backend PR 256 · 8-nov"] -- "es la base de" --> E["HU-M2.3-01 y HU-W2.3-03<br/>Asistencia (semana 6)"]
```

**4. Cómo entraron a `develop`.**

| Repositorio | PRs a `develop` | Condensados en un solo *commit* (*squash*) |
|---|---|---|
| Portal web | 4 | ✅ 4 |
| App móvil | 1 | ✅ 1 |
| Backend | 4 | 2. [#256](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/256) y [#257](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/257) entraron con *merge commit* |
| **Total** | **9** | **7** |

En el backend falta la regla que obliga a usar *squash*, igual que en el Sprint 2. Queda como acción en la sección 4.

**5. Versiones.**

| Componente | Versión vigente en `main` | Próxima |
|---|---|---|
| Backend | 2.0.1 ([#254](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/254), 2-nov) | 3.0.0 al cierre del Sprint 3 |
| Portal web | 2.0.1 ([#55](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/55), 2-nov) | 3.0.0 |
| App | 0.2.1 (tag [`v0.2.1`](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/releases/tag/v0.2.1), con su APK) | 0.3.0 |

### 1.5 Ejecución de pruebas

Las pruebas corren en cada PR, según la [estrategia de pruebas](Estrategia-de-Pruebas-v-1.2). Esta es la última ejecución sobre `develop`, comparada con el cierre del Sprint 2:

| Repositorio | Pruebas | Cobertura | Al cierre del Sprint 2 | Evidencia |
|---|---|---|---|---|
| Backend | 3 153 (8 omitidas, ninguna fallida) | 88,3 % de sentencias | 2 908 · 88,2 % | [Ejecución sobre `develop`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/42548610406), con la tabla de cobertura por paquete |
| Portal web | 1 689 unitarias y 172 recorridos, sin fallos | 97,8 % de líneas · 90,8 % de ramas | 1 455 y 150 · 97,8 % | [Ejecución sobre `develop`](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/42548598140) |
| App móvil | 520, sin fallos | 82,2 % de líneas · 60,6 % de ramas | 482 · 80,9 % | [Ejecución del PR #47](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/42531014613) y [de `develop`](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/42549779354) |

En una semana se sumaron **539 pruebas** (de 4 995 a 5 534). En el backend, el servicio de siniestros, que recibió las cuatro historias, subió de 83,5 % a **86,0 %** de cobertura.

**Tipos de prueba que se sumaron esta semana:**

- **Prueba de carga con fallas inyectadas (HA-L02).** [`tests/load-k6/ha-l02`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/tests/load-k6/ha-l02/README.md) levanta el servicio de siniestros real, con Toxiproxy delante de PostgreSQL y Redis como caché. k6 hace unas 1 800 lecturas por fase:

  | Fase | p95 | Responde |
  |---|---|---|
  | Normal | 6 ms | la base |
  | Base con 1,5 s de latencia | 903 ms | la caché, marcada como desactualizada |
  | Base caída | 3 ms | la caché |

  Ninguna fase tuvo errores. Además, otro asegurado nunca recibe un siniestro ajeno desde la caché.
- **Recorrido completo de la asignación de prestador (HU-W2.3-01).** [`tests/e2e/hu-w2.3`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/tests/e2e/hu-w2.3) usa contenedores para probar la asignación de punta a punta.
- **Pruebas de interfaz de las pantallas nuevas de la app (M9, M9c y M10).** Son 15 pruebas Compose sobre el emulador: lista, detalle, línea de tiempo y aviso de datos desde la caché. En el emulador local pasan las 15, y la suite completa da 154 aprobadas y 1 omitida.
- **Pruebas de integración contra PostgreSQL real** de la revisión del asesor, la cola por prioridad y la asignación (`services/claims/tests/integration`).

**Revisión nocturna: sigue en rojo, igual que en el Sprint 2.**

- **Web.** `npm audit` encuentra 4 vulnerabilidades altas en dependencias ([ejecución del 8-nov](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/42485972170)). Las actualizaciones ya están propuestas en 8 PRs de Dependabot que siguen abiertos.
- **App.** Las pruebas de interfaz no llegan a correr en el CI: el emulador de GitHub no queda en español (es-CO) y el paso se detiene ([ejecución del 8-nov](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/42475495298)). Las pruebas sí pasan en un emulador local. El arreglo es que lean los textos esperados de los recursos de la app en vez de compararlos en español, como ya hacen las de M9 y M10.

### 1.6 Revisión por pares

Otro integrante revisó e integró **8 de los 9 PRs de historias**:

| Integrante | PRs de otros que revisó e integró |
|---|---|
| Carlos Ríos | 3: backend [#256](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/256) y [#257](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/257) · portal [#59](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/59) |
| Cristhian Contreras | 2: backend [#255](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/255) · portal [#58](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/58) |
| Leonel Parrales | 2: backend [#258](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/258) · portal [#60](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/60) |

La excepción es el [PR #47 de la app (HA-L02)](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/47), que integró su propio autor, con el CI en verde. Los dos PRs de *release* y el ajuste del despliegue (#56) también los integró su autor. **La aprobación formal (*Approve*) quedó registrada solo en 2 de los 9** ([#255](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/255) y [portal #58](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/58)). Es la misma deuda del Sprint 2.

### 1.7 Revisión automática de código

| Herramienta | Qué revisa | Resultado de la semana |
|---|---|---|
| golangci-lint (backend) | Estilo, errores frecuentes y malas prácticas en Go | 0 hallazgos en todas las ejecuciones |
| ESLint (portal web) | Estilo y errores frecuentes en TypeScript | Todos los archivos pasan |
| Android Lint (app) | Problemas de código y de recursos de Android | Sin errores; reporte publicado en cada ejecución |
| Reporte de pruebas (backend) | Resultado de cada prueba en el PR | Activo en los 4 PRs de historias |
| Dependabot (web) | Librerías con versiones nuevas o vulnerables | 8 PRs abiertos sin atender |
| Dependabot (app) | Igual | Sigue silenciado (`open-pull-requests-limit: 0`) |

---

## 2. Evidencias de avance

Las gráficas usan los puntos de cada historia (campo *Estimate* del tablero) y el día en que entró el último PR de cada una, en hora de Colombia.

### 2.1 Burndown del sprint

La serie 1 es la línea **ideal**: baja parejo de 72 a 0 en los 21 días del sprint (3,4 por día) y llega a 48 al final de esta semana. La serie 2 es la **real**.

```mermaid
xychart-beta
    title "Sprint 3 · Burndown semana 1 (puntos pendientes)"
    x-axis ["Inicio", "2-nov", "3", "4", "5", "6", "7", "8"]
    y-axis "Puntos de historia" 0 --> 80
    line [72, 68.6, 65.1, 61.7, 58.3, 54.9, 51.4, 48.0]
    line [72, 72, 72, 72, 72, 72, 69, 57]
```

| Día | Inicio | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 72 | 68,6 | 65,1 | 61,7 | 58,3 | 54,9 | 51,4 | 48,0 |
| Real | 72 | 72 | 72 | 72 | 72 | 72 | 69 | **57** |

**Qué muestra.** La semana cerró con 57 puntos pendientes, 9 por encima del ideal. Del lunes 2 al viernes 6 no se cerró ninguna historia. Al comenzar la semana, el equipo terminó la versión 2.0.1 y el ensayo de la demo del Sprint 2, y las historias del Sprint 3 entraron el sábado 7 (3 puntos) y el domingo 8 (12). La concentración sí mejoró: el día con más cierres fue el 8-nov, con el 16,7 % del sprint, muy por debajo del 58 % del 25-oct.

### 2.2 Velocity

Barras = puntos terminados · línea = puntos planeados.

```mermaid
xychart-beta
    title "Velocidad por semana"
    x-axis ["S1 · sem 1", "S1 · sem 2", "S2 · sem 1", "S2 · sem 2", "S3 · sem 1"]
    y-axis "Puntos de historia" 0 --> 45
    bar [42, 34, 42, 31, 15]
    line [38, 38, 36.5, 36.5, 24]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Sprint 1 · semana 1 | 38 | 42 | 111 % |
| Sprint 1 · semana 2 | 38 | 34 | 89 % |
| Sprint 2 · semana 1 | 36,5 | 42 | 115 % |
| Sprint 2 · semana 2 | 36,5 | 31 | 85 % |
| **Sprint 3 · semana 1** | **24** | **15** | **63 %** |

**Qué muestra.** Es la semana más baja del proyecto: 15 de 24 puntos. El promedio de las cinco semanas es de 32,8 puntos. Para cerrar el sprint faltan 57 en dos semanas, 28,5 por semana. Es menos de lo que el equipo hizo en cualquier semana de los sprints 1 y 2, así que se puede cerrar, con una condición: que las 7 historias sin responsable se asignen el lunes 9, porque con solo tres integrantes trabajando el sprint no se cierra.

### 2.3 Value chart

El Sprint 3 vale **20,0** de los 100 del proyecto. Sus 21 historias son *Should* y el valor de cada una depende de su tamaño. La serie 1 es el valor **planeado**, repartido parejo en los 21 días; la serie 2, el **entregado**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 3 (semana 1)"
    x-axis ["Inicio", "2-nov", "3", "4", "5", "6", "7", "8"]
    y-axis "Valor (de 100)" 0 --> 20
    line [0, 1.0, 1.9, 2.9, 3.8, 4.8, 5.7, 6.7]
    line [0, 0, 0, 0, 0, 0, 0.8, 4.3]
```

| Día | Historias terminadas | Valor |
|---|---|---|
| 7-nov | HU-W2.1-03 (3 puntos) | 0,8 |
| 8-nov | HU-W2.3-01 (8 puntos, 2,3) · HA-L02 y HU-W2.2-02 (2 puntos, 0,6 cada una) | +3,5 |
| **Semana** | **4 historias** | **4,3** |

Valor acumulado del proyecto (serie 1 = planeado · serie 2 = real):

```mermaid
xychart-beta
    title "Valor de negocio acumulado del proyecto"
    x-axis ["Inicio", "Semana 1", "Semana 2", "Semana 3", "Semana 4", "Semana 5"]
    y-axis "Valor (de 100)" 0 --> 100
    line [0, 21.2, 42.3, 61.2, 80.0, 86.7]
    line [0, 23.2, 42.3, 62.7, 80.0, 84.3]
```

**Qué muestra.** El proyecto lleva **84,3 de 100**, 2,4 por debajo de lo planeado. La historia de 8 puntos ya entró, así que lo pendiente (15,7) está repartido en 17 historias de entre 2 y 8 puntos. La más valiosa es el borrador sin conexión (HU-M2.2-02, 2,3), que todavía no tiene responsable.

### 2.4 Release burndown (complementario)

Son 221 puntos comprometidos en siete semanas. La serie 1 es el ideal. La serie 2 es lo real hasta la semana 5 y, en las semanas 6 y 7, lo que hace falta para cerrar (28,5 por semana).

```mermaid
xychart-beta
    title "Release burndown por semana (puntos pendientes)"
    x-axis ["Inicio", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 189.4, 157.9, 126.3, 94.7, 63.1, 31.6, 0]
    line [221, 179, 145, 103, 72, 57, 28.5, 0]
```

| Semana | Inicio | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 221 | 189,4 | 157,9 | 126,3 | 94,7 | 63,1 | 31,6 | 0 |
| Real | 221 | 179 | 145 | 103 | 72 | **57** | *28,5* | *0* |

El proyecto sigue 6,1 puntos por debajo del ideal (57 contra 63,1), gracias al adelanto de los sprints 1 y 2. Pero el margen pasó de 22,7 a 6,1 en una semana.

---

## 3. Tablero del proyecto

El Sprint 3 se gestiona en el [Product Backlog de GitHub Projects](https://github.com/users/leonelparrales22/projects/3), con las mismas columnas: *Backlog* → *Ready* → *In progress* → *In review* → *Done*.

**1. Estado de las 21 historias al corte**

```mermaid
pie showData
    title Historias del Sprint 3 por columna del tablero
    "Done" : 4
    "In progress" : 2
    "Ready" : 2
    "Backlog" : 13
```

**2. Tarjetas que pasaron a *Done* esta semana**

| Tarjeta | Historia | Responsable | PRs que la completaron |
|---|---|---|---|
| [#81](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/81) | HU-W2.1-03 · Intervención del asesor | Carlos | backend [#255](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/255) · portal [#58](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/58) |
| [#86](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/86) | HU-W2.3-01 · Prestador más cercano | Cristhian | backend [#256](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/256) · portal [#59](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/59) |
| [#58](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/58) | HA-L02 · Consulta ágil del estado del siniestro | Leonel | backend [#257](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/257) · app [#47](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/47) |
| [#84](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/84) | HU-W2.2-02 · Cola por prioridad | Carlos | backend [#258](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/258) · portal [#60](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/60) |

**3. En curso.**

| Tarjeta | Historia | Responsable | Estado |
|---|---|---|---|
| [#108](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/108) | HU-M2.4-01 · Consulta y seguimiento del siniestro en la app | Leonel | *In progress*. Las pantallas M9 y M10 ya entraron con HA-L02 (app #47); falta cerrar los criterios propios de la historia |
| [#113](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/113) | HU-M3.3-01 · Notificación por cambio de etapa | Leonel | *In progress* |
| [#107](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/107) y [#88](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/88) | HU-M2.3-01 y HU-W2.3-03 · Asistencia | Cristhian | *Ready*, desbloqueadas por HU-W2.3-01 |

**4. Tarjetas y PRs.** Los 9 PRs de historias llevan el código de la historia en el título. Al pasar a *Done*, las tarjetas #81, #84, #86 y #58 quedaron cerradas.

---

## 4. Seguimiento de la retrospectiva y plan de las semanas 6 y 7

### 4.1 ¿Cómo van las acciones del Sprint 2?

| Acción acordada | Meta | Cómo va |
|---|---|---|
| Asignar al inicio las historias grandes (HU-W2.3-01 y HU-M2.2-02) | Las dos terminadas antes del cierre de la semana 6 | **A medias:** HU-W2.3-01 quedó terminada el 8-nov. HU-M2.2-02 sigue sin responsable |
| Acordar el contrato de la API el primer día | Ningún cliente espera más de un día al backend | **Cumplida:** en las cuatro historias, backend y cliente entraron el mismo día, cada una con su contrato en `docs/contratos` |
| Cerrar historias durante toda la semana | Nunca más de 2 días seguidos sin cierres y ningún día con más del 30 % | **A medias:** ningún día pasó del 16,7 %, pero hubo 5 días seguidos sin cierres (2 al 6 de noviembre) |
| Probar los cambios de CD en una rama aparte | Ninguna ejecución en rojo en `develop` por el *pipeline* | **Cumplida:** el ajuste del portal se probó en `feature/test-pipeline-cd` y `develop` siguió en verde |
| Aprobación obligatoria y validación del título en CI | 100 % de los PRs de historias con *Approve* | **No cumplida:** 2 de 9 con *Approve*; la regla todavía no está activa |
| Atender las actualizaciones de seguridad | Revisión nocturna de la web en verde | **No cumplida:** 8 PRs de Dependabot abiertos, 4 vulnerabilidades altas, Dependabot de la app en 0 |
| Subir la cobertura de ramas de la app y arreglar las pruebas en emulador | Ramas > 70 % y nocturna en verde | **En curso:** ramas de 60,1 % a 60,6 %; las pruebas nuevas ya no dependen del idioma, pero la nocturna sigue en rojo |
| Preparar con tiempo los entregables de cierre y la demo | Evidencias y guion listos el viernes antes del cierre | Es para las semanas 7 y 8 |

### 4.2 Plan de las semanas 6 y 7 (9 al 22 de noviembre)

Quedan **17 historias y 57 puntos**, 28,5 por semana.

| Prioridad | Historias | Puntos | Responsable |
|---|---|---|---|
| Asignar el lunes 9 | HU-M2.2-02 (8), HU-W1.4-02 (5), HU-W1.5-01 (2), HU-W1.5-03 (3), HU-W1.4-01 (3), HU-W1.6-01 (3) y HU-W2.3-02 (3) | 27 | Por asignar, empezando por Maycol y Nicolás |
| Asistencia, desbloqueada por HU-W2.3-01 | HU-M2.3-01 (2) y HU-W2.3-03 (3) | 5 | Cristhian |
| Siniestros en la app y notificaciones | HU-M2.4-01 (3), HU-M3.3-01 (3) y HU-M3.2-01 (3) | 9 | Leonel |
| Tablero de socios | HU-W3.2-01 (3) y HU-W3.2-03 (5) | 8 | Leonel |
| Posventa y siniestros web | HU-W2.1-02 (2), HU-W1.6-02 (3) y HU-W2.1-04 (3) | 8 | Carlos |

**Acciones de proceso para la semana 6**

1. Asignar las 7 historias sin responsable el lunes 9 y equilibrar la carga: hoy Leonel tiene 17 puntos pendientes y Maycol y Nicolás ninguno.
2. Cerrar al menos una historia cada dos días, para no repetir el arranque plano de esta semana.
3. Activar en `develop` del backend la aprobación obligatoria y el *squash*, y no integrar los PRs propios.
4. Integrar los PRs de Dependabot del portal y adaptar al idioma las pruebas de interfaz de la app, para que las dos revisiones nocturnas vuelvan a verde.

---

## 5. Video con evidencias

**Video de la semana:** [Sprint 3 · Semana 1](PEGAR-AQUÍ-EL-ENLACE-DEL-VIDEO)

El video recorre esta página en el mismo orden y muestra la demo de HA-L02 (la consulta del siniestro que sigue respondiendo con la base lenta o caída).

[c-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
[c-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
[cr-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
[cr-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
[l-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
[l-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
[m-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-11-02T00%3A00%3A00-05%3A00..2026-11-08T23%3A59%3A59-05%3A00
