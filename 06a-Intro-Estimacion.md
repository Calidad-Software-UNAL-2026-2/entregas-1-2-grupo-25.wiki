# 06a-Intro-Estimacion

**TechEdu · Grupo 25 · Entrega 1 · Paso 6: estimación de esfuerzos, cronograma y presupuesto**

> **Fuentes:** elaborado a partir de los Pasos 1 a 5 y de la hoja `Paso6_Estimacion_Cronograma_Presupuesto.xlsx`.

## 1. Propósito del documento

Este documento define cómo el equipo de TechEdu abordará la estimación de esfuerzos, el cronograma y el presupuesto de la versión beta, mediante la adaptación del proceso **6.3.1 Planificación del proyecto** de ISO/IEC/IEEE 12207:2017 y de las prácticas pertinentes del área **Planificación del Proyecto (PP)** de CMMI, tomando como referencia el documento *Una introducción a CMMI*. En el Paso 4 se aplicó la actividad a) *Definir el proyecto* (objetivos, alcance, ciclo de vida y EDT). El Paso 6 aplica la actividad b) *Planificar la gestión técnica y del proyecto*: estimaciones, cronograma y presupuesto.

El resultado es: (a) una estimación de esfuerzo con dos técnicas (FPA y Planning Poker) conciliadas con la capacidad del equipo; (b) un cronograma con 8 hitos, 41 actividades, PERT, ruta crítica, semanas y Gantt; y (c) un presupuesto con reservas de contingencia y de gestión y su curva S (en `06b-Presupuesto-Curva-S`).

## 2. Documentos complementarios

| Documento o artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| Especificación de requisitos (Paso 2) | 33 RF, 15 RNF, 8 RI y 9 módulos | Base del conteo FPA y de las historias del Planning Poker |
| Mapa de procesos (Paso 3) | 24 procesos ISO con su código 6.x.x | Cada actividad `[ACT-XX]` indica su proceso ISO |
| Alcance, EDT y ciclo de vida (Paso 4) | Objetivos, exclusiones, EDT y modelo iterativo-incremental | Cada elemento de segundo nivel de la EDT es un Milestone. Las exclusiones delimitan el presupuesto |
| Registro de Riesgos (Paso 5) | RSG-01 a RSG-08 (más RSG-09 y RSG-10 propuestos aquí) | Dimensiona la reserva de contingencia y asigna responsables |
| Hoja de cálculo `Paso6_Estimacion_Cronograma_Presupuesto.xlsx` | Supuestos, FPA, Planning Poker, conciliación, PERT, Gantt, presupuesto y curva S | Fuente única de las cifras de esta página y de `06b` |
| Issues `[ACT-XX]`, Milestones y Project (vista Roadmap) | Actividades con PERT, ruta crítica y semanas | Materializan el cronograma |

## 3. Uso y adaptación de las normas (tailoring)

### 3.1 ISO/IEC/IEEE 12207:2017 · Proceso 6.3.1 Planificación del proyecto

**Contexto que justifica la adaptación.** El equipo de cinco integrantes responde a una licitación con alcance, plazo (26 semanas) y precio comprometidos. Se selecciona la parte del proceso 6.3.1 que produce estimaciones, cronograma, presupuesto y asignación de recursos. La definición del proyecto (actividad a) se aplicó en el Paso 4 y no se repite. La activación y ejecución quedan fuera de esta entrega.

**Criterio de adaptación.** La norma busca facilitar el trabajo, y aplicarla con fricción va contra su espíritu. Por eso cada tarea se aplica solo si aporta a la estimación, el cronograma y el presupuesto de TechEdu, o si sin ella no podría afirmarse que el proceso se realizó. Cuando se descarta o se aplica en parte, la justificación dice por qué. La calidad del producto depende de la calidad de los procesos, así que lo que se adopta se define de forma representativa de cómo trabaja el equipo.

> Las citas de ISO/IEC/IEEE 12207:2017 corresponden a la cláusula 6.3.1.3 (y 6.3.7.3) del texto original en inglés, con la página impresa de la norma. La traducción al español es propia del equipo.

