# Paso 07e — Proceso 6.4.8 Integración

## 1. Identificación del proceso

- **Nombre del proceso:** 6.4.8 Integración (ISO/IEC/IEEE 12207:2017)
- **Relacionado con:** ruta crítica —tabla 1.3 de `07a`— y riesgos asociados —tabla 1.2 de `07a`, `RSG-01` y `RSG-02`—.
- **Justificación de la selección:** Origina cuatro de las 22 actividades con holgura cero en la ruta crítica del Paso 6 (`ACT-14`, `ACT-22`, `ACT-30` y `ACT-31`, tabla 1.3 de `07a`). Además, gestiona la articulación entre los módulos internos (`RSG-01`) y la conexión con la pasarela externa de pagos (`RI-01`), que concentra la mayor incertidumbre del proyecto ($P/O = 2,7$) y el riesgo de procesamiento incorrecto de confirmaciones de pago (`RSG-02`, tabla 1.2 de `07a`).

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

**Propósito (`6.4.8.1`):** Ensamblar los elementos de software implementados en un sistema funcional que cumpla los requisitos, la arquitectura y el diseño, activando y verificando sus interfaces internas y externas.

**Resultados seleccionados (`6.4.8.2`):** a) estrategia y criterios de integración definidos; b) elementos integrados y probados de extremo a extremo; c) anomalías de integración registradas y corregidas; d) trazabilidad de los elementos integrados mantenida.

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.8.3 a)** _Prepare for integration_ | **Aplica** | Preparación del ensamblaje antes de cerrar cada incremento. |
| 6.4.8.3 a) 1) _Define the integration strategy_ | **Aplica** | Integración incremental: primero se habilita y verifica la conectividad con los servicios externos en *sandbox* (`ACT-06`) y luego se ensamblan los módulos por incremento (`ACT-14`, `ACT-22`, `ACT-30` y `ACT-31`). |
| 6.4.8.3 a) 2) _Identify and define criteria for integration and points at which the correct operation and integrity of the assembled elements is verified_ | **Aplica** | Criterios de aceptación por incremento y puntos de verificación sobre la continuidad de los flujos entre módulos (`RSG-01`), el procesamiento correcto de confirmaciones de pago (`RSG-02`) y los permisos por rol (`RSG-03`). |
| 6.4.8.3 a) 3) _Identify and plan for the necessary enabling systems or services to support integration_ | **Aplica** | Entornos de pruebas (`ACT-06`) con *sandbox* de pagos (`RI-01`), MongoDB Cloud (`RI-02`), almacenamiento multimedia (`RI-03`) y correo transaccional (`RI-04`), presupuestados en `06b`. |
| 6.4.8.3 a) 4) _Obtain or acquire access to the enabling systems or services to be used_ | **Aplica** | Obtención de credenciales de prueba y acceso a los entornos *sandbox* de los servicios externos antes de `ACT-14` y `ACT-30`. |
| 6.4.8.3 a) 5) _Identify constraints for integration to be incorporated in the requirements, architecture, or design_ | **Aplica** | Las restricciones de la pasarela (`RI-01`, no guardar datos de tarjeta `RNF-12` e idempotencia ante confirmaciones repetidas `RSG-02`, además de notificaciones demoradas o fuera de orden) se trasladan al diseño de integraciones (`ACT-04`). |
| **6.4.8.3 b)** _Perform integration_ | **Aplica** | Ejecución del ensamblaje y verificación funcional de cada incremento. |
| 6.4.8.3 b) 1) _Obtain implemented software system elements in accordance with agreed schedules_ | **Aplica** | Entrega de los módulos en React y Node.js (`MOD-01` a `MOD-08`) en las fechas previstas para `ACT-14`, `ACT-22` y `ACT-30`. |
| 6.4.8.3 b) 2) _Integrate the implemented elements_ | **Aplica** | Integración continua en el repositorio de GitHub conectando frontend, backend, base de datos e interfaces externas por incremento para prevenir fallos entre módulos (`RSG-01`). |
| 6.4.8.3 b) 3) _Check that the integrated software interfaces or functions run from initiation to an expected termination_ | **Aplica** | Pruebas de extremo a extremo de los flujos entre módulos (`RSG-01`) y del flujo completo de compra en el Incremento 3 (`ACT-30` y `ACT-31`): catálogo, carrito, validación 2FA, pago en *sandbox* (incluyendo confirmaciones repetidas `RSG-02`, así como rechazos, demoras y notificaciones fuera de orden), activación de matrícula y descarga de recibo (`RF-25`). |
| **6.4.8.3 c)** _Manage results of integration_ | **Aplica** | Registro de fallos y trazabilidad en las herramientas del equipo. |
| 6.4.8.3 c) 1) _Record integration results and anomalies encountered_ | **Aplica** | Las anomalías detectadas en las pruebas se registran como *Issues* en GitHub con responsable asignado (*Assignee*). |
| 6.4.8.3 c) 2) _Maintain traceability of the integrated software system elements_ | **Aplica** | Trazabilidad entre cada versión integrada, los módulos (`MOD-01` a `MOD-08`) y los `RF` y `RNF` verificados. |
| 6.4.8.3 c) 3) _Provide key artifacts and information items that have been selected for baselines_ | **Aplica parcialmente** | Se crean etiquetas (*tags*) de versión estable al cierre de cada incremento en GitHub. El proceso `6.3.5` (Gestión de la configuración) no se caracteriza en detalle en este ejercicio, aunque el equipo sí utiliza el control de versiones de GitHub para sus entregas. |

