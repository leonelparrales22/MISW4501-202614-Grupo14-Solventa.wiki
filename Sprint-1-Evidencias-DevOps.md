

# Evidencias de avance DevOps

Evidencias del Sprint 1 sobre los tres repositorios del proyecto. Todas las cifras de esta página se
pueden comprobar abriendo los enlaces.

| Repositorio | Responsable principal | Contenido |
|---|---|---|
| [MISW4501-202614-Grupo14-Solventa](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa) | Leonel Parrales | Microservicios en Go, infraestructura como código y *stubs* |
| [MISW4501-202614-Grupo14-Solventa-FrontWeb](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb) | Nicolás Jaramillo | Portal web en Angular |
| [MISW4501-202614-Grupo14-Solventa-Movil](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil) | Carlos Ríos | Cliente móvil en Kotlin y Compose |

---

## 1. Commits y *pull requests*

**Sesenta y cuatro *pull requests* fusionados en el sprint, sin una sola rama integrada directamente a
`develop` o a `main`.**

| Repositorio | PR fusionados | Enlace |
|---|---|---|
| Servicios (Backend) | 29 | [`is:pr is:merged`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged) |
| Portal web (Frontend)| 15 | [`is:pr is:merged`](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pulls?q=is%3Apr+is%3Amerged) |
| Cliente móvil | 20 | [`is:pr is:merged`](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged) |

Cada repositorio tiene una plantilla de *pull request* que el autor diligencia: historia, pantallas del
prototipo, qué cambia, cómo probarlo y una lista de verificación. Un ejemplo representativo del cuerpo
que se exige:

