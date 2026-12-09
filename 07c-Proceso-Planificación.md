# Paso 07c — Proceso 6.3.1 Planificación del proyecto

## 1. Identificación del proceso

- **Nombre del proceso:** 6.3.1 Planificación del proyecto (ISO/IEC/IEEE 12207:2017)
- **Relacionado con (de la tabla de selección de 07a):** Riesgos / Ruta crítica
- **Justificación de la selección:** Origina cuatro de los ocho riesgos del Paso 5 (RSG-04, RSG-05, RSG-07 y RSG-08) y es la base del PERT y de la ruta crítica del Paso 6. Una estimación optimista desplaza toda la cadena.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017


**Propósito (6.3.1.1):** producir y coordinar planes efectivos y viables, determinar el alcance de las actividades de gestión y técnicas, y fijar cronogramas y recursos. Es un proceso continuo con revisiones periódicas.

**Resultados seleccionados (6.3.1.2):** a) objetivos y planes definidos; b) roles, responsabilidades y autoridades definidos; c) recursos y servicios necesarios solicitados y comprometidos; d) planes de ejecución activados.

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
 | **6.3.1.3 a)** _Define the project_ | **Aplica** | Definición del proyecto según el Paso 4. |
 | 6.3.1.3 a) 1) _Identify the project objectives and constraints_ | **Aplica** | OBJ-01 a OBJ-08 del Paso 4: beta en seis meses, usabilidad, operación confiable y cumplimiento del plan. |
 | 6.3.1.3 a) 2) _Define the project scope as established in the agreement_ | **Aplica** | Alcance de la beta, cinco cursos publicados y exclusiones (Paso 4). |
 | 6.3.1.3 a) 3) _Define and maintain a life cycle model that is comprised of stages_ | **Aplica** | Modelo iterativo-incremental con tres incrementos y etapas 0 a 4 (Paso 4, sección 4.6). |
 | 6.3.1.3 a) 4) _Establish a work breakdown structure (WBS)_ | **Aplica** | EDT con paquetes 1.1 a 1.8 (Paso 4, sección 4.5). |
 | 6.3.1.3 a) 5) _Define and maintain the processes that will be applied on the project_ | **Aplica parcialmente** | Procesos del proyecto tomados del mapa de procesos (Paso 3). No hay criterios formales de entrada y salida por proceso. |
 | **6.3.1.3 b)** _Plan project and technical management_ | **Aplica** | Planificación del cronograma, los costos, los roles y los servicios. |
 | 6.3.1.3 b) 1) _Define and maintain a project schedule_ | **Aplica** | Cronograma con PERT, ruta crítica y Gantt en el Paso 6, sobre la distribución de incrementos del Paso 4. |
 | 6.3.1.3 b) 2) _Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies_ | **Aplica** | Pruebas superadas y revisión aprobada por el cliente al cierre de cada incremento (EDT, Paso 4). |
 | 6.3.1.3 b) 3) _Define the costs and plan a budget_ | **Aplica** | Presupuesto y reservas en el Paso 6 (curva S). |
 | 6.3.1.3 b) 4) _Define roles, responsibilities, accountabilities, and authorities_ | **Aplica** | Líder del proyecto, equipo de cinco integrantes y responsables por paquete (Paso 3 y Paso 4). |
 | 6.3.1.3 b) 5) _Define the infrastructure and services required_ | **Aplica** | GitHub Projects, React, Node.js, MongoDB Cloud (Paso 3, P-04) y entorno de pruebas de la pasarela. |
 | 6.3.1.3 b) 6) _Plan the acquisition of materials and enabling systems and services supplied from outside the project_ | **Aplica parcialmente** | Servicios externos: pasarela de pagos (RI-01), contenido multimedia (RI-03) y correo transaccional (RI-04). El proveedor y el contrato están por definir. |
 | 6.3.1.3 b) 7) _Generate and communicate a plan for project and technical management and execution, including reviews_ | **Aplica** | Plan del proyecto y tailoring documentados en la wiki. |
 | **6.3.1.3 c)** _Activate the project_ | **Aplica** | Puesta en marcha del proyecto. |
 | 6.3.1.3 c) 1) _Obtain approval to start the project_ | **Aplica parcialmente** | La norma asigna la aprobación de inicio a la gestión del portafolio (6.2.3). El documento de trabajo no dice quién la otorga; el equipo debe definirlo. |
 | 6.3.1.3 c) 2) _Submit requests and obtain commitments for necessary resources to perform the project_ | **Aplica** | Recursos del curso: equipo, GitHub y entorno de pruebas (Paso 3). |
 | 6.3.1.3 c) 3) _Implement project plans_ | **Aplica** | Inicio de la ejecución en la Etapa 0 y el Incremento 1. |

