**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 3, semana 3** (16 – 22 nov 2026) · **Cierre del Sprint 3** · Corte de datos: domingo 22 nov 2026, 19:00 (GMT-5).

Esta es la evidencia del cierre del Sprint 3, el último sprint de construcción. Tiene lo mismo que la [semana 6](Sprint-3-Evidencias-Semana-6): DevOps, burndown, velocidad, valor y tablero. Además suma lo que se pide al cerrar un sprint: release burndown, cobertura, retrospectiva y demo. Cada cifra trae su enlace para comprobarla en GitHub. Los puntos y el valor de negocio salen del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

## El sprint en cifras

| | Planeado | Logrado |
|---|---|---|
| Puntos terminados en la semana | 17 (lo que quedó de la semana 6) | **17**: las 5 historias pendientes |
| Puntos terminados en el sprint | 72 | **72**: las 21 historias |
| Valor de negocio del sprint (el proyecto vale 100) | 20,0 | **20,0**. El proyecto llega a **100** |
| Puntos pendientes del proyecto | 0 | **0**: 221 de 221 en los tres sprints |
| PRs integrados en la semana | — | **13**, más 3 PRs de release abiertos a `main` |
| Pruebas automáticas en verde | — | **7 520**: 4 205 en backend, 2 360 + 257 en web y 698 en móvil |
| Cobertura | ≥ 70 % | **89,0 %** backend · **97,7 %** web · **84,0 %** móvil |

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
| Documentación del producto final | 6 |

---

## 1. Ambiente de trabajo DevOps

### 1.1 Integración y despliegue continuo

La última ejecución sobre `develop` quedó en verde en los tres repositorios.

| Repositorio | Qué verifica cada cambio | Ejecuciones sobre `develop` en la semana | Última ejecución |
|---|---|---|---|
| Backend | Estilo (golangci-lint), compilación y 4 205 pruebas, con la cobertura por módulo en el resumen | 8: 7 en verde y 1 en rojo (ver abajo) | [✅ 22-nov, 17:39](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/45078983409) |
| Portal web | Estilo, compilación, 2 360 pruebas unitarias y 257 recorridos en el navegador con verificación de accesibilidad | 7: 6 en verde y 1 en rojo (ver abajo) | [✅ 22-nov, 17:56](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/45080514918) |
| App móvil | Estilo, compilación y 698 pruebas; falla si la cobertura baja de 70 % | Ninguna: la app no cambió esta semana | [✅ 15-nov](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/43770907629) |

**Las dos ejecuciones en rojo.**

