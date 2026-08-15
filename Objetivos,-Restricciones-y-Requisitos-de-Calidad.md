# 1. Objetivos de Negocio (SMART)

### ON-01. Colocación y conversión en seguro embebido

Reducir el tiempo total de cotización y emisión del seguro de vida hipotecario a **menos de 5 minutos** a través de canales embebidos.

Como objetivo de negocio, se busca alcanzar una **tasa de conversión mínima del 15 %** sobre las solicitudes iniciadas durante el primer semestre de operación.

### ON-02. Integración y expansión B2B

Habilitar la integración técnica de al menos **5 socios comerciales estratégicos**, principalmente bancos y plataformas de e-commerce, mediante APIs abiertas durante los primeros **6 meses de operación**.

Esta integración deberá contribuir a reducir en al menos **25 % los costos operativos asociados a la suscripción manual**.

---

# 2. Restricciones de Negocio

### RN-01. Plazo y capacidad del equipo

El diseño, prototipado y validación de la arquitectura deberán ser realizados por un equipo de **5 ingenieros**, dentro de un plazo máximo e improrrogable de **8 semanas lectivas**, correspondiente al desarrollo del Proyecto Final 1.

### RN-02. Cumplimiento regulatorio y Habeas Data

Toda ingesta y tratamiento de datos financieros sensibles relacionados con Open Finance deberá contar con el **consentimiento explícito, informado y trazable del cliente**.

Además, el sistema deberá garantizar que el acceso a dichos datos pueda ser **revocado de manera efectiva en un tiempo máximo de 5 minutos**, ya sea por solicitud del titular de los datos o por instrucción de la autoridad competente.

---

# 3. Restricciones Tecnológicas

### RT-01. Multicanalidad obligatoria: Web y Móvil

La solución deberá contemplar dos canales diferenciados y complementarios:

- **Aplicación Web:** orientada al back-office operativo, analítica B2B y procesos de suscripción asistida.
- **Aplicación Móvil:** nativa o híbrida, con capacidad de acceder a funcionalidades de hardware como **cámara, geolocalización y biometría**, necesarias para los procesos de KYC.

### RT-02. Simulación y contratos desacoplados

La arquitectura deberá interactuar con los sistemas y proveedores externos mediante **contratos de API y adaptadores desacoplados**, utilizando Mocks/Stubs para las pruebas y experimentación.

Esta estrategia deberá permitir simular diferentes escenarios, como:

- Latencia variable.
- Caídas de proveedores.
- Respuestas inesperadas.
- Indisponibilidad temporal de servicios.

Los servicios a simular incluyen **Open Finance, KYC, Clima y Vuelos**, evitando incurrir en costos asociados al consumo de servicios comerciales productivos durante la etapa de experimentación.

---

# 4. Requisitos de Calidad de Alto Nivel

### RC-01. Latencia en la cotización embebida

**Atributo:** Latencia / Desempeño

**Estímulo:**  
Un socio comercial B2B solicita una cotización de seguro de vida hipotecario mediante la API durante un periodo de alta demanda transaccional.

**Respuesta esperada:**  
El sistema deberá orquestar las consultas a las diferentes fuentes de datos, ejecutar las reglas actuariales correspondientes y retornar la oferta calculada.

**Medida:**  
El tiempo de respuesta deberá ser de **p95 ≤ 250 ms** para la entrega de la cotización.

---

### RC-02. Disponibilidad y resiliencia ante terceros

**Atributo:** Disponibilidad / Tolerancia a fallos

**Estímulo:**  
El servicio externo de Open Finance de un banco aliado presenta una caída o registra una latencia superior a **700 ms**.

**Respuesta esperada:**  
El sistema deberá activar mecanismos de protección, como **Circuit Breaker y degradación elegante**, evitando que la falla del proveedor afecte al resto de la plataforma.

Cuando sea posible, la cotización deberá continuar utilizando **perfiles previamente estimados y almacenados en caché**.

**Medida:**  
El servicio core deberá mantener una disponibilidad de al menos **99,9 %**, evitando bloqueos o fallos en cascada dentro de la plataforma.

---

### RC-03. Seguridad y trazabilidad actuarial

**Atributo:** Trazabilidad / Auditoría

**Estímulo:**  
La autoridad de control o el área actuarial solicita reconstruir la justificación de una tarifa, una decisión de suscripción o la revocación de un consentimiento.

**Respuesta esperada:**  
El sistema deberá consultar una **bitácora inmutable de eventos** y generar el historial completo de las reglas, datos y decisiones que intervinieron en el proceso.

**Medida:**  
El **100 % de las decisiones de pricing y eventos relacionados con consentimientos** deberán poder ser reconstruidos en un tiempo máximo de **5 segundos**.

---

# 5. Backlog de Arquitectura

## HA-01. Implementación de API Gateway con Rate Limiting y caché distribuida

**Descripción:**  
Configurar una puerta de enlace para los socios B2B que permita gestionar y aislar el tráfico por aliado, controlar cuotas de consumo y administrar la entrega de perfiles actuariales almacenados en caché.

El objetivo es contribuir al cumplimiento del presupuesto de latencia establecido de **250 ms** para las cotizaciones.

---

## HA-02. Implementación de Circuit Breaker y adaptadores desacoplados

**Descripción:**  
Construir una capa de integración desacoplada para conectarse con las fuentes de Open Finance y los proveedores de KYC.

Esta capa deberá incorporar mecanismos como **Circuit Breaker**, timeouts y degradación elegante para aislar fallos de terceros y evitar que estos afecten la disponibilidad de los servicios principales.

---

## HA-03. Módulo de registro inmutable y trazabilidad de consentimientos

**Descripción:**  
Diseñar el modelo de persistencia y los servicios necesarios para registrar de forma **íntegra, trazable y no repudiable** cada decisión relevante del proceso.

Esto incluye:

- Decisiones de suscripción.
- Cálculos de riesgo.
- Reglas utilizadas para el pricing.
- Otorgamiento de consentimientos.
- Revocación de consentimientos.
- Eventos asociados al tratamiento de datos.

El objetivo es garantizar que cualquier decisión pueda ser auditada y reconstruida posteriormente.

---

## HA-04. Estrategia de persistencia local y sincronización offline para Móvil

**Descripción:**  
Implementar un mecanismo de persistencia local mediante una base de datos embebida y colas de sincronización bidireccional en segundo plano.

La solución deberá permitir que determinadas funcionalidades de la aplicación móvil, especialmente la **billetera de pólizas**, continúen disponibles incluso cuando el dispositivo no tenga conexión a Internet.

Una vez restablecida la conectividad, los datos deberán sincronizarse de manera controlada con los servicios centrales.

---

## HA-05. Arquitectura orientada a eventos (EDA) para siniestros paramétricos

**Descripción:**  
Diseñar y configurar un bus de eventos junto con consumidores asíncronos que permitan procesar información proveniente de fuentes externas, como **vuelos y condiciones climáticas**.

La arquitectura deberá permitir detectar automáticamente los eventos que cumplen las condiciones establecidas en las pólizas y **disparar el proceso de liquidación de siniestros paramétricos sin intervención humana**, cuando corresponda.