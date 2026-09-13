# EXP-D03 — Failover de infraestructura (cómputo y base de datos): análisis de resultados

**Atributo:** Disponibilidad · **Responsable:** Nicolás · **Trazabilidad:** RC-02 (≥ 99,9 % mensual, RTO ≤ 10 min), HA-D01, HA-D02, modelo de despliegue v2.2 · **Evidencia completa:** repositorio en branch "Experimento3_failoverInfraestructura" , carpeta `experimentos/exp-d03-failover/` (`resultados/`).

## 1. Qué se quería probar

El modelo de despliegue promete que la plataforma resiste la caída de una instancia de un servicio y el failover de su base de datos sin romper RC-02: 99,9 % mensual, es decir, 43 minutos de indisponibilidad permitidos al mes, y RTO de 10 minutos. Lo consigue con redundancia activa de cómputo, dos tareas Fargate por servicio en dos zonas de disponibilidad detrás de un ALB, y redundancia pasiva de datos, RDS PostgreSQL Multi-AZ con una standby síncrona que se promueve cuando la primaria falla.

Lo que no estaba medido es cuánto tiempo ven errores los clientes mientras esos mecanismos actúan. Ese tiempo lo fijan tres parámetros que el diagrama dejó abiertos con la nota "EXP-D03: health checks (intervalo × umbral) + draining":

- **El monitor de salud del ALB** pregunta a cada tarea, cada intervalo, por su interfaz de control `GET /health`; un chequeo que no responde antes del timeout falla, y tras superar el umbral de fallos seguidos el ALB retira la tarea. La detección tarda aproximadamente intervalo × umbral más timeouts. Un monitor agresivo detecta rápido pero puede retirar tareas sanas que respondieron lento, es decir un falso positivo, el trade-off central del experimento.
- **El reemplazo por ECS**, que lanza la tarea nueva y la reintegra cuando pasa el chequeo del ALB (reintegración).
- **El pool de conexiones** de la aplicación, que tras el failover debe descartar las conexiones muertas y abrir nuevas contra la nueva primaria.

**Hipótesis de diseño.** Ajustando únicamente configuración existe una combinación de monitor, draining y pool con la que (a) la muerte súbita de una tarea produce una ventana de error ≤ 30 s, sin falsos positivos y sin perder solicitudes aceptadas, y (b) un failover forzado de la base se recupera de extremo a extremo en ≤ 120 s.

| Criterio | Qué mide | Umbral |
|---|---|---|
| (a1) Ventana de error ante la falla de una tarea | Segundos entre el primer y el último error visible al cliente | ≤ 30 s |
| (a2) Falsos positivos del monitor | Veces que el ALB retira una tarea que no tiene la falla | 0 |
| (a3) Solicitudes aceptadas perdidas | Respuestas 201 sin fila en la base | 0 |
| (b) Recuperación tras el failover | Segundos entre la orden de failover y el último error visible | ≤ 120 s |

**Cómo leer las métricas de las tablas.**

- **Detección**: segundos desde que se inyecta la falla hasta que el ALB declara la tarea unhealthy y deja de enviarle tráfico.
- **Ventana de error**: segundos entre el primer y el último error que ve el cliente. Es la detección más el timeout de las solicitudes que ya iban en vuelo hacia la tarea caída (5 s).
- **Reintegración**: segundos desde la falla hasta que la tarea de reemplazo lanzada por ECS queda healthy en el ALB. Mientras tanto el servicio opera con una sola tarea (instancia única).
- **Falsos positivos**: veces que el ALB retira una tarea que no tiene la falla inyectada.
- **Recuperación tras failover**: segundos desde la orden de failover de RDS hasta el último error visible; incluye el failover en sí y lo que tarde el pool en reconectar.
- **Retardo de reconexión del pool**: segundos entre el momento en que la nueva primaria de RDS está activa y el momento en que la aplicación vuelve a escribir. Cero significa que el pool reconectó de inmediato.
- **Perdidas**: respuestas 201 (oferta aceptada) sin fila en la base al final de la ejecución.
- **Cumple**: la configuración satisface los cuatro criterios de la hipótesis; "no (a1)" indica cuál incumple.

