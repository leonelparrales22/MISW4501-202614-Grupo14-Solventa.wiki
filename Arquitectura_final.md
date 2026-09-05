## Diagrama de Secuencia
### Descripción
### Diagrama
<img width="100%" height="100%" alt="Blank diagram - Page 1 (1)" src="https://github.com/user-attachments/assets/c9313c95-5f98-49d2-b510-06dafe766342" />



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