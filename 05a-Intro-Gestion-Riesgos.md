# Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión
de riesgos, mediante un ejercicio de *tailoring* de los procesos
correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017)
y de los objetivos y prácticas específicas y genéricas del CMMI
asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quienes lideren los ejercicios de *tailoring* de los
> Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3)
> procesos mínimos del Paso 7 — cada uno de los cinco integrantes del
> equipo realice un ejercicio completo e independiente de *tailoring*
> de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

# Paso 5. Tailoring normativo de gestión de riesgos

## 1. Introducción

### 1.1 Propósito del documento

Este documento define cómo el equipo de TechEdu abordará la gestión de riesgos del proyecto mediante la adaptación del proceso **6.3.4 Gestión de riesgos de ISO/IEC/IEEE 12207:2017** y de los objetivos y prácticas pertinentes de **CMMI**, tomando como referencia el documento *Una introducción a CMMI*. Se justifica la selección de los elementos normativos y se describe cómo se aplicarán considerando el alcance, las restricciones y el modelo de ciclo de vida del proyecto.

La gestión de riesgos permitirá identificar y analizar situaciones que puedan afectar el alcance, el cronograma, el costo o la calidad de TechEdu y preparar respuestas. El resultado de esta entrega será una **línea base del Registro de Riesgos**, con causas, efectos, responsables, valoraciones cualitativas de probabilidad e impacto, estrategias de respuesta y planes de acción.

### 1.2 Documentos complementarios

| Documento o artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| Modelo verbal y extensión del modelo verbal definida por el equipo — Paso 1 | Contexto de TechEdu, características de la plataforma y oferta mixta de cursos gratuitos y de pago. | Permite reconocer condiciones del proyecto y dependencias que pueden originar riesgos. |
| Especificación de requisitos — Paso 2 | Actores, necesidades de negocio y de interesados, requisitos funcionales, no funcionales y de interfaz. | Permite identificar riesgos asociados al cumplimiento de las funcionalidades, las condiciones de calidad y las integraciones. |
| Mapa y caracterización de procesos — Paso 3 | Grupos de procesos seleccionados y su descripción mediante entradas, actividades, salidas y recursos. | Ubica la gestión de riesgos dentro de P-02 Riesgos, medición y aseguramiento y permite reconocer su relación con los demás grupos de procesos. |
| Declaración de alcance, EDT y modelo de ciclo de vida — Paso 4 | Objetivos, restricciones, inclusiones, exclusiones, entregables y organización del trabajo por incrementos. | Delimita el análisis y permite identificar riesgos sobre los entregables y sus dependencias. |
| Registro de Riesgos — Issues y vista del Project en GitHub | Riesgos con sus causas, efectos, responsables, valoraciones, estrategias y planes de acción. | Constituye el resultado de la aplicación del proceso adaptado y reúne la línea base inicial de riesgos. |

## 2. Uso y adaptación de las normas (tailoring)

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.4 Gestión de riesgos

**Contexto que justifica la adaptación.** TechEdu contempla una plataforma de cursos gratuitos y de pago, organizada en tres incrementos y con dependencias de servicios externos. La gestión de riesgos se apoyará en el modelo verbal, los requisitos, el mapa de procesos y el alcance definidos para identificar y analizar situaciones que puedan afectar el proyecto y preparar sus respuestas. Se seleccionan las tareas necesarias para elaborar la línea base del Registro de Riesgos; se excluyen la ejecución de tratamientos, el monitoreo posterior y las tareas que requieren parámetros de interesados no disponibles.