## 2. Cómo se ejecutó

- **Set de pruebas.** Un stub del servicio de originación en Go con la interfaz de negocio `POST /oferta`, que persiste una fila por solicitud en PostgreSQL, la interfaz de control `GET /health`, y una interfaz de inyección de fallas exclusiva del staging, con el mismo papel que Toxiproxy cumple para las dependencias externas (RT-02).
- **Staging efímero en AWS con Terraform**, réplica reducida del modelo de despliegue: API Gateway REST con API key, VPC Link V2, ALB interno, ECS Fargate con dos tareas en dos AZ, RDS PostgreSQL Multi-AZ y credencial en Secrets Manager. Se aprovisionó y destruyó por sesión; costo total sobre los créditos de la cuenta inferior a US$ 5.
- **Protocolo por ejecución.** 10 minutos a 50 solicitudes/s en modelo abierto (k6). Segundo 120: falla de cómputo en una tarea. Segundo 360: `reboot-db-instance --force-failover`. La falla de la matriz es un hang, proceso vivo que no responde, porque es la única que el monitor debe descubrir chequeo a chequeo; el crash y el stop-task se ejecutan como complementarias.
- **Medición.** Tres fuentes cruzadas por marca de tiempo: el CSV de k6 con cada solicitud, el timeline de eventos del ALB, ECS y RDS, y los identificadores persistidos en la base. Un analizador determinista produce las métricas y el veredicto por criterio; los datos dudosos se contrastaron con las métricas del ALB y de RDS en CloudWatch.
- **Nomenclatura de las ejecuciones.** Cada ejecución de la matriz se nombra `Mx-Py`: `M` es la configuración del monitor de salud del ALB y `P` la política del pool de conexiones; M1-P1 es el monitor agresivo con el pool por defecto. Las ejecuciones C1 a C6 son complementarias y de extensión: cada una cambia un solo factor sobre la configuración ganadora M1. "Tres muestras de M1-P1" son la ejecución original más dos repeticiones.

| Monitor | Intervalo entre chequeos | Timeout del chequeo | Chequeos fallidos seguidos para retirar la tarea (umbral unhealthy) | Detección teórica |
|---|---|---|---|---|
| M1, agresivo | 5 s | 3 s | 2 | 10 a 16 s |
| M2, medio | 10 s | 5 s | 2 | 20 a 30 s |
| M3, valores por defecto de AWS | 30 s | 5 s | 3 | 90 a 105 s |

En los tres casos el umbral healthy es 2: dos chequeos exitosos seguidos para reincorporar una tarea.

| Pool de conexiones | Vida máxima de cada conexión | Inactividad máxima |
|---|---|---|
| P1, valores por defecto del lenguaje | ilimitada | ilimitada |
| P2, con reciclaje | 30 s | 10 s |

La política del pool importa en el failover: con P1 las conexiones a la primaria vieja solo se descartan cuando fallan; con P2 se renuevan cada 30 s aunque no fallen.

