**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 2, semana 2** (26 oct – 1 nov 2026) · **Cierre del Sprint 2** · Corte de datos: domingo 1 nov 2026, 15:00 (GMT-5).

Aquí está la evidencia del cierre del Sprint 2. Tiene lo mismo que la [semana anterior](Sprint-2-Evidencias-Semana-3) (DevOps, burndown, velocidad, valor y tablero) y suma lo que se pide al cerrar un sprint: release burndown, cobertura, retrospectiva y demo del producto. Cada cifra trae un enlace para comprobarla en GitHub. Los puntos y el valor de negocio salen del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

## El sprint en cifras

| | Planeado | Logrado |
|---|---|---|
| Puntos terminados en la semana | 31 (lo que quedó de la semana 1) | **31**: las 6 historias pendientes |
| Puntos terminados en el sprint | 73 | **73**: las 16 historias |
| Valor de negocio del sprint (el proyecto vale 100) | 37,7 | **37,7**. El proyecto acumula **80,0** |
| Puntos pendientes del proyecto | 72 (Sprint 3) | **72** |
| PRs integrados en la semana | — | **27**, más 3 PRs de release abiertos a `main` |
| Pruebas automáticas en verde | — | **4 995**: 2 908 en backend, 1 455 + 150 en web y 482 en móvil |
| Cobertura | ≥ 70 % | **88,2 %** backend · **97,8 %** web · **80,9 %** móvil |

Una historia está terminada cuando todos sus cambios (backend, portal o app) están integrados en `develop` y pasaron las verificaciones automáticas, como dice el [AGENTS.md](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/AGENTS.md).

| Criterio de la entrega | Sección |
|---|---|
| Integración y despliegue continuo | 1.1 |
| Sprint Backlog y asignación por integrante | 1.2 |
| Commits y pull requests | 1.3 |
| Flujo de trabajo y versionamiento | 1.4 |
| Ejecución de pruebas y cobertura | 1.5 y 2.5 |
| Revisión por pares y revisión automática | 1.6 y 1.7 |
| Burndown, velocity, value chart y release burndown | 2 |
| Tablero del proyecto | 3 |
| Retrospectiva | 4 |
| Demo y video | 5 |

---

## 1. Ambiente de trabajo DevOps

### 1.1 Integración y despliegue continuo

Todas las ejecuciones de integración continua sobre `develop` de esta semana terminaron en verde en los tres repositorios.

| Repositorio | Qué verifica cada cambio | Última ejecución sobre `develop` |
|---|---|---|
| Backend | Estilo y errores frecuentes (golangci-lint), compilación y 2 908 pruebas con cobertura por módulo | [✅ 1-nov, 14:41](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/41342983359) · 12 de 12 en verde en la semana |
| Portal web | ESLint, compilación, 1 455 pruebas unitarias y 150 recorridos de usuario en navegador con verificación de accesibilidad | [✅ 1-nov, 12:42](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/41332881345) · 5 de 5 en verde |
| App móvil | Android Lint, compilación y 482 pruebas, con compuerta de cobertura de 70 % | [✅ 1-nov, 14:41](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/41342972407) · 10 de 10 en verde, y deja el APK de cada ejecución como artefacto |

**Despliegue.** El flujo no cambió desde la semana 1. Cuando el código llega a `main`, el backend se despliega solo en staging, el portal se publica en CloudFront y la app genera su APK. Por eso el cierre del sprint queda en los tres PRs de release de la sección 1.4: al integrarlos sale todo el Sprint 2 a staging.

### 1.2 Sprint Backlog y asignación por integrante

