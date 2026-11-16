**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 3, semana 2** (9 – 15 nov 2026) · Corte de datos: domingo 15 nov 2026, 21:30 (GMT-5).

Aquí está lo que hicimos en la segunda semana del Sprint 3, que va del 2 al 22 de noviembre. Seguimos el orden de los criterios de la entrega, y cada cifra tiene su enlace para que se pueda comprobar en GitHub. La página anterior es la de la [semana 5](Sprint-3-Evidencias-Semana-5). Los puntos y el valor de negocio de cada historia salen del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

## La semana en cifras

| | Planeado | Logrado |
|---|---|---|
| Puntos de historia terminados | 28,5 (lo que faltaba repartido en dos semanas) | **40**: 12 historias |
| Puntos pendientes para la semana 7 | 28,5 | **17**: 5 historias |
| Valor de negocio entregado (el proyecto completo vale 100) | 7,9 | **11,1**; el proyecto acumula **95,4** |
| PRs integrados | — | **28**: 23 de historias |
| Pruebas automáticas en verde | — | **6 684**: 3 818 en backend, 1 953 + 215 en web y 698 en móvil |
| Cobertura | ≥ 70 % | **88,6 %** backend · **97,9 %** web · **84,0 %** móvil |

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

Los flujos de GitHub Actions siguen iguales: cada PR se revisa, se compila y se prueba, y si algo falla no entra. **La última ejecución sobre `develop` quedó en verde en los tres repositorios.**

| Repositorio | Qué se verifica en cada cambio | Ejecuciones sobre `develop` en la semana | Evidencia |
|---|---|---|---|
| Backend | Estilo y errores frecuentes (golangci-lint), compilación y 3 818 pruebas, con la cobertura por módulo en el resumen | 14: 12 en verde y 2 en rojo (ver abajo) | [Última ejecución ✅](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/43783410478) |
| Portal web | Estilo, compilación, 1 953 pruebas unitarias y 215 recorridos de usuario en el navegador con verificación de accesibilidad | 7, todas en verde | [Última ejecución ✅](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/43783475100) |
| App móvil | Estilo, compilación y 698 pruebas; falla si la cobertura baja de 70 % | 6, todas en verde | [Última ejecución ✅](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/43770907629) |

**Las dos ejecuciones en rojo del backend.**