## 3. Caracterización según CMMI

**Tabla 3.2. Proceso 6.3.1**

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| PP SG 1 _Establecer estimaciones: se estiman alcance, atributos, ciclo de vida y esfuerzo (p. 17)._ | **Aplica** | Alcance, atributos y esfuerzo del proyecto. |
| PP SP 1.1 _Estimar el alcance del proyecto (p. 17)._ | **Aplica** | EDT y alcance del Paso 4. Práctica citada en el Paso 4. |
| PP SP 1.2 _Estimar los atributos de las tareas y de los productos (p. 17)._ | **Aplica** | Tamaño de los paquetes de trabajo. Práctica citada en el Paso 4. |
| PP SP 1.3 _Definir el ciclo de vida del proyecto (p. 17)._ | **Aplica** | Modelo iterativo-incremental (Paso 4, sección 4.6). Práctica citada en el Paso 4. |
| PP SP 1.4 _Estimar el esfuerzo y el costo del proyecto (p. 17)._ | **Aplica parcialmente** | Esfuerzo en horas-persona; costo monetario en el Paso 6. |
| PP SG 2 _Desarrollar el plan de proyecto (p. 17)._ | **Aplica** | Plan usado para administrar el proyecto. |
| PP SP 2.1 _Establecer el cronograma y el presupuesto (p. 17)._ | **Aplica** | Cronograma y presupuesto en el Paso 6. |
| PP SP 2.2 _Identificar los riesgos del proyecto (p. 17)._ | **Aplica** | RSG-01 a RSG-08 (Paso 5). |
| PP SP 2.3 _Planificar la administración de datos del proyecto (p. 17)._ | **No aplica** | No hay administración de datos formal en esta entrega. |
| PP SP 2.4 _Planificar los recursos necesarios (p. 17)._ | **Aplica** | Recursos humanos y de infraestructura (Paso 4). |
| PP SP 2.5 _Planificar la adquisición de conocimiento y habilidades (p. 17)._ | **No aplica** | Los integrantes tienen la formación del curso. |
| PP SP 2.6 _Planificar la participación de los interesados (p. 17)._ | **Aplica parcialmente** | Participación del cliente, del docente y de usuarios piloto en las revisiones. |
| PP SP 2.7 _Establecer el plan del proyecto (p. 17)._ | **Aplica** | Plan del proyecto en la wiki. |
| PP SG 3 _Obtener el compromiso de los interesados con el plan (p. 17)._ | **Aplica parcialmente** | Compromiso del equipo y del docente; no hay aprobación formal por escrito. |
| PP SP 3.2 _Ajustar el plan para reflejar recursos estimados frente a disponibles (p. 17)._ | **Aplica** | Ajuste cuando cambia la disponibilidad de integrantes (RSG-05). |
| PP SP 3.3 _Obtener compromisos respecto al plan (p. 17)._ | **Aplica** | Aceptación del plan por el equipo y el docente. |

**Tabla 3.5. Prácticas genéricas comunes a los cuatro procesos (GG 2)**

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| GP 2.1 _Establecer políticas organizacionales._ | **No aplica** | No se establecen políticas organizacionales en esta entrega. |
| GP 2.2 _Planificar el proceso._ | **Aplica** | Planificación del proceso en la wiki y en el cronograma. |
| GP 2.3 _Proveer recursos._ | **Aplica** | Documentos de los Pasos 1 a 4, tiempo del equipo y GitHub. |
| GP 2.4 _Asignar responsabilidades._ | **Aplica** | Responsable por riesgo y por paquete, con Assignees. |
| GP 2.5 _Entrenar al personal._ | **No aplica** | No se contempla una actividad de entrenamiento. |
| GP 2.6 _Administrar la configuración._ | **Aplica** | Historial de la wiki e Issues, y línea base de requisitos. |
| GP 2.7 _Identificar e involucrar a los interesados._ | **Aplica parcialmente** | Identificación de interesados (Paso 2) y participación prevista en los planes de acción, sin consultas realizadas. |
| GP 2.8 _Monitorear y controlar el proceso._ | **No aplica** | El monitoreo continuo queda fuera del alcance de esta entrega. |
| GP 2.9 _Evaluar objetivamente la adhesión._ | **No aplica** | La revisión de completitud no equivale al cumplimiento de esta práctica. |
| GP 2.10 _Revisar el estado con la alta gerencia._ | **Aplica** | Revisión con el docente y el monitor, que representan la alta gerencia en el ejercicio. |

