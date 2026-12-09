# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| 6.4.3 Definición de requisitos del sistema y del software | RNF-01 a RNF-15. Las métricas de RNF-01 a RNF-05, RNF-09 y RNF-15 aún deben precisarse. | Traduce cada RNF en enunciado, métrica y criterio de aceptación, y registra su origen en el Paso 2. |
| 6.4.4 Definición de la arquitectura | RNF-10 a RNF-14 | Define la arquitectura modular, la escalabilidad y el límite con la pasarela de pagos, donde se cumplen los controles de tarjeta y cifrado. |
| 6.3.7 Medición | RNF-01 a RNF-05, RNF-10 | Define cómo recolectar los datos y compararlos con los umbrales de rendimiento, disponibilidad y usabilidad. |
| 6.3.8 Aseguramiento de la calidad | RNF-05, RNF-06, RNF-07, RNF-13, RNF-14 | Revisa que los entregables y sus evidencias cumplan los criterios acordados. |
| 6.4.9 Verificación | RNF-01 a RNF-15 | Ejecuta las pruebas, compara resultados con los criterios y recopila evidencias, incluida la auditoría de pagos (RNF-15). |
| 6.4.11 Validación | RNF-05 y RNF-06 | Comprueba la usabilidad y la accesibilidad con usuarios piloto en la revisión de cada incremento. |
| 6.2.5 Gestión de la calidad | RNF-01 a RNF-15 | Establece el plan de calidad, las responsabilidades y las evidencias requeridas. |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| 6.3.4 Gestión de riesgos | RSG-01 a RSG-08 | Planifica la gestión, identifica y analiza los riesgos, y prepara sus respuestas y planes de acción. |
| 6.3.1 Planificación del proyecto | RSG-04, RSG-05, RSG-07 y RSG-08 | Define alcance, estimaciones, responsables y calendario de contenidos, fuentes de los riesgos de cronograma. |
| 6.4.3 Definición de requisitos del sistema y del software | RSG-01, RSG-02 y RSG-03 | Define interfaces, requisitos de pagos y permisos, que son las fuentes de estos riesgos. |
| 6.3.2 Evaluación y control del proyecto | RSG-04 y RSG-08 | Detecta desviaciones del plan y las reporta como riesgos cuando afectan la ruta crítica. |
| 6.3.5 Gestión de la configuración | RSG-04 | Controla los cambios no evaluados que amplían el trabajo comprometido. |
| 6.4.8 Integración | RSG-01 y RSG-02 | Ejecuta las pruebas de integración entre módulos y con la pasarela en su entorno de pruebas. |
| 6.4.9 Verificación | RSG-02 y RSG-03 | Incluye pruebas de pagos aprobados, rechazados y duplicados, y de permisos por rol. |
| 6.4.4 Definición de la arquitectura y 6.2.2 Gestión de la infraestructura | RSG-06 | Define y prepara los servicios externos de alojamiento y base de datos, y sus respaldos. |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| Diseño (6.4.5) | ACT-04 (Diseño de integraciones (pasarela, correo, multimedia, informes)), ACT-10 (Diseño detallado del Incremento 1), ACT-16 (Diseño detallado del Incremento 2), ACT-25 (Diseño detallado del Incremento 3) | Diseño detallado de cada incremento y de las integraciones. Cada diseño bloquea la implementación de su incremento; si se rehace, retrasa toda la cadena. |
| Integración (6.4.8) | ACT-14 (Integración y pruebas del Incremento 1), ACT-22 (Integración y pruebas del Incremento 2), ACT-30 (Integración y pruebas del módulo de compras y pagos (MOD-08)), ACT-31 (Integración y pruebas del resto del Incremento 3) | Integra cada incremento y el módulo de compras y pagos con la pasarela. Es la actividad con más incertidumbre del proyecto (P/O = 2,7 en el módulo de pagos). |
| Implementación (6.4.7) | ACT-13 (Administración de cursos (RF-18)), ACT-19 (Contenidos y actividades (MOD-03)), ACT-28 (Compras y pagos con pasarela e inscripción tras el pago (MOD-08)) | Construcción de los módulos sobre los que se integra. Sus actividades de cursos, contenidos y pagos tienen holgura cero. |
| Evaluación y control del proyecto (6.3.2) | ACT-24 (Control de avance y reevaluación de riesgos (cierre Inc. 2)), ACT-41 (Cierre del proyecto y acta de entrega de la beta) | Control de avance al cierre de los incrementos y cierre del proyecto. Controla la cadena completa. |
| Verificación (6.4.9) | ACT-34 (Verificación final de RNF: rendimiento, escalabilidad, accesibilidad (WCAG 2.1 AA) y compatibilidad), ACT-37 (Corrección de hallazgos de la auditoría (margen previsto)) | Verificación final de los RNF y corrección de hallazgos de la auditoría externa de pagos. |
| Gestión de la infraestructura (6.2.2) | ACT-06 (Preparar entornos de desarrollo, pruebas y CI) | Prepara los entornos de desarrollo, pruebas e integración continua. |
| Gestión de la calidad (6.2.5) | ACT-08 (Plan de pruebas y matriz de compatibilidad) | Define el plan de pruebas y la matriz de compatibilidad. |
| Análisis de negocio (6.4.1) | ACT-01 (Consolidar, corregir y aprobar la línea base de requisitos) | Consolida la línea base de requisitos, que condiciona toda la cadena. |
| Transición (6.4.10) | ACT-39 (Transición: despliegue en producción y carga de los 5 cursos) | Despliegue en producción y carga de los cinco cursos. |
| Validación (6.4.11) | ACT-23 (Revisión con cliente y usuarios piloto (Incremento 2)) | Revisión con el cliente y usuarios piloto al cierre de los incrementos. |
| Operación (6.4.12) | ACT-40 (Operación y mantenimiento de la beta) | Operación y mantenimiento de la beta. |
| Definición de la arquitectura (6.4.4) | ACT-02 (Definir la arquitectura modular (MOD-01…08, integraciones)) | Define la arquitectura modular de la que dependen los diseños. |

