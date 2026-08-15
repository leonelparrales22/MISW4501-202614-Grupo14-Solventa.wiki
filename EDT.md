# EDT – Estructura de desglose del trabajo
## EDT — Formato Árbol

<img width="1902" height="656" alt="image" src="https://github.com/user-attachments/assets/ee6d7b90-2847-4ed2-b227-1ce21d757a58" />

## EDT — Formato Tabular

```
Proyecto Solventa
├── 1. Gerencia del proyecto
│   ├── 1.1. Planeación
│   ├── 1.2. Estimación
│   ├── 1.3. Reportes
│   ├── 1.4. Gestión de riesgos
│   ├── 1.5. Cierre del proyecto
│   └── 1.6. Tablero de seguimiento del proyecto
│
├── 2. Diseño y arquitectura de la solución
│   ├── 2.1. Arquitectura de software
│   │   ├── 2.1.1. Selección del estilo arquitectónico
│   │   ├── 2.1.2. Vista C4 – Contexto
│   │   ├── 2.1.3. Vista C4 – Contenedor
│   │   ├── 2.1.4. Vista C4 – Componente
│   │   ├── 2.1.5. ADRs y registro de trade-offs
│   │   ├── 2.1.6. Modelo de dominio
│   │   └── 2.1.7. Modelo de despliegue
│   ├── 2.2. Escenarios de atributos de calidad
│   │   ├── 2.2.1. Escenarios de latencia
│   │   ├── 2.2.2. Escenarios de escalabilidad
│   │   ├── 2.2.3. Escenarios de disponibilidad
│   │   ├── 2.2.4. Escenarios de seguridad
│   │   ├── 2.2.5. Escenarios de facilidad de modificación
│   │   └── 2.2.6. Escenarios de facilidad de integración
│   ├── 2.3. Contratos de API
│   │   ├── 2.3.1. Especificación OpenAPI de dominios
│   │   └── 2.3.2. Especificación AsyncAPI de eventos
│   ├── 2.4. Experimentos de arquitectura
│   │   ├── 2.4.1. Pruebas de carga
│   │   ├── 2.4.2. Pruebas de resiliencia y caos
│   │   ├── 2.4.3. Spikes técnicos de proveedores/stack
│   │   └── 2.4.4. Validación de facilidad de modificación e integración
│   ├── 2.5. Backlog de arquitectura
│   │   ├── 2.5.1. HA-01 API Gateway con rate limiting y caché distribuida
│   │   ├── 2.5.2. HA-02 Circuit breaker y adaptadores desacoplados
│   │   ├── 2.5.3. HA-03 Registro inmutable y trazabilidad de consentimientos
│   │   ├── 2.5.4. HA-04 Persistencia local y sincronización offline para móvil 
│   │   └── 2.5.5. HA-05 Arquitectura orientada a eventos (EDA) para siniestros paramétricos
│   └── 2.6. Estrategia de pruebas
│       ├── 2.6.1. Componentes a probar
│       ├── 2.6.2. Alcance de las pruebas (unitarias, módulo, integrales)
│       └── 2.6.3. Tipos de prueba (manuales, automáticas, rendimiento, usabilidad, seguridad, internacionalización)
│
├── 3. Adecuación de infraestructura
│   ├── 3.1. Configuración de CI/CD
│   ├── 3.2. Despliegue en la nube
│   └── 3.3. Integraciones simuladas
│       ├── 3.3.1. Open Finance / Open Data
│       ├── 3.3.2. KYC / AML
│       ├── 3.3.3. Pasarela de pagos
│       └── 3.3.4. Firma electrónica
│
└── 4. Implementación de nuevas funcionalidades
    ├── 4.1. Fase de Inicio
    │   ├── 4.1.1. Definición del alcance
    │   ├── 4.1.2. Detalle de historias de usuario
    │   └── 4.1.3. Preparación de herramientas y ambiente
    ├── 4.2. Sprint 1
    │   ├── 4.2.1. Planeación del Sprint
    │   ├── 4.2.2. Implementación de historias de usuario
    │   ├── 4.2.3. Refinamiento de historias de usuario
    │   ├── 4.2.4. Revisión
    │   └── 4.2.5. Retrospectiva
    ├── 4.3. Sprint 2
    │   ├── 4.3.1. Planeación del Sprint
    │   ├── 4.3.2. Implementación de historias de usuario
    │   ├── 4.3.3. Refinamiento de historias de usuario
    │   ├── 4.3.4. Revisión
    │   └── 4.3.5. Retrospectiva
    └── 4.4. Sprint 3
        ├── 4.4.1. Planeación del Sprint
        ├── 4.4.2. Implementación de historias de usuario
        ├── 4.4.3. Refinamiento de historias de usuario
        ├── 4.4.4. Revisión
        └── 4.4.5. Retrospectiva
```