| Cláusula 6.3.1.3 (cita literal y página) | Decisión | Justificación para TechEdu |
|---|---|---|
| a) *Definir el proyecto*, tareas 1 a 4 · «Identify the project objectives and constraints.» / «Define the project scope as established in the agreement.» / «Define and maintain a life cycle model that is comprised of stages using the defined life cycle models of the organization.» / «Establish a work breakdown structure (WBS) based on the deliverable products or the evolving architecture of the software system.» / (Identificar los objetivos y restricciones del proyecto; definir el alcance según lo establecido en el acuerdo; definir y mantener un modelo de ciclo de vida compuesto por etapas; establecer una EDT basada en los productos entregables o en la arquitectura en evolución). (p. 39) | **Ya aplicada (Paso 4)** | Objetivos, alcance, ciclo de vida y EDT están en `04b` y `04c`. Se referencian sin repetir, para no contradecirlos. |
| a) tarea 5 · «Define and maintain the processes that will be applied on the project.» / «Definir y mantener los procesos que se aplicarán en el proyecto.» (p. 39). Su nota indica que la definición de los procesos incluye los criterios de entrada y de salida, las entradas, las restricciones de secuencia (relaciones predecesor/sucesor), los requisitos de concurrencia, las medidas de eficacia y de desempeño, y los parámetros de alcance y costo. | **Se aplica parcialmente** | En el Paso 3 se definieron, para los 24 procesos, las entradas, las salidas y los recursos. Esa definición no cubre lo que la nota exige además. Este paso completa lo que corresponde a la planificación: los criterios de salida son los de cada elemento de la EDT del Paso 4 (§4.5.1); las restricciones de secuencia y la concurrencia están en las predecesoras y los solapes de la hoja `PERT`; las medidas están en la tabla de §4.7 (6.3.7); y los parámetros de alcance y costo son los FP, los puntos y el presupuesto. No se vuelven a definir los 24 procesos, porque repetir el Paso 3 no aporta a esta entrega. Lo que falte (criterios de entrada de cada proceso) queda declarado como límite. |
| b) *Plan project and technical management*, tarea 1 · «Define and maintain a project schedule based on management and technical objectives and work estimates.» / «Definir y mantener un cronograma del proyecto basado en los objetivos de gestión y técnicos y en las estimaciones del trabajo.» (p. 39) | **Se aplica** | Origen del PERT, la ruta crítica, las semanas y el Gantt, a partir de la EDT del Paso 4. Las estimaciones del trabajo (FPA y Planning Poker) alimentan la duración de cada actividad. |
| b) tarea 2 · «Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs.» / «Definir los criterios de logro de las puertas de decisión de las etapas del ciclo de vida, las fechas de entrega y las dependencias principales de entradas o salidas externas.» (p. 40) | **Se aplica** | Los ocho hitos (Milestones) y su revisión al cierre de cada incremento; las dependencias externas son la pasarela, el correo, el multimedia y los informes (RI-01 a RI-04 y RI-08). |
| b) tarea 3 · «Define the costs and plan a budget.» / «Definir los costos y planificar un presupuesto.» (p. 40). Su nota indica que los costos presupuestados se basan en el cronograma, las estimaciones de tamaño y complejidad del software, las estimaciones de mano de obra, los costos de infraestructura, los elementos de adquisición y las reservas presupuestarias para la gestión de riesgos. | **Se aplica** | Origen de FPA y Planning Poker (estimaciones de tamaño y mano de obra), de las reservas de contingencia y de gestión y de la curva S. |
| b) tarea 4 · «Define roles, responsibilities, accountabilities, and authorities.» / «Definir roles, responsabilidades, rendición de cuentas y autoridades.» (p. 40). Su nota incluye definir la organización del proyecto, la adquisición de personal y el desarrollo de habilidades, y las autoridades. | **Se aplica** | Los roles ya venían del Paso 5. Para afirmar que esta tarea se realizó hace falta una **matriz RACI**, que está en §4.1 y en la hoja `RACI`: una sola persona rinde cuentas por componente, y cada fila indica la autoridad que aprueba (docente y monitor, o el cliente). De la nota, no aplican la adquisición de personal (el equipo es fijo, de 5 personas) ni el desarrollo de habilidades (SP 2.5 no se aplica y no hay capacitación presupuestada). |
| b) tarea 5 · «Define the infrastructure and services required.» / «Definir la infraestructura y los servicios requeridos.» (p. 40). Su nota incluye la capacidad necesaria, su disponibilidad y su asignación a las tareas. | **Se aplica** | La capacidad es la del equipo (5 integrantes, 40 h/semana, utilización 80 %) y se asigna a cada actividad por persona (hoja `Carga_por_persona`). Los servicios son la base de datos, el hosting, el video, el correo, los informes y la plataforma de pruebas, presupuestados en `06b` §1.2. |
| b) tarea 6 · «Plan the acquisition of materials and enabling systems and services supplied from outside the project.» / «Planificar la adquisición de materiales y de sistemas y servicios habilitantes suministrados desde fuera del proyecto.» (p. 40) | **No se aplica** | No se aplica: el proyecto solo usa suscripciones de servicios estándar y una auditoría puntual, sin solicitud de ofertas, selección de proveedores ni administración de contrato. Documentar ese proceso agregaría fricción sin aportar a la estimación (igual que en el Paso 3, donde 6.1.1 no se seleccionó). Los servicios externos se presupuestan con valores de referencia: en un proyecto real se obtendría una cotización de cada proveedor. |
| b) tarea 7 · «Generate and communicate a plan for project and technical management and execution, including reviews.» / «Generar y comunicar un plan de gestión y ejecución del proyecto y de la gestión técnica, incluidas las revisiones.» (p. 40) | **Se aplica** | `06a` y `06b` en la wiki, la hoja de cálculo y el tablero. Los planes de calidad, riesgos y configuración están en 6.2.5, 6.3.4 (Paso 5) y 6.3.5. |
| c) *Activate the project*, tareas 1 a 3 · «Obtain approval to start the project.» / «Submit requests and obtain commitments for necessary resources to perform the project.» / «Implement project plans.» / (Obtener la aprobación para iniciar el proyecto; solicitar y obtener compromisos de los recursos necesarios; implementar los planes) (p. 40) | **No se aplica** | No se aplica: la activación empieza cuando el docente y el monitor aprueban el plan, y la ejecución es posterior a esta entrega. Planificarla ahora no cambia las estimaciones, el cronograma ni el presupuesto. |
| 6.3.7 *Medición*, a) tarea 4 · «Select and specify measures that satisfy the information needs.» / «Seleccionar y especificar las medidas que satisfacen las necesidades de información.» (p. 52). Su nota indica que las medidas deben ser verificables y rentables. | **Se aplica como base** | Solo se dejan las bases del monitoreo, que empieza al terminar la planificación: la tabla de §4.7 define qué se mide, contra qué línea base y de dónde sale el dato. No se monitorea todavía, porque aún no hay ejecución. |
| 6.3.7 *Medición*, b) tarea 2 · «Collect, store, and verify data.» / «Recopilar, almacenar y verificar los datos.» (p. 53) | **No se aplica** | Recopilar datos reales de avance, horas y costos es posible solo al ejecutar el proyecto. Las cifras de este paso son estimaciones de línea base, no datos recolectados. Definir ahora un procedimiento de recolección sin ejecución sería fricción sin beneficio. |

### 3.2 CMMI · Área de proceso Planificación del Proyecto (PP) y GG 2

