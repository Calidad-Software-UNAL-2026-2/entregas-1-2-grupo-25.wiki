# Entrega 2 · Paso 3 — KPI del proceso de planificación del proyecto

## 1. Identificación del proceso

- **Proceso:** 6.3.1 Planificación del proyecto.
- **Caracterización en la Entrega 1:** [[07c-Proceso-Planificación]].
- **Por qué fue crítico:** según la selección registrada en [[07a-Aplicacion-Normativa]], la planificación se relaciona con RSG-04, RSG-05, RSG-07 y RSG-08. Las estimaciones, la asignación de recursos y las dependencias que establece sustentan el cronograma PERT y la ruta crítica. Una planificación incompleta puede incorporar trabajo no evaluado, sobrecargar al equipo o reducir el tiempo disponible para integración, pruebas y correcciones antes de entregar la beta en el plazo establecido.

## 2. Objetivo GQM

Analizar el proceso de planificación del proyecto con el propósito de controlarlo con respecto a la cobertura del trabajo necesario, la viabilidad de las asignaciones y la evaluación de cambios de alcance, desde el punto de vista del líder del proyecto, en el contexto de TechEdu, desarrollado por cinco integrantes mediante tres incrementos y con una beta comprometida en seis meses.

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Qué proporción de los paquetes de trabajo tiene una planificación completa que contempla las actividades necesarias y sus dependencias? | [RSG-08](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-25/issues/107): subestimación del esfuerzo por omisión de integración, pruebas y corrección. [RSG-07](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-25/issues/106): falta de coordinación de las fechas de recepción y revisión de contenidos. |
| P2 | ¿Qué proporción de las asignaciones de trabajo es compatible con la disponibilidad de los integrantes y contempla apoyo cuando existen dependencias importantes? | [RSG-05](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-25/issues/104): ausencia temporal de un integrante que retrase tareas dependientes. [RSG-07](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-25/issues/106): necesidad de contrastar las estimaciones con la capacidad disponible. |
| P3 | ¿Qué proporción de los cambios de alcance incorporados cuenta con una evaluación de impacto y una decisión documentada anterior a su incorporación? | [RSG-04](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-25/issues/103): incorporación de cambios no evaluados que amplíen el trabajo comprometido. |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Cobertura de planificación de los paquetes de trabajo** | P1 | **CP = (A / B) × 100.** A: número de paquetes revisados que cumplen todos los criterios de planificación indicados debajo de la tabla. B: total de paquetes incluidos en la revisión. Cada paquete se cuenta una sola vez. **Fuente:** EDT, cronograma, estimaciones y registro de riesgos existentes. **Recolección prevista:** antes de establecer la línea base y al revisar la planificación del siguiente incremento. | Razón, expresada como porcentaje de 0 a 100 %. Mayor es mejor. | **100 %.** | **CP < 100 %.** | RSG-08 identifica que omitir integración, pruebas o correcciones puede consumir el tiempo reservado para asegurar la calidad. RSG-07 exige prever la recepción de contenidos. Se propone revisar cualquier paquete incompleto antes de comprometer su ejecución; por eso la meta y el límite de alerta coinciden. |
| **KPI-2. Asignaciones compatibles con la capacidad y continuidad del equipo** | P2 | **AC = (A / B) × 100.** A: número de asignaciones que cumplen los criterios de capacidad y continuidad indicados debajo de la tabla. B: total de asignaciones persona–paquete revisadas para el periodo. **Fuente:** responsables de paquetes, estimaciones, calendario de disponibilidad y registros de coordinación en GitHub. **Recolección prevista:** antes de cada incremento y cuando cambie la disponibilidad de un integrante. | Razón, expresada como porcentaje de 0 a 100 %. Mayor es mejor. | **100 %.** | **AC < 100 %.** | En un equipo de cinco integrantes, una asignación inviable o sin continuidad puede retrasar tareas dependientes y sobrecargar a los demás, como señala RSG-05. La propuesta es analizar cualquier incumplimiento antes de mantener el compromiso de trabajo. No se establece un margen de sobrecarga porque no hay evidencia que permita justificarlo. |
| **KPI-3. Cambios incorporados con evaluación previa de impacto** | P3 | **CE = (A / B) × 100.** A: número de cambios de alcance incorporados que cuentan con evaluación de impacto y decisión documentada antes de incorporarse. B: total de cambios de alcance incorporados durante el periodo revisado. La evaluación debe considerar entregables, dependencias, esfuerzo y fechas afectadas. **Fuente:** historial de issues y Wiki, decisiones registradas y versiones de los documentos modificados. **Recolección prevista:** ante cada incorporación de un cambio y en la revisión de cierre del incremento. | Razón, expresada como porcentaje de 0 a 100 %. Mayor es mejor. | **100 %.** | **CE < 100 %.** | RSG-04 advierte que el trabajo adicional no evaluado puede desplazar actividades comprometidas y afectar el plazo de seis meses. Todo cambio incorporado debe tener una decisión sustentada antes de modificar la planificación. Un solo cambio sin evaluación requiere analizar la desviación; por ello la meta y el límite de alerta coinciden. |

### Criterios operativos del KPI-1

Un paquete se considera completamente planificado cuando:

- Su entregable y alcance están identificados y vinculados con la EDT.
- Tiene esfuerzo y duración estimados, responsable y dependencias registrados.
- Contempla las actividades de integración, verificación, validación y corrección que correspondan. Pueden estar dentro del paquete o en actividades relacionadas del cronograma, sin duplicar su esfuerzo.
- Si depende de contenidos externos, identifica las fechas necesarias de recepción y revisión antes de utilizarlos.

Los criterios no pertinentes se registrarán como «No aplica», con una justificación breve. No se exigirá trabajo técnico a paquetes que no lo requieran.

### Criterios operativos del KPI-2

Una asignación se considera compatible con la capacidad y continuidad cuando:

- Tiene un responsable identificado.
- Las horas asignadas a la persona, sumadas a sus demás compromisos del mismo periodo en el proyecto, no superan su disponibilidad declarada.
- Cuando la tarea tenga dependencias importantes, dispone de un integrante de apoyo identificado y de información accesible para continuarla, conforme al plan de respuesta de RSG-05.

Si cambia la disponibilidad, la asignación se revisará utilizando la nueva capacidad antes de confirmar las fechas afectadas.

### Reglas de interpretación y uso

- Estos KPI constituyen un plan de medición. En este paso no se reportan resultados reales.
- Cuando el denominador sea cero, el indicador se registrará como «No aplica», explicando la causa. Por ejemplo, si no se incorporan cambios de alcance, KPI-3 no se calculará ni se registrará automáticamente como 100 %.
- Si falta información necesaria para calcular un KPI, se registrará como «No calculable por datos incompletos»; no se asumirá cumplimiento.
- Los resultados se obtendrían de los documentos y registros existentes. Las observaciones y decisiones pueden documentarse en los issues correspondientes, sin crear una herramienta adicional.
- Las metas y los umbrales son criterios propuestos por el equipo para TechEdu. No son valores establecidos por ISO/IEC/IEEE 12207 ni por CMMI.
- Una alerta requiere analizar la causa y decidir el ajuste correspondiente. No autoriza por sí sola a ampliar el alcance, desplazar la entrega o eliminar las pruebas necesarias.

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
