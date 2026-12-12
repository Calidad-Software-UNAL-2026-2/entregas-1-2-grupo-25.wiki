# Entrega 2 · Paso 3 — KPI del proceso de definición del diseño

## 1. Identificación del proceso

- **Proceso:** 6.4.5 Definición del diseño.
- **Caracterización en la Entrega 1:** [[07d-Proceso-Diseño]].
- **Por qué fue crítico:** según la selección registrada en [[07a-Aplicacion-Normativa]], ACT-04, ACT-10, ACT-16 y ACT-25 tienen holgura cero. Un diseño que termina tarde o debe rehacerse puede retrasar la implementación y las actividades dependientes, afectando la fecha de la beta. El proceso contempla un diseño inicial acotado y un diseño detallado por incremento.

Aunque la selección inicial se fundamentó en la ruta crítica, el tailoring también relaciona el diseño de interfaces y reglas con la prevención de RSG-01 y RSG-02. Estas relaciones complementan la justificación inicial y permiten orientar los indicadores.

## 2. Objetivo GQM

Analizar el proceso de definición del diseño con el propósito de controlarlo y mejorarlo con respecto al retrabajo que genera, la detección de fallos antes de implementar y el cumplimiento de las fechas previstas, desde el punto de vista del responsable de diseño, en el contexto del proyecto TechEdu.

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Qué proporción del esfuerzo de diseño se dedica a corregir omisiones, ambigüedades o inconsistencias de diseños ya presentados a revisión? | Ruta crítica del Paso 6: ACT-04, ACT-10, ACT-16 y ACT-25. El Paso 7 identifica que rehacer un diseño retrasa las actividades dependientes. |
| P2 | ¿Qué proporción de los fallos de diseño detectados se identifica antes de comenzar la implementación del elemento afectado? | RSG-01 y RSG-02, relacionados en el tailoring con los contratos de interfaces y las reglas de procesamiento de confirmaciones de pago. Actividades ACT-04 y ACT-25. |
| P3 | ¿Cuántos días de retraso presenta la actividad de diseño más desviada respecto a su fecha comprometida? | Ruta crítica del Paso 6: ACT-04, ACT-10, ACT-16 y ACT-25, identificadas con holgura cero. |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Proporción de esfuerzo de retrabajo de diseño** | P1 | **RD = (HR / HT) × 100.** HR: horas-persona dedicadas a corregir omisiones, ambigüedades o inconsistencias de diseños ya presentados a revisión y a repetir las revisiones afectadas. HT: total de horas-persona dedicadas al diseño en el mismo periodo, incluidas HR. **Fuente:** registros de esfuerzo vinculados a los issues de diseño, observaciones de revisión e historial de versiones. **Recolección prevista:** por sesión de trabajo, con revisión en los controles de avance y consolidación al cierre de cada actividad de diseño. | Razón, porcentaje de 0 a 100 %. Menor es mejor. | **RD ≤ 10 %.** | **RD > 20 %.** | La meta propone limitar las correcciones a una de cada diez horas de diseño. Superar una de cada cinco horas indica un consumo significativo de capacidad en repetir trabajo, especialmente relevante en actividades sin holgura. El intervalo intermedio permite seguir una desviación moderada antes de activar el análisis formal. Estos valores son criterios propuestos por el equipo; no representan una reserva adicional ni autorizan a extender el cronograma. |
| **KPI-2. Detección temprana de fallos de diseño** | P2 | **DT = (A / B) × 100.** A: número de fallos de diseño detectados antes del inicio de la implementación del elemento afectado. B: total de fallos de diseño identificados hasta el corte para los mismos elementos, tanto antes como después de iniciar su implementación. Cada fallo se cuenta una sola vez. **Fuente:** observaciones de revisión, issues de anomalías, versiones de diseño y registros de inicio de implementación. **Recolección prevista:** durante las revisiones de diseño, con actualización al cierre de la integración de cada incremento para incorporar los fallos descubiertos posteriormente. | Razón, porcentaje de 0 a 100 %. Mayor es mejor. | **DT ≥ 90 %.** | **DT < 80 %.** | La revisión prevista en el tailoring debe detectar los fallos antes de que se trasladen a implementación e integración. La meta propone detectar al menos nueve de cada diez fallos conocidos en esa etapa temprana. Una detección inferior al 80 % significa que más de una quinta parte se descubre después de comenzar a implementar, cuando puede generar correcciones en otros trabajos. Son valores propuestos por el equipo para evaluar la eficacia de las revisiones. |
| **KPI-3. Retraso máximo de las actividades críticas de diseño** | P3 | **RE = máximo de los retrasos individuales.** Para cada actividad: **retrasoᵢ = máximo(0, días laborables transcurridos entre FPᵢ y FEᵢ)**. FPᵢ: fecha comprometida de finalización en la línea base vigente al iniciar la actividad. FEᵢ: fecha real de cierre; si continúa abierta y vencida, se utiliza la fecha del corte. **Fuente:** cronograma del Paso 6 y registros de estado y cierre de ACT-04, ACT-10, ACT-16 y ACT-25. **Recolección prevista:** en los controles de avance del tailoring —ACT-09, ACT-17, ACT-24 y ACT-35—, en las fechas comprometidas de finalización y al cierre de cada actividad. | Razón, días laborables de retraso. Menor es mejor. | **0 días.** | **RE > 0 días.** | Las cuatro actividades tienen holgura cero y condicionan trabajos posteriores. Cualquier retraso requiere analizar su efecto sobre la ruta crítica; no se añade tolerancia sin respaldo en el cronograma. Se utiliza el máximo para evitar que una actividad terminada a tiempo oculte otra retrasada. |