Todas las citas de esta sección son textuales del documento *Una introducción a CMMI*, el mismo que usó el Paso 5. El área PP está en el apartado «Planificación del Proyecto (PP)» (p. 17); las prácticas genéricas, en «Objetivos y Prácticas Genéricas» (p. 12). Se toma como orientación **GG 2 Institucionalizar un proceso administrado**, con el **mismo conjunto de prácticas genéricas del Paso 5** (GP 2.2, 2.3, 2.4, 2.6, 2.7 y 2.10), para que los dos ejercicios de tailoring sean consistentes.

> Propósito del área, según el documento: «Esta área de proceso tiene como propósito establecer y mantener el plan que será empleado para ejecutar y monitorear el proyecto.» (p. 17). El documento da el nombre de cada práctica y la descripción de cada objetivo específico, y no el texto completo de las prácticas.

| Objetivo / práctica (cita literal y página) | Decisión | Cómo se aplica en TechEdu |
|---|---|---|
| **SG 1** «Establecer estimaciones»: «Se realizan y mantienen estimaciones de las magnitudes del proyecto.» (p. 17) | **Se aplica** | Estimación con FPA y Planning Poker, con supuestos documentados en la hoja. |
| **SP 1.1** «Estimar el alcance del proyecto», **SP 1.2** «Estimar atributos de las tareas y de los productos del proyecto» y **SP 1.3** «Definir el ciclo de vida del proyecto» (p. 17) | **Referencia (Paso 4)** | El alcance, la EDT y el modelo de ciclo de vida ya están en el Paso 4 (§4.5 y §4.6). El tamaño funcional (FP y puntos) es el atributo estimado. |
| **SP 1.4** «Estimar esfuerzo y costo del proyecto» (p. 17) | **Se aplica** | Conversión de FP y puntos a horas (7,9 h/FP y 14,8 h/punto) y de horas a costo. |
| **SG 2** «Desarrollar el plan de proyecto»: «Se establece y mantiene un plan de proyecto que es empleado para administrar el proyecto.» (p. 17) | **Se aplica** | Cronograma y presupuesto integrados en la misma hoja. |
| **SP 2.1** «Establecer el cronograma y el presupuesto del proyecto» (p. 17) | **Se aplica** | PERT, ruta crítica, Gantt, reservas y curva S. |
| **SP 2.2** «Identificar los riesgos del proyecto» (p. 17) | **Se aplica por referencia** | Se parte del Registro de Riesgos del Paso 5. Alimenta la reserva de contingencia. |
| **SP 2.4** «Planificar recursos necesarios para el proyecto» (p. 17) | **Se aplica** | Roles, dedicación (40 h/semana, utilización 80 %), servicios en la nube. |
| **SP 2.5** «Planificar la adquisición de conocimiento y habilidades» (p. 17) | **No se aplica** | RSG-05 ya prevé un integrante de apoyo. No hay capacitación presupuestada. |
| **SG 3** «Obtener el compromiso de los interesados acerca del plan de proyecto»: «Los compromisos con el plan están formalmente establecidos y son mantenidos a lo largo del proyecto.» (p. 17) | **Se aplica parcialmente** | La revisión con el docente y el monitor (GP 2.10) y los comentarios en el historial. No se afirman compromisos que no existan. |
| **SP 3.2** «Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles» (p. 17) | **Se aplica** | Verifica que el esfuerzo estimado quepa en la capacidad del equipo y en 26 semanas; nivelación a 5 integrantes. |
| **SP 2.3** «Planificar la administración de datos del proyecto», **SP 2.6** «Planificar la participación de los interesados en el proyecto», **SP 2.7** «Establecer el plan del proyecto», **SP 3.1** «Revisar todos los planes que puedan afectar al proyecto» y **SP 3.3** «Obtener compromisos respecto al plan» (p. 17) | **No se aplican** | No hay gestión de datos propia, ni plan de involucrados separado; el plan es el conjunto de las páginas 06a y 06b y de la hoja; y no hay compromisos formales fuera del contrato del Paso 8. |
| **GP 2.2** «Planificar el proceso» (p. 12) | **Se aplica** | Esta página y la hoja describen cómo se estima, se programa y se presupuesta. |
| **GP 2.3** «Proveer Recursos» (p. 12) | **Se aplica** | Pasos 1 a 5, hoja de cálculo, wiki, Issues y Project. |
| **GP 2.4** «Asignar responsabilidades» (p. 12) | **Se aplica** | Un integrante lidera el Paso 6 (rol «estimación y cronograma» de RSG-08). Cada actividad tiene responsables en Assignees. |
| **GP 2.6** «Administrar la configuración» (p. 12) | **Se aplica** | Historial de la wiki y de los Issues. Todo cambio a pasos anteriores deja un comentario con el motivo. |
| **GP 2.7** «Identificar e involucrar a los interesados» (p. 12) | **Se aplica parcialmente** | Cliente, docente y monitor participan en las revisiones por incremento. No se afirman acuerdos que no existan. |
| **GP 2.10** «Revisar el estado con la alta gerencia» (p. 12) | **Se aplica** | Presentación al docente y al monitor. |
| GP 2.1 «Establecer políticas organizacionales», GP 2.5 «Entrenar al personal», GP 2.8 «Monitorear y controlar los procesos» y GP 2.9 «Evaluar adhesión objetivamente» (p. 12) | **No se seleccionan** | Mismas razones del Paso 5. GP 2.8 queda fuera: el seguimiento continuo corresponde al proceso 6.3.2 durante la ejecución. |

**Limitaciones y adaptaciones.** (1) FPA y puntos de historia miden construcción de funcionalidad. El resto de la EDT (1.1, 1.2, 1.3, 1.7 y 1.8) se estima con PERT directo. (2) El análisis PERT supone actividades independientes y solo sigue la ruta crítica. Subestima la duración cuando hay rutas casi críticas, como aquí. (3) El análisis de riesgos del Paso 5 es cualitativo. La contingencia usa un mapeo declarado de probabilidades, no una simulación.

## 4. Narrativa de implementación