| Actividad y tarea de 6.3.4.3 | Decisión | Justificación |
|---|---|---|
| **a) Planificar la gestión de riesgos — tarea 1. Definir la estrategia de gestión de riesgos.**<br><br>“Define the risk management strategy.” | **Se aplica.** | Permite establecer cómo el equipo identificará y analizará los riesgos de TechEdu, preparará sus respuestas y consolidará el registro. La estrategia definirá responsables, herramientas, uso de las escalas existentes y revisión de completitud y coherencia antes de establecer la línea base. Se documentará en la wiki y se aplicará mediante los Issues y la vista Registro de Riesgos del Project. |
| **a) Planificar la gestión de riesgos — tarea 2. Definir y registrar el contexto del proceso de gestión de riesgos.**<br><br>“Define and record the context of the Risk Management process.” | **Se aplica.** | Permite orientar la identificación y el análisis de riesgos a partir del alcance, las restricciones y las dependencias de TechEdu, documentados en el modelo verbal, los requisitos, el mapa de procesos y la planificación del proyecto. |
| **b) Gestionar el perfil de riesgos — tareas 1 a 3.** Definir umbrales y condiciones de aceptación, establecer y mantener el perfil de riesgos y comunicarlo periódicamente a los interesados.<br><br>**Tarea 1:** “Define and record the risk thresholds and conditions under which a level of risk may be accepted.”<br><br>**Tarea 2:** “Establish and maintain a risk profile.”<br><br>**Tarea 3:** “Periodically provide the relevant risk profile to stakeholders based upon their needs.” | **No se aplica.** | La entrega requiere un Registro de Riesgos con análisis cualitativo y planes de acción, sin exigir umbrales de aceptación ni la gestión y comunicación periódica de un perfil de riesgos. Además, no se dispone de los parámetros y las necesidades de información de los interesados necesarios para estas tareas. |
| **c) Analizar los riesgos — tarea 1. Identificar los riesgos en las categorías descritas en el contexto de gestión de riesgos.**<br><br>“Identify risks in the categories described in the risk management context.” | **Se aplica parcialmente.** | Se identificarán los riesgos relevantes para el alcance y las características de TechEdu utilizando los documentos y las fuentes existentes. Se omite la clasificación por categorías, porque no se requiere para elaborar el registro solicitado. |
| **c) Analizar los riesgos — tarea 2. Estimar la probabilidad de ocurrencia y las consecuencias de cada riesgo identificado.**<br><br>“Estimate the likelihood of occurrence and consequences of each identified risk.” | **Se aplica.** | Corresponde al análisis cualitativo exigido: se valoran la probabilidad y el impacto mediante los niveles bajo, medio y alto, considerando las consecuencias sobre alcance, cronograma, costo o calidad. |
| **c) Analizar los riesgos — tareas 3 y 4.** Evaluar cada riesgo frente a sus umbrales y definir y registrar estrategias y medidas de tratamiento recomendadas para los riesgos que no los cumplan.<br><br>**Tarea 3:** “Evaluate each risk against its risk thresholds.”<br><br>**Tarea 4:** “For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures.” | **No se aplica.** | Ambas tareas dependen de una comparación con umbrales de riesgo, que no se establecerán en esta adaptación. Las respuestas se definirán para los riesgos registrados a partir de su análisis cualitativo, sin utilizar umbrales de aceptación. |
| **d) Tratar los riesgos — tarea 1. Identificar las alternativas recomendadas para el tratamiento de los riesgos.**<br><br>“Identify recommended alternatives for risk treatment.” | **Se aplica.** | Permite identificar las alternativas de respuesta —evitar, transferir, mitigar o aceptar— y seleccionar la pertinente para cada riesgo, como base para elaborar el plan de acción exigido. |
| **d) Tratar los riesgos — tareas 2 a 4.** Implementar alternativas de tratamiento, monitorear continuamente los riesgos aceptados que no cumplan sus umbrales y coordinar las acciones de gestión del tratamiento seleccionado.<br><br>**Tarea 2:** “Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable.”<br><br>**Tarea 3:** “When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed.”<br><br>**Tarea 4:** “Once a risk treatment is selected, coordinate management action.” | **No se aplica.** | Estas tareas comprenden la ejecución y coordinación de tratamientos y el seguimiento de riesgos aceptados frente a umbrales. En esta entrega se prepararán los planes de acción, sin ejecutarlos, y no se establecerán umbrales ni acuerdos de aceptación con los interesados. |
| **e) Monitorear los riesgos — tareas 1 a 3.** Monitorear continuamente los riesgos y su contexto, reevaluarlos cuando cambie su estado, implementar y monitorear medidas para evaluar la efectividad de los tratamientos y detectar nuevos riesgos durante el ciclo de vida.<br><br>**Tarea 1:** “Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed.”<br><br>**Tarea 2:** “Implement and monitor measures to evaluate the effectiveness of risk treatments.”<br><br>**Tarea 3:** “Continually monitor for the emergence of new risks and sources throughout the life cycle.” | **No se aplica.** | Estas tareas requieren seguimiento continuo y evaluación de los resultados de los tratamientos. El trabajo comprende la identificación y el análisis inicial de los riesgos y la preparación de sus respuestas, sin ejecutar tratamientos ni realizar su seguimiento durante el proyecto. |