## 3. Caracterización según CMMI

**Tabla 3.1. Proceso `07e`: PI — Integración del producto (p. 26)**

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **PI** SG 1 _Preparar la integración del producto (p. 26)_ | **Aplica** | Planificación de la secuencia, el entorno y los criterios de integración por incremento. |
| PI SP 1.1 _Determinar la secuencia de integración (p. 26)_ | **Aplica** | Primero se habilita la conectividad con servicios externos (`ACT-06`) y se integra el núcleo de autenticación y cursos (`ACT-14`), seguido por contenidos y evaluaciones (`ACT-22`) y finalmente el módulo de compras y pagos (`ACT-30` y `ACT-31`). |
| PI SP 1.2 _Establecer el ambiente de integración (p. 26)_ | **Aplica** | Entornos de desarrollo, pruebas e integración continua (`ACT-06`) conectados a los *sandbox* externos. |
| PI SP 1.3 _Establecer procedimientos y criterios de integración (p. 26)_ | **Aplica** | Criterios de entrada y aceptación verificados al cierre de cada incremento. |
| **PI** SG 2 _Garantizar la compatibilidad de las interfaces (p. 26)_ | **Aplica** | Revisión y control de compatibilidad de interfaces internas y externas (`RI-01` a `RI-04`, `RI-08`). |
| PI SP 2.1 _Revisar las descripciones de las interfaces (p. 26)_ | **Aplica** | Revisión de las especificaciones de datos de la pasarela, correo, multimedia y reportes antes de integrar. |
| PI SP 2.2 _Administrar interfaces (p. 26)_ | **Aplica** | Control de cambios sobre contratos de API y *webhooks* mediante *Issues* y revisión en GitHub Project. |
| **PI** SG 3 _Ensamblar las componentes y liberar el producto (p. 26)_ | **Aplica parcialmente** | Ensamblaje y entrega del paquete integrado de la beta para su posterior despliegue (`ACT-39`), condicionando la habilitación de pagos reales a la auditoría externa de seguridad (`RNF-15`, `ACT-34` y `ACT-37`). |
| PI SP 3.1 _Confirmar aptitud de componentes para la integración (p. 26)_ | **Aplica** | Cada módulo se valida antes de integrarlo a la rama principal del proyecto. |
| PI SP 3.2 _Ensamblar las componentes del producto (p. 26)_ | **Aplica** | Integración por incrementos (`ACT-14`, `ACT-22`, `ACT-30` y `ACT-31`). |
| PI SP 3.3 _Evaluar los componentes ensamblados (p. 26)_ | **Aplica** | Ejecución de pruebas de integración al cierre de cada incremento (`ACT-14`, `ACT-22`, `ACT-30` y `ACT-31`); la verificación final de RNF (`ACT-34`) y la corrección de hallazgos (`ACT-37`) operan como condiciones previas para liberar la beta. |
| PI SP 3.4 _Empaquetar y entregar el producto o componente (p. 26)_ | **Aplica** | Integración prepara y entrega el paquete estable de la beta con sus evidencias de prueba para que el proceso de Transición (`6.4.10`) lo despliegue en producción junto con los cinco cursos iniciales (`ACT-39`). |

