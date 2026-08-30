# Modelos de Arquitectura
## Diagrama de Componentes

<img width="100%" height="100%" alt="svg_Diagrama en Compopnentes  -  Solventa  - Página 1 SOLVENTA" src="https://github.com/user-attachments/assets/e6baaa10-b721-4ab4-b489-4d33bd2f1ed9" />

### Convenciones del diagrama

| Notación | Significado |
|---|---|
| Línea continua negra | Llamada síncrona |
| Línea punteada gris con `«use»` | Uso de librería en proceso — sin salto de red |
| Línea punteada naranja, con nombre del evento | Publicación o consumo de evento asíncrono |
| **Línea continua roja** | **Camino crítico de latencia** — recorrido del escenario EC-L01 |
| Línea punteada verde | Nota de táctica de arquitectura |
| `«Facade»` `«Mediator»` `«library»` | Patrón utilizado en el componente |
| Banda rotulada `LAYER n` | Capa de la arquitectura; la capa superior usa servicios de la inferior |