- **Fallas que se inyectan.** **Hang**: la tarea sigue viva y acepta conexiones, pero no responde ninguna petición, ni siquiera `/health`; es la falla de la matriz porque el monitor tiene que descubrirla chequeo a chequeo. **Crash**: el proceso termina; las conexiones se rechazan de inmediato y el ALB y ECS lo notan sin esperar. **Stop-task**: retiro planeado del servicio, como en un despliegue; ECS avisa al ALB antes de apagar la tarea y el ALB deja de enviarle solicitudes nuevas y espera hasta el **deregistration delay** (30 s) a que terminen las que están en vuelo; a esa espera se le llama **draining**. **Failover forzado de RDS**: `reboot-db-instance --force-failover`, el mecanismo que AWS ofrece para probar Multi-AZ.
- **Modelo abierto de carga.** k6 emite 50 solicitudes por segundo pase lo que pase, sin esperar las respuestas, para que la ventana de error se cuente completa y no se acorte porque el generador se frenó.
- **Ejecuciones realizadas.** Validación del protocolo en un ambiente local con Docker Compose; en AWS, la matriz de 3 monitores × 2 pools, tres complementarias (C1 retiro planeado, C2 crash, C3 health check profundo), dos repeticiones de la configuración ganadora y cuatro de extensión (C4 tercera tarea, C5 health check de contenedor, C6a y C6b carga en rampa hasta saturación). Dieciséis ejecuciones en AWS en total.

**Figura 1. Staging efímero en AWS usado en el experimento.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/406ffe24-d1b1-4785-ac6e-840e6ffa3760" />

**Figura 2. Ejecución del protocolo en el ambiente local: inyección del hang y detección por el monitor.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/6ac0f795-0f1f-42ba-9c0b-e13ffbd38c44" />
**Figura 2b. Resumen que produce el analizador al cerrar la ejecución local: métricas, veredicto por criterio, intervalos de error y timeline de eventos**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/752ea5ce-a6bf-43f3-ab4c-7bfca2304bb6" />


## 3. Resultados

**Matriz principal** (health check superficial, deregistration delay 30 s, tareas de 0,25 vCPU, RDS `db.t4g.micro`):

| Configuración | Monitor (intervalo × umbral, timeout) | Detección | Ventana de error | Reintegración | Falsos positivos | Recuperación tras failover | Perdidas | Cumple |
|---|---|---|---|---|---|---|---|---|
| M1-P1 y M1-P2 | 5 s × 2, 3 s | 11,7 a 13,3 s | **18,1 a 19,2 s** | 64 a 69 s | 0 | 24,5 a 26,2 s | 0 | **sí** |
| M2-P1 y M2-P2 | 10 s × 2, 5 s | 25,4 a 26,1 s | 31,2 a 32,2 s | 82 a 83 s | 0 | 21,4 a 25,5 s | 0 | no (a1) |
| M3-P1 y M3-P2, valores por defecto de AWS | 30 s × 3, 5 s | 89,2 a 92,7 s | 95,0 a 99,5 s | 120 a 132 s | 0 | 29,2 s | 0 | no (a1) |

P1 (vida de conexión ilimitada) y P2 (30 s) fueron indistinguibles: el retardo de reconexión del pool fue 0 s en todas las ejecuciones. Tres muestras de M1-P1 dieron ventanas de 17,0 a 19,2 s y recuperaciones de 24,5 a 28,9 s.

**Figura 3. Ejecución M1-P1 en AWS: solicitudes exitosas y fallidas por segundo con los eventos de la infraestructura.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/4a7052a6-4297-4707-9bf6-ebd0f43883aa" />

**Figura 4. Timeline de M1-P1: hang, retiro por el ALB, reemplazo por ECS, failover de RDS y ventanas de error.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d4b033ec-69e1-405b-ad5d-90a1ed967108" />

**Figura 5. Detección y ventana de error por configuración frente al umbral de 30 s.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/61245a26-ec9d-4a69-a348-d8b21be0d7c9" />

**Complementarias y extensión, sobre M1:**

