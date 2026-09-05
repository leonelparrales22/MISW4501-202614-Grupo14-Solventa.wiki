## Modelo de flujo de control

### Descripción

Modela la **secuencia de invocaciones del proceso de cotización para un perfilamiento en línea**: El orden de los mensajes entre componentes, los intervalos durante los cuales cada uno tiene el control, los puntos de bifurcación del flujo y las restricciones temporales que gobiernan cada tramo.

El modelo fija cuatro decisiones de diseño:

- **La caché se consulta antes que cualquier fuente externa.** Si `Perfil_Riesgo_Cache` tiene un perfil vigente para ese cliente, el perfilamiento se resuelve con ese valor y el recorrido no emite ninguna consulta al ecosistema externo.
- **El acceso a las fuentes externas es concurrente**, bajo un presupuesto de 120 ms por dependencia y un corte total de 700 ms sobre el conjunto.
- **Que una dependencia venza su corte no aborta el recorrido.** El perfil se arma con las respuestas que sí llegaron dentro del plazo.
- **Las invocaciones entre Orquestador, perfilamiento y rating no cruzan la red** (marcadas `0 ms de red`), de modo que el presupuesto de latencia se consume íntegramente en el gateway, la caché y las llamadas al ecosistema externo.

Objetivo del escenario de calidad: **p95 ≤ 400 ms · p99 ≤ 800 ms**.

### Diagrama

<img width="100%" height="100%" alt="Blank diagram - Page 1" src="https://github.com/user-attachments/assets/75b3ad94-3dce-4c69-aabd-c1ca05a64f5d" />


### Secuencia

1. `Socio embebido → API Gateway → Orquestador de cotización` — entrada y enrutamiento de la solicitud.
2. `Orquestador → Servicio de perfilamiento` — invocación en proceso.
3. `Servicio de perfilamiento → Perfil_Riesgo_Cache` — consulta previa. El flujo bifurca en el fragmento `alt`.
4. **Rama `existe caché`:** `Perfil_Riesgo_Cache` retorna el perfil vigente (TTL 30 días) y el perfilamiento concluye sin acceso al ecosistema externo.
5. **Rama `no existe caché`:** `Servicio de perfilamiento → Capa de adaptadores`, con deadline de 700 ms sobre el conjunto. Dentro del fragmento `par`, la Capa de adaptadores emite las tres consultas de forma simultánea, con corte de 120 ms cada una. Open Finance y Open Data responden dentro de su corte; KYC vence el suyo y se representa como mensaje perdido.
6. La Capa de adaptadores retorna el subconjunto obtenido. El Servicio de perfilamiento agrega las respuestas disponibles y persiste el perfil resultante en caché.
7. `Orquestador → Motor de rating` — cálculo de prima y coberturas, en proceso.
8. Retorno de la oferta al socio a través del gateway.

### Convenciones utilizadas

| Notación | Significado | Aplicación en el modelo |
| --- | --- | --- |
| Barra gris sobre la línea de vida | Barra de activación | Intervalo en que el componente retiene el control. |
| Flecha continua / flecha punteada | Llamada síncrona / retorno | El emisor bloquea hasta recibir respuesta. |
| Flecha terminada en `X` | Mensaje perdido | La dependencia venció su corte; la espera se cancela. |
| Marco `alt` | Bifurcación excluyente | Ramas `existe caché` **o** `no existe caché`. |
| Marco `par` | Ejecución concurrente | Las tres consultas se emiten simultáneamente. |
| Flecha que retorna al mismo componente | Auto-mensaje | Procesamiento interno sin invocación externa. |
| Nota amarilla | Táctica de arquitectura | Ubica la táctica en el tramo donde se aplica. |
| Recuadro naranja `Ecosistema externo` | Sistemas de terceros | Componentes cuyo tiempo de respuesta Solventa no controla. |
| `0 ms de red` | Invocación en el mismo proceso | Sin serialización ni salto de red. |
| `120 ms` · `700 ms` · `p95 ≤ 400 ms` | Restricciones temporales | Presupuesto por dependencia, corte del conjunto y meta del escenario. |

### Tácticas visibles

| Táctica | Dónde se ve | ASR |
| --- | --- | --- |
| Introducir concurrencia | Fragmento `par` | HA-L01 |
| Limitar tiempo de ejecución | Cortes de 120 ms y 700 ms; mensaje perdido de KYC | HA-L01 · HA-D01 |
| Múltiples copias de datos | Rama `existe caché` | HA-L01 · HA-D01 |
| Degradación | Auto-mensaje `resolver con lo disponible` | HA-D01 |
| Reducir overhead | Invocaciones marcadas `0 ms de red` | HA-L01 |

---
## Modelo de componentes

### Descripción

El modelo de componentes describe cómo se distribuyen las responsabilidades internas de Solventa entre clientes, gateway, servicios de negocio, adaptadores, mecanismos de soporte y bases de datos independientes por servicio.

### Diagrama


### Convenciones utilizadas

| Notación o elemento visual | Significado | Aplicación en el modelo |
|---|---|---|
| Línea continua negra | Llamada síncrona | Comunicación inmediata entre componentes. |
| Línea punteada gris con `«use»` | Uso de una librería en proceso | Invocación sin salto de red. |
| Línea punteada naranja con nombre de evento | Publicación o consumo asíncrono | Comunicación mediante eventos de negocio. |
| Línea continua roja | Camino crítico de latencia | Recorrido del escenario EC-L01. |
| Línea punteada verde | Nota de táctica arquitectónica | Relaciona una táctica con un componente o recorrido. |
| `«Facade»`, `«Mediator»`, `«library»` | Patrón o tipo de componente | Identifica el patrón aplicado o el uso de una librería. |
| Banda `LAYER n` | Nivel de la arquitectura | Indica la organización en cuatro niveles y la dirección de dependencia. |
| Ecosistema externo fuera de las capas | Sistema de terceros | Representa Open Finance, Open Data, KYC, pagos y firma electrónica. |