# Modelo de ciclo de vida

Base normativa. Esta sección materializa la tarea 3 de la actividad a) Definir el proyecto del proceso 6.3.1 Planificación del proyecto de la ISO/IEC/IEEE 12207:2017 (definir y mantener un modelo de ciclo de vida compuesto por etapas), apoyada en la práctica SP 1.3 Definir el ciclo de vida del proyecto del área de proceso PP del CMMI (ver [[04a-Tailoring-Normativo-Planificacion-Proyecto]]). Parte del mapa de procesos del Paso 3 ([[03a-Mapa-Procesos-Caracterizacion]]), cuyos procesos se organizan en los grupos P-01 a P-09. Estos identificadores se utilizan para relacionar las etapas del ciclo de vida con los procesos seleccionados.

### 4.6.1 Modelo seleccionado

Se selecciona un modelo iterativo-incremental con una etapa inicial de alcance acotado, tres incrementos funcionales construidos en secuencia y una etapa final de estabilización, lanzamiento y operación de la beta. La etapa inicial establece la base general del producto y las decisiones de arquitectura necesarias para comenzar; los requisitos y el diseño detallado se desarrollan y revisan dentro de cada incremento.

- Incremental: el producto se entrega por partes. Cada incremento añade módulos completos y desplegables sobre los anteriores:
1. Incremento 1 (acceso y catálogo): MOD-01 Registro y acceso (incluye autenticación externa, RI-05), MOD-02 Catálogo e inscripción (cursos gratuitos) y la gestión administrativa de cursos (RF-18).
2. Incremento 2 (experiencia de aprendizaje): MOD-03 Contenidos y actividades, MOD-04 Interacción y retroalimentación y MOD-05 Evaluaciones y progreso.
3. Incremento 3 (certificación, administración y pagos): MOD-06 Certificación, MOD-07 Administración e informes (incluida la encuesta de satisfacción RF-33) y MOD-08 Compras y pagos, que completa la inscripción en cursos de pago.
- Iterativo: dentro de cada incremento se recorre el mismo ciclo (requisitos del incremento → diseño detallado → implementación e integración → verificación y validación) y lo aprendido en la revisión se incorpora al siguiente incremento.

### 4.6.2 Representación gráfica

![Modelo de ciclo de vida de TechEdu](images/04c-ciclo-vida.excalidraw.png)

Figura 2. Modelo de ciclo de vida iterativo-incremental

### 4.6.3 Orden y relación entre los procesos seleccionados

El ciclo de vida utiliza los grupos definidos en el mapa de procesos del Paso 3. Los procesos clave organizan el trabajo desde la definición de necesidades y requisitos hasta la puesta en servicio de la beta. P-01 orienta la planificación y el control, mientras que P-02, P-08 y P-09 proporcionan apoyo a las distintas etapas.

1. Etapa 0: base común. P-03 Negocio y requisitos establece el alcance general, toma la línea base del Paso 2 como referencia y distribuye las funcionalidades entre los incrementos. P-04 Arquitectura y diseño define la estructura modular, las relaciones principales entre componentes y las decisiones técnicas necesarias para iniciar. Esta etapa tiene un alcance acotado: los requisitos de cada incremento y su diseño detallado se desarrollan y revisan dentro del incremento correspondiente. La arquitectura inicial puede ajustarse cuando los resultados de las revisiones lo requieran.
2. Etapas 1 a 3: incrementos. Cada incremento recorre P-03 para detallar y revisar sus requisitos, P-04 para detallar el diseño de sus módulos, P-05 para implementarlos e integrarlos y P-06 para verificar el cumplimiento de sus requisitos y validar las funcionalidades correspondientes. Los resultados de cada revisión permiten ajustar el trabajo del incremento siguiente. Se conserva la distribución definida: acceso y catálogo; experiencia de aprendizaje; y certificación, administración y pagos.
3. Etapa 4: estabilización, lanzamiento y operación. P-06 comprende la verificación y validación del producto integrado (6.4.11) antes de la transición (6.4.10). A continuación, P-07 agrupa la transición, la operación y el mantenimiento: despliegue en producción, carga de los cinco cursos iniciales y comprobaciones de puesta en servicio. Después del lanzamiento comienza la operación asistida, con monitoreo y atención de incidencias hasta el cierre del proyecto. La duración y los criterios de cierre se precisan en [[08a-PMP]] y [[08b-Contrato]]. La operación y el mantenimiento posteriores al cierre permanecen fuera del alcance.
4. Procesos transversales (durante todas las etapas).

| Clasificación | Grupo | Relación con el ciclo de vida |
| --- | --- | --- |
| Estratégico | P-01 Planificación y control del proyecto | Organiza el alcance, el cronograma, los recursos y el presupuesto, y establece cómo se comparará el avance con lo planificado. |
| Apoyo | P-02 Riesgos, medición y aseguramiento | Reúne la gestión de riesgos, las mediciones necesarias y el aseguramiento del cumplimiento de los procesos y productos definidos para el proyecto. Su aplicación se precisa en los apartados y ejercicios de tailoring correspondientes. |
| Apoyo | P-08 Infraestructura y recursos humanos | Define los recursos del equipo y los entornos necesarios para las actividades previstas en cada etapa. |
| Apoyo | P-09 Configuración, información y conocimiento | Organiza el control de versiones, las líneas base, la documentación y la conservación del conocimiento generado durante el proyecto. |