**Fuente:** ISO/IEC/IEEE 12207:2017, apartado 6.3.4.3, «Activities and tasks».

### 2.2 CMMI — Objetivo y prácticas genéricas

Se toma como orientación **GG 2 Institucionalizar un proceso administrado**, para que la gestión de riesgos de TechEdu cuente con planificación, recursos, responsables y mecanismos de control de sus registros. La selección de prácticas no supone el cumplimiento integral de todas las prácticas de GG 2.

> “The process is institutionalized as a managed process.”

**Fuente:** *Una introducción a CMMI*, apartado «Objetivos y Prácticas Genéricas», p. 12. Las citas en inglés corresponden a los enunciados normativos; las otras columnas describen su interpretación y adaptación a TechEdu.

| Práctica genérica | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso.**<br><br>“Establish and maintain the plan for performing the process.” | Definir cómo se realizará el proceso. | Se documentan los pasos para identificar y analizar los riesgos, asignar responsables, seleccionar respuestas y consolidar el registro. El criterio de salida es una línea base con los campos exigidos completos y coherentes. |
| **GP 2.3 Proveer recursos.**<br><br>“Provide adequate resources for performing the process, developing the work products, and providing the services of the process.” | Disponer de los recursos necesarios para ejecutar el proceso y producir sus resultados. | Se utilizan los documentos de los Pasos 1 a 4, las fuentes normativas, el tiempo de trabajo del equipo y GitHub como herramienta para documentar y organizar los riesgos. |
| **GP 2.4 Asignar responsabilidades.**<br><br>“Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process.” | Establecer quién se encarga del proceso y sus resultados. | El equipo distribuye las actividades de elaboración y revisión del registro y asigna un responsable a cada riesgo mediante Assignees, como exige el formulario de GitHub. |
| **GP 2.6 Administrar la configuración.**<br><br>“Place selected work products of the process under appropriate levels of control.” | Identificar la línea base del registro y conservar el historial y la justificación de sus modificaciones. | La wiki y los Issues conservan el historial de cambios. Se identifica el conjunto de riesgos que conforma la línea base mediante sus códigos y enlaces. Las modificaciones de valoraciones, respuestas o planes de acción se explican mediante comentarios en los Issues correspondientes. |
| **GP 2.7 Identificar e involucrar a los interesados.**<br><br>“Identify and involve the relevant stakeholders of the process as planned.” | Determinar quiénes intervienen en el proceso y cómo participan. | **Se aplica parcialmente.** Se toman los actores e involucrados identificados en el Paso 2 para reconocer qué riesgos pueden afectarlos y definir su participación prevista en los planes de respuesta, según la información disponible. No se afirma que se realizaron consultas o acuerdos con ellos. |
| **GP 2.10 Revisar el estado con la alta gerencia.**<br><br>“Review the activities, status, and results of the process with higher level management and resolve issues.” | Presentar el estado y los resultados del proceso a un nivel superior de revisión y atender las observaciones. | El equipo presenta el tailoring y el Registro de Riesgos al docente y al monitor, quienes representan la alta gerencia de la empresa en el ejercicio, e incorpora las observaciones recibidas. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no se establecerán políticas organizacionales), GP 2.5 (no se contempla una actividad de entrenamiento del personal), GP 2.8 (el monitoreo y control continuado del proceso queda fuera del alcance de esta entrega) y GP 2.9 (no se realizará una evaluación objetiva de adhesión del proceso; la revisión de completitud y coherencia del registro no equivale al cumplimiento de esta práctica).