### 4.1 Planificación, recursos y responsabilidades (ISO 6.3.1.3 b) tareas 4 y 5 · CMMI SP 2.4, GP 2.2, 2.3 y 2.4)
El equipo lo forman Jerson Pemberthy Castaño (I1), Juan Sebastián Londoño Paniagua (I2), Brayan Uribe Sierra (I3), Daniel Steven de la Rosa Narváez (I4) y Luis Miguel Orozco Hincapié (I5), todos de nivel junior. Jerson Pemberthy Castaño (I1) lidera el Paso 6 con el rol «estimación y cronograma» ya nombrado en RSG-08.

**Roles.** Los ocho roles vienen del campo «Responsable» de los riesgos del Paso 5 (RSG-01 a RSG-08), y se reparten entre las cinco personas así:

| Id | Integrante | Roles del Paso 5 | Riesgos |
|---|---|---|---|
| I1 | Jerson Pemberthy Castaño | Planificación del proyecto, coordinar el equipo, estimación y cronograma | RSG-04, RSG-05, RSG-08 |
| I2 | Juan Sebastián Londoño Paniagua | Coordinar los contenidos | RSG-07 |
| I3 | Brayan Uribe Sierra | Integración; autenticación y permisos | RSG-01, RSG-03 |
| I4 | Daniel Steven de la Rosa Narváez | Compras y pagos | RSG-02 |
| I5 | Luis Miguel Orozco Hincapié | Infraestructura y despliegue | RSG-06 |

**Matriz RACI** (ISO 12207, 6.3.1.3 b, tarea 4). R: ejecuta. A: rinde cuentas, una sola persona por fila. C: consultado. I: informado. La última columna indica la autoridad que aprueba o valida (la hoja `RACI` del Excel tiene la misma tabla).

| Componente / entregable | I1 | I2 | I3 | I4 | I5 | Autoridad que aprueba |
|---|---|---|---|---|---|---|
| Gestión del proyecto: plan, cronograma, presupuesto e informes (1.1) | A/R | C | C | C | C | Docente y monitor (alta gerencia, GP 2.10) |
| Estimación: FPA, Planning Poker y conciliación | A/R | R | R | R | R | Docente y monitor |
| Gestión de riesgos y de cambios (Registro, RSG-09 y RSG-10, GP 2.6) | A/R | R | R | R | R | Docente y monitor |
| Requisitos (1.2) | A | R | C | C | C | Cliente (línea base) |
| Diseño y arquitectura, prototipo e integraciones (1.3) | C | C | A/R | R | R | Cliente (validación del prototipo) |
| Infraestructura y servicios en la nube: entornos, cotización y capacidad | C | I | C | C | A/R | Docente y monitor |
| Incremento 1: acceso y catálogo (1.4) | R | R | A/R | R | R | Cliente (revisión del incremento) |
| Incremento 2: experiencia de aprendizaje (1.5) | R | A/R | R | R | R | Cliente (revisión del incremento) |
| Incremento 3: certificación, administración y pagos (1.6) | R | R | R | A/R | R | Cliente (revisión del incremento) |
| Auditoría externa del módulo de pagos (RNF-15) | I | I | C | A/R | C | Docente y monitor |
| Aseguramiento de calidad: plan de pruebas y verificación de RNF (1.7) | A | R | R | R | R | Docente y monitor |
| Despliegue y operación de la beta (1.8) | C | R | C | C | A/R | Cliente (aceptación) |

**Carga por persona** en el cronograma nivelado (hoja `Carga_por_persona`):

| Id | Integrante | Horas asignadas | % de la capacidad en 34 semanas | Pico simultáneo (FTE) |
|---|---|---|---|---|
| I1 | Jerson Pemberthy Castaño | 1.086 | 100 % | 1,00 |
| I2 | Juan Sebastián Londoño Paniagua | 1.007 | 93 % | 1,00 |
| I3 | Brayan Uribe Sierra | 1.045 | 96 % | 1,00 |
| I4 | Daniel Steven de la Rosa Narváez | 886 | 81 % | 1,00 |
| I5 | Luis Miguel Orozco Hincapié | 959 | 88 % | 1,00 |

Cada issue `[ACT-XX]` indica quiénes trabajan en la actividad y con qué dedicación. Los Pasos 3 y 5 definieron los roles; esta matriz los vuelve operativos y es lo que permite afirmar que la definición de roles, responsabilidades, rendición de cuentas y autoridades se realizó.
 Los cinco integrantes, incluido el líder, votan en el Planning Poker y ejecutan el trabajo. Los supuestos de dedicación se declaran en la hoja: 5 integrantes, 40 h/semana, utilización 80 % (**4.160 h productivas** disponibles en 26 semanas).

### 4.2 Estimación del tamaño y el esfuerzo (ISO 6.3.1.3 b) tareas 1 y 3 · CMMI SP 1.2 y 1.4)
Se aplican dos técnicas sobre los 33 RF. La estimación del esfuerzo no funcional (gestión, requisitos, diseño global, calidad y despliegue) se hace con PERT directo, incluyendo explícitamente integración, verificación, validación y corrección (RSG-08).

### 4.3 Construcción del cronograma (ISO 6.3.1.3 b) tareas 1 y 2 · CMMI SP 2.1)
EDT (Paso 4) → 8 hitos → 41 actividades → PERT (O, M, P en días) → red de precedencias → ruta crítica → semanas → Gantt. Los hitos son los ocho elementos de segundo nivel de la EDT.

### 4.4 Presupuesto y reservas (ISO 6.3.1.3 b) tarea 3 · CMMI SP 2.1 y 2.2)
Costos laborales y no laborales; reserva de contingencia derivada del Registro de Riesgos; reserva de gestión como porcentaje de la línea base. Detalle en `06b-Presupuesto-Curva-S`.

### 4.5 Conciliación con la capacidad (CMMI SP 3.2)
Se compara el esfuerzo total requerido con la capacidad de 26 semanas y se corrige la distribución del Paso 4 (sección 7).