**Tabla 3.2. Prácticas genéricas comunes a los tres procesos seleccionados (GG 2)**

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| GP 2.1 _Establecer políticas organizacionales._ | **No aplica** | Somos un equipo de 5 integrantes enfocado en ejecutar el PMP de la beta a 6 meses; no se definen políticas corporativas permanentes. |
| GP 2.2 _Planificar el proceso._ | **Aplica** | Las actividades de integración (`ACT-14`, `ACT-22`, `ACT-30`, `ACT-31`) tienen duraciones PERT, precedencias y holguras definidas en el Paso 6. |
| GP 2.3 _Proveer recursos._ | **Aplica** | Se asignan horas del equipo, repositorio GitHub, servicios en la nube y cuentas *sandbox* presupuestadas en `06b`. |
| GP 2.4 _Asignar responsabilidades._ | **Aplica** | Cada paquete de integración y riesgo asociado (`RSG-01`, `RSG-02`) tiene un responsable asignado mediante *Assignees* en GitHub. |
| GP 2.5 _Entrenar al personal._ | **No aplica** | No se contempla una actividad de capacitación; el equipo ya maneja el stack web definido (React, Node.js, MongoDB). |
| GP 2.6 _Administrar la configuración._ | **Aplica** | Control de versiones con ramas, *Pull Requests*, historial de la Wiki e *Issues* en GitHub. |
| GP 2.7 _Identificar e involucrar a los interesados._ | **Aplica parcialmente** | Los interesados están identificados (Paso 2) y participan en las revisiones de incremento (`ACT-23`), sin comités externos formales. |
| GP 2.8 _Monitorear y controlar el proceso._ | **Aplica parcialmente** | El PMP contempla seguimiento del cronograma y puntos de control de avance —como la evaluación formal y reevaluación de riesgos al cierre del Incremento 2 (`ACT-24`) y el cierre del proyecto (`ACT-41`)—, sin monitoreo estadístico continuo en operación. |
| GP 2.9 _Evaluar objetivamente la adhesión._ | **Aplica parcialmente** | No contamos con un área independiente de auditoría de procesos, pero realizamos revisiones cruzadas entre compañeros con una lista de verificación antes de cerrar cada incremento. |
| GP 2.10 _Revisar el estado con la alta gerencia._ | **Aplica** | Revisiones periódicas de avance y sustentación con el docente y el monitor del curso. |

## 4. Narrativa de adaptación e implementación del proceso en TechEdu

Siguiendo la cláusula `4.3` de ISO/IEC/IEEE 12207:2017 (*Tailored conformance*), TechEdu adapta el proceso **6.4.8 Integración** (y el área **PI** de CMMI) a las condiciones reales de un equipo de cinco desarrolladores que debe sacar una versión beta con cinco cursos en seis meses (41 actividades, `ACT-01` a `ACT-41`), manteniendo como eje central la viabilidad del **Plan de Gestión del Proyecto (PMP)**.

**Estrategia de integración sobre la ruta crítica.** En el análisis PERT del Paso 6, las cuatro actividades de integración (`ACT-14`, `ACT-22`, `ACT-30` y `ACT-31`) tienen holgura cero, por lo que cualquier retraso al ensamblar módulos afecta directamente la fecha de entrega de la beta. Para reducir ese impacto y evitar fallos que impidan completar los flujos entre módulos (`RSG-01`), el equipo organiza la integración de forma progresiva: en la etapa inicial (`ACT-06`) se habilitan los entornos *sandbox* y se valida la conectividad básica con los servicios externos (`RI-01` a `RI-04`), y luego se integra y prueba cada grupo de módulos al cierre de su incremento (`ACT-14` en el Incremento 1 para autenticación y gestión de cursos; `ACT-22` en el Incremento 2 para contenidos y evaluaciones; y `ACT-30`/`ACT-31` en el Incremento 3 para compras y pagos).

**Caso práctico: control del riesgo `RSG-02` en pagos.** El punto más crítico del proyecto es la integración del módulo de compras y pagos (`MOD-08`), que se ejecuta en el Incremento 3 (`ACT-30` y `ACT-31`) y donde la incertidumbre de estimación alcanza $P/O = 2,7$. Aplicando las tareas `6.4.8.3 b) 3)` y `6.4.8.3 c) 1)`, durante `ACT-30` y `ACT-31` se ejecutan pruebas de extremo a extremo en *sandbox* simulando confirmaciones repetidas (`RSG-02`), además de pagos rechazados, notificaciones *webhook* demoradas y llegadas fuera de orden. Las fallas encontradas se registran como *Issues* en GitHub y se corrigen dentro del margen del Incremento 3, antes de pasar a la verificación final de RNF y a la auditoría externa de seguridad exigida por `RNF-15` (`ACT-34` y `ACT-37`).

**Prácticas descartadas o simplificadas por alcance del PMP.** Para mantener el enfoque en los objetivos del PMP, se excluyen prácticas propias de estructuras corporativas permanentes, como políticas organizacionales (`GP 2.1`) y planes formales de entrenamiento (`GP 2.5`). Asimismo, procesos como la gestión de configuración (`6.3.5`) no se caracterizan en detalle en este ejercicio, aunque el equipo sí aplica el control de versiones, ramas, *Pull Requests*, *Issues* y etiquetas de versión en GitHub para garantizar la trazabilidad (`6.4.8.3 c) 2)` y `GP 2.6`).