- [[Documentación Técnica Prototipo |Documentación-Técnica-prototipo]]# Retrospectiva del proyecto

## 1. Qué construimos

| Entregable | Estado al cierre |
|---|---|
| Épicas, features e historias | 54 historias de usuario y 5 de arquitectura · 239 SP · priorizadas con MoSCoW y repartidas en 3 sprints |
| Escenarios de calidad y árbol de utilidad | Latencia y disponibilidad |
| Modelos de arquitectura | Componentes, despliegue, flujo de control y concurrencia, organizados en cuatro capas |
| Experimentos de arquitectura | 5 experimentos definidos; EXP-L01 construido en Go, ejecutado en local y en AWS con Terraform, ECS Fargate, ElastiCache y k6 |
| Prototipo navegable | 4 páginas en Figma: Sistema de componentes "Paleta de colores y estilo de la marca", portal web con siete roles y el canal embebido (87 pantallas), aplicación móvil (58 pantallas) y evidencia de usabilidad (3 pantallas) |

## 2. Lo que funcionó

**Un dueño por modelo.** Cada integrante quedó responsable de un modelo de arquitectura y de un experimento. Eso produjo profundidad: quien construyó el experimento de latencia conocía el presupuesto por dependencia al detalle y pudo defender cada cifra.

**Seguimiento en Slack.** A medida que los diseños tomaban forma, cada uno publicaba en el grupo una decisión o un cambio clave que podría afectar a otros diagramas. Así mantuvimos la sincronización entre diseños y pudimos avanzar en paralelo.

**Construir el experimento sobre una porción real del diseño.** Cada experimento se desplegó en un ambiente lo más cercano al real (AWS), lo que permitió actualizar los diagramas en el momento justo y a bajo costo.

**El sistema de diseño primero, luego las pantallas.** Se investigaron los colores, la estructura y las formas de los sitios de varias compañías aseguradoras, y con eso se creó el sistema de diseño de Solventa. En el prototipo se crearon primero las variables de color, los estilos de texto, los componentes con sus variantes y los 75 íconos; solo después las pantallas. Las 148 pantallas tienen su base en ese sistema de diseño.

**La revisión entre pares con criterios INVEST.** Durante la revisión se encontraron problemas que a futuro habrían impactado los sprints: interfaces que hacían falta, el orden de desarrollo de las historias y componentes que se nombraban en la wiki pero no estaban en los diagramas.

**Detallar las historias contra el prototipo.** Al comparar los criterios de aceptación con las pantallas surgió la necesidad de complementar el prototipo para que ambos coincidieran: el listado sin resultados, la recotización en modo degradado y las validaciones y búsquedas que fallaban.

## 3. Lo que costó más de lo previsto

**Inconsistencias entre modelos.** Cada modelo era correcto por separado, pero al compararlos entre sí se contradecían: un componente ubicado en una capa distinta según el diagrama, una librería representada como servicio desplegable, un producto de mensajería nombrado en un modelo y no en otro, una cifra de latencia que decía menos de un segundo donde el enunciado exigía menos de cuatrocientos milisegundos.

**Un cambio obliga a tocar cuatro documentos.** Agregar la historia de arquitectura de autenticación implicó actualizar la priorización, el árbol de utilidad, el modelo de componentes y la página de historias. Se hizo en cuatro momentos distintos y durante varios días el conteo de ítems (HU - HA) no coincidía entre documentos.

**Los errores de navegación solo aparecieron al recorrer el prototipo.** Las pantallas estaban bien construidas, pero los flujos quedaban sin salida o mal conectados: una pantalla sin ninguna entrada, un elemento del menú que llevaba a un mensaje de confirmación fuera de contexto, una notificación que abría la pantalla equivocada, una acción que nunca cerraba su ciclo. Ser minuciosos con los flujos de cada rol fue la clave.

## 4. Recomendaciones

**Sobre la integración entre modelos**

1. Cerrar cada semana con una revisión cruzada de media hora: cada integrante revisa el modelo de otro buscando contradicciones.
2. Mantener una lista corta de elementos compartidos —nombres de componentes, capas, cifras de los escenarios de calidad— y revisarla antes de publicar.
3. Publicar a tiempo en Slack cualquier cambio que se aplique a un diagrama de arquitectura: sincroniza al equipo y evita pérdidas de tiempo y esfuerzo.

**Sobre el lenguaje**

4. Acordar en la primera semana las tecnologías que se van a utilizar y dejarlas en la wiki, en una tabla visible. Ayuda a que exista sinergia entre compañeros y entregables durante todo el proyecto.

**Sobre el prototipo**

5. Recorrer el prototipo en modo presentación desde el inicio de sesión antes de darlo por terminado, y verificar que toda pantalla tenga al menos una entrada y una salida.
6. Mantener los mismos datos de ejemplo —los mismos números de póliza, los mismos montos, las mismas fechas— en todas las pantallas y en los dos canales.
7. Escribir en la ficha de cada historia qué criterios no tienen pantalla: evidencia con facilidad las tareas pendientes.}

## 4. Video
https://uniandes-my.sharepoint.com/:v:/g/personal/c_riosp_uniandes_edu_co/IQD48zPR23mJQ7kNWUnsSlizAQiErpSP5hZKrXaKhHqrQDQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=8omee2