- **Backend, 22-nov 13:58.** Al entrar la cancelación con reembolso ([#279](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/279)) falló una prueba de integración de la cola por prioridad (HU-W2.2-02) ([ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/45058031722)). La prueba es intermitente: la siguiente ejecución, con el mismo código más [#278](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/278), pasó completa.
- **Web, 21-nov 19:12.** Tres pruebas de la bandeja de asistencias (HU-W2.3-03) comparaban la hora de un evento con datos fechados el 21-nov. Cuando el reloj de GitHub pasó al 22, la pantalla mostró «21/11, 16:16» en lugar de «16:16» y las pruebas fallaron ([ejecución](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/44965531356)). Se corrigieron fijando el reloj de esas pruebas en [portal #73](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/73), y desde entonces `develop` volvió a verde.

**Despliegue.** El CD del backend y el del portal se corrieron a pedido el 21 y el 22-nov, y los dos terminaron en verde. Staging estaba apagado, así que el paso `Terraform apply` se omitió y no cambió la infraestructura. El Sprint 3 llega a staging con la versión 3.0.0 de la sección 1.4.

### 1.2 Sprint Backlog y asignación por integrante

Las 21 historias del sprint quedaron terminadas. Las 16 de las semanas 5 y 6 están en sus páginas ([semana 5](Sprint-3-Evidencias-Semana-5) y [semana 6](Sprint-3-Evidencias-Semana-6#12-sprint-backlog-y-asignación-por-integrante)). Aquí van las 5 que se cerraron esta semana:

| Historia | Puntos | Valor | Responsable | Terminada | Evidencia (PRs) |
|---|---|---|---|---|---|
| HU-W1.4-01 · Solicitud de modificación por el asegurado | 3 | 0,8 | Nicolás Jaramillo | 18-nov | [backend #273](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/273) · [portal #68](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/68) |
| HU-W1.4-02 · Aplicación controlada del endoso | 5 | 1,4 | Nicolás Jaramillo | 18-nov | [backend #274](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/274) · [portal #69](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/69) |
| HU-W2.3-03 · Atención de solicitudes de asistencia entrantes | 3 | 0,8 | Cristhian Contreras | 21-nov | [backend #276](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/276) · [portal #70](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/70) |
| HU-W1.6-01 · Cancelación con reembolso prorrateado | 3 | 0,8 | Nicolás Jaramillo | 22-nov | [backend #279](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/279) · [portal #73](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/73) |
| HU-W2.3-02 · Seguimiento y cierre del caso | 3 | 0,8 | Leonel Parrales | 22-nov | [backend #278](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/278) · [portal #72](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/72) |

Con estas cinco se completan dos frentes del portal:

- **Posventa:** el asegurado pide una modificación de su póliza, el analista aplica el endoso de forma controlada y el asegurado puede cancelar con reembolso proporcional al tiempo no usado.
- **Asistencia en sitio:** el analista atiende la solicitud que llega desde la app, despacha un prestador, registra cada avance de la intervención y cierra el caso. El cierre libera al prestador para otro caso.

**Cómo cerró cada integrante.** Todos terminaron lo que tenían asignado.

| Integrante | Historias | Puntos | Semana 5 | Semana 6 | Semana 7 | Total |
|---|---|---|---|---|---|---|
| Carlos Ríos | HU-W2.1-03, HU-W2.2-02, HU-W2.1-04, HU-W2.1-02 y HU-W1.6-02 | 13 | 5 | 8 | 0 | **13** ✅ |
| Cristhian Contreras | HU-W2.3-01, HU-M2.3-01 y HU-W2.3-03 | 13 | 8 | 2 | 3 | **13** ✅ |
| Leonel Parrales | HA-L02, HU-M2.2-02 y HU-W2.3-02 | 13 | 2 | 8 | 3 | **13** ✅ |
| Maycol Avendaño | HU-M2.4-01, HU-M3.3-01, HU-M3.2-01, HU-W3.2-01 y HU-W3.2-03 | 17 | 0 | 17 | 0 | **17** ✅ |
| Nicolás Jaramillo | HU-W1.5-01, HU-W1.5-03, HU-W1.4-01, HU-W1.4-02 y HU-W1.6-01 | 16 | 0 | 5 | 11 | **16** ✅ |
| **Total** | **21** | **72** | **15** | **40** | **17** | **72** |

Lo que acordamos al cerrar la semana 6 se cumplió: el lunes 16 Nicolás tomó las tres historias sin responsable (11 puntos) y las cerró el 18 y el 22.

**Trabajo sin puntos de la semana.**

| Cambio | Responsable | Evidencia |
|---|---|---|
| Reloj de las cuotas en production-demo, para mostrar la cancelación por impago en la sustentación (HU-W1.6-02) | Carlos Ríos | backend [#275](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/275) |
| Corrección del consumo de CPU de ese reloj: calcula los meses sin recorrerlos | Carlos Ríos | backend [#277](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/277) |
| Ajuste de la revisión del asesor (S8): estado de la póliza en verde y decisiones al final (HU-W2.1-03) | Carlos Ríos | portal [#71](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/71) |

### 1.3 Commits y pull requests

Esta semana se integraron **13 PRs**: 10 de historias, 2 correcciones y 1 de infraestructura. Cada número abre la lista en GitHub:

| Integrante | Backend | Portal web | App móvil | Total |
|---|---|---|---|---|
| Nicolás Jaramillo | [3][n-b] | [3][n-w] | 0 | **6** |
| Carlos Ríos | [2][c-b] | [1][c-w] | 0 | **3** |
| Cristhian Contreras | [1][cr-b] | [1][cr-w] | 0 | **2** |
| Leonel Parrales | [1][l-b] | [1][l-w] | 0 | **2** |
| Maycol Avendaño | 0 | 0 | 0 | **0** |
| **Total** | **7** | **6** | **0** | **13** |

En todo el sprint fueron **52 PRs**: 11 en la semana 5, 28 en la 6 y 13 en la 7.

**Títulos.** Los 13 siguen Conventional Commits y los de historias llevan su código, por ejemplo `feat(claims): atención de solicitudes de asistencia entrantes (HU-W2.3-03)`. Es la primera semana sin excepciones: en la semana 6 fueron 27 de 28.

### 1.4 Flujo de trabajo y versionamiento

Seguimos con **GitFlow**: rama de la historia → PR con *squash* a `develop` → PR de release con *merge commit* a `main`.

**1. Ramas.** 10 PRs salieron de `feature/` con el código de la historia, 2 de `fix/` y 1 de `chore/`. Las cinco historias usaron **la misma rama en el backend y en el portal**, por ejemplo `feature/HU-W1.6-01-prorated-refund-cancellation`.

**2. Las dos partes de cada historia entraron el mismo día.**

| Historia | Backend | Portal |
|---|---|---|
| HU-W1.4-01 | [#273](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/273) · 18-nov 13:16 | [#68](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/68) · 13:16 |
| HU-W1.4-02 | [#274](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/274) · 18-nov 18:19 | [#69](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/69) · 18:20 |
| HU-W2.3-03 | [#276](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/276) · 21-nov 13:11 | [#70](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/70) · 14:16 |
| HU-W1.6-01 | [#279](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/279) · 22-nov 13:58 | [#73](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/73) · 13:57 |
| HU-W2.3-02 | [#278](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/278) · 22-nov 17:39 | [#72](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/72) · 17:56 |

**3. Cómo entraron a `develop`.** En el portal, los 6 PRs entraron con *squash*. En el backend entraron así 4 de 7; los otros 3 (#273, #274 y #275) entraron con *merge commit*, porque el repositorio todavía no obliga el *squash*.

**4. Historias en paralelo que tocaron lo mismo.** HU-W2.3-03 y HU-W2.3-02 trabajaron a la vez sobre el mismo servicio (`claims`) y la misma carpeta del portal. Al rebasar la segunda sobre la primera aparecieron tres choques:

- el número de migración, `0015`;
- dos nombres repetidos en el backend (`Close` y los cuerpos HTTP del cierre);
- dos nombres repetidos en el portal (`SolicitudCierre` y `aCierreDto`).

Se resolvieron antes de integrar: la migración pasó a `0016` y los nombres se renombraron. La versión del contrato OpenAPI quedó en la 0.19.0.

**5. Release del Sprint 3.** El 22-nov se abrió un PR de release en cada repositorio. Primero se incorporó `main` en la rama de release, así que no hay conflictos y el contenido es idéntico al de `develop`. Se integran con *merge commit*, como los del Sprint 2:

| Repositorio | PR | Versión | Qué pasa al integrarlo |
|---|---|---|---|
| Backend | [#280](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/280) | **3.0.0** (25 PRs desde la 2.0.1) | Despliegue automático en staging |
| Portal web | [#74](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/74) | **3.0.0** (18 PRs) | Publicación en staging |
| App móvil | [#54](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/54) | **0.3.0** (7 PRs) | Con el tag `v0.3.0` se publica el APK |

### 1.5 Ejecución de pruebas

| Repositorio | Pruebas | Cobertura | Semana 6 | Cierre del Sprint 2 | Evidencia |
|---|---|---|---|---|---|
| Backend | 4 205 sin fallos (8 omitidas a propósito) | 89,0 % de sentencias | 3 818 · 88,6 % | 2 908 · 88,2 % | [Ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/45078983409), con la tabla de cobertura por paquete |
| Portal web | 2 360 unitarias y 257 recorridos, sin fallos | 97,7 % de líneas · 89,7 % de ramas | 1 953 y 215 · 97,9 % | 1 455 y 150 · 97,8 % | [Ejecución](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/45080514918) |
| App móvil | 698 sin fallos | 84,0 % de líneas | sin cambios | 482 · 80,9 % | [Ejecución](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/43770907629) |

En la semana sumamos **836 pruebas** (de 6 684 a 7 520). En el sprint fueron **2 525** (de 4 995 al cierre del Sprint 2).

**Qué pruebas nuevas entraron:**

- **Una prueba de integración por criterio de aceptación** en las cinco historias, contra PostgreSQL real con Testcontainers. Por ejemplo, la del seguimiento del caso registra los cinco avances, intenta cerrar antes de tiempo y comprueba que el cierre libera al prestador.
- **42 recorridos nuevos del portal** con verificación de accesibilidad: endosos, cancelación con reembolso, bandeja y detalle de asistencias, y seguimiento de la intervención.
- **Recorrido completo en contenedores** de la bandeja de asistencias ([`tests/e2e/hu-w2.3-03`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/tree/develop/tests/e2e/hu-w2.3-03)).

**Las revisiones nocturnas siguen en rojo.**

- **Web:** `npm audit` sigue encontrando dependencias vulnerables ([corrida del 22-nov](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/45034383919)). Los recorridos de esa corrida pasan.
- **App:** el emulador de GitHub no queda en español (es-CO) y las pruebas de interfaz no llegan a correr ([corrida del 22-nov](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/45023591468)). En un emulador local sí pasan.

### 1.6 Revisión por pares

**11 de los 13 PRs los integró una persona distinta al autor.** Los dos restantes son:

- el cambio de infraestructura [#275](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/275);
- la parte de backend de HU-W2.3-02 ([#278](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/278)).

| Integrante | PRs de otros que revisó e integró |
|---|---|
| Cristhian Contreras | 5: backend #277 y #279 · portal #71, #72 y #73 |
| Carlos Ríos | 5: backend #273 y #274 · portal #68, #69 y #70 |
| Nicolás Jaramillo | 1: backend #276 |

**El *Approve* formal quedó en 5 de los 13**, todos de Cristhian: [backend #277](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/277) y [#279](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/279), y [portal #71](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/71), [#72](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/72) y [#73](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/73). Es el 38 %, contra el 22 % de la semana 6.

### 1.7 Revisión automática de código

| Herramienta | Qué revisa | Resultado de la semana |
|---|---|---|
| golangci-lint (backend) | Estilo, errores frecuentes y malas prácticas en Go | 0 hallazgos en todas las ejecuciones |
| ESLint (portal web) | Estilo y errores frecuentes en TypeScript | Todos los archivos pasan |
| Android Lint (app) | Problemas de código y de recursos de Android | Sin cambios esta semana; el último reporte, sin errores |
| axe-core (portal) | Accesibilidad en cada recorrido | Los 257 recorridos sin violaciones |
| Reporte de pruebas (backend) | Resultado de cada prueba en el PR | Activo en los 7 PRs del backend |
| Dependabot | Librerías con versiones nuevas o vulnerables | En web, PRs abiertos sin atender; en la app, sigue silenciado |

---

## 2. Evidencias de avance

Las gráficas usan los puntos de cada historia y el día en que entró el último PR de cada una, en hora de Colombia.

### 2.1 Burndown del sprint

La serie 1 es la línea **ideal**: baja parejo de 72 a 0 en los 21 días (3,4 por día). La serie 2 es la **real**.

```mermaid
xychart-beta
    title "Sprint 3 · Burndown (puntos pendientes)"
    x-axis ["Inicio", "2-nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22"]
    y-axis "Puntos de historia" 0 --> 80
    line [72, 68.6, 65.1, 61.7, 58.3, 54.9, 51.4, 48.0, 44.6, 41.1, 37.7, 34.3, 30.9, 27.4, 24.0, 20.6, 17.1, 13.7, 10.3, 6.9, 3.4, 0]
    line [72, 72, 72, 72, 72, 72, 69, 57, 52, 49, 41, 41, 33, 30, 17, 17, 17, 9, 9, 9, 6, 0]
```

| Día | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 24,0 | 20,6 | 17,1 | 13,7 | 10,3 | 6,9 | 3,4 | 0 |
| Real | 17 | 17 | 17 | 9 | 9 | 9 | 6 | **0** |

**Qué muestra.** El sprint terminó en 0, en la fecha prevista. La semana 5 arrancó lento: seis días sin cerrar historias. Desde el domingo 15 la línea real quedó siempre por debajo de la ideal. Esta semana hubo tres días de cierre: el 18 (8 puntos), el 21 (3) y el 22 (6). En todo el sprint, ningún día pasó del 18 % de los puntos, por debajo del límite de 30 % que nos pusimos al cerrar el Sprint 2.

### 2.2 Velocity

Barras = puntos terminados · línea = puntos planeados.

```mermaid
xychart-beta
    title "Velocidad por semana"
    x-axis ["S1 · sem 1", "S1 · sem 2", "S2 · sem 1", "S2 · sem 2", "S3 · sem 1", "S3 · sem 2", "S3 · sem 3"]
    y-axis "Puntos de historia" 0 --> 45
    bar [42, 34, 42, 31, 15, 40, 17]
    line [38, 38, 36.5, 36.5, 24, 28.5, 17]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Sprint 1 · semana 1 | 38 | 42 | 111 % |
| Sprint 1 · semana 2 | 38 | 34 | 89 % |
| Sprint 2 · semana 1 | 36,5 | 42 | 115 % |
| Sprint 2 · semana 2 | 36,5 | 31 | 85 % |
| Sprint 3 · semana 1 | 24 | 15 | 63 % |
| Sprint 3 · semana 2 | 28,5 | 40 | 140 % |
| Sprint 3 · semana 3 | 17 | 17 | 100 % |
| **Sprint 3** | **72** | **72** | **100 %** |

**Qué muestra.** Los tres sprints cerraron al 100 %. La velocidad promedio del proyecto fue de **31,6 puntos por semana** (221 en 7 semanas). El Sprint 3 tuvo la semana más baja (15) y la más alta después de las del Sprint 1 (40). Fue el sprint más desigual, porque la primera semana tres integrantes no tenían historias asignadas.

### 2.3 Value chart

El Sprint 3 vale **20,0** de los 100 del proyecto. La serie 1 es el valor **planeado**, repartido parejo en los 21 días; la serie 2, el **entregado**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 3"
    x-axis ["Inicio", "2-nov", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22"]
    y-axis "Valor (de 20)" 0 --> 20
    line [0, 1.0, 1.9, 2.9, 3.8, 4.8, 5.7, 6.7, 7.6, 8.6, 9.5, 10.5, 11.4, 12.4, 13.3, 14.3, 15.2, 16.2, 17.1, 18.1, 19.0, 20.0]
    line [0, 0, 0, 0, 0, 0, 0.8, 4.3, 5.7, 6.5, 8.8, 8.8, 11.0, 11.8, 15.4, 15.4, 15.4, 17.6, 17.6, 17.6, 18.4, 20.0]
```

| Día | Historias terminadas | Valor |
|---|---|---|
| Semanas 5 y 6 | 16 historias | 15,4 |
| 18-nov | HU-W1.4-01 (0,8) y HU-W1.4-02 (1,4) | +2,2 |
| 21-nov | HU-W2.3-03 | +0,8 |
| 22-nov | HU-W1.6-01 y HU-W2.3-02 (0,8 cada una) | +1,6 |
| **Sprint 3** | **21 historias** | **20,0** |

Valor acumulado del proyecto (serie 1 = planeado · serie 2 = real):

```mermaid
xychart-beta
    title "Valor de negocio acumulado del proyecto"
    x-axis ["Inicio", "Semana 1", "Semana 2", "Semana 3", "Semana 4", "Semana 5", "Semana 6", "Semana 7"]
    y-axis "Valor (de 100)" 0 --> 100
    line [0, 21.2, 42.3, 61.2, 80.0, 86.7, 93.3, 100]
    line [0, 23.2, 42.3, 62.7, 80.0, 84.3, 95.4, 100]
```

**Qué muestra.** El proyecto entregó **100 de 100**: todas las *Must* quedaron en los sprints 1 y 2 (80,0 acumulado) y las 21 *Should* restantes, en este sprint (20,0). Solo en la semana 5 el valor real quedó por debajo del planeado.

### 2.4 Release burndown

Puntos que le faltaban al proyecto al cerrar cada sprint. El alcance comprometido fueron 221 puntos y no cambió desde el [plan](Plan-de-trabajo-por-sprints). La serie 1 es lo **planeado** y la serie 2 lo **real**.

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
| Real | 221 | **145** | **72** | **0** |
| Historias terminadas | — | 14 | 16 | 21 |

Vista semanal (serie 1 = ideal · serie 2 = real):

```mermaid
xychart-beta
    title "Release burndown por semana (puntos pendientes)"
    x-axis ["Inicio", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 189.4, 157.9, 126.3, 94.7, 63.1, 31.6, 0]
    line [221, 179, 145, 103, 72, 57, 17, 0]
```

**Qué muestra.** Las dos líneas por sprint coinciden en los tres cierres: cada sprint terminó exactamente lo que se comprometió. En la vista semanal, la línea real estuvo por debajo de la ideal en todas las semanas menos la 5. Esa semana el sprint arrancó lento y el colchón bajó a 6,1 puntos; en la semana 6 se recuperó.

### 2.5 Cobertura de código

Meta del proyecto: **≥ 70 %**. Las cifras salen del CI de cada repositorio: backend con `go test -coverprofile` (sentencias), web con Vitest (líneas) y móvil con Kover (líneas).

```mermaid
xychart-beta
    title "Cobertura en develop al cierre de cada sprint (%)"
    x-axis ["Cierre Sprint 1", "Cierre Sprint 2", "Cierre Sprint 3"]
    y-axis "Cobertura (%)" 60 --> 100
    line [70, 70, 70]
    line [93.0, 88.2, 89.0]
    line [96.9, 97.8, 97.7]
    line [80.3, 80.9, 84.0]
```

Series: 1 = umbral de 70 % · 2 = backend · 3 = web · 4 = móvil.

| Componente | Cobertura al cierre del Sprint 3 | Comentario |
|---|---|---|
| Backend | **89,0 %** de sentencias | 4 205 pruebas; el detalle por paquete está en el resumen de la [ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/45078983409) |
| Web | **97,7 %** de líneas | 89,7 % de ramas · 96,2 % de funciones |
| Móvil | **84,0 %** de líneas | Subió desde 80,9 % al cierre del Sprint 2 |

**Qué muestra.** Los tres repositorios terminan por encima del 70 %. El backend recuperó 0,8 puntos mientras seguía creciendo, el móvil pasó de 80,9 % a 84,0 % y la web se mantiene en 97,7 %.

---

## 3. Tablero del proyecto

El sprint se gestionó en el [Product Backlog](https://github.com/users/leonelparrales22/projects/3), con las columnas *Backlog* → *Ready* → *In progress* → *In review* → *Done*.

**1. Estado del Sprint 3 al cierre**

```mermaid
pie showData
    title Historias del Sprint 3 por columna
    "Done" : 21
```

Las 21 tarjetas están en *Done* y sus *issues* cerradas. Antes de mover cada tarjeta se revisó que sus PRs estuvieran integrados, porque el tablero no se sincroniza solo.

**2. Tarjetas que pasaron a *Done* esta semana**

| Tarjeta | Historia | Responsable | PRs |
|---|---|---|---|
| [#71](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/71) | HU-W1.4-01 · Solicitud de modificación | Nicolás | backend #273 · portal #68 |
| [#72](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/72) | HU-W1.4-02 · Aplicación del endoso | Nicolás | backend #274 · portal #69 |
| [#88](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/88) | HU-W2.3-03 · Atención de asistencias | Cristhian | backend #276 · portal #70 |
| [#77](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/77) | HU-W1.6-01 · Cancelación con reembolso | Nicolás | backend #279 · portal #73 |
| [#87](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/87) | HU-W2.3-02 · Seguimiento y cierre del caso | Leonel | backend #278 · portal #72 |

**3. Pendiente de orden.** Las cinco tarjetas de Maycol de la semana 6 (#91, #93, #108, #111 y #113) siguen sin responsable asignado en el tablero.

---

## 4. Retrospectiva del Sprint 3

La armamos con lo que muestran los datos del sprint y lo que acordamos en las semanas 5 y 6.

### 4.1 ¿Qué salió bien?

- **Cerramos todo el alcance.** 72 de 72 puntos en este sprint y 221 de 221 en el proyecto. Los tres sprints cerraron al 100 % y el valor de negocio llegó a 100.
- **El reparto se corrigió a tiempo.** En la semana 5 tres integrantes no tenían historias. En la semana 6 Maycol y Nicolás tomaron historias, y el lunes 16 Nicolás tomó las tres que quedaban sin responsable, como acordamos. Al final los cinco cerraron entre 13 y 17 puntos.
- **El cierre fue más parejo.** Ningún día pasó del 18 % del sprint (en el Sprint 2 hubo un día con el 58 %), y desde el 7-nov nunca pasaron más de dos días seguidos sin cerrar una historia.
- **Historias completas y en el mismo día.** Las 16 historias con backend y cliente de las semanas 6 y 7 entraron con sus dos partes el mismo día, casi todas con la misma rama en los dos repositorios.
- **Más pruebas y mejor cobertura.** El sprint sumó 2 525 pruebas automáticas. Cada historia trae una prueba de integración por criterio de aceptación y sus recorridos con verificación de accesibilidad.
- **Títulos de PR al 100 %.** Los 13 PRs de la semana siguen Conventional Commits con el código de la historia.

### 4.2 ¿Qué no salió bien?

- **El arranque del sprint.** La semana 5 cerró 15 de 24 puntos (63 %) y hubo seis días seguidos sin cierres, porque las historias no se repartieron todas el primer día.
- **La aprobación formal sigue baja.** Solo 5 de 13 PRs de la semana tienen *Approve* en GitHub, todos del mismo revisor. Dos PRs los integró su propio autor.
- **El backend sigue sin obligar el *squash*.** Esta semana 3 de 7 PRs entraron con *merge commit*, entre ellos dos historias.
- **Pruebas que dependen del reloj o del orden.** Una prueba del portal falló al cambiar el día y dejó `develop` en rojo unas horas. Una prueba de integración de la cola falló de forma intermitente.
- **Choques entre historias paralelas.** Dos historias de asistencia tocaron el mismo servicio a la vez y chocaron en el número de migración y en nombres de funciones. Se resolvió al rebasar, pero costó tiempo el último día.
- **Las revisiones nocturnas terminaron el sprint en rojo**, igual que en el Sprint 2: dependencias vulnerables en web y el idioma del emulador en la app.
- **Las decisiones de la semana 6 no se registraron.** Firebase Cloud Messaging para los *push* y CloudWatch para el desempeño del socio siguen sin entrada en el [log de decisiones](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/docs/decisions/README.md).
- **El release quedó para el último día.** Los PRs de la versión 3.0.0 se abrieron el 22-nov, y staging no tenía el sprint desplegado al corte.

### 4.3 ¿Cómo cerramos el proyecto en la semana 8?

| Acción | Responsable | Métrica de éxito | Cuándo |
|---|---|---|---|
| Integrar los tres PRs de release y crear los tags `v3.0.0` y `v0.3.0` | Quien revise cada repositorio | Tags creados y APK 0.3.0 publicado | Lunes 23 |
| Encender staging y validar ahí las 21 historias del sprint | Maycol y Cristhian | Cada historia recorrida en staging antes de la demo final | Martes 24 |
| Registrar en el log las decisiones de FCM y de CloudWatch | Maycol | Dos filas nuevas en `docs/decisions/README.md` | Semana 8 |
| Dejar en verde las revisiones nocturnas: integrar los PRs de Dependabot del portal y fijar el idioma del emulador | Nicolás y Carlos | Las dos corridas nocturnas en verde | Semana 8 |
| Fijar el reloj en las pruebas que dependen de la fecha y aislar la prueba intermitente de la cola | Cristhian | Ninguna ejecución en rojo en `develop` por pruebas intermitentes | Semana 8 |
| Preparar el video público y la demo final: historias hechas y no hechas, arquitectura final frente a la de PF1 | Todo el equipo | Video de máximo 15 minutos publicado | Domingo 29 |

### 4.4 ¿Cumplimos lo que acordamos?

| Acción acordada (semanas 5 y 6) | Meta | Resultado |
|---|---|---|
| Asignar el lunes 16 las tres historias sin responsable | Las tres con responsable el lunes | **Cumplida**: Nicolás las tomó y las cerró el 18 y el 22 |
| Cerrar historias durante toda la semana | Ningún día con más del 30 % y nunca más de 2 días sin cierres | **Cumplida** desde el 7-nov; **no** en la semana 5 (seis días sin cierres) |
| Aprobación obligatoria y *squash* en el backend | 100 % con *Approve* y *squash* | **No cumplida**: 5 de 13 con *Approve* y 3 *merge commits* en el backend |
| Revisiones nocturnas en verde | Web y app en verde | **No cumplida** |
| Registrar las decisiones de FCM y CloudWatch | Dos filas en el log | **No cumplida** |
| Versión 3.0.0 y demo en staging | Release integrado al cierre | **A medias**: los PRs están abiertos; falta integrarlos y encender staging |

---

## 5. Demo y video

**Video del cierre del sprint:** https://voicethread.com/myvoice/thread/34796686

El video recorre las secciones 1 y 2 de esta página (tablero, DevOps y gráficas del cierre) y termina con el producto funcionando: los recorridos del portal de las cinco historias de la semana, cada uno con su título. La retrospectiva se presenta en la sesión en vivo con el tutor.

**Demo en vivo con el tutor.** Se hace en staging, una vez integrados los PRs de release. Estos son los recorridos del sprint:

| Rol | Recorrido | Historias |
|---|---|---|
| Asesor | Pólizas por vencer → renovación asistida con recotización | HU-W1.5-01 · HU-W1.5-03 |
| Asegurado | Pedir una modificación de la póliza · cancelar con reembolso prorrateado · consultar el estado del siniestro | HU-W1.4-01 · HU-W1.6-01 · HU-W2.1-02 |
| Asesor de siniestros | Revisar la radicación → aprobar o devolver · editar la radicación devuelta | HU-W2.1-03 · HU-W2.1-04 |
| Operaciones | Cola por prioridad · asignar el prestador más cercano · atender una asistencia · seguir la intervención y cerrar el caso · aplicar un endoso · cancelación por impago | HU-W2.2-02 · HU-W2.3-01 · HU-W2.3-03 · HU-W2.3-02 · HU-W1.4-02 · HU-W1.6-02 |
| Socio | Tablero de integración y desempeño técnico de la API | HU-W3.2-01 · HU-W3.2-03 |
| App móvil | Mis siniestros con línea de tiempo y sin conexión · borrador sin red · solicitud de asistencia · *push* por etapa · alertas de vencimiento | HA-L02 · HU-M2.2-02 · HU-M2.4-01 · HU-M2.3-01 · HU-M3.3-01 · HU-M3.2-01 |

---

## 6. Documentación del producto final

| Documento | Qué tiene |
|---|---|
| [Documentación técnica del producto](Documentación-técnica-del-producto) | Qué construimos, la arquitectura en una vista, los cinco microservicios, las tecnologías, dónde están los contratos y la documentación de cada repositorio, cómo ejecutarlo en local y en AWS, CI/CD, pruebas y seguridad |
| [Instructivo de usuario](Instructivo-de-usuario) | Cómo usar Solventa según el rol: compra en el canal del aliado, asegurado en el portal y en la app, asesor comercial, analista de operaciones y socio, más preguntas frecuentes |

[c-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[c-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[cr-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[cr-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[l-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[l-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[n-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
[n-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-11-16T00%3A00%3A00-05%3A00..2026-11-22T23%3A59%3A59-05%3A00