### 4.1 Criterios del KPI-1

Se considera retrabajo la corrección de un diseño ya presentado a revisión cuando contiene información omitida, ambigua o inconsistente respecto a los requisitos, la arquitectura o las condiciones conocidas que debía resolver.

Por ejemplo, corregir una ficha de interfaz porque no define qué hacer ante una confirmación de pago repetida, cuando esa condición ya estaba identificada, se registra como retrabajo. También se incluye el esfuerzo de repetir la revisión afectada.

No se considera retrabajo el refinamiento previsto por el ciclo iterativo-incremental. Detallar en ACT-25 un aspecto de pagos que deliberadamente quedó a nivel general en la Etapa 0 forma parte del trabajo planificado. Tampoco se incluyen cambios derivados de nuevos requisitos aprobados o de capacidades del proveedor que no podían conocerse y estaban registradas como pendientes.

HT incluye la elaboración inicial, el refinamiento previsto, las revisiones y las correcciones del diseño. Cada hora se registra una sola vez. Si dos integrantes trabajan una hora en una corrección, se contabilizan dos horas-persona. La espera sin trabajo activo puede afectar las fechas, pero no se cuenta como esfuerzo.

### 4.2 Criterios del KPI-2

Se considera fallo de diseño una omisión, ambigüedad o inconsistencia que impida implementar o comprobar correctamente un elemento según las condiciones conocidas al preparar su diseño. Puede afectar, por ejemplo, los datos intercambiados, las respuestas de una interfaz o las reglas de procesamiento de pagos.

Un fallo se cuenta como detectado tempranamente cuando su primera observación documentada ocurre antes de comenzar la implementación del elemento afectado. La comparación utiliza las fechas registradas, no la fecha posterior de cierre de la anomalía.

Los fallos descubiertos durante implementación o integración se incorporan al denominador de la misma cohorte de diseños. Por eso, la medición al cierre de integración es más informativa que la medición realizada inmediatamente después de revisar el diseño.

No se cuentan como fallos de diseño los errores de código cuando el diseño era correcto, las interrupciones externas ni las ampliaciones de alcance aprobadas. Si la causa no está determinada, la anomalía permanece pendiente de clasificación; se informa esa cantidad y el indicador se considera provisional.

El indicador refleja la detección temprana de los fallos conocidos hasta el corte. No demuestra que todos los fallos posibles hayan sido descubiertos ni sustituye la revisión y aceptación de los diseños.

### 4.3 Criterios del KPI-3

Las fechas se comparan con el calendario laboral del cronograma. El cierre requiere que el diseño correspondiente cumpla los criterios establecidos para su etapa y tenga documentada su revisión.

Se respeta el nivel de detalle del tailoring: el diseño inicial debe resolver lo necesario para su etapa, mientras que ACT-10, ACT-16 y ACT-25 desarrollan el detalle del incremento correspondiente. No se exige que todo el diseño del producto quede terminado antes del primer incremento.

Se incluyen las actividades terminadas y las abiertas cuya fecha comprometida haya vencido. Una actividad abierta dentro de su plazo no se considera retrasada.

Si una dependencia externa impide cerrar el diseño, su efecto temporal se registra y su causa se identifica por separado. Una reprogramación posterior conserva el historial y no elimina la desviación respecto al compromiso utilizado para medir.

### 4.4 Reglas de interpretación

- Los KPI constituyen un plan de medición. En este paso no se presentan resultados reales.
- Si no hay horas registradas para KPI-1, fallos identificados para KPI-2 o actividades terminadas o vencidas para KPI-3, se registrará «No aplica», indicando la causa. Si deberían existir registros y faltan, se utilizará «No calculable por datos incompletos».
- En KPI-2, la ausencia de fallos identificados no se registrará automáticamente como 100 % de detección.
- En KPI-1, un resultado mayor que 10 % y menor o igual que 20 % incumple la meta sin cruzar todavía el umbral de alerta. En KPI-2 ocurre lo mismo con un resultado entre 80 % y menos de 90 %. Estos valores requieren seguimiento.
- Los porcentajes se presentarán con sus cantidades originales: HR y HT para KPI-1; A y B para KPI-2. Esto permite interpretar resultados basados en pocas horas o pocos fallos.
- Las metas y los umbrales porcentuales son criterios propuestos por el equipo para planificar el control del proceso; no proceden de mediciones reales ni son valores establecidos por las normas.
- Los registros y las revisiones se apoyarán en los issues, el historial de versiones y los controles de avance ya previstos en el tailoring. No se requiere una herramienta adicional.
- Cruzar un umbral exige analizar la causa. No autoriza a omitir revisiones, reducir el alcance de los diseños comprometidos ni modificar automáticamente las fechas.