Relación con el mapa de procesos. El flujo principal conecta P-03 → P-04 → P-05 → P-06 → P-07. Dentro de cada incremento se repite el recorrido P-03 → P-04 → P-05 → P-06. P-01 orienta el conjunto y los grupos de apoyo P-02, P-08 y P-09 respaldan las etapas según las necesidades del proyecto. El proceso de Suministro (6.1.2) del Paso 3 respalda los acuerdos con el cliente y la entrega contractual.

### Distribución aproximada en el tiempo

| Etapa | Semanas | Procesos clave | Hito de cierre |
| --- | --- | --- | --- |
| Etapa 0: base común | 1 a 5 | P-03 y P-04, con alcance inicial acotado | Base general del producto y arquitectura inicial establecidas |
| Incremento 1 | 5 a 9 | P-03, P-04, P-05 y P-06 | Acceso, catálogo e inscripción gratuita funcionando |
| Incremento 2 | 9 a 16 | P-03, P-04, P-05 y P-06 | Experiencia de aprendizaje completa |
| Incremento 3 | 17 a 29 | P-03, P-04, P-05 y P-06 | Certificación, administración, encuesta y compras operativas |
| Etapa 4: estabilización y lanzamiento | 29 a 32 | P-06 y P-07 | Beta en producción con cinco cursos (límite: semana 34) |
| Etapa 4 (continuación): operación asistida | 32 a 34 | P-07 | Acta de cierre tras ocho días hábiles de operación asistida (límite: semana 36) |

El Incremento 3 recibe más tiempo que el Incremento 1 porque concentra más requisitos e incluye la integración con la pasarela de pagos. El cronograma detallado del Paso 6 ([[06a-Intro-Estimacion]]) se construye a partir de esta distribución y de los paquetes de trabajo de la EDT.

En el Paso 4 esta distribución se hizo en meses, sobre el plazo de seis meses del modelo verbal. La estimación del Paso 6 la reemplazó por las semanas del cronograma nivelado que muestra la tabla, con un plazo de 36 semanas ([[08a-PMP]], sección 1.1.4). El esfuerzo de especificación de requisitos y diseño detallado se incluye en cada incremento; la etapa inicial contempla únicamente la base general del producto y la arquitectura necesaria para comenzar.

### 4.6.4 Justificación

1. Fecha de beta comprometida. El modelo verbal pedía seis meses; la estimación del Paso 6 mostró que el alcance no cabe en ese plazo, y el plazo acordado es de 36 semanas ([[06a-Intro-Estimacion]], sección 7). Con entregas incrementales, el cliente cuenta con producto funcionando desde la semana 9, al cierre del Incremento 1. Si surge un retraso, el equipo podrá proponer que algunas funcionalidades pasen a una entrega posterior (RF-28, RF-30 y RF-20). El cambio de alcance se tramitará mediante el procedimiento de control de cambios.
2. Las metas del proyecto solo se validan con usuarios reales. Un SUS de al menos 68 y una tasa de finalización del 70 % dependen de cómo los usuarios viven la plataforma. Las revisiones con usuarios piloto al cierre de cada incremento permiten corregir la usabilidad antes del lanzamiento, y no descubrir los problemas en la validación final.
3. Desarrollo progresivo de requisitos y diseño. La organización de TechEdu en módulos permite distribuir las funcionalidades entre los tres incrementos. Se establece una arquitectura inicial acotada y, dentro de cada incremento, se detallan y revisan sus requisitos y su diseño, incorporando los ajustes derivados de las revisiones anteriores.
4. El orden de los incrementos sigue el recorrido del estudiante (registrarse → inscribirse → aprender → certificarse → comprar más cursos) y las dependencias técnicas entre módulos, de modo que cada incremento se apoya en el anterior.
5. Planificación de la integración de pagos. El módulo de compras y pagos (MOD-08) depende de una pasarela externa y exige una auditoría de seguridad (RNF-15). La arquitectura inicial identifica esta dependencia y sus condiciones técnicas principales, y en la Etapa 0 se hace una prueba inicial de la pasarela en sandbox (EDT 1.3.4). El diseño detallado y las pruebas de integración completas se incluyen en el Incremento 3, junto con la auditoría y la corrección de hallazgos antes del lanzamiento.
6. Requisitos no funcionales verificables en cada incremento. Rendimiento (≤ 2 s), accesibilidad (WCAG 2.1 AA) y seguridad (2FA, cifrado) se verifican de forma acumulada en cada incremento, en lugar de concentrar todas las pruebas al final.

### Modelos descartados

| Modelo | Por qué no se eligió |
| --- | --- |
| Cascada | Toda la validación con usuarios ocurre al final; un SUS insuficiente o un retraso se detectarían cuando ya no hay margen dentro del plazo. |
| Paralelo | No hay ramas independientes (como hardware y software); los módulos de TechEdu dependen unos de otros y comparten arquitectura. |
| Ágil puro (Scrum sin planificación de alcance) | El escenario es una licitación con alcance y plazo comprometidos en un contrato y un límite de costos; se necesita una planificación con línea base, aunque la ejecución dentro de cada incremento sea iterativa. |
