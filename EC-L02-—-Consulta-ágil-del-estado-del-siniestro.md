## EC-L02 — Consulta ágil del estado del siniestro

### Contexto

El diseño consulta el estado del siniestro contra PostgreSQL como fuente primaria. Para evaluar el comportamiento bajo degradación de esa fuente, el servicio incorpora un timeout de lectura de **900 ms** y un mecanismo de *fallback* hacia Redis como caché de lectura. La meta del enunciado del caso es que el **P95 ≤ 2 s**, incluso cuando PostgreSQL se degrada.

El experimento introduce una latencia artificial en PostgreSQL mediante la variable `SIMULATED_DB_LATENCY_MS`, superior al timeout configurado, para forzar de manera controlada el escenario degradado y verificar que (a) la latencia se mantenga dentro de la meta y (b) la respuesta se marque correctamente como desactualizada (`stale=true`, `origen=redis`).

### 1. Infraestructura desplegada

| Recurso | Configuración | Función |
|---|---|---|
| **EC2** | Instancia única | Host que aloja el entorno de Docker Compose. |
| **Docker Compose** | 3 servicios | Orquesta el API de siniestros, PostgreSQL y Redis en el mismo host. |
| **API Go** | `:8080` | **Componente bajo prueba.** Recibe la consulta `GET /siniestros/{id}`, intenta leer de PostgreSQL respetando el timeout de 900 ms y, si se agota, hace *fallback* a Redis. |
| **PostgreSQL** | Fuente primaria | Almacena el estado real del siniestro. Latencia artificial inyectada vía `SIMULATED_DB_LATENCY_MS`. |
| **Redis** | Caché de lectura | Mantiene la última versión disponible del siniestro para servirla cuando PostgreSQL se degrada. |
| **JMeter** | Generador de carga externo | Ejecuta las solicitudes contra el endpoint y produce el Aggregate Report. |

Parámetros fijos de configuración:

```
SIMULATED_DB_LATENCY_MS = 1500 ms
DB_QUERY_TIMEOUT_MS     = 900 ms
```

### 2. Combinación ejecutada

| # | Escenario | Latencia inyectada | Timeout | Solicitudes | Objetivo |
|---|---|---|---|---|---|
| 1 | Degradado | 1500 ms | 900 ms | 500 | Verificar que el fallback a Redis mantenga P95 ≤ 2 s y marque la respuesta como `stale` |

### 3. Resultados

**Aggregate Report — JMeter**
<img width="2376" height="638" alt="image" src="https://github.com/user-attachments/assets/9040a10a-1482-4e8c-97b1-11093723f879" />
<img width="2558" height="350" alt="image" src="https://github.com/user-attachments/assets/f400ef1b-ed47-4f7f-a707-981589b96ac5" />

| Métrica | Valor |
|---|---|
| Samples | 500 |
| Average | 1021 ms |
| P95 | **1121 ms** |
| P99 | 1219 ms |
| Max | 1371 ms |
| Min | ~990 ms |
| Error % | 0 % |
| Throughput | 25 req/s |

Los umbrales definidos (P95 ≤ 2000 ms, 0 % de errores) se cumplieron en la ejecución. El margen respecto a la meta fue de **865 ms** (1135 ms obtenidos vs. 2000 ms objetivo).

**Evidencia funcional — Response Body**

<img width="2112" height="463" alt="image" src="https://github.com/user-attachments/assets/54f7aad0-3ee0-4a33-9f60-2a83bdc813cd" />

```json
{
  "id": "6bd52e56-6db6-41a3-bd0d-a753ec95bf2a",
  "poliza_id": "bce9fcce-04bf-4be7-b4ca-1f4ff079c83f",
  "prioridad": 1,
  "estado_actual": "abierto",
  "actualizado_en": "2026-09-14T01:23:08.614773Z",
  "stale": true,
  "origen": "redis"
}
```

El comportamiento `stale=true` / `origen=redis` se presentó consistentemente en las 500 solicitudes evaluadas.

### 4. Hallazgos

**El timeout de 900 ms determina el punto de corte, no la latencia inyectada.** La latencia artificial fue de 1500 ms, pero el servicio abandona la espera a PostgreSQL a los 900 ms y continúa con Redis. Esto explica que el mínimo observado (~990 ms) sea cercano al timeout más el tiempo de lectura de Redis, y no a los 1500 ms completos.

**El fallback a Redis es consistente.** Las 500 solicitudes retornaron `stale=true` y `origen=redis`, confirmando que el mecanismo de degradación se activa de forma predecible ante la condición forzada.

**La meta de P95 se cumple con margen amplio.** P95 = 1135 ms frente a una meta de 2000 ms, es decir, un margen de 865 ms (aproximadamente 43 % por debajo del límite).

**Sin errores durante la degradación.** 0 % de error en las 500 solicitudes indica que el mecanismo de fallback evita que la degradación de PostgreSQL se traduzca en fallas visibles para el cliente.

### 5. Conclusiones

1. **La hipótesis del escenario degradado queda confirmada.** El timeout de 900 ms hacia PostgreSQL, combinado con el fallback a Redis, mantiene el P95 (1135 ms) por debajo de la meta de 2 s y comunica correctamente el estado desactualizado del dato.
2. **El punto de corte es el timeout, no la latencia de la fuente degradada.** Cualquier latencia de PostgreSQL superior a 900 ms produce el mismo comportamiento observado; el valor de 1500 ms fue solo el mecanismo para forzarlo de manera reproducible.
3. **El fallback no introduce errores.** Las 500 solicitudes se resolvieron exitosamente, con `stale=true` como señal explícita de que el dato proviene de caché.

### 6. Impacto en la arquitectura

| Decisión | Resultado | Evidencia |
|---|---|---|
| Timeout de lectura de 900 ms hacia PostgreSQL | **Se conserva** | P95 = 1135 ms, dentro de la meta de 2 s |
| Fallback a Redis con marca `stale=true` | **Se conserva** | Presente de forma consistente en las 500 respuestas, sin errores |