- [Servicios · PR #203 — Desplegar en AWS el cobro de la prima, la bandeja y el documento contractual](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/203):
  resumen, qué incluye, decisiones tomadas con su alternativa descartada, cómo se verificó y notas
  dirigidas por nombre a cada revisor.
- [Cliente móvil · PR #19 — Autenticar contra el *user pool* permanente de Cognito](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pull/19)
- [Portal web · PR #21 — Capturar el medio de pago en la pantalla E4](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/pull/21)

Los mensajes de *commit* siguen Conventional Commits con el dominio de negocio como alcance y el
identificador de la historia: `feat(origination): capturar el medio de pago antes de cobrar la prima
(HU-W1.3-02)`.

---

## 2. Flujo de trabajo y estrategia de versionamiento

### Ramas

`main` (entrega evaluable) ← `develop` (integración del sprint) ← rama de trabajo nombrada por el
identificador de la historia. Las ramas de trabajo se integran a `develop` con *squash*, de modo que
cada historia queda en un *commit*; `develop` se integra a `main` con *merge commit*, para conservar la
ascendencia entre las dos ramas de larga vida.

El flujo está escrito y versionado, no acordado de palabra: `docs/flujo-de-trabajo.md` en el cliente
móvil y `docs/arquitectura.md` en el portal web.

### Reglas que lo hacen cumplir

| Repositorio | `develop` | `main` |
|---|---|---|
| Cliente móvil | PR obligatorio, verificaciones requeridas, historia lineal, sin borrado ni reescritura | PR obligatorio, verificaciones requeridas, sin borrado ni reescritura |
| Portal web | PR obligatorio, verificaciones requeridas, historia lineal, sin borrado ni reescritura | PR obligatorio, verificaciones requeridas, sin borrado ni reescritura |
| Servicios | Sin *ruleset* configurado; la práctica se sostiene por convención y lo acreditan los 29 PR fusionados con revisión | Sin *ruleset* configurado |

Configurar las reglas en el repositorio de servicios queda identificado como mejora para el Sprint 2.

Un episodio del cierre del sprint muestra que las reglas se aplican de verdad y no son decorativas: la
historia lineal exigida en `develop` impide los *merge commits*, de modo que la integración del Sprint 1
tuvo que hacerse por una rama de entrega creada desde `main`, dejando `develop` como su ancestro. Está
documentado en el [PR de la entrega](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+base%3Amain).

### Versionamiento de los artefactos

| Artefacto | Estrategia |
|---|---|
| APK del cliente móvil | [Releases](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/releases): `v0.1.0` fija la entrega del sprint y `produccion-demo` es un Release permanente que el *pipeline* actualiza en cada integración a `main`. El archivo lleva el SHA del *commit* en el nombre |
| Imágenes de contenedor | Etiqueta igual al SHA del *commit*, sobre repositorios de ECR declarados `IMMUTABLE`: una etiqueta nunca se sobrescribe, así que un SHA es siempre la misma imagen y volver atrás es redesplegar una etiqueta anterior, no reconstruir |
| Versión desplegada | Parámetro de SSM `/solventa/production-demo/image-tag`, que el despliegue continuo actualiza y el encendido del ambiente lee |

La decisión y sus alternativas están en
[`infra/terraform/bootstrap/cd-ecr/README.md`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/blob/develop/infra/terraform/bootstrap/cd-ecr/README.md).

---

## 3. Ejecución de pruebas

### Integración continua

Cada *pull request* ejecuta análisis estático, construcción y pruebas. El PR no se puede fusionar si
alguna falla.

| Repositorio | Flujo de trabajo | Última corrida en verde sobre `main` |
|---|---|---|
| Cliente móvil | CI · Cliente móvil | [Corrida 39194753631](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/actions/runs/39194753631) |
| Servicios | `backend-ci` | [Corrida 39193062211](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/actions/runs/39193062211) |
| Portal web | CI · Cliente web | [Corrida 39191209382](https://github.com/nicolasjaramillocely99/MISW4501-202614-Grupo14-Solventa-FrontWeb/actions/runs/39191209382) |

Cada corrida publica sus reportes como artefactos descargables. La del cliente móvil deja
`reporte-lint`, `pruebas-unitarias` y `cobertura-unitarias`, además del APK.

### La cobertura es una compuerta, no un reporte

El umbral del **70 %** está configurado como condición de fusión en los tres repositorios: por debajo de
esa cifra el *pull request* queda bloqueado. No se trata de publicar un número, sino de impedir la
integración cuando no se alcanza.

### Qué se prueba, y dónde

| Tipo | Dónde |
|---|---|
| Unitarias | Los tres repositorios, en cada *pull request* |
| **Sobre base de datos real** | Servicios: las pruebas de almacenamiento levantan PostgreSQL en contenedor con *testcontainers*, de modo que se verifican las restricciones de la tabla y no una simulación |
| **En dispositivo físico** | Cliente móvil: el almacenamiento cifrado de la sesión y la renovación contra el *user pool* real se ejecutan en un Moto G20, no en emulador |
| De interfaz y accesibilidad | Portal web: Playwright con axe-core, que falla ante cualquier violación de accesibilidad |
| Nocturnas | Cliente móvil y portal web, en flujos de trabajo aparte del de integración |
| De resiliencia | Servicios: el experimento de HA-D02 verifica que no se pierdan ni se dupliquen cobros con la pasarela caída |

### Cifras del cierre

| Repositorio | Pruebas |
|---|---|
| Cliente móvil | 84 unitarias y 7 instrumentadas en dispositivo, 0 fallos, cobertura 72,4 % |
| Servicios | 38 paquetes en verde; cobertura de 87,0 % en el adaptador de PostgreSQL y 94,3 % en el módulo de cobro |
| Portal web | 603 unitarias y 74 de extremo a extremo al cierre de HU-W1.3-02, 0 fallos |

---

## 4. Revisión por pares

Los *pull requests* del repositorio de servicios se aprueban explícitamente antes de fusionarse:
[`is:pr is:merged review:approved`](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved).

El caso que mejor muestra para qué sirve la revisión es la cadena entre dos *pull requests*:

1. En el [PR #203](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/203), quien
   revisó dejó dos observaciones dirigidas por nombre al autor de la historia HU-W1.3-02.
2. De ahí salió el [PR #205](https://github.com/leonelparrales22/MISW4501-202614-Grupo14-Solventa/pull/205),
   que corrige un defecto con consecuencias reales: reanudar un cobro que nunca tuvo medio de pago
   llamaba a la pasarela sin token y, con la pasarela simulada, **confirmaba un pago inexistente y
   activaba la cobertura con su póliza**.

Es decir, la revisión no produjo comentarios de forma: encontró un defecto funcional y generó una
corrección rastreable, con sus pruebas.

---

## 5. Revisión automática de código

| Mecanismo | Dónde |
|---|---|
| Análisis estático en cada PR | `ktlint` y Android Lint en el cliente móvil, `golangci-lint` en los servicios, ESLint en el portal web |
| Formato verificado | `gofmt` en los servicios; el análisis estático falla ante un archivo sin formatear |
| Validación de infraestructura | `terraform fmt`, `terraform validate` y pruebas de los módulos de Terraform |
| Dependencias | Dependabot semanal en los tres repositorios: [9 actualizaciones fusionadas en el cliente móvil](https://github.com/CarlosARios/MISW4501-202614-Grupo14-Solventa-Movil/pulls?q=is%3Apr+is%3Amerged+author%3Aapp%2Fdependabot) |

---

