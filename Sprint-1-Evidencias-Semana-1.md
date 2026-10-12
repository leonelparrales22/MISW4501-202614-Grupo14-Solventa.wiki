**Grupo 14 — Solventa** · Proyecto Final 2 · **Sprint 1, semana 1** (05 – 11 oct 2026) · Corte de datos: domingo 11 oct 2026, 21:30 (GMT-5).

Fuentes: [Product Backlog](https://github.com/users/leonelparrales22/projects/3) (campos `Sprint` y `Estimate`), [Gestión del Proyecto](https://github.com/users/leonelparrales22/projects/5), las fechas de *merge* de los pull requests y las corridas de GitHub Actions de los tres repositorios. Puntos de historia y valor de negocio según el [plan de trabajo por sprints](Plan-de-trabajo-por-sprints).

| Indicador | Planeado semana 1 | Real semana 1 |
|---|---|---|
| Puntos de historia terminados | 38 SP (mitad de 76) | **42 SP** (6 ítems) |
| SP restantes del sprint | 38 SP | **34 SP** |
| Valor de negocio entregado (de 100) | 21,2 | **23,2** |

Un ítem cuenta como terminado cuando su PR está integrado en `develop` con el pipeline en verde (*Definition of Done* del [AGENTS.md](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/AGENTS.md)).

---

## 1. Sprint backlog y asignación por integrante

### Historias del sprint 1 (76 SP · valor 42,3)

| # | ID | Historia | SP | Valor | Responsable | Estado al corte | Evidencia |
|---|---|---|---|---|---|---|---|
| 1 | HU-W1.2-01 | Consentimiento en el flujo del crédito | 3 | 1,7 | — | Por hacer (semana 2) | — |
| 2 | HA-L01 | Cotización embebida rápida bajo tráfico pico | 8 | 4,4 | Nicolás Jaramillo | ✅ Terminado 11-oct | [backend #182](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/182) |
| 3 | HA-D01 | Oferta continua ante caída de la fuente de datos externa | 8 | 4,4 | Leonel Parrales | ✅ Terminado 10-oct | [backend #179](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/179) |
| 4 | HU-W1.2-02 | Cálculo del perfil de riesgo individualizado | 8 | 4,4 | Cristhian Contreras | ✅ Terminado 11-oct | [backend #186](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/186) · [web #11](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/11) |
| 5 | HU-W1.2-03 | Oferta personalizada en el flujo de originación | 5 | 2,8 | — | Por hacer (semana 2) | — |
| 6 | HU-W1.3-01 | Aceptación de la oferta y disparo de la emisión | 5 | 2,8 | Maycol Avendaño | ✅ Terminado 11-oct | [backend #187](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/187) |
| 7 | HA-D02 | Cobro de la prima sin pérdida ante caída de la pasarela | 5 | 2,8 | — | Por hacer (semana 2) | — |
| 8 | HU-W1.3-02 | Cobro de la prima y activación de la cobertura | 5 | 2,8 | — | Por hacer (semana 2) | — |
| 9 | HU-W1.3-03 | Documento contractual y notificación | 3 | 1,7 | Maycol Avendaño | Por hacer (semana 2) | — |
| 10 | HA-S01 | Autenticación y autorización por roles | 5 | 2,8 | Nicolás Jaramillo | ✅ Terminado 11-oct | [backend #183](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/183) · [web #10](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/10) |
| 11 | HU-W1.1-01 | Cotización asistida por asesor | 5 | 2,8 | — | Por hacer (semana 2) | — |
| 12 | HU-W1.1-02 | Bandeja de solicitudes a decisión humana | 5 | 2,8 | — | Por hacer (semana 2) | — |
| 13 | HU-M1.1-01 | Registro con verificación de identidad (KYC) | 8 | 4,4 | Carlos Ríos | ✅ Terminado 10-oct | [mobile #1](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile/pull/1) |
| 14 | HU-M1.1-02 | Autenticación con biometría del dispositivo | 3 | 1,7 | — | Por hacer (semana 2) | — |

### Tareas técnicas de la semana 1 (sin puntos de historia)

| Tarea | Responsable | Estado | Evidencia |
|---|---|---|---|
| Repositorio y estructura de carpetas · backend | Cristhian Contreras | ✅ | [backend #177](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/177) · [#178](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/178) |
| Repositorio, estructura y CI · web (T1, T3, T7) | Nicolás Jaramillo | ✅ | [FrontWeb](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb) · [#9](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/9) |
| Repositorio, estructura y CI · móvil (T1, T3, T7) | Carlos Ríos | ✅ | [Mobile](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile) |
| Despliegue continuo · móvil (T5: APK por *tag*) | Carlos Ríos | ✅ | [mobile #2](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile/pull/2) · release `v0.1.0` |
| Estado remoto de Terraform (T4) | Nicolás Jaramillo | ✅ | [backend #181](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/181) |
| Propuesta de `AGENTS.md` (GitFlow y reglas de calidad) | Cristhian Contreras | ✅ | [AGENTS.md](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/AGENTS.md), replicado en web y móvil |
| Asignación de roles en AWS | Carlos Ríos | ✅ | IAM: un usuario por integrante (`cristhian`, `leonel`, `maycol`, `nicolas`) en un grupo con sus permisos, sin uso de la cuenta raíz, y un usuario `carlos-cli` para el acceso programático (CLI y base del CD) |
| Configuración del pipeline de GitHub (CI/CD backend y web) | Maycol Avendaño | ✅ CI · 🔄 CD en revisión | CI activo: [backend-ci](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/workflows/backend-ci.yml) · [CI web](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions). El CD de backend y web está en revisión |

---

## 2. Sprint burndown

SP restantes del sprint 1 al cierre de cada día. Serie 1 = **ideal** (76 → 0 en 14 días, 5,43 SP/día); serie 2 = **real**.

```mermaid
xychart-beta
    title "Sprint 1 · Burndown semana 1 (SP restantes)"
    x-axis ["Inicio", "05-oct", "06-oct", "07-oct", "08-oct", "09-oct", "10-oct", "11-oct"]
    y-axis "Puntos de historia" 0 --> 80
    line [76, 70.6, 65.1, 59.7, 54.3, 48.9, 43.4, 38.0]
    line [76, 76, 76, 76, 76, 76, 60, 34]
```

| Día | Inicio | 05 | 06 | 07 | 08 | 09 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|
| Ideal | 76 | 70,6 | 65,1 | 59,7 | 54,3 | 48,9 | 43,4 | 38,0 |
| Real | 76 | 76 | 76 | 76 | 76 | 76 | 60 | 34 |

**Lectura.** De lunes a viernes la curva real queda plana: esos días se montaron los tres repositorios, la estructura de carpetas, los pipelines y el `AGENTS.md`, tareas técnicas sin puntos de historia que son condición de la *Definition of Done*. Con esa base lista, el sábado y el domingo se integraron 6 historias (42 SP) y la curva cerró la semana 4 SP por debajo de la línea ideal. Riesgo para la semana 2: los 34 SP restantes incluyen la cadena cobro → emisión (HA-D02, HU-W1.3-02 y HU-W1.3-03), que es secuencial.

---

## 3. Gráfica de velocidad

SP planeados contra SP terminados en la semana.

```mermaid
xychart-beta
    title "Velocidad · Sprint 1"
    x-axis ["S1 planeado", "S1 real"]
    y-axis "Puntos de historia" 0 --> 45
    bar [38, 42]
```

| Semana | Planeado | Terminado | Cumplimiento |
|---|---|---|---|
| Semana 1 | 38 SP | 42 SP | 111 % |

---

## 4. Gráfica de valor

Valor de negocio acumulado (sobre 100 del proyecto; el sprint 1 aporta 42,3). Serie 1 = **planeado** (42,3 repartido en 14 días); serie 2 = **real**.

```mermaid
xychart-beta
    title "Valor de negocio acumulado · Sprint 1"
    x-axis ["Inicio", "05-oct", "06-oct", "07-oct", "08-oct", "09-oct", "10-oct", "11-oct"]
    y-axis "Valor (de 100)" 0 --> 45
    line [0, 3.0, 6.0, 9.1, 12.1, 15.1, 18.1, 21.2]
    line [0, 0, 0, 0, 0, 0, 8.8, 23.2]
```

| Ítem terminado | Valor |
|---|---|
| HA-D01 | 4,4 |
| HU-M1.1-01 | 4,4 |
| HA-L01 | 4,4 |
| HU-W1.2-02 | 4,4 |
| HA-S01 | 2,8 |
| HU-W1.3-01 | 2,8 |
| **Total entregado** | **23,2 / 100** (55 % del valor del sprint 1) |

---

## 5. Evidencias DevOps

### Integración y despliegue continuo

| Repositorio | Pipelines | Última corrida en `develop` |
|---|---|---|
| [Backend (Go)](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions) | `backend-ci`: golangci-lint (con `depguard` para el aislamiento entre servicios) → build → pruebas unitarias e integración con cobertura | ✅ [run](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/38191669796) |
| [Web (Angular)](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions) | `CI · Cliente web`: ESLint → build → Vitest con cobertura · `E2E nocturno`: Playwright + axe-core · Dependabot | ✅ [run](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/38191712976) |
| [Móvil (Kotlin)](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile/actions) | `CI · Cliente móvil`: lint → build → unitarias con compuerta Kover ≥ 70 % · `Instrumentadas nocturnas` · **`Publicar APK` (CD por *tag*)** | ✅ [run](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile/actions/runs/38183841581) · APK `v0.1.0` publicado |

El despliegue continuo del backend (ECS Fargate vía Terraform) y de la web queda para la semana 2; el estado remoto de Terraform (T4) ya está creado.

### Flujo de trabajo y versionamiento

GitFlow definido en el `AGENTS.md` de cada repositorio:

```text
feature/<id-historia>-<descripción> · fix/* · chore/*  ──(PR, squash)──▶  develop  ──(PR, merge commit)──▶  main
```

- Cada historia se desarrolla en una rama propia, por ejemplo `feature/HA-D01-continuous-offer-source-outage`.
- El título del PR es el commit final, en formato Conventional Commits y con el ID de la historia, por ejemplo `feat(origination): … (HA-D01)`.
- Ningún PR se integra con el pipeline en rojo.
- El móvil versiona sus entregables con *tags* semánticos (`v0.1.0`).

### Commits y pull requests por integrante (semana 1)

| Integrante | PRs integrados | Repositorios |
|---|---|---|
| Nicolás Jaramillo | 5 | backend #181, #182, #183 · web #9, #10 |
| Cristhian Contreras | 4 | backend #177, #178, #186 · web #11 |
| Carlos Ríos | 3 | mobile #1, #2, #3 |
| Leonel Parrales | 1 | backend #179 |
| Maycol Avendaño | 1 | backend #187 |

Historial completo: [backend](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/commits/develop) · [web](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/commits/develop) · [móvil](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile/commits/develop).

### Ejecución de pruebas

Según la [estrategia de pruebas](Estrategia-de-Pruebas-v-1.2):

| Componente | Resultado en CI |
|---|---|
| Backend | Cobertura por paquete de lo construido: `origination` 92–100 % (`profiling` 98,2 %, `domain` 100 %, `adapters/http` 98,1 %, `adapters/redis` 92 %+), `pkg/security` 99,6 %. Pruebas de integración de `origination` en verde. Los servicios aún sin código (`claims`, `partners`, `audit`, `notifications`) solo tienen su `main` de arranque. |
| Web | 185 pruebas en 30 archivos, todas en verde. Cobertura: 99,34 % de sentencias, 97,56 % de ramas, 96,69 % de funciones y 99,37 % de líneas. |
| Móvil | Pruebas unitarias en verde con la compuerta Kover ≥ 70 % superada. |
| Resiliencia (HA-D01) | Escenario `tests/resilience/ha-d01` con Docker Compose, Toxiproxy y k6: caída total de Open Finance, latencia de 900 ms y recuperación. |
| Latencia (HA-L01) | Secuencia k6 parametrizada y resultados registrados en *staging*. |

### Revisión por pares y revisión automática (opcionales)

- **Revisión por pares:** los PRs de HA-L01 (#182), HA-S01 (#183) y HU-W1.3-01 (#187) tienen aprobación formal de otro integrante; el PR mobile #3 tuvo revisión automática de GitHub Copilot. Para la semana 2 queda como regla que ningún PR se integre sin al menos una aprobación.
- **Revisión automática:**
  - golangci-lint (con `depguard`) en el backend.
  - ESLint en la web.
  - Android Lint en el móvil.
  - Dependabot en la web, que abre PRs automáticos de actualización de dependencias.
  - GitHub Copilot como revisor automático de PRs ([mobile #3](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Mobile/pull/3)).