### 2.3 CMMI — Área de proceso Gestión de Riesgos (RSKM)

Esta área permite preparar la gestión de riesgos, identificarlos y analizarlos, y desarrollar planes de respuesta. Tomando como referencia *Una introducción a CMMI*, se seleccionan los siguientes objetivos y prácticas y se relacionan con las tareas ISO previamente seleccionadas.

| Objetivo / práctica | Aplicación |
|---|---|
| **SG 1 Preparar la gestión de riesgos.**<br><br>“Preparation for risk management is conducted.” | **Se aplica parcialmente.** Se define la estrategia para elaborar el registro, utilizando la información y las escalas existentes. |
| **SP 1.1 Determinar las fuentes y categorías de riesgos.**<br><br>“Determine risk sources and categories.” | **No se aplica.** Se utilizan las fuentes ya definidas y no se establecerán categorías. |
| **SP 1.2 Definir los parámetros de los riesgos.**<br><br>“Define parameters used to analyze and categorize risks and to control the risk management effort.” | **No se aplica.** Se utilizan las escalas de probabilidad e impacto ya establecidas. |
| **SP 1.3 Establecer una estrategia de gestión de riesgos.**<br><br>“Establish and maintain the strategy to be used for risk management.” | **Se aplica.** Se documentarán el alcance de la gestión, los métodos de identificación y análisis, los responsables, las herramientas, las estrategias de respuesta y la revisión previa a la consolidación de la línea base. La estrategia se registrará en la wiki y los riesgos se documentarán mediante Issues y la vista Registro de Riesgos del Project. Se relaciona con **ISO 6.3.4.3 a), tareas 1 y 2**. |
| **SG 2 Identificar y analizar los riesgos.**<br><br>“Risks are identified and analyzed to determine their relative importance.” | **Se aplica parcialmente.** Se identificarán y analizarán los riesgos relevantes para los objetivos y compromisos del proyecto, utilizando las escalas existentes. Se omiten la categorización y la priorización. |
| **SP 2.1 Identificar los riesgos.**<br><br>“Identify and document risks.” | **Se aplica.** Se identificarán situaciones inciertas que puedan afectar el alcance, el cronograma, los costos o la calidad de TechEdu. Cada riesgo se documentará con su causa, posible efecto y responsable. Se relaciona con **ISO 6.3.4.3 c), tarea 1**, aplicada parcialmente al omitir las categorías. |
| **SP 2.2 Evaluar, categorizar y priorizar los riesgos.**<br><br>“Evaluate and categorize each identified risk using defined risk categories and parameters, and determine its relative priority.” | **No se aplica.** No se realizará categorización ni priorización. La valoración cualitativa exigida se aborda mediante **ISO 6.3.4.3 c), tarea 2**. |
| **SG 3 Mitigar los riesgos.**<br><br>“Risks are handled and mitigated as appropriate to reduce adverse impacts on achieving objectives.” | **Se aplica parcialmente.** Se preparan las respuestas y los planes de acción, sin ejecutarlos. |
| **SP 3.1 Desarrollar planes de mitigación de riesgos.**<br><br>“Develop a risk mitigation plan in accordance with the risk management strategy.” | **Se aplica.** Para cada riesgo se documentará la respuesta seleccionada y un plan con acciones concretas de prevención o contingencia, responsables y condiciones de activación cuando corresponda. Se consideran los recursos disponibles y las restricciones del proyecto. Complementa **ISO 6.3.4.3 d), tarea 1**, mediante el desarrollo de las alternativas seleccionadas en planes de acción. |
| **SP 3.2 Implementar los planes de mitigación de riesgos.**<br><br>“Monitor the status of each risk periodically and implement the risk mitigation plan as appropriate.” | **No se aplica.** La entrega comprende la preparación del plan de gestión del proyecto; no se ejecutarán los planes de respuesta ni se monitorearán sus resultados. |