Las 16 historias del sprint quedaron terminadas. Las 10 de la semana 1 están en la [página anterior](Sprint-2-Evidencias-Semana-3#12-sprint-backlog-y-asignación-por-integrante), así que aquí van las 6 que se cerraron esta semana:

| # | Historia | Puntos | Valor | Responsable | Terminada | Evidencia (PRs) |
|---|---|---|---|---|---|---|
| 17 | HU-W4.2-01 · Listado de consentimientos para cumplimiento | 3 | 1,7 | Nicolás Jaramillo | 31-oct | [backend #245](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/245) · [portal #51](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/51) |
| 20 | HU-W2.2-01 · Prioridad automática del siniestro (triage) | 8 | 4,4 | Cristhian Contreras | 31-oct | [backend #241](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/241) · [portal #49](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/49) |
| 21 | HU-W2.2-03 · Evaluación, aprobación y pago del siniestro | 5 | 2,8 | Carlos Ríos | 31-oct | [backend #237](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/237), [#242](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/242) y [#243](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/243) · [portal #50](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/50) |
| 26 | HU-M1.2-01 · Pólizas consultables sin conexión | 5 | 2,8 | Maycol Avendaño | 1-nov | [backend #247](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/247) · [app #42](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/42) |
| 25 | HU-W3.1-01 · Credenciales para un socio nuevo | 5 | 2,8 | Maycol Avendaño | 1-nov | [backend #249](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/249) · [portal #52](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/52) |
| 24 | HU-M3.1-01 · Notificación del pago automático del seguro | 5 | 2,8 | Maycol Avendaño | 1-nov | [backend #248](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/248) · [app #43](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/43) |

**Cómo cerró cada integrante.** Todos terminaron lo que tenían asignado.

| Integrante | Puntos asignados | Semana 1 | Semana 2 | Total |
|---|---|---|---|---|
| Nicolás Jaramillo | 13 | 10 | 3 | **13** ✅ |
| Cristhian Contreras | 16 | 8 | 8 | **16** ✅ |
| Carlos Ríos | 13 | 8 | 5 | **13** ✅ |
| Maycol Avendaño | 15, más los *pipelines* | 0 | 15 | **15** ✅ |
| Leonel Parrales | 16 | 16 | 0 | **16** ✅ |
| **Total** | **73** | **42** | **31** | **73** |

En la segunda semana, Leonel no tenía historias pendientes y se dedicó a revisar e integrar PRs de los compañeros (8 de los 24 de esta semana, sección 1.6) y a preparar el cierre.

**Trabajo sin puntos de la semana.** Hubo cambios que completaron historias ya terminadas o que eran ajustes del Sprint 1:

| Cambio | Responsable | Evidencia |
|---|---|---|
| Soportes de la radicación web en S3 con URL firmada y rutas de siniestros abiertas al portal (completa HU-W2.1-01) | Cristhian Contreras | backend [#239](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/239) · portal [#48](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/48) |
| Publicar en el gateway las rutas de evidencia y revocación de consentimientos para el portal de cumplimiento (HU-W4.2-02) | Cristhian Contreras | backend [#240](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/240) |
| Monto estimado en la radicación desde el móvil (HU-M2.2-01, lo necesita el triage) | Carlos Ríos | backend [#244](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/244) · app [#41](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/41) |
| Registro con verificación de identidad: lectura, verificación, nitidez e idioma (cierre de HU-M1.1-01) | Carlos Ríos | backend [#238](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/238) · app [#36](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/36) y [#38](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/38) |
| Idioma de la app en hojas y diálogos, y pruebas de interfaz de la evidencia y del asistente | Carlos Ríos | app [#39](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/39) y [#40](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/40) |
| Detalle del rechazo y medio de pago completo en E4 (HU-W1.3-02) | Carlos Ríos | portal [#46](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/46), integrado el 25-oct después del corte de la semana 1 |

### 1.3 Commits y pull requests

Esta semana se integraron **27 PRs**. Ninguno entró con verificaciones fallidas. Cada número abre la lista en GitHub:

| Integrante | Backend | Portal web | App móvil | Total |
|---|---|---|---|---|
| Carlos Ríos | [5][c-b] | [1][c-w] | [6][c-m] | **12** |
| Maycol Avendaño | [3][m-b] | [1][m-w] | [2][m-m] | **6** |
| Cristhian Contreras | [3][cr-b] | [2][cr-w] | 0 | **5** |
| Nicolás Jaramillo | [1][n-b] | [1][n-w] | 0 | **2** |
| Dependabot | 0 | 0 | 2 | **2** |
| Leonel Parrales | 0 | 0 | 0 | **0** (revisó 8) |
| **Total** | **12** | **5** | **10** | **27** |

En todo el sprint fueron **67 PRs**: 40 en la semana 1 y 27 en la semana 2.

**Títulos.** 23 de los 27 siguen Conventional Commits con el código de la historia, frente a 28 de 40 en la semana 1. Los cuatro que no lo cumplen son [#238](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/238) (quedó con el nombre de la rama), [#248](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/248) y [app #43](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/43) («se implementa hu-m3.1-01») y [app #37](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/37). Como el título se vuelve el *commit* en `develop`, el *squash* deja ese nombre en el historial. Por eso aparece en la retrospectiva.

### 1.4 Flujo de trabajo y versionamiento

Seguimos con **GitFlow**: rama de la historia → PR con *squash* a `develop` → PR de release con *merge commit* a `main`.

**Ramas de la semana.** De los 27 PRs, 19 salieron de `feature/` con el código de la historia (6 sin la descripción corta, como `feature/HU-M1.2-01`), 1 de `chore/`, 4 de `fix/` o `test/` y 2 de Dependabot. Solo uno salió de una rama fuera de la convención: `CarlosARios-patch-1`, creada desde el editor web de GitHub. Los 27 se integraron con *squash*.

**Historias en dos repositorios.** Las 6 usaron la misma rama en los dos repositorios. En 5, el backend entró primero y el portal o la app después, en el mismo día: por ejemplo, HU-W4.2-01 a las 19:43 y a las 19:48 del 31-oct. En HU-M3.1-01 los dos PRs entraron con segundos de diferencia y la app quedó primero.

**Release del Sprint 2.** El 1-nov se abrió un PR de release en cada repositorio. Primero se incorporó `main` en la rama de release, así que no hay conflictos y el contenido es idéntico al de `develop`. Se integran con *merge commit*, como el de la 1.0.0 ([#211](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/211)):

| Repositorio | PR | Versión | Qué pasa al integrarlo |
|---|---|---|---|
| Backend | [#250](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/250) | **2.0.0** (52 commits) | Despliegue automático en staging |
| Portal web | [#53](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/53) | **2.0.0** (primera entrega en `main`) | Publicación en staging con CloudFront |
| App móvil | [#44](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/44) | **0.2.0** (la 0.1.0 fue la del Sprint 1) | Genera el APK; con el tag `v0.2.0` queda como versión |

### 1.5 Ejecución de pruebas

| Repositorio | Pruebas | Cobertura | Semana 1 del sprint | Cierre del Sprint 1 | Evidencia |
|---|---|---|---|---|---|
| Backend | 2 908 sin fallos (8 omitidas a propósito) | 88,2 % de sentencias | 2 406 · 89,8 % | 93,0 % | [Ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/41342983359), artefacto `cobertura-y-tests` |
| Portal web | 1 455 unitarias y 150 recorridos completos, sin fallos | 97,8 % de líneas | 1 117 y 112 · 97,4 % | 603 y 74 · 96,9 % | [Ejecución](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/41332881345), artefactos `cobertura-unitarias` y `reporte-playwright` |
| App móvil | 482 sin fallos | 80,9 % de líneas | 369 · 78,0 % | 84 · 80,3 % | [Ejecución](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/41342972407), artefactos `pruebas-unitarias` y `cobertura-unitarias` |

En una semana se sumaron 991 pruebas. Las historias nuevas vinieron con sus propias pruebas:

- el triage, con pruebas de integración, de contrato y de punta a punta (HU-W2.2-01);
- la evaluación y el pago del siniestro, con su excepción de pago y el reintento (HU-W2.2-03);
- la billetera sin conexión, con pruebas de la base local, la migración y la sincronización en segundo plano (HU-M1.2-01).

**Revisión nocturna.** Sigue en rojo en web y en móvil, igual que en la semana 1:

- **Web:** falla la auditoría de dependencias (`npm audit`). Los recorridos de usuario y las unitarias de la corrida nocturna pasan. Las actualizaciones que lo arreglan son PRs de Dependabot que siguen abiertos ([#39](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/39), [#40](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/40) y [#47](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/47), entre otros) ([corrida del 1-nov](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/41312168481)).
- **App:** fallan las pruebas de interfaz en el emulador de Android ([corrida del 1-nov](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/41301551018)).

Ninguna de las dos bloquea los PRs. Quedan como acción para el Sprint 3.

### 1.6 Revisión por pares

**24 de los 27 PRs los integró una persona distinta al autor**, entre ellos los 13 PRs que cerraron las 6 historias. Los 3 restantes ([app #36](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/36), [#37](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/37) y [#40](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/40)) son pruebas y configuración de la app.

| Integrante | PRs de otros que revisó e integró |
|---|---|
| Cristhian Contreras | 9: backend [#237](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/237), [#238](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/238), [#242](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/242), [#243](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/243) y [#244](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/244) · portal [#50](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/50) · app [#38](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/38), [#39](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/39) y [#41](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/41) |
| Leonel Parrales | 8: backend [#245](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/245), [#247](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/247), [#248](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/248) y [#249](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/249) · portal [#51](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/51) y [#52](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/52) · app [#42](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/42) y [#43](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/43) |
| Carlos Ríos | 7: backend [#239](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/239), [#240](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/240) y [#241](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/241) · portal [#48](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/48) y [#49](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/49) · app [#34](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/34) y [#35](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/35) (Dependabot) |

**La aprobación formal sigue siendo el punto débil.** 9 de los 27 PRs tienen *Approve* registrado en GitHub (33 %). De los 13 que cerraron historias, solo 3 lo tienen: backend [#242](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/242) y [#243](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/243) y portal [#50](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/50). Los demás se revisaron, pero solo queda registrado quién los integró. Para el Sprint 3 la aprobación se vuelve obligatoria en las reglas de las ramas (sección 4).

### 1.7 Revisión automática de código

| Herramienta | Resultado de la semana |
|---|---|
| golangci-lint (backend) | 0 hallazgos en las 12 ejecuciones |
| ESLint (portal) | Todos los archivos pasan |
| Android Lint (app) | Reporte `reporte-lint` publicado en cada ejecución |
| axe-core (portal) | Los 150 recorridos verifican accesibilidad sin violaciones |
| Dependabot | Actualizó okhttp y gradle en la app ([#34](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/34) y [#35](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/35)). En la app su límite se puso en 0 PRs abiertos ([#37](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/37)), así que dejó de proponer cambios; en web hay 9 propuestas abiertas |
| Reporte de pruebas (backend) | Publica en cada PR el resultado de cada una de las 2 908 pruebas |

---

## 2. Evidencias de avance

Las gráficas usan los puntos de cada historia (campo *Estimate* del tablero) y el día en que entró el último PR de cada una, en hora de Colombia.

### 2.1 Burndown del sprint

La serie 1 es la línea **ideal**: baja parejo de 73 a 0 en los 14 días. La serie 2 es la **real**.

```mermaid
xychart-beta
    title "Sprint 2 · Burndown (puntos pendientes)"
    x-axis ["Inicio", "19-oct", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31", "1-nov"]
    y-axis "Puntos de historia" 0 --> 80
    line [73, 67.8, 62.6, 57.4, 52.1, 46.9, 41.7, 36.5, 31.3, 26.1, 20.9, 15.6, 10.4, 5.2, 0]
    line [73, 73, 73, 73, 73, 73, 73, 31, 31, 31, 31, 31, 31, 15, 0]
```

| Día | Inicio | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ideal | 73 | 67,8 | 62,6 | 57,4 | 52,1 | 46,9 | 41,7 | 36,5 | 31,3 | 26,1 | 20,9 | 15,6 | 10,4 | 5,2 | 0 |
| Real | 73 | 73 | 73 | 73 | 73 | 73 | 73 | 31 | 31 | 31 | 31 | 31 | 31 | **15** | **0** |

**Qué muestra.** El sprint terminó en 0, en la fecha prevista. La curva tiene forma de escalera: tres caídas, el 25-oct (42 puntos), el 31-oct (16) y el 1-nov (15). Entre el 26 y el 30 no se cerró ninguna historia. Sí hubo trabajo en esos días (Carlos integró los ajustes de la app el 28 y los *stubs* de pagos el 30), pero una historia solo cuenta cuando entra su último PR. La concentración bajó con respecto a la semana 1: ningún día de esta semana pasó del 22 % del sprint, pero fueron cinco días seguidos sin cerrar historias. La retrospectiva lo retoma.

### 2.2 Velocity

Barras = puntos terminados · línea = puntos planeados.

```mermaid
xychart-beta
    title "Velocidad por semana"
    x-axis ["S1 · sem 1", "S1 · sem 2", "S2 · sem 1", "S2 · sem 2"]
    y-axis "Puntos de historia" 0 --> 45
    bar [42, 34, 42, 31]
    line [38, 38, 36.5, 36.5]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Sprint 1 · semana 1 | 38 | 42 | 111 % |
| Sprint 1 · semana 2 | 38 | 34 | 89 % |
| Sprint 2 · semana 1 | 36,5 | 42 | 115 % |
| Sprint 2 · semana 2 | 36,5 | 31 | 85 % |
| **Sprint 2** | **73** | **73** | **100 %** |

**Qué muestra.** Pasó lo mismo que en el Sprint 1: la primera semana se adelanta y la segunda cierra lo que falta. Los dos sprints cerraron al 100 %. La velocidad promedio es de **37,3 puntos por semana** (149 en 4 semanas). El Sprint 3 tiene 72 puntos en 3 semanas, es decir 24 por semana, menos de lo que el equipo viene haciendo. Ese margen se puede usar para estabilizar, preparar la demo final y cerrar la deuda de pruebas nocturnas.

### 2.3 Value chart

Serie 1 = valor **planeado** (37,7 del sprint repartido en 14 días) · serie 2 = valor **entregado**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 2"
    x-axis ["Inicio", "19-oct", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31", "1-nov"]
    y-axis "Valor (de 100)" 0 --> 40
    line [0, 2.7, 5.4, 8.1, 10.8, 13.5, 16.2, 18.9, 21.5, 24.2, 26.9, 29.6, 32.3, 35.0, 37.7]
    line [0, 0, 0, 0, 0, 0, 0, 20.4, 20.4, 20.4, 20.4, 20.4, 20.4, 29.3, 37.7]
```

| Día | Historias terminadas | Valor |
|---|---|---|
| 25-oct | Las 10 de la semana 1 | 20,4 |
| 31-oct | HU-W2.2-01 (*Must* de 8 puntos, 4,4) · HU-W2.2-03 (*Must* de 5, 2,8) · HU-W4.2-01 (*Must* de 3, 1,7) | +8,9 |
| 1-nov | HU-M1.2-01, HU-W3.1-01 y HU-M3.1-01 (*Must* de 5, 3 × 2,8) | +8,4 |
| **Sprint 2** | **16 historias** | **37,7** |

Valor acumulado del proyecto (serie 1 = planeado · serie 2 = real):

```mermaid
xychart-beta
    title "Valor de negocio acumulado del proyecto"
    x-axis ["Inicio", "Semana 1", "Semana 2", "Semana 3", "Semana 4"]
    y-axis "Valor (de 100)" 0 --> 100
    line [0, 21.2, 42.3, 61.2, 80.0]
    line [0, 23.2, 42.3, 62.7, 80.0]
```

**Qué muestra.** El proyecto lleva **80 de 100** puntos de valor. Las **27 historias *Must* del alcance ya están todas terminadas**. Lo que queda (20,0) son las 21 historias *Should* del Sprint 3.

### 2.4 Release burndown

Puntos que le faltan al proyecto al cerrar cada sprint. El alcance comprometido son 221 puntos y no cambió desde el [plan](Plan-de-trabajo-por-sprints). La serie 1 es lo **planeado** en el plan (76 + 73 + 72) y la serie 2 lo **real**. El Sprint 3 todavía es una proyección.

```mermaid
xychart-beta
    title "Release burndown por sprint (puntos pendientes)"
    x-axis ["Inicio", "Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 145, 72, 0]
    line [221, 145, 72, 0]
```

| Sprint | Inicio | Sprint 1 | Sprint 2 | Sprint 3 |
|---|---|---|---|---|
| Planeado | 221 | 145 | 72 | 0 |
| Real | 221 | **145** | **72** | *0 (proyección)* |
| Historias terminadas | — | 14 | 16 | *21 por hacer* |

Vista semanal, para ver el ritmo dentro de los sprints (serie 1 = ideal · serie 2 = real hasta la semana 4 y después la proyección con 37,3 puntos por semana):

```mermaid
xychart-beta
    title "Release burndown por semana (puntos pendientes)"
    x-axis ["Inicio", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 189.4, 157.9, 126.3, 94.7, 63.1, 31.6, 0]
    line [221, 179, 145, 103, 72, 34.7, 0, 0]
```

**Qué muestra.** Las dos líneas por sprint coinciden: los sprints 1 y 2 cerraron exactamente lo comprometido. En la vista semanal, el proyecto está 22,7 puntos por debajo de la línea ideal (72 contra 94,7). Si el ritmo se mantiene, el alcance se termina en la semana 6, una antes de lo previsto.

### 2.5 Cobertura de código

Meta del proyecto: **≥ 70 %**. Las cifras salen de los artefactos del CI de cada repositorio: backend con `go test -coverprofile` (sentencias), web con Vitest (`lcov`, líneas) y móvil con Kover (líneas).

```mermaid
xychart-beta
    title "Cobertura en develop (%)"
    x-axis ["Cierre Sprint 1", "Semana 3", "Cierre Sprint 2"]
    y-axis "Cobertura (%)" 60 --> 100
    line [70, 70, 70]
    line [93.0, 89.8, 88.2]
    line [96.9, 97.4, 97.8]
    line [80.3, 78.0, 80.9]
```

Series: 1 = umbral de 70 % · 2 = backend · 3 = web · 4 = móvil.

| Componente | Cobertura al cierre del Sprint 2 | Comentario |
|---|---|---|
| Backend · `origination` | 89,9 % | El servicio más grande (5 365 sentencias) |
| Backend · `audit` | 89,1 % | |
| Backend · `claims` | 83,5 % | Arrancó en este sprint y ya tiene radicación, triage, evaluación y pago |
| Backend · `partners` | 82,2 % | Nuevo en este sprint |
| Backend · `notifications` | 80,1 % | Nuevo en este sprint |
| Backend · `pkg` | 96,7 % | Librerías compartidas |
| **Backend · total** | **88,2 %** | 12 684 sentencias, casi tres veces las 4 255 del Sprint 1 |
| Web | **97,8 %** de líneas (8 699 de 8 898) | 90,7 % de ramas · 96,7 % de funciones |
| Móvil | **80,9 %** de líneas (2 814 de 3 479) | 60,1 % de ramas · 82,5 % de instrucciones |

**Qué muestra.** Los tres repositorios superan el 70 %. En el backend, la cobertura bajó 4,8 puntos desde el Sprint 1, pero el código medido se triplicó y los tres servicios que antes estaban vacíos (`claims`, `partners` y `notifications`) ya pasan del 80 %. El móvil recuperó la cobertura de líneas (de 78,0 % a 80,9 %), pero las ramas siguen en 60,1 %, por debajo de la meta de 70 % que se fijó en la retrospectiva del Sprint 1.

---

## 3. Tablero del proyecto

El sprint se gestionó en el [Product Backlog](https://github.com/users/leonelparrales22/projects/3), con las vistas *Backlog*, *Team items* e *Insights*. Cada tarjeta lleva sprint, puntos, prioridad y responsable.

**1. Estado del Sprint 2 al cierre**

```mermaid
pie showData
    title Tarjetas del Sprint 2 por columna
    "Done" : 18
```

Son las 16 historias más las dos tarjetas de ajustes del Sprint 1 ([#219](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/219) y [#220](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/220), sin puntos). Las 18 *issues* quedaron cerradas. No hay tarjetas del Sprint 1 abiertas y las del Sprint 3 siguen en *Backlog*.

**2. Tarjetas que pasaron a *Done* esta semana**

| Tarjeta | Historia | Responsable | PRs |
|---|---|---|---|
| [#96](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/96) | HU-W4.2-01 · Listado de consentimientos | Nicolás | backend [#245](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/245) · portal [#51](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/51) |
| [#83](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/83) | HU-W2.2-01 · Prioridad automática | Cristhian | backend [#241](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/241) · portal [#49](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/49) |
| [#85](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/85) | HU-W2.2-03 · Evaluación y pago | Carlos | backend [#242](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/242) y [#243](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/243) · portal [#50](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/50) |
| [#100](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/100) | HU-M1.2-01 · Pólizas sin conexión | Maycol | backend [#247](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/247) · app [#42](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/42) |
| [#89](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/89) | HU-W3.1-01 · Credenciales de socios | Maycol | backend [#249](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/249) · portal [#52](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/52) |
| [#110](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/110) | HU-M3.1-01 · Notificación del pago | Maycol | backend [#248](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/248) · app [#43](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/43) |

**3. Tarjetas y PRs no se sincronizan solos.** Al cierre se revisó a mano que cada tarjeta en *Done* tuviera sus PRs integrados. El backend [#246](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/246) (HU-M1.2-01) se cerró sin integrar porque estaba duplicado; el que entró fue el #247.

---

## 4. Retrospectiva del Sprint 2

Cada integrante dejó sus notas. Aquí van consolidadas en una sola respuesta del equipo, y al final, lo que dijo cada uno.

### 4.1 ¿Qué salió bien?

- **Cerramos todo lo comprometido.** 73 de 73 puntos y 16 de 16 historias, igual que en el Sprint 1. Con eso quedan terminadas las 27 historias *Must* del proyecto.
- **El DevOps maduró.** El backend se despliega solo en staging desde `main`, con credenciales temporales de AWS y sin contraseñas guardadas en GitHub. El portal se publica en cada entrega. El CI del backend muestra la cobertura por módulo, detecta errores de concurrencia y cancela la ejecución anterior cuando se sube una versión nueva del PR.
- **Reutilizamos en vez de duplicar.** La revocación de consentimientos que Nicolás hizo para la app es la misma que usa el portal de cumplimiento (backend [#230](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/230)). Hay una sola regla de negocio para los dos canales.
- **Pagamos la deuda del Sprint 1.** La bandeja y las aceptaciones ya se guardan en PostgreSQL, el registro del asegurado funciona contra AWS y el rechazo del cobro muestra su motivo.
- **Las historias llegaron completas y probadas.** Cada historia entró con backend y cliente juntos, y ningún PR entró en rojo. Las pruebas pasaron de 4 004 a 4 995 en una semana, y la cobertura está por encima de 80 % en los tres repositorios.
- **Mejor forma en los PRs.** Usamos la plantilla de PR con la historia, las pantallas del prototipo, las decisiones y la guía de revisión. Los títulos fuera de Conventional Commits bajaron de 12 de 40 a 4 de 27.

### 4.2 ¿Qué no salió bien?

- **El cierre se amontonó otra vez.** El 25-oct se cerró el 58 % del sprint y después pasaron cinco días (26 al 30) sin cerrar ninguna historia. Las seis historias que faltaban, entre ellas la más grande (el triage, de 8 puntos), entraron el 31-oct y el 1-nov.
- **El trabajo técnico sin puntos empujó las historias.** Maycol pasó la primera semana en los *pipelines*, que no tienen puntos, y sus 15 puntos se fueron a la última semana. Los *pipelines* fueron inestables al comienzo: hicieron falta varios PRs de ajuste (#226, #228, #229 y #233) y hubo una ejecución en rojo en `develop`.
- **Dependencias entre repositorios.** El portal de siniestros y el de cumplimiento se bloquearon esperando rutas e infraestructura del backend (#239 y #240). El triage, además, necesitaba el monto estimado del móvil (#244).
- **Retrabajo por la persistencia.** Como el Sprint 1 no guardaba la bandeja ni las aceptaciones en base de datos, hubo que hacer varios *fix*, y el registro con verificación de identidad necesitó más ajustes (#238).
- **La aprobación formal no se registra.** Solo el 33 % de los PRs de la semana tiene *Approve* en GitHub, aunque casi todos los revisó otra persona.
- **La revisión nocturna sigue en rojo** en web (dependencias vulnerables) y en móvil (pruebas en emulador). En la app, Dependabot quedó silenciado con un límite de 0 PRs abiertos (#37), así que no avisa de las actualizaciones de seguridad.
- **Cobertura de ramas de la app**: 60,1 %, por debajo de la meta de 70 %.

### 4.3 ¿Cómo mejoramos en el Sprint 3?

| Acción | Responsable | Métrica de éxito | Cuándo |
|---|---|---|---|
| Asignar al inicio las historias grandes (8 puntos: HU-W2.3-01 y HU-M2.2-02) y dejar margen a quien tome trabajo técnico sin puntos | Todo el equipo | Las dos historias de 8 puntos terminadas antes del cierre de la semana 6 | Lunes 2-nov |
| Acordar el contrato OpenAPI de cada historia el primer día, para que backend, portal y app avancen en paralelo | Cada responsable de historia | Ninguna historia del portal o de la app espera más de un día una ruta del backend | Todo el sprint |
| Cerrar historias durante toda la semana | Todo el equipo | Nunca más de 2 días seguidos sin cerrar una historia y ningún día con más del 30 % del sprint | Se mide cada domingo |
| Probar los cambios de CD en una rama aparte antes de la ventana de entrega | Maycol | Ninguna ejecución en rojo en `develop` por cambios de *pipeline* | Todo el sprint |
| Volver obligatoria la aprobación y validar en CI el título del PR (Conventional Commits con el ID de la historia) | Nicolás | 100 % de los PRs de historias con *Approve* y título válido | Semana 5 |
| Atender las actualizaciones de seguridad: integrar los PRs de Dependabot de la web y quitar el límite de 0 en la app | Carlos y Nicolás | Revisión nocturna de la web en verde | Semana 5 |
| Subir la cobertura de ramas de la app y arreglar las pruebas en emulador | Carlos y Maycol | Ramas > 70 % y prueba nocturna de interfaz en verde | Cierre del Sprint 3 |
| Preparar con tiempo los entregables de cierre y la demo en vivo | Leonel y Carlos | Página de evidencias y guion de demo listos el viernes antes de cada cierre | Semanas 7 y 8 |

### 4.4 ¿Cumplimos lo que acordamos al cerrar el Sprint 1?

| Acción del Sprint 1 | Meta | Resultado del Sprint 2 |
|---|---|---|
| Asignar las historias al inicio del sprint | Todas con responsable el primer día | **Cumplida**: las 16 tuvieron responsable desde el 19-oct |
| Que otra persona apruebe antes de integrar | 100 % de los PRs de historias | **Parcial**: otra persona integró el 100 % de los PRs de historias, pero la aprobación formal quedó registrada solo en 6 de 20 (semana 1) y 3 de 13 (semana 2) |
| Repartir el cierre de historias en el sprint | Ningún día con más del 30 % | **No cumplida**: el 25-oct se cerró el 58 % y hubo cinco días seguidos sin cierres |
| Mantener la cobertura del móvil | Líneas > 80 % y ramas > 70 % | **Parcial**: líneas en 80,9 % ✅, ramas en 60,1 % ❌ |
| Publicar las métricas desde el primer PR | Cobertura del backend visible en cada ejecución | **Cumplida** desde [#225](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/225) |

### 4.5 Notas de cada integrante

| Integrante | Salió bien | Costó más | Propone |
|---|---|---|---|
| **Maycol Avendaño** · CI/CD | Despliegue automático del backend a staging sin contraseñas guardadas; CI con cobertura por módulo y concurrencia | La primera semana se fue en *pipelines* sin puntos; ajustes y una ejecución en rojo; Dependabot de la app silenciado | Probar el CD en una rama aparte; revisar la política de Dependabot |
| **Leonel Parrales** · alcance y datos | La semana 1 superó lo planeado (42 contra 36,5) y cerró sus 16 puntos; deuda del Sprint 1 pagada | Retrabajo por la persistencia que faltaba y ajustes del registro KYC; tablero y PRs que no se sincronizan solos | Asignar las historias grandes la primera semana; preparar antes los entregables de cierre |
| **Cristhian Contreras** · backend e integración | Revocación reutilizada entre portal y app; historias completas y sin PRs en rojo | El triage, de 8 puntos, pasó a la segunda semana; bloqueos por rutas e infraestructura del backend | Contratos OpenAPI acordados al inicio; mantener la cobertura sobre 70 % |
| **Nicolás Jaramillo** · consentimientos y PRs | Su revocación en la app se adoptó en el portal; plantilla de PR completa | Su historia quedó para la segunda semana; títulos de PR sin la convención | Validar los títulos en CI; repartir pronto las historias móviles complejas |
| **Carlos Ríos** · siniestros, calidad y demo | Portal publicado en cada entrega; más de 4 000 pruebas en verde desde la semana 1 | Su historia quedó para la segunda semana; contratos y rutas del backend que llegaron tarde | Validar los contratos temprano; preparar con tiempo la demo y la retrospectiva |

---

## 5. Demo y video

**Video del cierre del sprint:** [Sprint 2 · Cierre](PEGAR-AQUÍ-EL-ENLACE-DEL-VIDEO)

El video sigue el orden de esta página y termina con el producto funcionando. Muestra en el portal las historias del Sprint 2 y en la app sus capacidades móviles.

**Demo en vivo con el tutor.** Seguimos estos recorridos, uno por historia del sprint, con un usuario de prueba de cada rol:

| Rol | Recorrido | Historias |
|---|---|---|
| Asegurado | Mis pólizas → renovar → confirmación; radicar un siniestro con soportes → ver su prioridad | HU-W1.5-02 · HU-W2.1-01 · HU-W2.2-01 |
| Asesor | Formalizar una compra con la llamada grabada | HU-W1.1-03 |
| Operaciones | Monitoreo de emisiones y reintento de una excepción; cola de siniestros → evaluar → aprobar → pagado | HU-W1.3-04 · HU-W2.2-03 |
| Cumplimiento | Registro de auditoría de una póliza; listado de consentimientos → detalle → revocar | HU-W4.1-01 · HU-W4.2-01 · HU-W4.2-02 |
| Socio / administración | Socios → aprobar uno → secreto mostrado una sola vez → rotar | HU-W3.1-01 |
| App móvil | Consentimientos y revocación; foto del siniestro con ubicación; asistente de radicación; billetera sin conexión; notificación del pago | HU-M1.3-01 · HU-M1.3-02 · HU-M2.1-01 · HU-M2.2-01 · HU-M1.2-01 · HU-M3.1-01 |

[c-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[c-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[c-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[m-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[m-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[m-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[cr-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[cr-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[n-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
[n-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-10-26T00%3A00%3A00-05%3A00..2026-11-01T23%3A59%3A59-05%3A00
