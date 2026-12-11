# Entrega 2 · Paso 3 — KPI del proceso de integración

## 1. Identificación del proceso

- **Proceso:** 6.4.8 Integración.
- **Caracterización en la Entrega 1:** [[07e-Proceso-Integración]].
- **Por qué fue crítico:** según la selección registrada en [[07a-Aplicacion-Normativa]], las actividades ACT-14, ACT-22, ACT-30 y ACT-31 tienen holgura cero. Un retraso en su ejecución puede desplazar las actividades dependientes y comprometer la entrega de la beta. Además, el proceso se relaciona con RSG-01, por las incompatibilidades entre módulos, y RSG-02, por el procesamiento incorrecto de las confirmaciones de la pasarela de pagos.

## 2. Objetivo GQM

Analizar el proceso de integración con el propósito de controlarlo con respecto a la preparación de sus actividades, la ejecución de las pruebas previstas y el cumplimiento de sus fechas, desde el punto de vista del integrante encargado de la integración, en el contexto de TechEdu, desarrollado por cinco integrantes mediante tres incrementos y con una beta comprometida en seis meses.

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Qué proporción de las actividades de integración comienza con los módulos, las interfaces, el entorno y los criterios necesarios revisados? | RSG-01: fallos de integración que impidan completar los flujos entre módulos. Actividades ACT-14, ACT-22, ACT-30 y ACT-31. |
| P2 | ¿Qué proporción de los casos de prueba de integración previstos se ejecuta y queda documentada antes del cierre de la actividad correspondiente? | RSG-01: necesidad de probar los flujos completos entre módulos. RSG-02: necesidad de comprobar pagos aprobados, rechazados y pendientes y notificaciones repetidas, demoradas o fuera de orden. |
| P3 | ¿Cuánto retraso presentan las actividades de integración respecto a las fechas comprometidas en el cronograma? | Ruta crítica del Paso 6: ACT-14, ACT-22, ACT-30 y ACT-31, identificadas con holgura cero. |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Actividades de integración con preparación verificada al inicio** | P1 | **PI = (A / B) × 100.** A: número de actividades iniciadas que tenían documentada, antes de comenzar, la revisión de los módulos y versiones que se ensamblarán, sus interfaces, el acceso al entorno requerido y los criterios y casos de prueba aplicables. B: total de actividades de integración iniciadas hasta el corte. Una actividad cuenta en A únicamente si cumple las cuatro condiciones. **Fuente:** documentación de integración, versiones y Pull Requests, y registros de revisión en GitHub. **Recolección prevista:** al inicio de ACT-14, ACT-22, ACT-30 y ACT-31, con consolidación por incremento. | Razón, expresada como porcentaje de 0 a 100 %. Mayor es mejor. | **100 %.** | **PI < 100 %.** | RSG-01 identifica diferencias entre interfaces, datos y reglas compartidas como fuentes de fallos y retrabajo. El tailoring contempla preparar la integración y revisar la aptitud de los componentes antes de ensamblarlos. Se propone analizar cualquier actividad iniciada sin esa preparación, porque las cuatro están en la ruta crítica. |
| **KPI-2. Cobertura de ejecución documentada de pruebas de integración** | P2 | **CP = (A / B) × 100.** A: número de casos de prueba previstos para la actividad que se ejecutaron y tienen registrados versión evaluada, resultado y evidencia; cuando se detecte una anomalía, también su issue asociado. B: total de casos de prueba previstos para esa actividad en el plan vigente antes de iniciarla. Cada caso se cuenta una sola vez, aunque se repita después de una corrección. **Fuente:** plan y registros de pruebas, versiones integradas e issues de anomalías. **Recolección prevista:** antes del cierre de cada actividad de integración. Los casos bloqueados o no ejecutados no se cuentan en A. | Razón, expresada como porcentaje de 0 a 100 %. Mayor es mejor. | **100 %.** | **CP < 100 % al cierre previsto de la actividad.** | RSG-01 y RSG-02 requieren probar los flujos entre módulos y las situaciones particulares de las confirmaciones de pago. Omitir casos puede dejar sin comprobar esas situaciones. La meta y el umbral coinciden porque se espera ejecutar todos los casos comprometidos antes del cierre; los cambios al conjunto previsto deben justificarse y conservar su historial. |
| **KPI-3. Retraso máximo de las actividades de integración** | P3 | **RI = máximo de [0; días laborables entre FPᵢ y FEᵢ].** FPᵢ: fecha de finalización comprometida para la actividad i en la línea base vigente al iniciarla. FEᵢ: fecha real de finalización; si la actividad continúa abierta después de FPᵢ, se utiliza la fecha del corte. Se incluyen las actividades terminadas y las abiertas cuya fecha comprometida ya venció. **Fuente:** cronograma del Paso 6 y registros de inicio, cierre y estado de las actividades en GitHub. **Recolección prevista:** semanalmente mientras exista integración en curso y al cierre de ACT-14, ACT-22, ACT-30 y ACT-31. | Razón, expresada en días laborables de retraso. Menor es mejor. | **0 días.** | **RI > 0 días.** | Las cuatro actividades tienen holgura cero según el Paso 6. Por ello, cualquier retraso requiere analizar su efecto sobre las actividades dependientes y la fecha de la beta. Se utiliza el máximo para evitar que el cumplimiento de otras actividades oculte una actividad retrasada. |

### Precisiones de cálculo

- Los indicadores constituyen un plan de medición; en este paso no se presentan resultados reales.
- Si el denominador de KPI-1 o KPI-2 es cero, se registrará «No aplica», indicando la causa. Si aún no existen actividades terminadas o vencidas para KPI-3, se registrará «No aplica: sin actividades evaluables al corte».
- Si faltan datos necesarios, se registrará «No calculable por datos incompletos», sin asumir cumplimiento.
- KPI-2 mide la ejecución y documentación del trabajo de pruebas. Un caso ejecutado con resultado fallido cuenta como ejecutado, pero no como aprobado. Alcanzar el 100 % no demuestra que la integración sea aceptable ni permite ignorar anomalías pendientes.
- Las repeticiones de pruebas tras corregir anomalías se conservarán como evidencia, sin aumentar artificialmente el número de casos ejecutados.
- Para KPI-3 se utilizará el mismo calendario laboral del cronograma. Una reprogramación posterior no borrará el retraso respecto al compromiso utilizado para la medición.
- Las metas y los umbrales son propuestas del equipo justificadas por los riesgos y la ruta crítica de TechEdu; no son valores impuestos por ISO/IEC/IEEE 12207 ni por CMMI.