**Fuente:** *Una introducción a CMMI*, apartado «Gestión del Riesgo (RSKM)», p. 33.

## 3. Narrativa de implementación: cómo se llevará a cabo el proceso

La gestión de riesgos de TechEdu se organizará considerando el plazo de seis meses para la beta, el equipo de cinco integrantes y el desarrollo en tres incrementos. El proceso abarcará la identificación, el análisis cualitativo y la planificación de respuestas a los riesgos que puedan afectar el alcance, el cronograma, los costos y la calidad. En esta entrega se establecerán la estrategia y la línea base inicial del Registro de Riesgos, con causas, efectos, responsables, valoraciones de probabilidad e impacto, estrategias de respuesta y planes de acción.

### 3.1 Planificación, recursos y responsabilidades

El equipo de TechEdu documentará en `05a-Intro-Gestion-Riesgos` la estrategia para elaborar el registro: revisar el contexto, identificar los riesgos, describir sus causas y efectos, valorar su probabilidad e impacto y definir las respuestas y los planes de acción. Se seguirá esta secuencia hasta obtener una línea base con los campos exigidos completos y coherentes. Así se aplican conjuntamente **ISO 6.3.4.3 a), tarea 1**, **CMMI RSKM SP 1.3 Establecer una estrategia de gestión de riesgos** y **GP 2.2 Planificar el proceso**.

Como recursos, se utilizarán los documentos de los Pasos 1 a 4, las fuentes normativas, el tiempo de trabajo de los cinco integrantes y GitHub: la wiki para documentar el tailoring, los Issues para registrar cada riesgo y el Project para reunirlos. El equipo distribuirá las tareas de identificación, análisis y preparación de respuestas y asignará un responsable a cada riesgo mediante Assignees. Esto concreta **CMMI GP 2.3 Proveer recursos** y **GP 2.4 Asignar responsabilidades**.

### 3.2 Contexto e identificación de riesgos

El equipo revisará el modelo verbal y su extensión, los requisitos, el mapa de procesos, el alcance, la EDT y el modelo de ciclo de vida para reconocer las condiciones que pueden originar riesgos en TechEdu. Considerará el plazo de seis meses para la beta, los tres incrementos, las dependencias entre módulos y los servicios externos previstos. Esta información permitirá describir el contexto del análisis, aplicando **ISO 6.3.4.3 a), tarea 2**.

A partir de estos insumos, los integrantes identificarán eventos inciertos que puedan afectar el alcance, el cronograma, el costo o la calidad y distinguirán sus causas y posibles efectos. Cada riesgo se documentará mediante el formulario Riesgo, con un título iniciado por `[RSG-XX]`, la etiqueta `riesgo` y un responsable en Assignees. Así se aplica **CMMI RSKM SP 2.1 Identificar los riesgos**, relacionada con la identificación prevista en **ISO 6.3.4.3 c), tarea 1**, aplicada parcialmente al omitir la clasificación por categorías.

### 3.3 Análisis cualitativo de los riesgos

Para cada riesgo identificado, el equipo analizará las condiciones que podrían provocar su ocurrencia y las consecuencias sobre el alcance, el cronograma, el costo o la calidad de TechEdu. Con base en ese análisis, completará los campos Probabilidad de ocurrencia e Impacto, utilizando los niveles bajo, medio y alto establecidos en el formulario de GitHub. Esto aplica **ISO 6.3.4.3 c), tarea 2**: estimar la probabilidad de ocurrencia y las consecuencias de cada riesgo identificado.

