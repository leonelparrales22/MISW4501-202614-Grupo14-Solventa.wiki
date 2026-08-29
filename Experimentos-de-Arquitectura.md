# Experimentos de arquitectura — Semanas 4-5

Este documento consolida el diseño de los experimentos de arquitectura del equipo (Semana 4: diseño; Semana 5: cierre y evidencia). Cada experimento formula una **hipótesis de diseño** sobre un **punto de sensibilidad** real — una decisión de arquitectura sobre la que el equipo tiene incertidumbre — nunca la validación de que una herramienta o producto ya probado por la industria funciona.

Distribución del equipo (5 experimentos: 3 de Disponibilidad, 2 de Latencia):

| Experimento | Atributo | Responsable |
|---|---|---|
| EC-D01 — Circuit breaker + caché de perfil | Disponibilidad | Leonel |
| EC-D02 — Cobro idempotente con reintentos | Disponibilidad | Leonel |
| (por definir) | Disponibilidad | Cristhian / Nicolás |
| (por definir) | Latencia | Carlos |
| (por definir) | Latencia | Maycol |

---

## Experimento EC-D01: Circuit breaker + caché de perfil de riesgo

**Historia de arquitectura relacionada:** [HA-D01 — Oferta continua ante caída de la fuente de datos externa](Historias-de-usuario-y-Historias-de-arquitectura#ha-d01-oferta-continua-ante-caída-de-la-fuente-de-datos-externa) · Escenario de calidad [EC-D01](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d01-continuidad-de-la-oferta-y-suscripción-con-fuente-de-datos-caída)

### 1. Propósito y resultado esperado

Determinar la combinación de **umbral del circuit breaker** (número de fallos/latencia que dispara la apertura) y **TTL de la caché de perfil de riesgo** (`Perfil_Riesgo_Cache`, ver [Modelo de Información](VisArquitectura#111-modelo-de-entidades-diagrama-er)) que permite que el 100 % de las solicitudes de oferta reciban respuesta (normal o degradada) durante una caída simulada de Open Finance, sin exceder el presupuesto de latencia de 700 ms por dependencia externa. Resultado esperado: una configuración de umbral + TTL respaldada por datos, documentada como decisión de arquitectura (ADR), no una suposición.

### 2. Estimación de recursos necesarios

- 1 integrante (Leonel), ~10-12 horas durante la Semana 5 para la ejecución y el análisis.
- Ambiente Docker Compose local o Test-CI con Testcontainers (ver `frameworks.md`).
- Cuenta/crédito de prueba en AWS no requerida para este experimento (se ejecuta local/CI, no contra infraestructura productiva).

### 3. Elementos de arquitectura a implementar

- Servicio de originación (stub mínimo del endpoint de cotización/oferta) con cliente HTTP hacia el adaptador de Open Finance.
- Adaptador de integración externa con circuit breaker configurable (umbral de fallos, timeout, ventana de recuperación).
- Caché de perfil de riesgo sobre Redis (TTL configurable) con lógica de fallback a "perfil actuarial base" cuando no hay entrada en caché.
- Stub de Open Finance detrás de Toxiproxy, para inyectar caída total y latencia > 700 ms de forma controlada.

### 4. Punto de sensibilidad

La decisión crítica no es *si* un circuit breaker funciona (ya probado por la industria), sino **dónde fijar su umbral y el TTL de la caché** para que la app degrade sin que el cliente perciba error, sin servir datos demasiado obsoletos, y sin que el circuit breaker "aletee" (abra/cierre repetidamente) bajo latencia intermitente. Esa combinación es la incertidumbre real del equipo.

### 5. Patrones y tácticas de arquitectura a validar

- **Circuit breaker** (táctica de detección/recuperación de fallas).
- **Caché con fallback degradado** (perfil en caché → perfil actuarial base).
- **Timeout presupuestado** (120 ms por dependencia, timeout duro a 700 ms, según el enunciado del caso).

### 6. Componentes/microservicios involucrados y comportamiento esperado

| Componente | Comportamiento esperado durante la falla |
|---|---|
| Servicio de originación | Continúa respondiendo el journey de oferta sin error visible; marca la oferta como `provisional`. |
| Adaptador de integración externa (circuit breaker) | Abre tras el umbral configurado; deja de intentar contra Open Finance hasta la ventana de recuperación; cierra al detectar recuperación. |
| Caché de perfil de riesgo (Redis) | Sirve el último perfil válido (< 30 días) o señala ausencia para caer al perfil actuarial base. |

### 7. Conectores requeridos y comportamiento esperado

- Conector HTTP síncrono `Servicio de originación → Adaptador de integración externa`, con timeout duro a 700 ms.
- Conector `Adaptador → Stub de Open Finance` vía Toxiproxy (inyección de latencia/caída).
- Conector `Servicio de originación ↔ Redis` (lectura/escritura de caché), sin timeout agresivo (falla de caché no debe bloquear el journey).

### 8. Ficha de tecnología

| Ítem | Tecnología |
|---|---|
| Lenguaje / runtime | Go (`net/http/httptest` + Testify, per `frameworks.md`) |
| Caché | Redis (ElastiCache en despliegue; contenedor Redis local en el experimento) |
| Inyección de fallos | Toxiproxy |
| Generación de carga | k6 (carga concurrente simulando el pico de EC-L01, para que el experimento sea representativo del tráfico real) |
| Orquestación del experimento | Docker Compose / Testcontainers-Go |
| Análisis de resultados | Métricas de k6 (p95/p99, % de respuestas con oferta) + logs de apertura/cierre del circuit breaker |

### 9. Distribución de actividades

| Actividad | Responsable |
|---|---|
| Implementar stub de originación + adaptador con circuit breaker | Leonel |
| Configurar Toxiproxy y guion de falla (caída total + latencia > 700 ms) | Leonel |
| Ejecutar matriz de pruebas (umbral × TTL) con k6 | Leonel |
| Documentar resultados y ADR de la configuración elegida | Leonel |

---

## Experimento EC-D02: Cobro idempotente con reintentos

**Historia de arquitectura relacionada:** [HA-D02 — Cobro de la prima sin pérdida ante caída de la pasarela de pago](Historias-de-usuario-y-Historias-de-arquitectura#ha-d02-cobro-de-la-prima-sin-pérdida-ante-caída-de-la-pasarela-de-pago) · Escenario de calidad [EC-D02](Escenarios-de-calidad-y-arbol-de-utilidad#ec-d02-cobro-de-la-prima-con-pasarela-de-pago-caída)

### 1. Propósito y resultado esperado

Validar que la política de reintentos con backoff e idempotencia sobre `Intento_Cobro` (ver [Modelo de Información](VisArquitectura#111-modelo-de-entidades-diagrama-er)) garantiza **exactamente un cobro exitoso por aceptación** —ninguno perdido, ninguno duplicado— ante una caída de la pasarela de pago, incluyendo el caso de reintentos concurrentes (dos workers procesando la misma aceptación a la vez). Resultado esperado: la política de backoff (intervalos, número máximo de intentos dentro de la ventana de 24 h) documentada con evidencia de cero duplicados y cero pérdidas.

### 2. Estimación de recursos necesarios

- 1 integrante (Leonel), ~8-10 horas durante la Semana 5.
- Ambiente Docker Compose local o Test-CI con Testcontainers.

### 3. Elementos de arquitectura a implementar

- Tabla/entidad `Intento_Cobro` con `idempotency_key` única (constraint de unicidad a nivel de base de datos, no solo aplicativo).
- Cola de reintentos con backoff exponencial (in-process o vía RabbitMQ, a decidir en el experimento).
- Stub de pasarela de pago detrás de Toxiproxy, simulando caída total y respuestas ambiguas (timeout sin confirmar si el cobro se procesó o no — el caso más peligroso para duplicidad).

### 4. Punto de sensibilidad

La incertidumbre real no es si un mecanismo de reintentos con idempotencia "funciona" en general, sino **cómo se comporta bajo el caso ambiguo**: la pasarela no responde a tiempo pero el cobro sí se procesó del lado del proveedor. Ahí es donde un diseño ingenuo duplica el cobro. El experimento debe demostrar que la clave de idempotencia (no solo el reintento) evita la duplicación incluso en ese escenario, y que dos workers concurrentes procesando la misma aceptación no generan dos cobros.

### 5. Patrones y tácticas de arquitectura a validar

- **Idempotencia mediante clave única** (constraint de base de datos, no solo verificación aplicativa).
- **Reintentos con backoff exponencial** dentro de una ventana acotada (24 h).
- **Excepción visible** cuando la ventana vence sin éxito (pasa a gestión manual, HU-W1.3-04).

### 6. Componentes/microservicios involucrados y comportamiento esperado

| Componente | Comportamiento esperado durante la falla |
|---|---|
| Servicio de originación (módulo de cobro) | Persiste la aceptación antes de intentar el cobro; nunca pierde una aceptación aunque la pasarela esté caída. |
| Cola/worker de reintentos | Reintenta con backoff creciente; respeta la `idempotency_key`; dos ejecuciones concurrentes del mismo intento no producen dos cobros. |
| Base de datos (`Intento_Cobro`) | El constraint de unicidad sobre `idempotency_key` es la última línea de defensa contra duplicados, incluso si la lógica de aplicación falla. |

### 7. Conectores requeridos y comportamiento esperado

- Conector `Servicio de originación → Adaptador de pasarela de pago`, con `idempotency_key` propagada en cada request (si la pasarela la soporta) y con timeout que distingue "no responde" de "respondió con error".
- Conector interno `Servicio de originación ↔ Intento_Cobro` (transacción atómica: no se marca "pagado" sin confirmación explícita).

### 8. Ficha de tecnología

| Ítem | Tecnología |
|---|---|
| Lenguaje / runtime | Go (`net/http/httptest` + Testify) |
| Base de datos | PostgreSQL (constraint `UNIQUE` sobre `idempotency_key`), vía Testcontainers |
| Inyección de fallos | Toxiproxy (caída total + timeout ambiguo) |
| Generación de carga concurrente | k6 (simular dos workers/reintentos concurrentes sobre la misma aceptación) |
| Análisis de resultados | Conteo de cobros por `aceptacion_id` (debe ser siempre 1), logs de reintentos |

### 9. Distribución de actividades

| Actividad | Responsable |
|---|---|
| Modelar `Intento_Cobro` con constraint de idempotencia | Leonel |
| Implementar worker de reintentos con backoff | Leonel |
| Configurar Toxiproxy (caída total + timeout ambiguo) | Leonel |
| Ejecutar prueba de concurrencia (dos workers, misma aceptación) | Leonel |
| Documentar resultados y ADR de la política de reintentos elegida | Leonel |