| Ejecución | Resultado |
|---|---|
| C1 retiro planeado (`stop-task`) | 0 errores: el draining de 30 s retira la tarea sin afectar solicitudes; reintegración 34,5 s |
| C2 crash | Detección 8,5 s y ventana 9,6 s: la conexión rechazada falla el chequeo sin esperar el timeout |
| C3 health check profundo (ping a la base) | 2 falsos positivos durante el failover: el ALB retira las dos tareas a la vez |
| C4 tercera tarea | Misma ventana (19,3 s), un tercio menos de solicitudes afectadas, dos tareas sanas mientras ECS reacciona |
| C5 health check de contenedor en ECS | Además del chequeo del ALB, ECS ejecuta su propio chequeo dentro del contenedor cada 5 s. Reintegración 108,6 s frente a 52 a 77 s: ECS no registra la tarea nueva en el ALB hasta que ese chequeo la declara sana, y eso suma 30 s |
| C6a y C6b carga en rampa | Sin fallas inyectadas. Para saturar las tareas se emula un costo de 10 ms de CPU por solicitud, el trabajo de perfilamiento y rating del servicio real; con 0,25 vCPU por tarea la capacidad es de 50 req/s. La carga sube por escalones de 2 min desde 50 hasta 180 req/s. A 50 req/s, 0 falsos positivos; en el primer escalón por encima, 8 a 9 falsos positivos y una tormenta de reemplazos, tanto con M1 (C6a) como con M2 (C6b): ECS reemplaza las tareas saturadas por otras que se saturan igual |

**Figura 6. Ejecución C3, health check profundo: las dos tareas retiradas a la vez durante el failover.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/787e390e-ef54-4965-ad8b-4d3bd9e91d74" />

**Figura 7. Rampas C6a y C6b: falsos positivos y tormenta de reemplazos cuando la carga supera la capacidad.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/cd6400e6-1aef-40a3-a19f-e96d855f727e" />

## 4. Análisis frente a los ASR

- **(a1) La ventana de error es detección más timeout del cliente.** La detección medida coincide con la teoría intervalo × umbral más timeouts en las tres configuraciones. Las solicitudes enrutadas a la tarea con hang justo antes del retiro pagan además los 5 s de timeout del cliente. Con ese timeout, la detección debe cerrar en unos 25 s: M1 cumple con 11 s de margen, M2 falla por 1 a 2 s y M3, la configuración por defecto de AWS, deja a los clientes entre 95 y 100 s en error. Dejar el monitor sin configurar incumple RC-02.
- **(a2) Con margen de CPU no hay falsos positivos con ningún monitor; sin margen, los hay con todos.** Un health check que corre en el mismo proceso compite por la CPU con las solicitudes, así que bajo saturación sostenida el monitor retira tareas vivas y ECS las reemplaza por otras que se saturan igual. El monitor no es una señal de capacidad: el autoescalado por CPU que exige el escenario de escalabilidad EC-E03 (pico de campaña de un socio).
- **(a3) Ninguna solicitud aceptada se perdió** en las dieciséis ejecuciones.
- **(b) El failover de RDS costó entre 16 y 25 s** desde "failover started" hasta "DB instance restarted", y la aplicación volvió a escribir en el mismo segundo: el driver `pgx` v5 verifica cada conexión inactiva antes de reutilizarla. La fila "la base se recupera pero la aplicación sigue fallando" de la tabla de interpretación de resultados del diseño del experimento no ocurrió; RDS Proxy, el intermediario administrado de conexiones que se habría agregado en ese caso, no es necesario.
- **Reintegración.** La gobierna ECS: 35 a 40 s entre el retiro por el ALB y el lanzamiento del reemplazo, más 20 a 30 s de arranque. No se reduce por configuración (C5); la tercera tarea (C4) no la acorta pero evita la instancia única.
- **Frente a RC-02.** Con M1, cada hang cuesta unos 19 s y cada failover unos 25 s de errores visibles frente a 43 minutos mensuales de presupuesto; el RTO de 10 minutos se cumple con holgura.

**Limitación reconocida.** El generador de carga corrió fuera de AWS. Dos ejecuciones sufrieron degradación del trayecto de red del cliente, identificada con las métricas del ALB (tiempo de respuesta plano en 3 a 4 ms y solicitudes que nunca llegaron) y descontada del análisis. La estrategia de pruebas ya preveía k6 dentro del staging, que es lo correcto.

