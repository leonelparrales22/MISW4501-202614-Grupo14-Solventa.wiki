**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 2, semana 1** (19 – 25 oct 2026) · Corte de datos: domingo 25 oct 2026, 18:45 (GMT-5).

Esta página reúne la evidencia del avance en la primera semana del Sprint 2. Sigue el orden de los criterios de la entrega, y cada cifra lleva un enlace para comprobarla en GitHub. Es la continuación de las evidencias del Sprint 1 ([semana 1](Sprint-1-Evidencias-Semana-1), [semana 2](Sprint-1-Evidencias-Semana-2) y [DevOps](Sprint-1-Evidencias-DevOps)). Los puntos y el valor de negocio de cada historia vienen del [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

## La semana en cifras

| | Planeado | Logrado |
|---|---|---|
| Puntos de historia terminados | 36,5 (la mitad de los 73 del sprint) | **42**: 10 de las 16 historias |
| Puntos pendientes para la segunda semana | 36,5 | **31**: 6 historias |
| Valor de negocio entregado (el proyecto completo vale 100) | 18,9 | **20,4**; el proyecto acumula **62,7** |
| Cambios integrados al código (*pull requests*) | — | **40** |
| Pruebas automáticas que se ejecutan con cada cambio | — | **4 004**, todas exitosas |

Una historia se da por terminada cuando todos sus cambios (en el backend, el portal web o la app móvil) están integrados en `develop` y pasaron las verificaciones automáticas, como lo define el [AGENTS.md](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/AGENTS.md) del equipo.

| Criterio de la entrega | Sección |
|---|---|
| Parametrización de integración y despliegue continuo | 1.1 |
| Sprint Backlog y asignación por integrante | 1.2 |
| Commits y pull requests | 1.3 |
| Flujo de trabajo y estrategia de versionamiento | 1.4 |
| Ejecución de pruebas | 1.5 |
| Revisión por pares y revisión automática (opcionales) | 1.6 y 1.7 |
| Burndown, velocity y value chart | 2 |
| Tablero del proyecto | 3 |
| Video con evidencias | 5 |

---

## 1. Ambiente de trabajo DevOps

Esta sección muestra cómo el equipo automatizó la verificación, la integración y la publicación del software, y cómo organizó el trabajo sobre el código.

### 1.1 Integración y despliegue continuo

El proyecto tiene tres repositorios: el **backend** (servicios en Go y la infraestructura de AWS), el **portal web** (Angular) y la **app móvil** (Kotlin). Cada uno tiene flujos automáticos en GitHub Actions. Cuando alguien abre un PR, el flujo de integración continua revisa el código, lo compila y ejecuta las pruebas. Si algo falla, GitHub marca el PR en rojo y el cambio no se integra. Cuando el código llega a las ramas permanentes, el flujo de despliegue lo publica.

| Repositorio | Qué se verifica en cada cambio | Cómo se publica | Evidencia |
|---|---|---|---|
| Backend | Revisión automática de estilo y de errores frecuentes, compilación y 2 406 pruebas | Empaqueta cada servicio y lo despliega en staging | [Verificación ✅](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/40245715804) · [despliegue ✅](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/40221134197) |
| Portal web | Revisión de estilo, compilación, 1 117 pruebas y 112 recorridos completos de usuario simulados en un navegador, que además verifican la accesibilidad | Publica el portal en staging como sitio web servido por CloudFront | [Verificación ✅](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/40245861065) · [publicación ✅](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/40237763505) |
| App móvil | Revisión de estilo, compilación y 369 pruebas; falla si la cobertura baja de 70 % | Genera el instalador (APK) y lo publica como versión descargable en GitHub | [Verificación ✅](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/40239240695) |

**Qué cambió esta semana.** Se hicieron tres mejoras:

1. **El backend se despliega solo en staging.** En el Sprint 1, el despliegue apuntaba al ambiente de demostración y pedía una aprobación manual. Ahora, cada vez que el código llega a `main`, se despliega automáticamente en staging, y también se puede desplegar a pedido desde `develop` con un botón. Para que sea seguro, el flujo entra a AWS con credenciales temporales (no hay contraseñas guardadas en GitHub). Antes de aplicar, confirma que solo va a actualizar los servicios de la aplicación, sin tocar la red ni la base de datos, y al terminar verifica que queden funcionando. Si staging está apagado para ahorrar presupuesto, el despliegue se omite con un aviso en vez de fallar. PRs [#226](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/226), [#228](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/228) y [#229](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/229).
2. **El portal web también se publica con cada entrega.** Antes solo se publicaba a mano. Ahora cada llegada a `main` lo publica en staging, y la opción manual sigue disponible. PRs [web #37](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/37) y [backend #233](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/233), probados con los PRs de web [#42](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/42) a [#44](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/44).
3. **La verificación del backend da más información.** Cada ejecución muestra una tabla con la cobertura de cada módulo y el resultado de cada prueba, visible desde el mismo PR. Además, las pruebas detectan errores de concurrencia (dos procesos que modifican el mismo dato a la vez). Si se sube una versión nueva de un PR, la verificación anterior se cancela para no gastar tiempo. PR [#225](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/225).

El recorrido de un cambio queda así:

```text
Rama de la historia ──PR + verificación──▶ develop ──PR al cerrar el sprint──▶ main
                                              │                                  │
                               despliegue en staging a pedido     despliegue en staging automático
                                                                   y publicación del APK
```

### 1.2 Sprint Backlog y asignación por integrante

El Sprint 2 tiene cinco frentes:

- Cumplir las obligaciones regulatorias sobre el consentimiento para compartir datos financieros (Open Finance) y sobre la auditoría, tanto en la app como en el portal.
- Construir el núcleo de siniestros: radicar, priorizar, evaluar y pagar.
- Entregar las funciones propias del móvil: fotos con ubicación, notificaciones y consulta sin conexión.
- Dar de alta a los socios empresariales.
- Arrancar la posventa.

Son **16 historias y 73 puntos**, que el equipo repartió siguiendo el orden de prioridad del [plan de trabajo](Plan-de-trabajo-por-sprints). Cada integrante responde por sus historias completas, aunque toquen varios repositorios.

| # | Historia | Puntos | Valor | Responsable | Estado al corte | Evidencia (PRs) |
|---|---|---|---|---|---|---|
| 15 | HU-M1.3-01 · Consulta de consentimientos en la app | 5 | 2,8 | Nicolás Jaramillo | ✅ Terminada (25-oct) | [backend #223](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/223) · [app #30](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/30) |
| 16 | HU-M1.3-02 · Revocación del consentimiento desde la app | 5 | 2,8 | Nicolás Jaramillo | ✅ Terminada (25-oct) | [backend #224](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/224) · [app #31](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/31) |
| 17 | HU-W4.2-01 · Listado de consentimientos para cumplimiento | 3 | 1,7 | Nicolás Jaramillo | Pendiente (semana 2) | [tarjeta #96](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/96) |
| 18 | HU-W4.2-02 · Revocación desde el portal en menos de 5 minutos | 5 | 2,8 | Cristhian Contreras | ✅ Terminada (25-oct) | [backend #230](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/230) · [portal #35](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/35) |
| 19 | HU-W2.1-01 · Radicación de siniestro con soportes | 3 | 1,7 | Cristhian Contreras | ✅ Terminada (25-oct) | [backend #222](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/222) · [portal #33](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/33) |
| 20 | HU-W2.2-01 · Prioridad automática del siniestro (triage) | 8 | 4,4 | Cristhian Contreras | Lista para empezar (semana 2) | [tarjeta #83](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/83) |
| 21 | HU-W2.2-03 · Evaluación, aprobación y pago del siniestro | 5 | 2,8 | Carlos Ríos | Pendiente (semana 2) | [tarjeta #85](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/85) |
| 22 | HU-M2.1-01 · Fotos del siniestro con ubicación | 5 | 2,8 | Carlos Ríos | ✅ Terminada (25-oct) | [backend #231](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/231) · [app #29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) y [#32](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/32) |
| 23 | HU-M2.2-01 · Asistente guiado para radicar | 3 | 1,7 | Carlos Ríos | ✅ Terminada (25-oct) | [backend #217](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/217) · [app #29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) |
| 24 | HU-M3.1-01 · Notificación del pago automático del seguro | 5 | 2,8 | Maycol Avendaño | Pendiente (semana 2) | [tarjeta #110](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/110) |
| 25 | HU-W3.1-01 · Credenciales para un socio nuevo | 5 | 2,8 | Maycol Avendaño | Pendiente (semana 2) | [tarjeta #89](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/89) |
| 26 | HU-M1.2-01 · Pólizas consultables sin conexión | 5 | 2,8 | Maycol Avendaño | Pendiente (semana 2) | [tarjeta #100](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/100) |
| 27 | HU-W4.1-01 · Consulta del registro de auditoría | 5 | 2,8 | Leonel Parrales | ✅ Terminada (25-oct) | [backend #227](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/227) · [portal #34](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/34) |
| 28 | HU-W1.3-04 · Monitoreo de emisiones y excepciones | 5 | 1,4 | Leonel Parrales | ✅ Terminada (25-oct) | [backend #232](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/232) · [portal #36](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/36) |
| 29 | HU-W1.1-03 · Formalización de la compra por el asesor | 3 | 0,8 | Leonel Parrales | ✅ Terminada (25-oct) | [backend #234](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/234) · [portal #41](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/41) |
| 30 | HU-W1.5-02 · Renovación en línea por el asegurado | 3 | 0,8 | Leonel Parrales | ✅ Terminada (25-oct) | [backend #235](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/235) · [portal #45](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/45) |

**Avance por integrante.** Leonel terminó sus cuatro historias. Nicolás, Cristhian y Carlos tienen una pendiente cada uno. Maycol dedicó la semana a los *pipelines*, una tarea técnica sin puntos, y sus tres historias quedan para la semana 2.

| Integrante | Puntos asignados | Puntos terminados | Pendiente |
|---|---|---|---|
| Nicolás Jaramillo | 13 | 10 | HU-W4.2-01 (3) |
| Cristhian Contreras | 16 | 8 | HU-W2.2-01 (8) |
| Carlos Ríos | 13 | 8 | HU-W2.2-03 (5) |
| Maycol Avendaño | 15, más los *pipelines* | 0 (los *pipelines* quedaron terminados) | HU-M3.1-01, HU-W3.1-01 y HU-M1.2-01 (15) |
| Leonel Parrales | 16 | 16 | — |
| **Total** | **73** | **42** | **31** |

**Trabajo sin puntos de historia.** Además de las historias, el equipo cerró tareas de soporte y completó historias del Sprint 1 que necesitaban ajustes para funcionar en AWS:

| Tarea | Responsable | Evidencia |
|---|---|---|
| *Pipelines*: despliegue continuo del backend y del portal (sección 1.1) | Maycol Avendaño | CI del backend: [#225](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/225) · CD del backend: [#226](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/226), [#228](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/228) y [#229](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/229) · CD del portal: backend [#233](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/233) y portal [#37](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/37) · pruebas del CD del portal: [#42](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/42), [#43](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/43) y [#44](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/44) |
| Registro del asegurado desde la app contra AWS, con creación de su cuenta de acceso (cierre de HU-M1.1-01) | Carlos Ríos | backend [#215](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/215), [#216](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/216) y [#221](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/221) · app [#26](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/26) y [#28](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/28) |
| Guardar en base de datos la bandeja del asesor y las aceptaciones de oferta, que antes se perdían al reiniciar el servicio (HU-W1.1-02 y HU-W1.3-01) | Nicolás Jaramillo | backend [#218](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/218) |
| Detalle del motivo cuando se rechaza el cobro de la prima (HU-W1.3-02) | Carlos Ríos | backend [#236](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/236) |
| Pantalla de bienvenida de la app fiel al prototipo y cambio de idioma | Carlos Ríos | app [#27](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/27) |

### 1.3 Commits y pull requests

Cada historia entra al código por medio de PRs, uno por cada repositorio que toque. Esta semana se integraron **40**, y ningún PR de historia entró con verificaciones fallidas. La única ejecución en rojo sobre `develop` fue después de un ajuste de los *pipelines* (#228), y la siguiente volvió a verde. Cada número de la tabla abre en GitHub la lista de esos PRs:

| Integrante | Backend | Portal web | App móvil | Total |
|---|---|---|---|---|
| Carlos Ríos | [6][c-b] | 0 | [5][c-m] | **11** |
| Leonel Parrales | [7][l-b] | [4][l-w] | 0 | **11** |
| Maycol Avendaño | [5][m-b] | [4][m-w] | 0 | **9** |
| Nicolás Jaramillo | [3][n-b] | 0 | [2][n-m] | **5** |
| Cristhian Contreras | [2][cr-b] | [2][cr-w] | 0 | **4** |
| **Total** | **23** | **10** | **7** | **40** |

**Cómo se nombran los cambios.** Al integrarse, cada PR queda como un solo registro (*commit*) en `develop`. Su título sigue la convención Conventional Commits, en español: tipo de cambio, parte del sistema, qué hace y código de la historia. Por ejemplo, en `feat(audit): revocar desde el móvil un consentimiento de Open Finance y avisar a las entidades (HU-M1.3-02)`, `feat` indica una funcionalidad nueva y `audit`, el servicio de auditoría. La siguen 28 de los 40 títulos. Los otros 12 son, sobre todo, ajustes y pruebas de los *pipelines* que se quedaron con el nombre de la rama.

**Cómo se describen.** Cada repositorio tiene una plantilla de PR que pide:

- la historia y sus pantallas del prototipo;
- qué cambia y qué decisiones se tomaron;
- cómo se verificó;
- qué debe mirar el compañero que revisa.

Tres ejemplos de la semana:

- [Backend #230 (HU-W4.2-02)](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/230): Cristhian implementó la revocación del consentimiento desde el portal **reutilizando** el proceso que Nicolás construyó para la app en HU-M1.3-02, en vez de crear uno nuevo. Así, los dos canales comparten una sola regla de negocio.
- [App #31 (HU-M1.3-02)](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/31): enlaza las pantallas del prototipo y explica cómo probar la confirmación con huella y qué pasa si se revoca sin conexión.
- [Portal #35 (HU-W4.2-02)](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/35): enlaza su historia y sus pantallas, y aclara qué parte le corresponde a otra historia (el listado es de HU-W4.2-01).

### 1.4 Flujo de trabajo y estrategia de versionamiento

El equipo trabaja con **GitFlow**, documentado en el `AGENTS.md` de cada repositorio:

```text
rama de la historia ──PR──▶ develop ──PR al cerrar el sprint──▶ main
```

Así funcionó esta semana, en cinco puntos.

**1. Ramas usadas** en los 38 PRs que entraron a `develop`:

| Tipo de rama | PRs | Ejemplo |
|---|---|---|
| ✅ `feature/` con el código de la historia | 22 | `feature/HU-W4.2-02-compliance-revocation` |
| ✅ `fix/` con el código de la historia | 4 | `fix/HU-M1.1-01-store-identity-document-images` |
| ✅ `chore/` para tareas técnicas | 5 | `chore/staging-web-cd-main` |
| ✅ `feature/` sin código, en tareas de *pipelines* | 7 | `feature/ajuste-pipeline-cd` |

**2. Historias en dos repositorios.** Las 10 historias terminadas tocan dos repositorios. Esta es la hora en que entró cada parte; todas fueron integradas 25-oct, salvo las dos marcadas:

| Historia | Misma rama en los dos | Backend | Portal o app |
|---|---|---|---|
| HU-M2.2-01 | — | [#217](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/217) · **23-oct** | app [#29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) · 14:38 |
| HU-M1.3-01 | ✅ | [#223](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/223) · **24-oct** | app [#30](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/30) · 14:56 |
| HU-M1.3-02 | ✅ | [#224](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/224) · 11:32 | app [#31](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/31) · 15:33 |
| HU-W2.1-01 | ✅ | [#222](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/222) · 12:29 | portal [#33](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/33) · 12:30 |
| HU-W4.1-01 | ✅ | [#227](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/227) · 13:05 | portal [#34](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/34) · 13:06 |
| HU-M2.1-01 | — | [#231](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/231) · 14:37 | app [#29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) · 14:38 |
| HU-W4.2-02 | ✅ | [#230](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/230) · 14:52 | portal [#35](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/35) · 14:53 |
| HU-W1.3-04 | ✅ | [#232](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/232) · 14:55 | portal [#36](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/36) · 15:03 |
| HU-W1.1-03 | ✅ | [#234](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/234) · 18:25 | portal [#41](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/41) · 17:23 |
| HU-W1.5-02 | ✅ | [#235](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/235) · 18:39 | portal [#45](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/45) · 18:40 |

- **Misma rama en los dos repositorios: 8 de 10.** En HU-M2.1-01 y HU-M2.2-01, la app juntó las dos historias en un solo PR (#29).
- **Primero el backend, después el cliente: 9 de 10.** El backend ofrece los servicios que el portal o la app usan, así que entra primero. La excepción fue HU-W1.1-03.

**3. Dependencias entre historias.** Cuando una historia se apoya en otra, entró después de ella:

```mermaid
flowchart LR
    A["HU-M1.3-02<br/>Revocación desde la app<br/>backend PR 224 · 11:32"] -- "su proceso se reutiliza en" --> B["HU-W4.2-02<br/>Revocación desde el portal<br/>backend PR 230 · 14:52"]
    C["HU-W1.1-03<br/>Formalización de la compra<br/>backend PR 234 · 18:25"] -- "su rama es la base de" --> D["HU-W1.5-02<br/>Renovación en línea<br/>backend PR 235 · 18:39"]
```

**4. Cómo entraron a `develop`:**

| Repositorio | PRs a `develop` | Condensados en un solo registro (*squash*) | Reglas de GitHub que lo exigen |
|---|---|---|---|
| Portal web | 10 | ✅ 10 | Activas: PR obligatorio, verificaciones en verde e historial lineal |
| App móvil | 7 | ✅ 7 | Activas |
| Backend | 21 | ✅ 18: [#218](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/218), [#228](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/228) y [#229](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/229) | Activas
| **Total** | **38** | **35** | |

**5. `main` y versiones.**

- **Sin versión nueva en `main` esta semana.** El Sprint 2 se acumula en `develop` y sale completo al cierre del sprint; la versión del Sprint 1 fue la **1.0.0** ([#211](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/211)). Lo único que llegó a `main` fue el ajuste de configuración ([#214](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/214) y #212).
- **Lo que sí se versionó y desplegó:**

| Componente | Qué pasó esta semana |
|---|---|
| Backend | El 25-oct se desplegó en staging la versión `ee928d9` de `develop`, con el código hasta el PR #229. Ya incluía el backend de HU-M2.2-01, HU-M1.3-01, HU-M1.3-02, HU-W2.1-01 y HU-W4.1-01. Cada servicio usó su imagen ya publicada, identificada por *commit* y sin posibilidad de sobrescribirse, así que esa versión se puede volver a desplegar tal cual ([ejecución](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/40221134197)) |
| Portal web | Se publicó cuatro veces en staging el 25-oct, mientras se probaba su nuevo despliegue continuo |
| App | No hubo instalador nuevo. La app publica el APK cuando el código llega a `main` o cuando se marca una versión (`v0.1.0` en el Sprint 1), y eso pasará al cerrar el sprint |

### 1.5 Ejecución de pruebas

Las pruebas automáticas se ejecutan en cada PR y siguen la [estrategia de pruebas](Estrategia-de-Pruebas-v-1.2) del proyecto. La tabla compara la última ejecución sobre `develop` con el cierre del Sprint 1:

| Repositorio | Pruebas | Cobertura | ¿Bloquea el PR si baja de 70 %? | Al cierre del Sprint 1 | Evidencia |
|---|---|---|---|---|---|
| Backend | 2 406, sin fallos | 89,8 % | Todavía no; se reporta en cada ejecución | 93,0 % | [Resultado de las pruebas](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/40245715804/job/121327401015) · [cobertura por módulo](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/40245715804) |
| Portal web | 1 117 unitarias y 112 recorridos completos, sin fallos | 97,4 % | Sí | 603 y 74 pruebas · 96,9 % | [Ejecución](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/40245861065), con los reportes `reporte-playwright` y `cobertura-unitarias` |
| App móvil | 369, sin fallos | 78,0 % | Sí | 84 pruebas · 80,3 % | [Ejecución](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/40239240695), con el reporte `pruebas-unitarias` |

**Capturas de las ejecuciones del 25-oct.** Son los reportes que dejó el CI en cada repositorio. En la página de cada ejecución aparecen al final, en *Artifacts*.

**Backend: resultado de las 2 406 pruebas**

<img width=100% height=100% alt="image" src="https://github.com/user-attachments/assets/c2b8568e-36f4-4240-8018-0593e2f1be41" />

**Portal web: los 112 recorridos de usuario aprobados (Playwright con verificación de accesibilidad)**

<img width=100% height=100% alt="image" src="https://github.com/user-attachments/assets/e821d97f-f942-4c65-8a43-2b46a04678b9" />

**Portal web: cobertura de las 1 117 pruebas unitarias**

<img width=100% height=100% alt="image" src="https://github.com/user-attachments/assets/041b64b4-a71f-43fa-b679-006dfbd885f6" />

**App móvil: las 369 pruebas unitarias, 100 % exitosas**

<img width=100% height=100% alt="image" src="https://github.com/user-attachments/assets/8f5ff91f-d34b-4585-8e7c-0f91e8240eeb" />

Los servicios de auditoría y de siniestros del backend, que al cierre del Sprint 1 no tenían funcionalidad, ya tienen 87,8 % y 87,0 % de cobertura. En la app, el número de pruebas se multiplicó por cuatro. Su cobertura bajó un poco porque el código medido creció más de siete veces (de 356 a 2 587 líneas).

**Tipos de prueba que se sumaron en este sprint:**

- Pruebas contra una base de datos PostgreSQL real, que se crea y se destruye en cada ejecución, para los servicios de auditoría (41 pruebas) y de siniestros (20).
- Recorridos completos con todos los servicios levantados en contenedores, para los consentimientos desde la app, la radicación de siniestros y la revocación desde el portal.
- Recorridos de usuario en el navegador con verificación automática de accesibilidad, como la revocación de un consentimiento en el portal.
- En la app, pruebas del almacenamiento local (consentimientos y borradores de radicación) que permite usarla sin conexión.

**Revisión nocturna.** Cada noche se ejecuta además una revisión completa de la web y de la app. Hay dos alertas abiertas, que quedan como acciones de la semana 2:

- **Web:** la auditoría de dependencias encontró vulnerabilidades altas en librerías externas, que ya tienen su actualización propuesta por Dependabot.
- **App:** fallan las pruebas de interfaz que corren en un emulador de Android.

### 1.6 Revisión por pares 

En el equipo nadie integra sus propios PRs de historia: otro compañero revisa el cambio y es quien lo integra. Esta semana se cumplió en los **20 PRs de historias del Sprint 2**. Contando todos los PRs, se cumplió en 33 de 40; los otros 7 los integró su propio autor y son ajustes y pruebas de los *pipelines* y un cambio menor de configuración. La revisión estuvo repartida entre cuatro integrantes:

| Integrante | PRs de otros que revisó e integró |
|---|---|
| Nicolás Jaramillo | 15: backend [#212](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/212), [#221](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/221), [#230](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/230), [#231](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/231), [#232](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/232), [#234](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/234) y [#235](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/235) · portal [#35](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/35), [#36](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/36), [#37](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/37) y [#45](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/45) · app [#26](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/26), [#27](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/27), [#28](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/28) y [#29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) |
| Cristhian Contreras | 10: backend [#215](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/215), [#216](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/216), [#217](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/217), [#223](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/223), [#224](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/224), [#226](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/226), [#227](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/227) y [#236](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/236) · portal [#34](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/34) y [#41](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/41) |
| Leonel Parrales | 7: backend [#222](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/222), [#225](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/225) y [#233](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/233) · portal [#33](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/33) · app [#30](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/30), [#31](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/31) y [#32](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/32) |
| Carlos Ríos | 1: backend [#218](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/218) |

Lo que falta es que esa revisión quede registrada. GitHub guarda una aprobación formal solo cuando el revisor usa la opción *Approve* antes de integrar; si integra directamente, solo queda registrado quién lo integró. Por eso, de los 20 PRs de historias, 6 muestran la aprobación formal (el 30 %, frente al 21 % del Sprint 1) y los otros 14 solo muestran quién los integró. La acción para la semana 2 es aprobar formalmente antes de integrar y, en el backend, volverlo obligatorio con las reglas de la sección 1.4.

### 1.7 Revisión automática de código 

Varias herramientas revisan el código en cada PR, sin intervención humana:

| Herramienta | Qué revisa | Resultado de la semana |
|---|---|---|
| golangci-lint (backend) | Estilo, errores frecuentes y malas prácticas en Go | 0 hallazgos |
| ESLint (portal web) | Estilo y errores frecuentes en TypeScript | Todos los archivos pasan |
| Android Lint (app) | Problemas de código y de recursos de Android | Reporte publicado en cada ejecución |
| Pruebas de Terraform (infraestructura) | Que la infraestructura descrita en código sea válida y haga lo esperado | Pasan en los PRs de infraestructura, por ejemplo 6 de 6 en [#233](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/233) |
| Dependabot (web y app) | Librerías con versiones nuevas o vulnerables | 11 actualizaciones propuestas, cada una con sus verificaciones |
| Reporte de pruebas (backend) | Publica en el PR el resultado de cada prueba | Activo desde [#225](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/225) |

---

## 2. Evidencias de avance semanal

Las gráficas se calculan con los puntos de cada historia (campo *Estimate* del tablero) y con el día en que se integró el último PR de cada una.

### 2.1 Burndown

Muestra cuántos puntos faltan al final de cada día. La serie 1 es la línea **ideal**, que baja de forma pareja de 73 a 0 en los 14 días del sprint. La serie 2 es la **real**, que baja cada vez que se termina una historia.

```mermaid
xychart-beta
    title "Sprint 2 · Burndown semana 1 (puntos pendientes)"
    x-axis ["Inicio", "19-oct", "20-oct", "21-oct", "22-oct", "23-oct", "24-oct", "25-oct"]
    y-axis "Puntos de historia" 0 --> 80
    line [73, 67.8, 62.6, 57.4, 52.1, 46.9, 41.7, 36.5]
    line [73, 73, 73, 73, 73, 73, 73, 31]
```

| Día | Inicio | 19 | 20 | 21 | 22 | 23 | 24 | 25 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 73 | 67,8 | 62,6 | 57,4 | 52,1 | 46,9 | 41,7 | 36,5 |
| Real | 73 | 73 | 73 | 73 | 73 | 73 | 73 | 31 |

**Qué muestra.** La semana cerró con 31 puntos pendientes, 5,5 menos que el ideal (36,5). Pero la línea real se mantuvo plana seis días y cayó toda el domingo. Hubo integraciones durante la semana: la parte de backend del asistente de radicación entró el 23 y la de la consulta de consentimientos, el 24. Aun así, una historia solo cuenta cuando entra su último PR, y en las diez historias eso pasó el 25. Ese día concentró el 58 % del sprint dada la disponibilidad del equipo de poder trabajar plenamente en el proyecto el fin de semana. 

### 2.2 Velocity

Compara, semana a semana, los puntos planeados (línea) con los terminados (barras).

```mermaid
xychart-beta
    title "Velocidad por semana"
    x-axis ["S1 · semana 1", "S1 · semana 2", "S2 · semana 1"]
    y-axis "Puntos de historia" 0 --> 45
    bar [42, 34, 42]
    line [38, 38, 36.5]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Sprint 1 · semana 1 | 38 | 42 | 111 % |
| Sprint 1 · semana 2 | 38 | 34 | 89 % |
| **Sprint 2 · semana 1** | **36,5** | **42** | **115 %** |

**Qué muestra.** El equipo terminó 42 puntos contra 36,5 planeados (115 %). Su promedio es de 39,3 puntos por semana, y para cerrar el sprint faltan 31, el 79 % de ese promedio, así que es alcanzable. El riesgo está en dos frente a tratar: la prioridad automática de siniestros (HU-W2.2-01, con 8 puntos la historia más grande del sprint) y el cierre con tiempo del sprint 2 para poder testear en vivo en la rama main todo el recorrido del sprint 2 para evaluar su desempeño de forma temprana. 

### 2.3 Value chart

Cada historia tiene un valor de negocio según su tamaño y su prioridad, que puede ser *Must* (imprescindible) o *Should* (deseable). Las 51 historias del alcance suman 100 y el Sprint 2 vale 37,7. La serie 1 es el valor **planeado**, repartido de forma pareja en los 14 días; la serie 2, el **entregado**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 2"
    x-axis ["Inicio", "19-oct", "20-oct", "21-oct", "22-oct", "23-oct", "24-oct", "25-oct"]
    y-axis "Valor (de 100)" 0 --> 40
    line [0, 2.7, 5.4, 8.1, 10.8, 13.5, 16.2, 18.9]
    line [0, 0, 0, 0, 0, 0, 0, 20.4]
```

| Historias terminadas | Prioridad y tamaño | Valor |
|---|---|---|
| HU-M1.3-01, HU-M1.3-02, HU-W4.2-02, HU-M2.1-01 y HU-W4.1-01 | *Must* de 5 puntos | 5 × 2,8 = 14,0 |
| HU-W2.1-01 y HU-M2.2-01 | *Must* de 3 puntos | 2 × 1,7 = 3,4 |
| HU-W1.3-04 | *Should* de 5 puntos | 1,4 |
| HU-W1.1-03 y HU-W1.5-02 | *Should* de 3 puntos | 2 × 0,8 = 1,6 |
| **Total de la semana** | | **20,4** |

Valor acumulado del proyecto, semana a semana (serie 1 = planeado; serie 2 = real):

```mermaid
xychart-beta
    title "Valor de negocio acumulado del proyecto"
    x-axis ["Inicio", "Semana 1", "Semana 2", "Semana 3"]
    y-axis "Valor (de 100)" 0 --> 70
    line [0, 21.2, 42.3, 61.2]
    line [0, 23.2, 42.3, 62.7]
```

**Qué muestra.** La semana entregó 20,4 de valor, un 8 % más de lo planeado (18,9), y el proyecto lleva 62,7 de 100. Las tres historias *Should* del sprint ya están listas, así que todo el valor pendiente (17,3) está en las seis *Must* que faltan. Al completarlas, el proyecto tendrá sus 27 historias imprescindibles, como prevé el plan para el cierre de este sprint.

### 2.4 Release burndown (complementario)

El alcance comprometido del proyecto: 221 puntos en siete semanas. La serie 1 es el ideal. La serie 2 es lo real hasta la semana 3 y, desde la semana 4, una proyección con el promedio de 39,3 puntos por semana.

```mermaid
xychart-beta
    title "Release burndown (puntos pendientes del proyecto)"
    x-axis ["Inicio", "Sem 1", "Sem 2", "Sem 3", "Sem 4", "Sem 5", "Sem 6", "Sem 7"]
    y-axis "Puntos de historia" 0 --> 230
    line [221, 189.4, 157.9, 126.3, 94.7, 63.1, 31.6, 0]
    line [221, 179, 145, 103, 63.7, 24.3, 0, 0]
```

| Semana | Inicio | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 221 | 189,4 | 157,9 | 126,3 | 94,7 | 63,1 | 31,6 | 0 |
| Real | 221 | 179 | 145 | **103** | — | — | — | — |
| *Proyección* | | | | | *63,7* | *24,3* | *0* | *0* |

Quedan 103 puntos, 23,3 por debajo del ideal. De continuar este ritmo, el alcance se completaría en la semana 6, una antes del cierre previsto.

---

## 3. Tablero del proyecto

El Sprint 2 se gestiona en el [Product Backlog de GitHub Projects](https://github.com/users/leonelparrales22/projects/3). Cada historia es una tarjeta con su sprint, sus puntos, su prioridad y su responsable, y avanza por columnas: *Backlog* (sin empezar) → *Ready* (lista) → *In progress* → *In review* → *Done*. Para el seguimiento usamos tres vistas: *Backlog* (por estado), *Team items* (por responsable) e *Insights* (gráficas). Así se movió el tablero esta semana.

**1. Estado de las 16 historias del Sprint 2 al corte**

```mermaid
pie showData
    title Historias del Sprint 2 por columna del tablero
    "Done" : 10
    "Ready" : 1
    "Backlog" : 5
```

Las 10 tarjetas en *Done* son las 10 historias terminadas de la sección 1.2.

**2. Tarjetas que pasaron a *Done* esta semana**

| Tarjeta | Historia | Responsable | PRs que la completaron |
|---|---|---|---|
| [#102](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/102) | HU-M1.3-01 · Consulta de consentimientos en la app | Nicolás | backend [#223](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/223) · app [#30](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/30) |
| [#103](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/103) | HU-M1.3-02 · Revocación desde la app | Nicolás | backend [#224](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/224) · app [#31](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/31) |
| [#79](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/79) | HU-W2.1-01 · Radicación de siniestro | Cristhian | backend [#222](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/222) · portal [#33](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/33) |
| [#97](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/97) | HU-W4.2-02 · Revocación desde el portal | Cristhian | backend [#230](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/230) · portal [#35](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/35) |
| [#104](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/104) | HU-M2.1-01 · Fotos del siniestro con ubicación | Carlos | backend [#231](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/231) · app [#29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) y [#32](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/32) |
| [#105](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/105) | HU-M2.2-01 · Asistente guiado para radicar | Carlos | backend [#217](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/217) · app [#29](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/29) |
| [#94](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/94) | HU-W4.1-01 · Registro de auditoría | Leonel | backend [#227](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/227) · portal [#34](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/34) |
| [#70](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/70) | HU-W1.3-04 · Monitoreo de emisiones | Leonel | backend [#232](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/232) · portal [#36](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/36) |
| [#63](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/63) | HU-W1.1-03 · Formalización de la compra | Leonel | backend [#234](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/234) · portal [#41](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/41) |
| [#75](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/75) | HU-W1.5-02 · Renovación en línea | Leonel | backend [#235](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/235) · portal [#45](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/45) |

**3. Tarjetas nuevas.** El 24-oct se crearon dos tarjetas sin puntos para los ajustes del Sprint 1 que se hicieron esta semana, y las dos se cerraron el 25:

- [#219](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/219): bandeja y aceptaciones en base de datos (Nicolás).
- [#220](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/220): registro del asegurado contra AWS (Carlos).

**4. Tarjetas y PRs.** Cada PR identifica su historia con el código en el título, y 12 de los 20 PRs de historias enlazan además su tarjeta en la descripción, como el [PR #35 del portal](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/35) con la [tarjeta #97](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/issues/97).

---


## 4. Retrospectiva del Sprint 1 y plan de la semana 2

Al cierre del Sprint 1, el equipo acordó cuatro acciones de mejora y sacó una lección técnica. Así van:

| Acción acordada | Meta | Cómo va |
|---|---|---|
| Asignar las historias al inicio del sprint | Todas con responsable | **Cumplida:** las 16 historias tienen responsable |
| Aprobación de otro integrante antes de integrar | 100 % de los PRs de historias | **Cumplida:** Todos los PR han sido revisados e integrados por un miembro distinto al que hizo la modificación |
| Repartir el cierre de historias a lo largo del sprint | Ningún día con más del 30 % de los puntos | **Cumplida parcialmente:** Aunque se avanzo durante la semana, el domingo 25 concentró el 58 % de integraciones definitivas|
| Mantener la cobertura de la app | Más de 80 % de las líneas y más de 70 % de las decisiones (*if/else*) del código | **Por cumplir:** 78,0 % y 59,2 %. La app creció más de siete veces; el mínimo de 70 % que bloquea los PRs sí se cumple |
| Publicar las métricas desde el primer PR (lección técnica) | Cobertura del backend visible en cada ejecución | **Cumplida** con el PR [#225](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/225) |

**Lo que queda para la semana 2 (26-oct a 1-nov): 6 historias y 31 puntos, todas *Must*.**

| Historia | Responsable |
|---|---|
| Listado de consentimientos (HU-W4.2-01) | Nicolás |
| Prioridad automática de siniestros (HU-W2.2-01) | Cristhian |
| Evaluación y pago del siniestro (HU-W2.2-03) | Carlos |
| Notificación del pago automático (HU-M3.1-01), credenciales de socios (HU-W3.1-01) y pólizas sin conexión (HU-M1.2-01) | Maycol |

Leonel terminó las suyas y queda disponible para apoyar.

**Acciones de proceso para la semana 2**

1. Recuperar la revisión nocturna: aplicar las actualizaciones de librerías del portal y corregir las pruebas de interfaz de la app.
2. Llevar la cobertura de decisiones de la app por encima de 70 % y hacer que la cobertura del backend también bloquee los PRs que bajen de 70 %.

---

## 5. Video con evidencias

**Video de la semana:** [Sprint 2 · Semana 1](PEGAR-AQUÍ-EL-ENLACE-DEL-VIDEO)

El video recorre esta página en el mismo orden: Sprint Backlog y reparto, tablero, integración y despliegue continuo, PRs y flujo de trabajo, pruebas, revisión, gráficas de avance y plan de la semana 2.

[c-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[c-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3ACarlosARios+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[l-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[l-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Aleonelparrales22+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[m-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[m-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Amaycolan+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[n-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[n-m]: https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Anicolasjaramillocely99+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[cr-b]: https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
[cr-w]: https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged+author%3Acriscont17+merged%3A2026-10-19T00%3A00%3A00-05%3A00..2026-10-25T23%3A59%3A59-05%3A00