El efecto descrito en cada Issue sustentará la valoración del impacto, mientras que la causa y las condiciones del proyecto permitirán estimar la probabilidad. Ambas valoraciones orientarán la preparación de la respuesta correspondiente. De esta manera, la tarea ISO complementa la identificación realizada mediante **CMMI RSKM SP 2.1** y contribuye parcialmente al objetivo **SG 2 Identificar y analizar los riesgos**, sin incorporar categorías, prioridades ni umbrales de aceptación.

### 3.4 Estrategias de respuesta y planes de acción

El equipo examinará las alternativas evitar, transferir, mitigar o aceptar y seleccionará la respuesta adecuada para cada riesgo, considerando su causa, efecto y valoración cualitativa. La elección quedará documentada en el campo Estrategia de respuesta del Issue, aplicando **ISO 6.3.4.3 d), tarea 1**: identificar alternativas recomendadas para el tratamiento de riesgos. Para los ocho riesgos de la línea base propuesta se seleccionó mitigar, porque las acciones previstas buscan reducir su probabilidad o sus consecuencias.

A continuación, se completará el campo Plan de acción con pasos concretos de prevención o contingencia. Por ejemplo, ante posibles incompatibilidades entre módulos, se propondrá acordar sus interfaces y realizar pruebas de integración antes de validar el incremento. Así se aplica **CMMI RSKM SP 3.1 Desarrollar planes de mitigación de riesgos**, que complementa la identificación de alternativas de ISO mediante su desarrollo en acciones planificadas. Esto evidencia la aplicación parcial de **SG 3 Mitigar los riesgos**, limitada a preparar las respuestas.

### 3.5 Participación de los involucrados y revisión con la alta gerencia

El equipo revisará los actores e involucrados identificados en el Paso 2 para reconocer quiénes podrían verse afectados por los riesgos y qué participación se preverá para ellos en los planes de acción, cuando corresponda. Por ejemplo, una respuesta relacionada con la pasarela de pagos podrá contemplar solicitar soporte al proveedor. Esta participación quedará planteada como una acción prevista, sin afirmar que se realizaron consultas o acuerdos. Así se evidencia la aplicación parcial de **CMMI GP 2.7 Identificar e involucrar a los interesados**.

El equipo presentará el tailoring y el Registro de Riesgos al docente y al monitor, quienes representan la alta gerencia de la empresa en el ejercicio. Con ellos revisará las decisiones de adaptación y los resultados obtenidos, aclarará las observaciones recibidas y realizará los ajustes correspondientes en la wiki y los Issues. Esto concreta **CMMI GP 2.10 Revisar el estado con la alta gerencia**.

### 3.6 Consolidación de la línea base y registro de cambios

El equipo reunirá los Issues en la vista Registro de Riesgos del Project, filtrada por `label:riesgo`. Antes de consolidar la línea base, comprobará que cada riesgo tenga causa, efecto, responsable en Assignees, probabilidad, impacto, estrategia de respuesta y plan de acción, y que estos campos sean coherentes entre sí. Con ello se cumple el criterio de salida establecido mediante **CMMI GP 2.2 Planificar el proceso**.

La página de la wiki incluirá los enlaces a los Issues que conforman la línea base inicial. El historial de la wiki y de los Issues permitirá reconocer los cambios realizados durante su elaboración; cuando se modifique una valoración, una respuesta o un plan de acción, el equipo dejará un comentario que explique el ajuste. Así se aplica **CMMI GP 2.6 Administrar la configuración**, manteniendo identificados los registros y las razones de sus modificaciones.

### 3.7 Resultado

Al finalizar, TechEdu contará con una estrategia documentada en la wiki y una línea base del Registro de Riesgos reunida en el Project. Cada riesgo tendrá su Issue con causa, efecto, responsable, valoración cualitativa de probabilidad e impacto, estrategia de respuesta y plan de acción.

El resultado integra la planificación, la identificación, el análisis y la preparación de respuestas seleccionados de ISO/IEC/IEEE 12207:2017 con las prácticas pertinentes de CMMI. La distribución de responsabilidades, la participación prevista de los involucrados, la revisión con el docente y el monitor y el historial de cambios respaldarán la elaboración del registro.

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