### 4.6 Revisión y control de cambios (CMMI GP 2.10 y 2.6)
El tailoring, la estimación y el cronograma se presentan al docente y al monitor. Los ajustes a los Pasos 2, 4 y 5 listados en `Correcciones_Pasos_Previos.md` se registran con un comentario que explica el motivo.

### 4.7 Bases de medición (ISO 6.3.7, a, tarea 4)

Las medidas salen de los registros que el equipo ya genera (Issues, Milestones, historial de la wiki y registro semanal de horas), por lo que son verificables y no requieren herramientas adicionales. El monitoreo empieza cuando termina la planificación.

| Necesidad de información | Medida | Línea base de este paso | Fuente del dato |
|---|---|---|---|
| ¿Se cumple el cronograma? | Actividades `[ACT-XX]` cerradas por Milestone; desviación en semanas frente al Gantt | 41 actividades en 8 Milestones; 166,1 días | Issues y Project (Roadmap) |
| ¿Alcanza el presupuesto? | Costo real acumulado frente a la curva S | Línea base COP 297.608.000 | Registro semanal de horas y facturas |
| ¿Se estimó bien el tamaño? | Horas reales por incremento frente a las estimadas | 2.737 h (FPA) y 3.197 h (Poker); adoptadas 3.289 h | Registro semanal de horas |
| ¿Se mantiene el alcance? | FP o puntos agregados o retirados por solicitud de cambio | 346,5 FP y 216 puntos | Solicitudes de cambio (GP 2.6) |
| ¿Se consumen las reservas? | Contingencia usada por riesgo materializado | COP 29.300.000 | Comentarios en los Issues de riesgo |
| ¿La calidad es suficiente? | Pruebas superadas por incremento (criterio de terminación del Paso 4 §4.5.1) | 100 % de los criterios de aceptación | Informes de pruebas |

## 5. Estimación de esfuerzo

**Frontera FPA:** TechEdu (MOD-01 a MOD-08). Pasarela, correo, multimedia, informes y base de datos en la nube quedan fuera (RI-01 a RI-04 y RI-08). **EIF:** ninguno, porque TechEdu guarda el resultado de cada pago y no consulta datos mantenidos por otra aplicación.
**Conteo:** 15 ILF, 53 funciones transaccionales, **UFP = 315**, ΣGSC = 45, **VAF = 1,10**, **FP ajustados = 346,5**. Los RNF entran por el VAF: rendimiento, seguridad, accesibilidad, disponibilidad y compatibilidad.
**Planning Poker:** 33 historias, escala Fibonacci modificada de Cohn (0, 1, 2, 3, 5, 8, 13, 20, 40, 100), referencia RF-05 = 3 puntos, **216 puntos** en total. Siguen el material de estudio *Estimación de esfuerzos con Planning Poker* (V01; Grenning, 2002; Cohn, 2005): votan los cinco integrantes como Developers (I1 a I5), incluido el líder del proyecto, Jerson Pemberthy Castaño (I1); un integrante, por turnos, lee cada historia y sus criterios, y también vota; participan solo los cinco integrantes del grupo; los votos se revelan a la vez; se escuchan primero los extremos; **no se promedian cartas**; tope de 3 rondas y, si no hay consenso, se aclara, divide o pospone y se registra provisionalmente el valor más alto con su riesgo. Cada historia lleva anotados sus supuestos y riesgos. Las historias de 13 puntos o más son RF-09 (13), RF-15 (13), RF-17 (13), RF-20 (13), RF-23 (13), RF-24 (20), RF-27 (13): Cohn recomienda revisar si conviene dividirlas. RF-09, RF-26 no alcanzan consenso en 3 rondas y se registran con el valor más alto y su riesgo. Se recomiendan 2 o 3 sesiones de 60 a 90 minutos y dos historias de referencia visibles.

### Registro de la sesión de Planning Poker

- **Fecha y hora:** 2 de diciembre de 2026, 12:00 p. m.
- **Participantes:** los cinco integrantes del grupo: Jerson Pemberthy Castaño (I1, líder y facilitador), Juan Sebastián Londoño Paniagua (I2), Brayan Uribe Sierra (I3), Daniel Steven de la Rosa Narváez (I4) y Luis Miguel Orozco Hincapié (I5). Votaron los cinco.
- **Dinámica:** un integrante, por turnos, leyó cada historia con sus criterios; los votos se revelaron a la vez; los valores extremos se explicaron antes de votar de nuevo; no se promediaron cartas; el tope fue de 3 rondas. La referencia fue RF-05 = 3 puntos, fijada antes de votar.
- **Resultado:** las 33 historias suman **216 puntos**. 7 historias llegaron a consenso en la ronda 1, 18 en la ronda 2 y 8 necesitaron 3 rondas. De estas últimas, RF-09 y RF-26 no alcanzaron consenso y se registró el valor más alto votado, con el riesgo RSG-08 como respaldo.
- **Historias de 13 puntos o más** (RF-09, RF-15, RF-17, RF-20, RF-23, RF-24, RF-27): se propuso dividirlas siguiendo a Cohn y, por ahora, se mantiene el valor votado.
- **Votos por ronda y observaciones:** hoja `PlanningPoker` del Excel (columnas I1 a I5, R2, R3 y Observaciones).

### Tabla resumen (obligatoria)

| Técnica | Unidad | Inc. 1 | Inc. 2 | Inc. 3 | Total | Horas equivalentes | Supuesto clave |
|---|---|---|---|---|---|---|---|
| FPA (IFPUG) | FP ajustados | 66,0 | 116,6 | 163,9 | 346,5 | 2.737 | 7,9 h/FP (calibrado con el Planning Poker) |
| Planning Poker | Puntos de historia | 29 | 68 | 119 | 216 | 3.197 | 14,8 h/punto (RF-05 = 3 puntos ≈ 44 h) |
| **Estimación adoptada** | Horas | 521 | 1.006 | 1.761 | 3.289 | 3.289 | Regla: el mayor de las dos por incremento (prudencia frente a RSG-08) |

