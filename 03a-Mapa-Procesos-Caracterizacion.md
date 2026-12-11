# Paso 3. Mapa de procesos y ciclo de vida

## 1. Documentación en la wiki y en GitHub Actions (Instrucción)

La página 03a-Mapa-Procesos-Caracterizacion reúne las fichas de los procesos estratégicos, de apoyo y clave, junto con el diagrama del mapa completo. El workflow de flujo único genera docs/mapa-procesos.md con las fichas de los procesos clave, de acuerdo con el flujo definido en el Paso 4.

## 2. Selección y tailoring de procesos (Instrucción)

Se seleccionaron 24 procesos de ISO/IEC/IEEE 12207:2017. Las tres categorías reflejan la función de cada proceso en TechEdu. Los códigos P-01 a P-09 conservan la correspondencia con los bloques del Paso 4 y aparecen junto a las fichas correspondientes.

El Suministro (6.1.2) se incorpora como proceso de apoyo contractual porque el equipo participa como proveedor en la licitación. La Adquisición (6.1.1) queda fuera de la selección: el alcance contempla integrar servicios externos y no desarrolla un proceso independiente para su contratación.

## 3. Caracterización de los procesos

### 3.1 Procesos estratégicos

#### P-01 Planificación y control del proyecto

**Procesos ISO:** 6.3.1 Planificación del proyecto y 6.3.2 Evaluación y control del proyecto.

**Tipo:** Estratégico.

**Justificación de la selección:** Se selecciona porque permite convertir los requisitos y las restricciones de TechEdu en un plan con alcance, entregables, responsabilidades, cronograma y presupuesto coherentes. El plazo de seis meses y la organización en tres incrementos requieren establecer dependencias y distribuir los recursos disponibles. Durante la elaboración del plan, la evaluación y el control permiten comprobar el avance de los entregables académicos y ajustar el trabajo cuando se presenten desviaciones.

**Entradas:** Modelo verbal, requisitos, condiciones de la entrega, alcance y disponibilidad del equipo.

**Actividades:** Definir el alcance, los entregables y la EDT; estimar esfuerzo, duración y costos; establecer el cronograma y distribuir responsabilidades. Revisar el avance de la elaboración del plan y acordar ajustes ante desviaciones.

**Salidas:** Alcance, EDT, estimaciones, cronograma, presupuesto y ajustes de planificación documentados.

**Recursos:** Integrantes del equipo, docente y monitor como instancia de revisión, documentos del proyecto y GitHub Projects.

### 3.2 Procesos de apoyo

#### P-02 Riesgos, medición y aseguramiento

**Procesos ISO:** 6.3.4 Gestión de riesgos, 6.3.7 Medición y 6.3.8 Aseguramiento de la calidad.

**Tipo:** De apoyo.

**Justificación de la selección:** Se selecciona porque la viabilidad del plan depende de reconocer las situaciones que pueden afectar sus compromisos y comprobar la consistencia de los entregables. La gestión de riesgos permite anticipar dificultades relacionadas con pagos, seguridad, servicios externos y disponibilidad del equipo, y preparar respuestas. La medición aporta las medidas que se incluyan expresamente en la planificación, mientras que el aseguramiento permite revisar que los documentos y registros cumplan los criterios de la entrega. Estas funciones respaldan transversalmente la elaboración del plan, por lo que el grupo se clasifica como apoyo.

**Entradas:** Requisitos, alcance, EDT, estimaciones, restricciones, rúbrica e instrucciones del repositorio.

**Actividades:** Identificar riesgos, valorar su probabilidad e impacto y preparar estrategias y planes de acción; definir las medidas y fuentes de datos que se utilizarán para evaluar los aspectos contemplados en el plan; revisar la correspondencia de los entregables con los criterios establecidos y registrar las correcciones necesarias.

**Salidas:** Línea base del Registro de Riesgos, medidas previstas documentadas y observaciones de revisión con sus ajustes.

