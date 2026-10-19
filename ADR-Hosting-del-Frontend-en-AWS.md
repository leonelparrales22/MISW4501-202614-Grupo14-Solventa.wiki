# ADR: Hosting del Frontend en AWS

| Campo | Detalle |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-10-18 |
| Sección | Proyecto Final 2 · Semana 2 (Sprint 1) |
| Aprobadores | Carlos A. Ríos P., Cristhian S. Contreras B., Leonel A. Parrales M., Maycol S. A. Niño, Nicolás J. Jaramillo C. |

## Contexto

La citación del miércoles exige que todo lo que se muestre esté desplegado en la nube. El backend ya corre en AWS, pero ninguna HU del Sprint 1, 2 o 3, ni las tareas técnicas T4 y T5, contempla un hosting para el frontend (Angular), por lo que hoy solo se puede mostrar en local.

Además, si el navegador llama directamente al API Gateway desde otro dominio, lo bloquea por CORS (en local no ocurre porque `ng serve` actúa como proxy).

## Decisión

Publicar el build estático de Angular en un bucket **S3 privado** con **CloudFront** al frente, que entrega la aplicación por HTTPS. CloudFront también reenvía `/api/*` al API Gateway, de modo que navegador, frontend y API comparten un único origen y no hay CORS.

Es una decisión de despliegue: no cambia los componentes lógicos ni los atributos de calidad de la arquitectura. Se implementa como infraestructura en una rama aparte.

## Alternativas

| Opción | Por qué no |
|---|---|
| **AWS Amplify Hosting** | Usa S3 y CloudFront por debajo con costo similar, pero ofrece menos control sobre el proxy `/api` y añade un servicio más sin beneficio para este alcance. |
| **Nginx en ECS Fargate + ALB** | Reutiliza la infraestructura del backend, pero cuesta más (tareas y ALB siempre activos) y obliga a operar un contenedor para servir archivos estáticos. |

También se descartó hospedar fuera de AWS (no cumple la exigencia de la citación) y el website hosting de S3 sin CloudFront (no ofrece HTTPS).

## Consecuencias

**Positivas**
- URL HTTPS pública, costo bajo y sin servidores que operar.
- Sin CORS gracias al origen único (CloudFront).
- El resto del equipo no se ve afectado: se implementa en una rama aparte.

**Negativas**
- Cada despliegue exige subir el build a S3 e invalidar la caché de CloudFront; si se omite, se ve la versión anterior.
- El fallback de SPA (403/404 hacia `index.html`) puede ocultar errores reales del bucket.
- Infraestructura nueva fuera de las HU planeadas, a cargo de una sola persona (Nicolás) hasta que otros la conozcan.
- `/api/*` pasa por CloudFront: un error en sus reglas afecta al frontend y a la API, y se suma un salto de latencia.
- Genera un costo recurrente en AWS (S3, CloudFront e invalidaciones), aunque pequeño.
- Al no estar en la arquitectura original, el tutor podría cuestionarla; se justifica como decisión de despliegue.