## 4. Narrativa de implementación consolidada

TechEdu implementa los tres procesos seleccionados con conformidad adaptada según ISO/IEC/IEEE 12207:2017 (cláusula 4.3). La norma no prescribe un modelo de ciclo de vida (cláusula 1.4): el equipo adopta un modelo iterativo e incremental, con una etapa inicial común, tres incrementos y una etapa final de estabilización, y se gestiona con GitHub (Issues, Project y wiki). El proyecto tiene 41 actividades (ACT-01 a ACT-41) y un plazo de seis meses (Paso 6).

**Planificación del proyecto (6.3.1).** El propósito del proceso es producir planes efectivos y viables (6.3.1.1). La definición del proyecto (6.3.1.3 a) fija objetivos, alcance, ciclo de vida y EDT con los paquetes 1.1 a 1.8. La planificación (6.3.1.3 b) estima el tamaño con dos técnicas, puntos de función (346,5 FP) y Planning Poker (216 puntos), y las concilia en 3.289 horas de construcción. Con esas estimaciones se calculan el PERT de cada actividad, la red de precedencias y la ruta crítica, y se verifica la capacidad del equipo (Paso 6, secciones 5 y 6). Este proceso también origina cuatro riesgos del Paso 5 (RSG-04, RSG-05, RSG-07 y RSG-08). En CMMI corresponde a PP SG 1 y SG 2 (Axentia, p. 17).

**Definición del diseño (6.4.5).** El propósito del proceso es dar el detalle de diseño que guía la implementación de cada elemento (6.4.5.1). La actividad a) prepara el diseño: estrategia, principios, sistemas habilitantes y acceso (tareas 1 a 4). La actividad b) establece el diseño de cada elemento: transforma la arquitectura en diseño, prepara los habilitantes, examina alternativas y factibilidad, define las interfaces y produce los artefactos (tareas 1 a 5). La actividad c) evalúa las alternativas de construcción o compra (tareas 1 a 4), y la d) gestiona el diseño: registra su justificación, mantiene su trazabilidad con los requisitos y determina su estado (tareas 1 a 3). El diseño de cada incremento (ACT-10, ACT-16 y ACT-25) y el diseño de las integraciones con la pasarela, el correo y el multimedia (ACT-04) tienen holgura cero: si se rehacen, el retraso pasa íntegro al plazo. En CMMI corresponde a TS SG 1 y SG 2 (Axentia, p. 25).

**Integración (6.4.8).** El propósito del proceso es sintetizar los elementos del sistema en un sistema realizado (6.4.8.1). La actividad a) prepara la integración: estrategia, criterios y puntos de verificación, sistemas habilitantes, acceso y restricciones (tareas 1 a 5). La actividad b) integra: obtiene los elementos implementados según el calendario, los integra y comprueba que las interfaces y funciones se ejecuten de inicio a fin (tareas 1 a 3). La actividad c) gestiona los resultados: registra las anomalías, mantiene la trazabilidad y propone los artefactos para la línea base (tareas 1 a 3). La integración de cada incremento (ACT-14, ACT-22, y ACT-30 y ACT-31 para el módulo de compras y pagos) tiene holgura cero y es el punto de mayor incertidumbre del proyecto, por la dependencia de la pasarela de pagos (RI-01). En CMMI corresponde a PI SG 1, SG 2 y SG 3 (Axentia, p. 26).

**Ejemplo práctico.** El riesgo RSG-02, «Procesamiento incorrecto de confirmaciones de pago», recorre los tres procesos. La integración con la pasarela se diseña en ACT-04 (6.4.5), con holgura cero. La integración y las pruebas del módulo de compras y pagos son ACT-30 y ACT-31 (6.4.8), también con holgura cero. Las estimaciones de 6.3.1 fijan la duración de esas actividades, y por eso la prueba de confirmaciones repetidas o demoradas se programa dentro de la integración del Incremento 3, con margen antes de la auditoría externa de RNF-15 (ACT-34 y ACT-37).

**Articulación de los procesos.** Las estimaciones de 6.3.1 son la base del PERT que determina qué actividades tienen holgura cero; el diseño (6.4.5) alimenta la integración (6.4.8), y la integración devuelve los resultados que confirman o corrigen el plan. Los requisitos de calidad no funcionales se verifican al final de la cadena (ACT-34), fuera de las caracterizaciones seleccionadas.