*Puntos de RF-06: 2 en Inc. 1 (inscripción gratuita) y 3 en Inc. 3 (activación tras pago), como en la EDT.*

### Conciliación y capacidad
- **Diferencia FPA vs Planning Poker:** total -14 % (FPA frente a Poker). Por incremento: Inc. 1 21 %, Inc. 2 -8 %, Inc. 3 -26 %. En el Inc. 1 el Poker queda por debajo porque asigna pocos puntos a RF-18, que en FPA genera cuatro transacciones y un ILF. En los Incrementos 2 y 3 el Poker supera al FPA: las historias de contenidos, evaluaciones y sobre todo de la pasarela (RF-23, RF-24, RF-27) reciben muchos puntos porque el equipo ve incertidumbre de integración que el conteo funcional no mide. Por eso la regla del mayor adopta el Poker en esos incrementos.
- **Productividad:** se adopta la **mediana del ISBSG para desarrollo nuevo, 7,9 h/FP** (P25 de 6,8 y P75 de 9,4; [ISBSG, 2023](https://isbsg.org/wp-content/uploads/2023/11/Short-Paper-2023-10-How-to-use-ISBSG-data-for-Software-Project-Estimation.pdf)). Es un valor fácil de sustentar para un equipo junior: no se usa el percentil bajo. La conversión del Planning Poker se mantiene proporcional (14,8 h/punto, RF-05 = 3 puntos ≈ 44 h), de modo que ambas técnicas parten de la misma productividad. En el total, el Poker queda por encima del FPA, porque el equipo percibe más trabajo del que recoge el conteo funcional.
- **Límite de la conversión puntos → horas:** el material del curso advierte que los puntos de historia miden tamaño relativo, no horas, y que su relación con el tiempo sale de la velocidad observada por el equipo. Como TechEdu aún no tiene velocidad histórica, se usa una calibración de referencia (RF-05 ≈ 44 h) para poder conciliar con FPA, y se declara como limitación. En la ejecución se debe reemplazar por la velocidad real al cierre de cada incremento (y reestimar).
- **Contraste con la distribución de la Sesión 07** (Análisis 10 %, Diseño 20 %, Programación 40 %, Pruebas 15 %, Mantenimiento 15 %), aplicada al esfuerzo de las actividades del cronograma (≈4.000 h): análisis 3 % (los requisitos ya vienen de los Pasos 1 y 2), diseño 20 %, construcción 37 %, pruebas, integración y calidad 24 % (incluye la auditoría y los RNF, por RSG-08), despliegue y operación 8 % (la operación posterior al cierre está excluida en el Paso 4) y gestión 7 %. El diseño y la construcción coinciden con la referencia. El resto se aparta por razones del dominio que quedan declaradas.
- **Esfuerzo total requerido:** construcción 3.289 h + gestión continua del líder 136 h + resto de actividades (1.1, 1.2, 1.3, 1.7, 1.8 y revisiones) 1.342 h = **4.767 h**. Capacidad: **4.160 h**. **Utilización: 115 %.**
- **Capacidad según la duración nivelada:** la comparación anterior usa las 26 semanas comprometidas. Si el proyecto dura 34 semanas, la capacidad productiva sube a 5.440 h y la utilización baja a 88 %, pero ese tiempo adicional está fuera del plazo contratado y se paga como costo de servicios y de gestión (ver `06b`).
- **Sensibilidad:** si la productividad de construcción es 20 % peor, el esfuerzo de construcción sube a 3.947 h, el total requerido llega a 5.441 h (131 % de la capacidad), el cronograma esperado a 188,3 días (37,7 semanas) y la probabilidad de cerrar en 26 semanas a < 1 % (red recalculada con esa productividad).

## 6. Cronograma

- **Hitos:** 1.1 Gestión del proyecto, 1.2 Requisitos, 1.3 Diseño, 1.4 Incremento 1, 1.5 Incremento 2, 1.6 Incremento 3, 1.7 Aseguramiento de calidad y 1.8 Despliegue y operación (los mismos nombres del Paso 4).
- **Actividades:** 41 issues `[ACT-01]` a `[ACT-41]` (ver `Actividades_ACT.md`).
- **Semanas:** 1 semana = 5 días laborables. La actividad se ubica en la semana que contiene su inicio y su fin.

| Resultado | Valor |
|---|---|
| Duración sin límite de recursos (red lógica) | 162,6 días laborables = 32,5 semanas |
| Duración esperada **nivelada** (suma de TE de la cadena crítica) | **166,1 días laborables = 33,2 semanas** |
| σ de la cadena crítica | 7,73 días |
| Plazo | 130 días (26 semanas) |
| Z = (130 − 166,1) / 7,73 | -4,67 |
| **Probabilidad de terminar en ≤ 26 semanas** | **< 1 %** |

**Cadena crítica (nivelada):** ACT-01 → ACT-02 → ACT-04 → ACT-06 → ACT-08 → ACT-10 → ACT-13 → ACT-14 → ACT-16 → ACT-19 → ACT-22 → ACT-23 → ACT-24 → ACT-25 → ACT-28 → ACT-30 → ACT-31 → ACT-34 → ACT-37 → ACT-39 → ACT-40 → ACT-41.

![Gantt](gantt.png)

*(Arrastre `gantt.png` al editor de la wiki para incrustarlo.)*

### Interpretación de la ruta crítica
1. La cadena crítica (que incluye las dependencias por recursos de la nivelación) recorre, por hito: 1.1 Gestión del proyecto: ACT-24, ACT-41; 1.2 Requisitos: ACT-01; 1.3 Diseño: ACT-02, ACT-04, ACT-06; 1.4 Incremento 1: acceso y catálogo: ACT-10, ACT-13, ACT-14; 1.5 Incremento 2: experiencia de aprendizaje: ACT-16, ACT-19, ACT-22, ACT-23; 1.6 Incremento 3: certificación, administración y pagos: ACT-25, ACT-28, ACT-30, ACT-31; 1.7 Aseguramiento de calidad: ACT-08, ACT-34, ACT-37; 1.8 Despliegue y operación de la beta: ACT-39, ACT-40. Las integraciones con la pasarela son el punto de mayor incertidumbre (P/O = 2,7 en el módulo de pagos).
2. La **auditoría externa y la corrección de hallazgos** tienen solo 6,5 días de holgura. Por eso se programan junto al cierre del Inc. 3 y no en serie después de él.
3. **La probabilidad de < 1 % es muy baja para un compromiso contractual.** Hay cuatro razones: la nivelación de recursos alarga la red lógica, el plan no tiene colchón de tiempo, PERT ignora las rutas casi críticas y la pasarela está aún «por definir» (RI-01). Esto justifica la reserva de gestión del 10 % y las **decisiones de la sección 7**.
4. La recepción de materiales de los 5 cursos (RSG-07) tiene 86,8 días de holgura. Aun así tiene fecha propia y es visible en el Gantt.

**Nivelación de recursos.** La red logística, sin límite de recursos, duraría 162,6 días y llegaría a picos de más de 5 integrantes equivalentes, lo que un equipo de 5 no puede ejecutar. Se **niveló** (ver abajo): el pico de la red nivelada es de 5,00 integrantes equivalentes y la duración sube a 166,1 días (+3,5 d). Actividades retrasadas por falta de recursos: ACT-07 (+5,0 d); ACT-08 (+3,5 d); ACT-25 (+2,0 d); ACT-36 (+4,3 d); ACT-37 (+6,5 d).

*Método.* Se parte de la red lógica (predecesoras del Paso 4) y se programa con un esquema en serie: cada actividad, en el orden de una lista de prioridad que respeta las precedencias, se ubica en el primer instante en que cabe con las demás. La restricción es **por persona**: nadie puede superar 1,0 FTE al mismo tiempo. Cada actividad tiene un responsable principal (el primero de su lista de roles, ver `06a` §4.1) y el resto de su dedicación se completa con las personas disponibles, empezando por las que tienen el rol afín, con un mínimo de 0,25 FTE por persona. Se evaluaron 4.000 listas de prioridad (holgura lógica LS con perturbación aleatoria y semilla fija) y se adoptó la de menor duración. Los controles de avance de gestión (hito 1.1) tienen prioridad máxima para cerrar cada etapa sin demora. Cuando una actividad se retrasa por falta de recursos, la hoja registra como predecesoras adicionales las actividades que liberaron la capacidad. Esas dependencias entran en el cálculo de la ruta crítica y de σ.
*Límites.* (1) La asignación por persona resulta del propio cronograma: cada issue `[ACT-XX]` indica quién trabaja y con qué dedicación, y la hoja `Carga_por_persona` verifica que el pico de cada persona sea de 1,0 FTE como máximo. (2) La recepción de materiales (ACT de 1.8) no cuenta para la capacidad: su duración la fija la entrega del cliente y su revisión parcial (25 %) se absorbe en el 15 % de tiempo no productivo. (3) El seguimiento semanal del líder (4 h por semana, 10 %) se mide aparte, como en el cálculo de utilización. (4) Es una heurística, no un óptimo garantizado.

## 7. Conciliación con el Paso 4 y decisiones sobre el plazo

**Reajuste de la distribución en el tiempo.** El Paso 4 §4.6.3 afirma que el Incremento 3 «recibe más tiempo porque concentra el mayor número de requisitos», pero su tabla le da 1,5 meses, igual que al Incremento 2. Con los FP calculados, la distribución real es:

| Etapa | % de FP | Semanas del cronograma | Días | Meses aprox. |
|---|---|---|---|---|
| Etapa 0: base común | n/a | S1–S5 | 24,3 | ≈ 1,1 |
| Incremento 1 | 19 % | S5–S9 | 19,7 | ≈ 0,9 |
| Incremento 2 | 34 % | S9–S16 | 38,0 | ≈ 1,8 |
| Incremento 3 | 47 % | S17–S29 | 63,7 | ≈ 2,9 |
| Etapa 4 (verificación final, validación, transición y operación) | n/a | S27–S34 | 35,0 | ≈ 1,6 |

El Inc. 3 es el más largo y el Inc. 1 el más corto, en proporción a sus FP. La tabla del Paso 4 debe reemplazarse por esta, con un comentario que explique el cambio (GP 2.6). Las etapas se solapan unas pocas semanas: el diseño detallado del Inc. 2 empieza durante la revisión del Inc. 1 y la auditoría arranca al integrar el módulo de pagos, antes de cerrar el resto del Inc. 3. Los hitos de cierre siguen en el mismo orden del Paso 4.

**Escenarios de decisión (calculados con el mismo modelo).**

| Escenario | FP aprox. | Puntos | Horas de construcción | Duración esperada | Probabilidad de cerrar en 26 sem. |
|---|---|---|---|---|---|
| Línea base | 346,5 | 216 | 3.289 | 166,1 d (33,2 sem.) | < 1 % |
| Recorte de la política del Paso 4: RF-28, RF-30 y RF-20 | 310,2 | 195 | 2.978 | 155,4 d (31,1 sem.) | < 1 % |
| Anterior + RF-19 (fuera de la política del Paso 4) | 305,8 | 190 | 2.904 | 153,9 d (30,8 sem.) | < 1 % |
| Anterior + RF-26 (fuera de la política del Paso 4) | 299,2 | 185 | 2.830 | 153,1 d (30,6 sem.) | < 1 % |
| Anterior + RF-17 certificado (último recurso: explícito en el modelo verbal) | 290,4 | 172 | 2.638 | 146,2 d (29,2 sem.) | < 1 % |

*Las diferencias de menos de 2 días entre escenarios cercanos están dentro del margen de la heurística de nivelación; no deben leerse como efecto del recorte.*

### Propuesta: ampliar el plazo de la beta a 36 semanas

El Paso 4 fija la beta en seis meses (OBJ-01) y manda recortar alcance de los últimos incrementos si hay retraso. Esa fecha viene del enunciado y se fijó **antes de contar con una estimación cuantitativa**. El Paso 6 es la primera vez que el plan se mide contra la capacidad real del equipo, y la medición contradice el plazo. La guía del Paso 6 prevé este caso («recortar alcance, ampliar equipo o cambiar plazo», por escrito y coherente con el Paso 4). Se propone **ampliar el plazo**, por los siguientes fundamentos.

**1. La carga no cabe en 26 semanas.** El esfuerzo requerido es de 4.767 h y la capacidad del equipo en 26 semanas es de 4.160 h (115 %). Para cumplir, cada integrante tendría que producir más de lo que un equipo de software sostiene: las fuentes publicadas dan una utilización de 70 a 80 % (`06b` §6).

**2. Dos técnicas independientes apuntan en la misma dirección.** El FPA (2.737 h) y el Planning Poker (3.197 h) dan, cada una por separado, una construcción cercana o superior a las 2.700 h, y se adopta la mayor por incremento (3.289 h). La productividad es la mediana publicada por el ISBSG (7,9 h/FP), no una cifra pesimista. Para un equipo junior sin velocidad histórica, un valor menor no tiene sustento.

**3. El problema no es de personas, sino de dependencias.** Aun con recursos ilimitados, la red lógica dura 162,6 días (32,5 semanas), más que los 130 días del plazo. La cadena Etapa 0, Incremento 1, Incremento 2, Incremento 3, auditoría y transición es secuencial por diseño del Paso 4, porque cada incremento se revisa con el cliente antes de alimentar el diseño del siguiente. Por eso **ampliar el equipo no resuelve el problema** y, además, rompe la restricción de cinco integrantes del Paso 4 (§4.2).

**4. Recortar alcance no basta.** Los recortes que respetan los objetivos (no se tocan RF-29, RF-33 ni los RF de compra, pago, inscripción, recibo y reembolso, exigidos por OBJ-06 y OBJ-07) reducen la duración, pero ninguno alcanza las 26 semanas. El más amplio de la tabla, que incluso quita el certificado RF-17 (escrito explícitamente en el modelo verbal y ligado a N-3 y N-4), llega a 29,2 semanas. La ruta crítica la determinan compras y pagos, su auditoría y las pruebas del Inc. 3, que esos recortes casi no tocan.

**5. Mantener 26 semanas traslada el riesgo a la calidad.** Con una probabilidad de cierre menor de 1 %, la forma de «cumplir» sería comprimir pruebas y correcciones, que es exactamente el riesgo RSG-08 del Paso 5 («Subestimación del esfuerzo que reduzca el tiempo de pruebas y correcciones»). Se comprometerían los requisitos de calidad, en particular los del módulo de pagos y su auditoría externa (RNF-15).

**6. La ampliación es acotada y su costo es pequeño.** El esfuerzo de las actividades no cambia, así que el costo laboral de la red tampoco. Solo se suman las semanas adicionales de gestión continua del líder y de servicios mensuales. Frente al plan esperado de 34 semanas, 36 semanas añaden unos COP 901.986 (gestión continua más servicios de nube de USD 315 al mes).

| Plazo | Equivale a | Probabilidad de cerrar |
|---|---|---|
| 26 semanas (plazo actual) | 6,0 meses | < 1 % |
| 30 semanas | 6,9 meses | 2 % |
| 34 semanas | 7,9 meses | 69 % |
| 36 semanas (propuesta) | 8,3 meses | 96 % |

La propuesta es de **36 semanas** (probabilidad cercana al 90 %), es decir, unos 8,3 meses en lugar de seis. Las semanas 1 a 26 del cronograma se mantienen y la ampliación se concentra al final (Inc. 3, auditoría y transición). Se recomienda **mantener, además, la política de recorte del Paso 4** (RF-28, RF-30 y RF-20) como reserva de alcance para un nuevo retraso, y aplicar las medidas de reducción de riesgo de la cadena de pagos: un checkout alojado de la pasarela que reduzca RF-23 y RF-24 (decisión ligada a RI-01 y RSG-10) y dividir RF-24 asignándole más integrantes desde el diseño.

**Qué se modifica y cómo queda trazado.** Se presenta como **propuesta fundamentada** al docente y al monitor, que representan la alta gerencia (GP 2.10), junto con esta argumentación. La propuesta modifica en el Paso 4: OBJ-01 (indicador de plazo), la restricción de seis meses del §4.2, la justificación 1 del §4.6.4 y la tabla del §4.6.3. Cada cambio deja un comentario con el motivo en la wiki y en los Issues (GP 2.6). El presupuesto y el cronograma de este paso ya parten del plazo que el análisis sustenta, y la diferencia con las 26 semanas del enunciado queda documentada y justificada, no oculta.

## 8. Resultado

TechEdu cuenta con una estimación de **346,5 FP y 216 puntos de historia** conciliadas en **3.289 h de construcción**, un cronograma de **33,2 semanas esperadas** con < 1 % de probabilidad de cerrar en 26, y un presupuesto con línea base de **COP 297.608.000** y presupuesto total de **COP 327.368.800** (ver `06b`). La duración esperada supera las 26 semanas. Con base en la argumentación de la sección 7 (la carga no cabe, las dos técnicas coinciden, las dependencias impiden acortar con más personas, el recorte no basta y mantener 26 semanas sacrifica la calidad), se **propone ampliar el plazo a 36 semanas**, con una probabilidad cercana al 90 %.

## 9. Archivos adjuntos
- `Paso6_Estimacion_Cronograma_Presupuesto.xlsx` (carpeta `02_Hoja_de_calculo`; arrastrar al editor de la wiki).
- `gantt.png` y `curva_s.png` (en esta carpeta).