**Recursos:** Equipo, docente y monitor, formularios de riesgos, wiki, Issues y GitHub Projects.

#### P-08 Infraestructura y recursos humanos

**Procesos ISO:** 6.2.2 Gestión de infraestructura y 6.2.4 Gestión de recursos humanos.

**Tipo:** De apoyo.

**Justificación de la selección:** Se selecciona porque las estimaciones solo son viables si consideran las herramientas, los servicios y las personas necesarios para realizar el trabajo. Las restricciones tecnológicas de TechEdu y la disponibilidad de cinco integrantes condicionan la distribución de tareas, los costos y los tiempos. Este grupo permite identificar los recursos previstos y asignar responsabilidades, además de disponer de las herramientas que utiliza el equipo para elaborar y organizar el plan.

**Entradas:** Alcance, EDT, restricciones tecnológicas y disponibilidad de los integrantes.

**Actividades:** Identificar herramientas, servicios y necesidades de infraestructura que deben considerarse en las estimaciones; definir roles y asignar responsabilidades para elaborar los entregables.

**Salidas:** Recursos previstos, necesidades de infraestructura y distribución de roles y responsabilidades.

**Recursos:** Equipo, información de las tecnologías previstas, documentos de estimación y GitHub Projects.

#### P-09 Configuración, información y conocimiento

**Procesos ISO:** 6.3.5 Gestión de la configuración, 6.3.6 Gestión de la información y 6.2.6 Gestión del conocimiento.

**Tipo:** De apoyo.

**Justificación de la selección:** Se selecciona porque los documentos del plan se relacionan entre sí y una modificación de requisitos o alcance puede afectar la EDT, las estimaciones y los riesgos. Identificar versiones, conservar el historial de cambios y mantener enlaces entre los registros ayuda a evitar que el equipo trabaje con información contradictoria. Registrar las decisiones y aclaraciones permite compartir su fundamento entre los integrantes y mantener la coherencia de la documentación publicada en GitHub.

**Entradas:** Documentos del proyecto, requisitos registrados, observaciones recibidas y decisiones del equipo.

**Actividades:** Identificar las versiones y líneas base; conservar el historial de cambios; organizar y enlazar la documentación; registrar decisiones y aclaraciones para que los integrantes puedan consultarlas y reutilizarlas.

**Salidas:** Documentación organizada, versiones y líneas base identificadas, historial de cambios y decisiones registradas.

**Recursos:** Integrantes del equipo, Git, repositorio, wiki e Issues.

### 3.3 Procesos clave o misionales

#### P-03 Negocio y requisitos

**Procesos ISO:** 6.4.1 Análisis del negocio o misión, 6.4.2 Definición de necesidades y requisitos de los interesados y 6.4.3 Definición de requisitos del sistema y del software.

**Tipo:** Clave o misional.

**Justificación de la selección:** Se selecciona porque el alcance y las estimaciones necesitan partir de una comprensión clara del problema que TechEdu busca resolver y de las capacidades que debe ofrecer. Relacionar las necesidades de negocio, los actores y los requisitos permite justificar cada funcionalidad y distinguir lo solicitado de las extensiones propuestas por el equipo. Sus resultados constituyen la base para definir los entregables, elaborar la EDT e identificar los riesgos, evitando planificar trabajo sin un requisito o una necesidad que lo respalde.

**Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.

**Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.

**Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.

**Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

#### P-04 Arquitectura y diseño

**Procesos ISO:** 6.4.4 Definición de la arquitectura y 6.4.5 Definición del diseño.

**Tipo:** Clave o misional.

**Justificación de la selección:** Se selecciona porque estimar el desarrollo requiere considerar cómo se organizará la solución y qué relaciones existirán entre sus componentes. La separación entre interfaz, servidor, base de datos y servicios externos introduce trabajo y dependencias que deben contemplarse en la planificación. Representar arquitectura y diseño permite prever esas actividades, sus recursos y sus resultados, sin afirmar que en esta entrega se producirá un diseño técnico completo.

**Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.

**Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.

**Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.

**Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

#### P-05 Implementación e integración

**Procesos ISO:** 6.4.7 Implementación y 6.4.8 Integración.

**Tipo:** Clave o misional.

**Justificación de la selección:** Se selecciona porque la construcción de funcionalidades y la conexión entre módulos representan una parte central del esfuerzo y del costo del proyecto que estamos planificando. Considerarlas conjuntamente permite organizar los tres incrementos y reconocer que desarrollar componentes por separado no garantiza que funcionen como un sistema. Su inclusión sustenta la estimación, la asignación de recursos y las dependencias del cronograma; la programación y la integración se describen como trabajo futuro previsto.

**Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.

**Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.

**Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.

**Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

#### P-06 Verificación y validación

**Procesos ISO:** 6.4.9 Verificación y 6.4.11 Validación.

**Tipo:** Clave o misional.

**Justificación de la selección:** Se selecciona porque el plan debe reservar esfuerzo, tiempo y recursos para comprobar tanto el cumplimiento de los requisitos como la adecuación de la solución a las necesidades identificadas. Los flujos de aprendizaje, certificación y pagos y los requisitos no funcionales requieren comprobaciones que no pueden quedar implícitas dentro de la programación. Este grupo permite contemplar las pruebas, revisiones y correcciones necesarias antes de aceptar cada incremento y realizar la transición a la beta.

**Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.

**Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.

**Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.

**Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

#### P-07 Transición, operación y mantenimiento

**Procesos ISO:** 6.4.10 Transición, 6.4.12 Operación y 6.4.13 Mantenimiento.

**Tipo:** Clave o misional.

**Justificación de la selección:** Se selecciona porque el resultado futuro previsto es una beta disponible con cinco cursos, lo que exige planificar su puesta en servicio y la atención de su funcionamiento durante el periodo incluido en el alcance. El despliegue, la atención de incidentes y las correcciones requieren recursos y tiempo que deben reflejarse en el presupuesto y el cronograma. Su inclusión permite delimitar estos compromisos y evitar que el plan termine en la construcción del software sin contemplar cómo se pondrá a disposición de los usuarios.

**Entradas previstas:** Versión validada, cinco cursos iniciales, infraestructura prevista y requisitos operativos.

**Actividades previstas:** Preparar y desplegar la beta; comprobar su disponibilidad inicial; atender reportes de funcionamiento y realizar las correcciones correspondientes durante el periodo contemplado.

**Salidas previstas:** Beta puesta en servicio, registros de operación y actualizaciones verificadas.

**Recursos previstos:** Equipo técnico, infraestructura, herramientas de soporte y documentación de despliegue.

## 3.4 Diagrama del mapa de procesos

El mapa muestra cómo los procesos estratégicos orientan el trabajo y cómo los de apoyo aportan recursos, información y acuerdos. Los procesos clave convierten las necesidades y requisitos en una beta operativa.

<img width="3260" height="2109" alt="Mapa de procesos de TechEdu" src="https://github.com/user-attachments/assets/7f258024-1a40-461a-980b-68f73357d12c" />

Figura 1. Mapa de procesos de TechEdu.

### Descripción del mapa

El mapa organiza los procesos de TechEdu en estratégicos, clave y de apoyo. La planificación y el control orientan el proyecto. Los procesos clave siguen el flujo desde negocio y requisitos hasta arquitectura y diseño, implementación e integración, verificación y validación y, finalmente, transición, operación y mantenimiento.

Los procesos de apoyo respaldan estas actividades mediante la gestión de riesgos, la medición, el aseguramiento, los recursos, la infraestructura y la administración de la configuración, la información y el conocimiento. Las entradas son las necesidades, los requisitos y las restricciones; el resultado previsto es una beta operativa con cinco cursos. El Paso 4 detalla cómo se organizan estos procesos en el ciclo de vida del proyecto.