**Figura 8. Ejecución M3-P2: latencia vista por k6 frente a la medida por el ALB en CloudWatch.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d5f3eb71-d910-4b2f-bea0-e6ad7f412836" />


## 5. Decisiones de diseño

**Confirmadas.** Redundancia activa de dos tareas en dos AZ con failover por el monitor del ALB (HA-D01, HA-D02); RDS Multi-AZ con failover automático; Health Check API superficial con detección ping/echo; retiro de operación con draining; pool de conexiones sin RDS Proxy.

**Corregidas o precisadas.** La nota del ALB se convierte en decisión (ADR-02). La profundidad del health check queda fijada en superficial: el profundo produce falsos positivos en cada failover. El timeout de integración de API Gateway en las rutas de cotización se acota a 5 s, porque la ventana visible es detección más timeout. Se agregan reintentos idempotentes en el borde, en el SDK del socio y en los clientes, con la clave de idempotencia que HA-D02 ya exige para el cobro, como historia de arquitectura para la etapa 2. Se precisa API Gateway **REST** y **VPC Link V2**, el ALB pasa a **interno**, se agregan **NAT Gateway por AZ** y **gateway endpoint de S3** para que las tareas de reemplazo puedan arrancar, y se incorpora el **autoescalado por CPU** como elemento explícito del despliegue. Se descartan el health check de contenedor en ECS y RDS Proxy.

**Cerradas por la extensión.** El tiempo de reacción de ECS no se reduce por configuración; la palanca es una tercera tarea en los servicios del camino crítico. Los falsos positivos bajo carga alta se evitan con capacidad, no con el monitor.

## 6. Ajustes al modelo de despliegue (v2.3)

1. Nota del ALB reemplazada por los valores del ADR-02, incluida la profundidad superficial del health check.
2. Amazon API Gateway rotulado como API REST; enlace al ALB como VPC Link V2.
3. ALB interno en subredes privadas, alcanzable solo desde el VPC Link.
4. NAT Gateway por AZ en las subredes públicas y gateway endpoint de S3.
5. Autoescalado por CPU del servicio ECS como elemento del despliegue.
6. RDS Proxy y health check de contenedor no se incorporan.
7. Tres tareas en los servicios del camino crítico de cotización; dos en el resto.

**Figura 9. Modelo de despliegue v2.3 con los ajustes del ADR-02.**
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/f960c2b0-3498-4c16-bc35-29c077b1f2e9" />


## 7. ADR-02: parámetros del plano de despliegue para el failover de infraestructura

| Parámetro | Valor | Evidencia |
|---|---|---|
| Health check del target group (el conjunto de tareas a las que el ALB reparte) | intervalo 5 s, timeout 3 s, umbral unhealthy 2, umbral healthy 2, `/health` superficial | M1, tres muestras: ventana 17 a 19 s, 0 falsos positivos |
| Deregistration delay | 30 s | C1 |
| Idle timeout del ALB (tiempo máximo que espera la respuesta de una tarea antes de responder 504) | 10 s | Acota el fallo de una petición a una tarea con hang |
| Pool de conexiones | `database/sql` + `pgx` v5, valores por defecto; sin RDS Proxy | Retardo de reconexión 0 s |
| Timeout de integración de API Gateway, rutas de cotización | 5 s | Ventana = detección + timeout del cliente |
| Autoescalado, prerrequisito del monitor | target tracking por CPU al 60 %: ECS agrega o quita tareas para mantener la CPU media del servicio en ese valor, con reacción ≤ 60 s | C6a y C6b |
| Tareas por servicio | 2; 3 en el camino crítico de cotización | C4 |

**Consecuencias.** Ventana de error de 17 a 19 s ante la falla de una tarea y de 21 a 32 s ante el failover de la base, dentro de la hipótesis. El servicio opera con una sola tarea entre 50 y 80 s por incidente. El monitor M1 es seguro solo mientras las tareas conservan margen de CPU: el autoescalado es la condición que impide que el propio monitor cause la indisponibilidad.