**Conteo de la dimensión ruta crítica (Paso 6):**

| Proceso | Actividades donde nace la causa | Veces | % | % acumulado |
|---|---|---|---|---|
| Diseño (6.4.5) | ACT-04, ACT-10, ACT-16, ACT-25 | 4 | 18,2 % | 18,2 % |
| Integración (6.4.8) | ACT-14, ACT-22, ACT-30, ACT-31 | 4 | 18,2 % | 36,4 % |
| Implementación (6.4.7) | ACT-13, ACT-19, ACT-28 | 3 | 13,6 % | 50,0 % |
| Evaluación y control del proyecto (6.3.2) | ACT-24, ACT-41 | 2 | 9,1 % | 59,1 % |
| Verificación (6.4.9) | ACT-34, ACT-37 | 2 | 9,1 % | 68,2 % |
| Gestión de la infraestructura (6.2.2) | ACT-06 | 1 | 4,5 % | 72,7 % |
| Gestión de la calidad (6.2.5) | ACT-08 | 1 | 4,5 % | 77,3 % |
| Análisis de negocio (6.4.1) | ACT-01 | 1 | 4,5 % | 81,8 % |
| Transición (6.4.10) | ACT-39 | 1 | 4,5 % | 86,4 % |
| Validación (6.4.11) | ACT-23 | 1 | 4,5 % | 90,9 % |
| Operación (6.4.12) | ACT-40 | 1 | 4,5 % | 95,5 % |
| Definición de la arquitectura (6.4.4) | ACT-02 | 1 | 4,5 % | 100,0 % |
| **Total** | | **22** | **100 %** | |

## 2. Selección consolidada (mínimo 3, principio de Pareto)
A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Riesgos (Paso 5) | Ruta crítica (Paso 6) | Total | % del total | % acumulado |
|---|---|---|---|---|---|
| 6.3.1 Planificación del proyecto | 4 | 0 | 4 | 13,3 % | 13,3 % |
| 6.4.5 Definición del diseño | 0 | 4 | 4 | 13,3 % | 26,7 % |
| 6.4.8 Integración | 0 | 4 | 4 | 13,3 % | 40,0 % |
| 6.4.3 Definición de requisitos (no seleccionado) | 3 | 0 | 3 | 10,0 % | 50,0 % |
| 6.4.7 Implementación (no seleccionado) | 0 | 3 | 3 | 10,0 % | 60,0 % |

**Proceso seleccionados:** los tres primeros, por ser los de mayor número de causas. Juntos concentran 12 de 30 causas (40 %).

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| 6.3.1 Planificación del proyecto | Riesgos / Ruta crítica | Origina cuatro riesgos (RSG-04, RSG-05, RSG-07 y RSG-08, el 50 % de los riesgos). Sus estimaciones son la base del PERT y de la ruta crítica del Paso 6: una estimación optimista desplaza toda la cadena. Ver [[07c-Proceso-Planificación]]. |
| 6.4.5 Definición del diseño | Ruta crítica | Origina 4 de las 22 actividades con holgura cero (ACT-04, ACT-10, ACT-16 y ACT-25). Cada incremento solo puede implementarse cuando su diseño está listo; un diseño que se rehace retrasa toda la cadena. Ver [[07d-Proceso-Diseño]]. |
| 6.4.8 Integración | Ruta crítica / Riesgos | Origina 4 de las 22 actividades con holgura cero (ACT-14, ACT-22, ACT-30 y ACT-31). Depende de la pasarela de pagos, que concentra la mayor incertidumbre del proyecto (P/O = 2,7), y se relaciona con el riesgo RSG-01. Ver [[07e-Proceso-Integración]]. |


> Por cada proceso seleccionado existe una página de caracterización creada a partir del molde [[07b-Molde-Caracterizacion-Proceso]]. [[07c-Proceso-Planificación]] (6.3.1), [[07d-Proceso-Diseño]] (6.4.5) y [[07e-Proceso-Integración]] (6.4.8). Estas páginas están enlazadas desde `_Sidebar.md`.