- **10-nov.** Al entrar la edición de la radicación devuelta ([#261](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/261)) se rompió una prueba de integración del triage ([ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/42744220553)). Carlos la corrigió el 11-nov con [#262](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/262): el estado del triage ahora sale del mismo historial que lo acompaña.
- **13-nov.** Falló una prueba intermitente del PDF de originación ([ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/43519252109)). Compara dos PDF generados uno tras otro, y el PDF lleva la hora con segundos. No es de ninguna historia. Cristhian además estabilizó otras pruebas intermitentes de los *workers* de originación con [#268](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/268).

**Despliegue.** Esta semana no hubo versión nueva en `main`: las 16 historias del Sprint 3 que ya están en `develop` salen juntas en la 3.0.0, al cierre del sprint, y con ella se despliega staging. Para la demo dejamos listos los cambios de infraestructura de las historias: el secreto de Firebase para los *push* (HU-M3.3-01), la ruta del tablero de socios (HU-W3.2-01), las alarmas del SLO en CloudWatch (HU-W3.2-03) y un segundo asegurado de prueba en el pool de identidad ([#271](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/271)).

### 1.2 Sprint Backlog y asignación por integrante

**Historias terminadas esta semana**

| # | Historia | Puntos | Valor | Responsable | Terminada | Evidencia (PRs) |
|---|---|---|---|---|---|---|
| 31 | HU-W1.5-01 · Consulta de pólizas próximas a vencer | 2 | 0,6 | Nicolás Jaramillo | 9-nov | [backend #259](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/259) · [portal #61](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/61) |
| 39 | HU-W2.1-04 · Edición de la radicación devuelta | 3 | 0,8 | Carlos Ríos | 9-nov | [backend #261](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/261) · [portal #63](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/63) |
| 32 | HU-W1.5-03 · Renovación asistida con recotización | 3 | 0,8 | Nicolás Jaramillo | 10-nov | [backend #260](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/260) · [portal #62](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/62) |
| 45 | HU-M2.2-02 · Borrador local y sincronización sin conexión | 8 | 2,3 | Leonel Parrales | 11-nov | [app #48](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/48) |
| 37 | HU-W2.1-02 · Consulta de estado del siniestro | 2 | 0,6 | Carlos Ríos | 13-nov | [backend #263](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/263) · [portal #64](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/64) |
| 47 | HU-M2.4-01 · Consulta y seguimiento del siniestro en la app | 3 | 0,8 | Maycol Avendaño | 13-nov | [backend #264](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/264) · [app #49](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/49) |
| 48 | HU-M3.3-01 · Notificación por cambio de etapa | 3 | 0,8 | Maycol Avendaño | 13-nov | [backend #265](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/265) · [app #50](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/50) |
| 49 | HU-M3.2-01 · Alertas de vencimiento de póliza | 3 | 0,8 | Maycol Avendaño | 14-nov | [backend #266](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/266) · [app #51](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/51) |
| 42 | HU-M2.3-01 · Solicitud de asistencia (GPS + llamada) | 2 | 0,6 | Cristhian Contreras | 15-nov | [backend #267](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/267) · [app #52](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/52) y [#53](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/53) |
| 50 | HU-W3.2-01 · Resumen del tablero para socios | 3 | 0,8 | Maycol Avendaño | 15-nov | [backend #269](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/269) · [portal #65](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/65) |
| 51 | HU-W3.2-03 · Disponibilidad y tiempos de respuesta de la API | 5 | 1,4 | Maycol Avendaño | 15-nov | [backend #270](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/270) · [portal #66](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/66) |
| 36 | HU-W1.6-02 · Cancelación automática por impago | 3 | 0,8 | Carlos Ríos | 15-nov | [backend #272](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/272) · [portal #67](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/67) |

Cerramos cuatro frentes:
- **Posventa en el portal:** el asesor ve las pólizas por vencer, las renueva recotizando, y una póliza sin pago se cancela sola.
- **Siniestros en la app:** borrador sin conexión, línea de tiempo con la resolución automática de los paramétricos y solicitud de asistencia con la ubicación del teléfono.
- **Notificaciones:** un *push* por cada cambio de etapa del siniestro y alertas de vencimiento a 30, 15 y 5 días. Los *push* ahora salen por Firebase Cloud Messaging, así que llegan con la app cerrada.
- **Tablero del socio:** resumen de cotizaciones, pólizas y conversión, y desempeño técnico de la API medido con el SLO.

**Reparto del sprint al corte**

| Integrante | Historias | Puntos | Terminados | Pendientes |
|---|---|---|---|---|
| Carlos Ríos | HU-W2.1-03, HU-W2.2-02, HU-W2.1-04, HU-W2.1-02 y HU-W1.6-02 | 13 | **13** | — |
| Cristhian Contreras | HU-W2.3-01, HU-M2.3-01 y HU-W2.3-03 | 13 | **10** | HU-W2.3-03 (3) |
| Leonel Parrales | HA-L02, HU-M2.2-02 y HU-W2.3-02 | 13 | **10** | HU-W2.3-02 (3) |
| Maycol Avendaño | HU-M2.4-01, HU-M3.3-01, HU-M3.2-01, HU-W3.2-01 y HU-W3.2-03 | 17 | **17** | — |
| Nicolás Jaramillo | HU-W1.5-01 y HU-W1.5-03 | 5 | **5** | — |
| Sin responsable | HU-W1.4-01, HU-W1.4-02 y HU-W1.6-01 | 11 | — | 11 |
| **Total** | **21** | **72** | **55** | **17** |

**Lo que cambió en el reparto.** La semana pasada Leonel tenía 19 puntos y Maycol y Nicolás ninguno. El lunes 9 Maycol tomó las cinco historias de notificaciones y del tablero de socios que estaban a nombre de Leonel (17 puntos), y Leonel tomó el borrador sin conexión (HU-M2.2-02, la más grande del sprint). Nicolás tomó las dos de renovaciones. Así ningún integrante quedó con más de 17 puntos. **Quedan tres historias sin responsable**, todas de endosos y cancelación con reembolso (11 puntos): es lo primero del lunes 16 (sección 4).

### 1.3 Commits y pull requests

En la semana integramos **28 PRs**: 23 de historias, 2 correcciones, 2 tareas de infraestructura o pruebas y 1 del *pipeline*. Ninguno entró con verificaciones en rojo. Cada número de la tabla abre esos PRs en GitHub:

| Integrante | Backend | Portal web | App móvil | Total |
|---|---|---|---|---|
| Carlos Ríos | [4][c-b] | [3][c-w] | 0 | **7** |
| Cristhian Contreras | [2][cr-b] | 0 | [2][cr-m] | **4** |
| Leonel Parrales | 0 | 0 | [1][l-m] | **1** |
| Maycol Avendaño | [5][m-b] | [3][m-w] | [3][m-m] | **11** |
| Nicolás Jaramillo | [3][n-b] | [2][n-w] | 0 | **5** |
| **Total** | **14** | **8** | **6** | **28** |

**Títulos.** 27 de 28 siguen Conventional Commits y los de historias llevan su código, por ejemplo `feat(partners): desempeño técnico de la API de socios desde las alarmas del SLO (HU-W3.2-03)`. El único fuera de la convención es [portal #57](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/57) («Feature/test pipeline cd»), el ajuste del despliegue del portal que venía de la semana 5. La semana pasada eran 10 de 11.

**Descripciones.** Los PRs de historias usan la plantilla de cada repositorio. Dos ejemplos:

- [Backend #270 (HU-W3.2-03)](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/270): explica de dónde sale el SLO en la wiki (p95 ≤ 400 ms de HA-L01 y disponibilidad ≥ 99,9 % de RC-02), cómo las alarmas de CloudWatch producen los incidentes, las decisiones tomadas y lo que falta probar en AWS.
- [Backend #265 (HU-M3.3-01)](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/265): cuenta por qué los *push* pasan a Firebase Cloud Messaging (con la app cerrada, el aviso tardaba hasta 15 minutos) y deja la decisión para registrarla con el equipo.

### 1.4 Flujo de trabajo y versionamiento

Seguimos con **GitFlow**: cada historia en su rama, PR a `develop` y, al cerrar el sprint, PR de *release* a `main`.

**1. Ramas usadas**

| Tipo de rama | PRs | Ejemplo |
|---|---|---|
| ✅ `feature/` con el código de la historia | 23 | `feature/HU-W3.2-03` |
| ✅ `fix/` | 2 | `fix/triage-estado-coherente` |
| ✅ `chore/` | 2 | `chore/T4-second-insured-user` |
| `feature/` sin código, en una tarea de *pipeline* | 1 | `feature/test-pipeline-cd` |

**2. Historias en dos repositorios.** De las 11 historias con dos partes, **10 usan la misma rama en los dos repositorios**. La excepción es HU-M2.3-01 (`feature/HU-M2.3-01-assistance-request` en el backend y `…-solicitud-de-asistencia` en la app). En todas, las dos partes entraron el mismo día:

| Historia | Misma rama | Backend | Portal o app |
|---|---|---|---|
| HU-W1.5-01 | ✅ | [#259](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/259) · 9-nov 20:26 | portal [#61](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/61) · 22:20 |
| HU-W2.1-04 | ✅ | [#261](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/261) · 9-nov 21:39 | portal [#63](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/63) · 21:39 |
| HU-W1.5-03 | ✅ | [#260](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/260) · 9-nov 21:38 | portal [#62](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/62) · 10-nov 10:46 |
| HU-W2.1-02 | ✅ | [#263](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/263) · 13-nov 17:09 | portal [#64](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/64) · 17:09 |
| HU-M2.4-01 | ✅ | [#264](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/264) · 13-nov 17:26 | app [#49](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/49) · 20:58 |
| HU-M3.3-01 | ✅ | [#265](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/265) · 13-nov 21:00 | app [#50](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/50) · 22:06 |
| HU-M3.2-01 | ✅ | [#266](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/266) · 14-nov 17:40 | app [#51](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/51) · 10:24 (antes que el backend) |
| HU-M2.3-01 | ❌ | [#267](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/267) · 15-nov 12:42 | app [#52](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/52) · 12:42 |
| HU-W3.2-01 | ✅ | [#269](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/269) · 15-nov 13:01 | portal [#65](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/65) · 13:01 |
| HU-W3.2-03 | ✅ | [#270](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/270) · 15-nov 14:41 | portal [#66](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/66) · 14:42 |
| HU-W1.6-02 | ✅ | [#272](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/272) · 15-nov 19:57 | portal [#67](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/67) · 19:58 |

HU-M2.2-02 solo tiene parte en la app: el borrador y la cola de envío viven en el teléfono y usan la radicación que ya existía.

**3. Dependencias entre historias.** Entraron en el orden que necesitaban:

```mermaid
flowchart LR
    A["HU-W1.5-01<br/>Pólizas por vencer<br/>9-nov"] -- "es la entrada de" --> B["HU-W1.5-03<br/>Renovación asistida<br/>10-nov"]
    C["HU-W2.1-03 (semana 5)<br/>Historial de estados"] -- "alimenta" --> D["HU-W2.1-02<br/>Estado del siniestro<br/>13-nov"]
    C -- "cada cambio dispara" --> E["HU-M3.3-01<br/>Push por etapa<br/>13-nov"]
    F["HU-W2.3-01 (semana 5)<br/>Prestador más cercano"] -- "es la base de" --> G["HU-M2.3-01<br/>Solicitud de asistencia<br/>15-nov"]
    G -- "deja lista" --> H["HU-W2.3-03<br/>Atención de solicitudes<br/>(semana 7)"]
    I["HU-W3.2-01<br/>Tablero del socio<br/>15-nov"] -- "abre la sección de" --> J["HU-W3.2-03<br/>Desempeño técnico<br/>15-nov"]
```

**4. Cómo entraron a `develop`.**

| Repositorio | PRs de historias a `develop` | Condensados en un solo *commit* (*squash*) |
|---|---|---|
| Portal web | 7 | ✅ 7 |
| App móvil | 5 | ✅ 5 |
| Backend | 11 | 5. Entraron con *merge commit* [#260](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/260), [#263](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/263), [#264](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/264), [#265](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/265), [#267](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/267) y [#269](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/269) |
| **Total** | **23** | **17** |

En el backend sigue sin haber una regla que obligue el *squash*. Varios de esos PRs se actualizaron con `develop` mediante un *merge* para resolver conflictos, y al integrarlos se usó el botón por defecto. Va como acción en la sección 4.

**5. Versiones.** No cambiaron esta semana.

| Componente | Versión vigente en `main` | Próxima |
|---|---|---|
| Backend | 2.0.1 ([#254](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/254), 2-nov) | 3.0.0 al cierre del Sprint 3 |
| Portal web | 2.0.1 ([#55](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/55), 2-nov) | 3.0.0 |
| App | 0.2.1 (tag [`v0.2.1`](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/releases/tag/v0.2.1), con su APK) | 0.3.0 |

### 1.5 Ejecución de pruebas

Las pruebas corren en cada PR, como dice la [estrategia de pruebas](Estrategia-de-Pruebas-v-1.2). Así quedó la última ejecución sobre `develop`, al lado de la semana 5:

| Repositorio | Pruebas | Cobertura | Semana 5 | Evidencia |
|---|---|---|---|---|
| Backend | 3 818 (8 omitidas, ninguna fallida) | 88,6 % de sentencias | 3 153 · 88,3 % | [Ejecución sobre `develop`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/43783410478), con la tabla de cobertura por paquete |
| Portal web | 1 953 unitarias y 215 recorridos, sin fallos | 97,9 % de líneas · 90,8 % de ramas | 1 689 y 172 · 97,8 % | [Ejecución sobre `develop`](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/43783475100) |
| App móvil | 698, sin fallos | 84,0 % de líneas · 63,4 % de ramas | 520 · 82,2 % | [Ejecución sobre `develop`](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/43770907629) |

En una semana sumamos **1 150 pruebas** (de 5 534 a 6 684), y la cobertura subió en los tres repositorios.

**Qué pruebas nuevas entraron:**

- **Una prueba de integración por criterio de aceptación** en las historias del backend: renovaciones, cancelación por impago, asistencia, notificación por etapa, alertas de vencimiento y tablero del socio. Corren contra PostgreSQL real con Testcontainers.
- **Recorridos completos en contenedores** para probar las historias móviles contra el backend local: [`tests/e2e/hu-m2.3`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/tests/e2e/hu-m2.3), [`hu-m2.4`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/tests/e2e/hu-m2.4), [`hu-m3.2`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/tests/e2e/hu-m3.2) y [`hu-m3.3`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/tests/e2e/hu-m3.3). Cada uno levanta los servicios, LocalStack y un *gateway* con un solo guion.
- **5 recorridos nuevos del portal con verificación de accesibilidad:** renovación asistida, cancelación por no pago, estado del siniestro, tablero del socio y desempeño técnico de la API (este último en sus tres estados: operativo, degradado y no disponible).
- **Pruebas de interfaz de la app** para el borrador sin conexión, la línea de tiempo con resolución automática, la solicitud de asistencia, los cambios de etapa y las alertas de vencimiento, más las migraciones de la base local de la app.
- **Pruebas de Terraform** de las alarmas del SLO y de los permisos de lectura de CloudWatch: `modules/apigateway` 50/50 y `modules/platform` 61/61.

**Las revisiones nocturnas siguen en rojo.**

- **Web.** `npm audit` encuentra 18 vulnerabilidades en dependencias, 4 de ellas altas ([ejecución del 15-nov](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/43722556932)). Hay 9 PRs de Dependabot abiertos.
- **App.** Las pruebas de interfaz del CI no arrancan: el emulador de GitHub no queda en español (es-CO) y el paso se corta ([ejecución del 15-nov](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/43711763841)). En un emulador local sí pasan.

### 1.6 Revisión por pares

**Los 23 PRs de historias los revisó e integró otra persona del equipo** (la semana pasada fueron 8 de 9). El único PR que integró su autor fue la corrección [#262](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/262), para devolver `develop` a verde.

| Integrante | PRs de otros que revisó e integró |
|---|---|
| Carlos Ríos | 10: backend #260, #264, #265, #269 y #271 · portal #57 y #65 · app #48, #50 y #53 |
| Cristhian Contreras | 5: backend #270 y #272 · portal #66 y #67 · app #49 |
| Leonel Parrales | 5: backend #259 y #266 · portal #61 y #62 · app #51 |
| Maycol Avendaño | 5: backend #263, #267 y #268 · portal #64 · app #52 |
| Nicolás Jaramillo | 2: backend #261 · portal #63 |

**El *Approve* formal quedó en 5 de los 23** ([backend #270](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/270) y [#272](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/272), [portal #66](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/66) y [#67](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/67), y [app #49](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/49)), todos de Cristhian. Mejora frente a 2 de 9, pero la regla todavía no es obligatoria.

### 1.7 Revisión automática de código

| Herramienta | Qué revisa | Resultado de la semana |
|---|---|---|
| golangci-lint (backend) | Estilo, errores frecuentes y malas prácticas en Go | 0 hallazgos en todas las ejecuciones |
| ESLint (portal web) | Estilo y errores frecuentes en TypeScript | Todos los archivos pasan |
| Android Lint (app) | Problemas de código y de recursos de Android | Sin errores; reporte publicado en cada ejecución |
| Reporte de pruebas (backend) | Resultado de cada prueba en el PR | Activo en los 11 PRs de historias |
| Presupuesto de estilos (portal) | Hojas de estilo por componente de más de 4 kB | Las pantallas nuevas quedaron dentro; siguen dos advertencias viejas de siniestros |
| Dependabot (web) | Librerías con versiones nuevas o vulnerables | 9 PRs abiertos sin atender |
| Dependabot (app) | Igual | Sigue silenciado (`open-pull-requests-limit: 0`) |

---

## 2. Evidencias de avance

Las gráficas usan los puntos de cada historia y el día en que entró el último PR de cada una, en hora de Colombia.

### 2.1 Burndown del sprint

La serie 1 es la línea **ideal**: baja parejo de 72 a 0 en los 21 días del sprint (3,4 por día) y llega a 24 al final de esta semana. La serie 2 es la **real**.

```mermaid
xychart-beta
    title "Sprint 3 · Burndown semanas 1 y 2 (puntos pendientes)"
    x-axis ["Inicio", "2-nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15"]
    y-axis "Puntos de historia" 0 --> 80
    line [72, 68.6, 65.1, 61.7, 58.3, 54.9, 51.4, 48.0, 44.6, 41.1, 37.7, 34.3, 30.9, 27.4, 24.0]
    line [72, 72, 72, 72, 72, 72, 69, 57, 52, 49, 41, 41, 33, 30, 17]
```

| Día | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 48,0 | 44,6 | 41,1 | 37,7 | 34,3 | 30,9 | 27,4 | 24,0 |
| Real | 57 | 52 | 49 | 41 | 41 | 33 | 30 | **17** |

**Qué muestra.** Empezamos la semana 9 puntos por encima de lo ideal y la terminamos **7 puntos por debajo** (17 contra 24). La línea real cruzó la ideal el domingo 15, cuando entraron las cuatro últimas historias. Cerramos historias seis de los siete días; solo el jueves 12 no entró ninguna. El día con más cierres fue el domingo 15, con 13 puntos (el 18 % del sprint), por debajo del 30 % que nos pusimos como límite.

### 2.2 Velocity

Barras = puntos terminados · línea = puntos planeados.

```mermaid
xychart-beta
    title "Velocidad por semana"
    x-axis ["S1 · sem 1", "S1 · sem 2", "S2 · sem 1", "S2 · sem 2", "S3 · sem 1", "S3 · sem 2"]
    y-axis "Puntos de historia" 0 --> 45
    bar [42, 34, 42, 31, 15, 40]
    line [38, 38, 36.5, 36.5, 24, 28.5]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Sprint 1 · semana 1 | 38 | 42 | 111 % |
| Sprint 1 · semana 2 | 38 | 34 | 89 % |
| Sprint 2 · semana 1 | 36,5 | 42 | 115 % |
| Sprint 2 · semana 2 | 36,5 | 31 | 85 % |
| Sprint 3 · semana 1 | 24 | 15 | 63 % |
| **Sprint 3 · semana 2** | **28,5** | **40** | **140 %** |

**Qué muestra.** Fue nuestra segunda mejor semana: 40 puntos con los cinco integrantes cerrando historias, contra 15 la semana anterior con tres. El promedio de las seis semanas sube a 34,0. Para la semana 7 quedan 17 puntos, menos que cualquier semana anterior, y deja tiempo para la versión 3.0.0 y la demo.

### 2.3 Value chart

El Sprint 3 vale **20,0** de los 100 del proyecto. La serie 1 es el valor **planeado**, repartido parejo en los 21 días; la serie 2, el **entregado**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 3 (semanas 1 y 2)"
    x-axis ["Inicio", "2-nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15"]
    y-axis "Valor (de 20)" 0 --> 20
    line [0, 1.0, 1.9, 2.9, 3.8, 4.8, 5.7, 6.7, 7.6, 8.6, 9.5, 10.5, 11.4, 12.4, 13.3]
    line [0, 0, 0, 0, 0, 0, 0.8, 4.3, 5.7, 6.5, 8.8, 8.8, 11.0, 11.8, 15.4]
```

| Día | Historias terminadas | Valor |
|---|---|---|
| 9-nov | HU-W1.5-01 (0,6) y HU-W2.1-04 (0,8) | +1,4 |
| 10-nov | HU-W1.5-03 | +0,8 |
| 11-nov | HU-M2.2-02 | +2,3 |
| 13-nov | HU-W2.1-02 (0,6), HU-M2.4-01 (0,8) y HU-M3.3-01 (0,8) | +2,2 |
| 14-nov | HU-M3.2-01 | +0,8 |
| 15-nov | HU-M2.3-01 (0,6), HU-W3.2-01 (0,8), HU-W3.2-03 (1,4) y HU-W1.6-02 (0,8) | +3,6 |
| **Semana** | **12 historias** | **11,1** |

Valor acumulado del proyecto (serie 1 = planeado · serie 2 = real):

```mermaid
xychart-beta
    title "Valor de negocio acumulado del proyecto"
    x-axis ["Inicio", "Semana 1", "Semana 2", "Semana 3", "Semana 4", "Semana 5", "Semana 6"]
    y-axis "Valor (de 100)" 0 --> 100
    line [0, 21.2, 42.3, 61.2, 80.0, 86.7, 93.3]
    line [0, 23.2, 42.3, 62.7, 80.0, 84.3, 95.4]
```

**Qué muestra.** Vamos en **95,4 de 100**, 2,1 por encima de lo planeado; la semana pasada estábamos 2,4 por debajo. Lo que falta (4,6) está en cinco historias: endosos (HU-W1.4-01 y HU-W1.4-02), cancelación con reembolso (HU-W1.6-01) y el seguimiento y la atención de la asistencia (HU-W2.3-02 y HU-W2.3-03).

### 2.4 Release burndown (complementario)

Son 221 puntos comprometidos en siete semanas. La serie 1 es el ideal; la serie 2, lo real hasta la semana 6 y lo que falta en la 7.

```mermaid
xychart-beta
    title "Release burndown por semana (puntos pendientes)"
    x-axis ["Inicio", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 189.4, 157.9, 126.3, 94.7, 63.1, 31.6, 0]
    line [221, 179, 145, 103, 72, 57, 17, 0]
```

| Semana | Inicio | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 221 | 189,4 | 157,9 | 126,3 | 94,7 | 63,1 | 31,6 | 0 |
| Real | 221 | 179 | 145 | 103 | 72 | 57 | **17** | *0* |

Recuperamos el colchón: pasó de 6,1 a **14,6 puntos** por debajo del ideal (17 contra 31,6).

---

## 3. Tablero del proyecto

El Sprint 3 lo llevamos en el mismo [Product Backlog de GitHub Projects](https://github.com/users/leonelparrales22/projects/3), con las mismas columnas: *Backlog* → *Ready* → *In progress* → *In review* → *Done*.

**1. Estado de las 21 historias al corte**

```mermaid
pie showData
    title Historias del Sprint 3
    "Done" : 16
    "Pendientes con responsable" : 2
    "Pendientes sin responsable" : 3
```

**2. Tarjetas que pasaron a *Done* esta semana**

| Tarjeta | Historia | Responsable | PRs que la completaron |
|---|---|---|---|
| [#74](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/74) | HU-W1.5-01 · Pólizas por vencer | Nicolás | backend #259 · portal #61 |
| [#76](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/76) | HU-W1.5-03 · Renovación asistida | Nicolás | backend #260 · portal #62 |
| [#82](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/82) | HU-W2.1-04 · Edición de la radicación devuelta | Carlos | backend #261 · portal #63 |
| [#106](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/106) | HU-M2.2-02 · Borrador sin conexión | Leonel | app #48 |
| [#80](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/80) | HU-W2.1-02 · Estado del siniestro | Carlos | backend #263 · portal #64 |
| [#108](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/108) | HU-M2.4-01 · Consulta del siniestro en la app | Maycol | backend #264 · app #49 |
| [#113](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/113) | HU-M3.3-01 · Notificación por cambio de etapa | Maycol | backend #265 · app #50 |
| [#111](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/111) | HU-M3.2-01 · Alertas de vencimiento | Maycol | backend #266 · app #51 |
| [#107](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/107) | HU-M2.3-01 · Solicitud de asistencia | Cristhian | backend #267 · app #52 y #53 |
| [#91](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/91) | HU-W3.2-01 · Tablero del socio | Maycol | backend #269 · portal #65 |
| [#93](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/93) | HU-W3.2-03 · Desempeño técnico de la API | Maycol | backend #270 · portal #66 |
| [#78](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/78) | HU-W1.6-02 · Cancelación por impago | Carlos | backend #272 · portal #67 |

**3. Pendientes para la semana 7.**

| Tarjeta | Historia | Puntos | Responsable |
|---|---|---|---|
| [#88](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/88) | HU-W2.3-03 · Atención de solicitudes de asistencia entrantes | 3 | Cristhian |
| [#87](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/87) | HU-W2.3-02 · Seguimiento y cierre del caso | 3 | Leonel |
| [#71](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/71) | HU-W1.4-01 · Solicitud de modificación | 3 | Sin responsable |
| [#72](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/72) | HU-W1.4-02 · Aplicación controlada del endoso | 5 | Sin responsable |
| [#77](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/77) | HU-W1.6-01 · Cancelación con reembolso prorrateado | 3 | Sin responsable |

**4. Tarjetas y PRs.** Los 23 PRs de historias llevan el código de la historia en el título, y las 12 tarjetas se cerraron al pasar a *Done*. Dos cosas por ordenar:
- Las cinco tarjetas de Maycol (#91, #93, #108, #111 y #113) se cerraron sin responsable asignado.
- Las de renovaciones (#74 y #76) se cerraron la noche del 8-nov, un día antes de que entraran sus PRs.

---

## 4. Seguimiento de la retrospectiva y plan de la semana 7

### 4.1 ¿Cómo van las acciones de la semana 5?

| Acción acordada | Meta | Cómo va |
|---|---|---|
| Repartir el lunes 9 las 7 historias sin responsable y equilibrar la carga | Nadie sin historias y nadie con más de 17 puntos pendientes | **A medias:** se tomaron 4 de las 7 y Maycol tomó 5 historias de Leonel; los cinco integrantes cerraron historias. Quedan 3 sin responsable (11 puntos) |
| Cerrar al menos una historia cada dos días | Ningún tramo de más de 2 días sin cierres | **Cumplida:** solo el jueves 12 no hubo cierres, y ningún día pasó del 30 % del sprint |
| Aprobación obligatoria y *squash* en el backend; no integrar los propios PRs | 100 % de los PRs de historias con *Approve* y en *squash* | **A medias:** los 23 PRs de historias los integró otra persona, pero solo 5 tienen *Approve* y en el backend 6 de 11 entraron con *merge commit*. La regla del repositorio sigue sin activarse |
| Integrar los PRs de Dependabot y arreglar las pruebas de interfaz de la app | Las dos revisiones nocturnas en verde | **No cumplida:** 9 PRs de Dependabot abiertos y 4 vulnerabilidades altas; la nocturna de la app sigue fallando por el idioma del emulador |

### 4.2 Plan de la semana 7 (16 al 22 de noviembre)

Nos quedan **5 historias y 17 puntos**, y el cierre del Sprint 3.

| Prioridad | Qué | Puntos | Responsable |
|---|---|---|---|
| Asignar el lunes 16 | HU-W1.4-01 (3), HU-W1.4-02 (5) y HU-W1.6-01 (3): endosos y cancelación con reembolso | 11 | Por asignar, entre Maycol, Nicolás y Carlos, que terminaron todo lo suyo |
| Asistencia | HU-W2.3-03 (3) y HU-W2.3-02 (3) | 6 | Cristhian y Leonel |
| Versión 3.0.0 | PR de *release* de `develop` a `main` en backend y portal, y tag `v0.3.0` de la app con su APK | — | Todo el equipo |
| Staging y demo | Encender staging, aplicar la plataforma y validar las historias con sus guías de validación | — | Todo el equipo |

**Acciones de proceso para la semana 7**

1. Asignar el lunes 16 las tres historias sin responsable y dejar asignadas en el tablero las tarjetas que ya se cerraron.
2. Activar en `develop` del backend la aprobación obligatoria y el *squash* antes del PR de *release*.
3. Dejar en verde las dos revisiones nocturnas: integrar los PRs de Dependabot del portal y hacer que las pruebas de interfaz de la app no dependan del idioma del emulador.
4. Registrar en el log de decisiones las tomadas en la semana: Firebase Cloud Messaging para los *push* y las alarmas de CloudWatch como fuente del desempeño técnico del socio.

---

## 5. Video con evidencias

**Video de la semana:** https://voicethread.com/myvoice/thread/34704432
https://youtu.be/xZB_wwa6xHA

[c-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[c-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[cr-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[cr-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[l-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[m-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[m-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[m-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[n-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
[n-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-11-09T00%3A00%3A00-05%3A00..2026-11-15T23%3A59%3A59-05%3A00
