# Entrega 2 · Paso 3 — KPI del proceso de integración

## 1. Identificación del proceso

- **Proceso:** 6.4.8 Integración.
- **Caracterización en la Entrega 1:** [[07e-Proceso-Integración]].
- **Por qué fue crítico:** según la selección registrada en [[07a-Aplicacion-Normativa]], ACT-14, ACT-22, ACT-30 y ACT-31 son actividades con holgura cero. Los fallos de integración pueden generar retrabajo y desplazar las actividades dependientes, comprometiendo la entrega de la beta en seis meses. El proceso se relaciona con RSG-01, por incompatibilidades entre módulos, y RSG-02, por el procesamiento incorrecto de las confirmaciones de pago. La integración del módulo de compras y pagos concentra una incertidumbre elevada en las estimaciones del Paso 6.

## 2. Objetivo GQM

Analizar el proceso de integración con el propósito de controlarlo y mejorarlo con respecto a su capacidad para integrar los módulos sin fallos al primer intento, reducir el retrabajo y cumplir las fechas previstas, desde el punto de vista del responsable de integración, en el contexto del proyecto TechEdu, desarrollado por cinco integrantes mediante tres incrementos y con una beta comprometida en seis meses.

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Qué proporción de las unidades de integración se completa correctamente al primer intento, sin requerir correcciones por incompatibilidades? | RSG-01: diferencias entre interfaces, datos y reglas compartidas. RSG-02: procesamiento incorrecto de confirmaciones de pago. |
| P2 | ¿Qué proporción del esfuerzo de integración se consume en corregir fallos y repetir trabajo debido a anomalías detectadas durante la integración? | RSG-01: retrabajo por fallos entre módulos. RSG-02: correcciones del flujo de compra y de las confirmaciones de pago. Actividades críticas ACT-14, ACT-22, ACT-30 y ACT-31. |
| P3 | ¿Cuántos días de retraso acumula la actividad de integración más desviada respecto a su fecha comprometida? | Ruta crítica del Paso 6: ACT-14, ACT-22, ACT-30 y ACT-31, identificadas con holgura cero. |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Integraciones correctas al primer intento** | P1 | **IP = (A / B) × 100.** A: número de unidades de integración completadas al primer intento, sin correcciones por incompatibilidades. B: total de unidades cuyo primer intento se haya evaluado en el periodo. Las unidades y el criterio de primer intento se precisan debajo de la tabla. **Fuente:** secuencia de integración, versiones y Pull Requests, registros de pruebas e issues de anomalías. **Recolección prevista:** al terminar el primer intento de cada unidad, con consolidación al cierre de cada actividad de integración. | Razón, porcentaje de 0 a 100 %. Mayor es mejor. | **IP ≥ 90 %.** | **IP < 80 %.** | La meta propone que al menos nueve de cada diez unidades se integren sin repetir el ensamblaje o sus comprobaciones por incompatibilidades. Se admite una variación limitada por la integración progresiva y las dependencias externas. Un resultado inferior al 80 % significa que más de una de cada cinco unidades requiere corrección, señal suficiente para analizar la preparación y coordinación del proceso. Son límites iniciales del equipo, pendientes de contrastarse con las primeras mediciones. |
| **KPI-2. Proporción de esfuerzo de retrabajo de integración** | P2 | **ER = (HR / HT) × 100.** HR: horas-persona dedicadas a diagnosticar anomalías de integración, corregirlas y repetir las comprobaciones afectadas. HT: total de horas-persona dedicadas a la integración durante el mismo periodo, incluidas HR. **Fuente:** registros de esfuerzo vinculados a las actividades e issues de anomalías en GitHub. **Recolección prevista:** registro por sesión de trabajo, revisión semanal y consolidación al cierre de cada actividad de integración. | Razón, porcentaje de 0 a 100 %. Menor es mejor. | **ER ≤ 10 %.** | **ER > 20 %.** | La meta limita el retrabajo a una de cada diez horas de integración, para conservar la mayor parte del esfuerzo en el ensamblaje y las comprobaciones previstas. Superar una de cada cinco horas indica que la repetición del trabajo está consumiendo una parte significativa de la capacidad del equipo, especialmente sensible en actividades sin holgura. El intervalo entre 10 % y 20 % permite observar una variación moderada sin activar automáticamente un análisis formal. Son criterios iniciales del equipo; no representan una reserva adicional de tiempo ni una autorización para extender el cronograma. |
| **KPI-3. Retraso máximo de las actividades de integración** | P3 | **RI = máximo de los retrasos individuales.** Para cada actividad: **retrasoᵢ = máximo(0, días laborables transcurridos entre FPᵢ y FEᵢ)**. FPᵢ: fecha comprometida de finalización en la línea base vigente al comenzar la actividad. FEᵢ: fecha real de cierre; si continúa abierta y vencida, se utiliza la fecha del corte. **Fuente:** cronograma del Paso 6 y registros de estado y cierre de ACT-14, ACT-22, ACT-30 y ACT-31. **Recolección prevista:** semanalmente mientras exista integración en curso, en cada fecha comprometida de finalización y al cierre de la actividad. | Razón, días laborables de retraso. Menor es mejor. | **0 días.** | **RI > 0 días.** | Las cuatro actividades tienen holgura cero. Por tanto, cualquier retraso necesita analizarse por su posible efecto sobre las actividades dependientes y la entrega de la beta. No se propone tolerancia adicional sin respaldo en el cronograma. Se utiliza el máximo para evitar que otras actividades terminadas a tiempo oculten una actividad retrasada. |

### 4.1 Criterios del KPI-1

Una **unidad de integración** es un ensamblaje identificable entre componentes o con un servicio externo que permite comprobar un flujo definido. Las unidades se identificarán antes de iniciar la actividad, utilizando la secuencia y los casos de integración previstos; no se dividirán después para mejorar el indicador.

Por ejemplo, en compras y pagos pueden identificarse unidades asociadas al envío de una compra a la pasarela y al procesamiento de su confirmación para habilitar la inscripción. Cada unidad tendrá componentes, versiones, condiciones de entrada y comprobaciones de aceptación identificados.

El **primer intento** comprende el ensamblaje inicial de las versiones previstas y la primera ejecución del conjunto de comprobaciones definido para la unidad. Cuenta como correcto cuando supera esas comprobaciones sin modificar los componentes, interfaces o configuración para corregir una incompatibilidad.

Una unidad cuyo primer intento falle permanece en el denominador, aunque posteriormente se corrija. Las repeticiones no se cuentan como unidades nuevas. Si el intento no puede evaluarse por una interrupción externa comprobada, se registra como bloqueado y se informa por separado hasta disponer de un resultado; no se cuenta como éxito.

Este KPI evalúa la capacidad del proceso para integrar sin repetir trabajo. No sustituye la aceptación funcional del producto ni demuestra por sí solo que todos sus requisitos se cumplan.

### 4.2 Criterios del KPI-2

Se incluyen en **HR** las horas de diagnóstico, corrección y repetición de comprobaciones originadas por anomalías de integración: diferencias entre contratos de interfaces, datos incompatibles, reglas compartidas inconsistentes o tratamiento incorrecto de confirmaciones de pago.

Se incluyen en **HT** la preparación, el ensamblaje, las comprobaciones previstas y el retrabajo de integración. Cada hora se registra una sola vez. Si dos integrantes trabajan una hora en una corrección, se contabilizan dos horas-persona.

No se considera retrabajo la primera ejecución de pruebas prevista, la incorporación planificada de una nueva unidad ni una ampliación de alcance aprobada. Las esperas sin trabajo activo tampoco se registran como esfuerzo, aunque puedan afectar el KPI-3. Las correcciones ajenas a la integración se registran en la actividad que corresponda.

Para que el porcentaje sea interpretable, se utilizará el mismo periodo y alcance en numerador y denominador. Se revisará semanalmente y de forma acumulada por actividad, conservando el detalle por anomalía.

### 4.3 Criterios del KPI-3

Las fechas se compararán utilizando el calendario laboral del cronograma. Una actividad se considera cerrada cuando cumple los criterios de terminación establecidos en su planificación y caracterización, con sus comprobaciones y evidencias correspondientes.

El cálculo incluirá las actividades terminadas y las abiertas cuya fecha comprometida ya haya vencido. Una actividad abierta que todavía esté dentro de su plazo no se considera retrasada.

Los cambios posteriores del cronograma conservarán su historial y no borrarán el retraso respecto al compromiso utilizado para evaluar la actividad. El indicador señala una desviación temporal; su causa debe investigarse antes de atribuirla al equipo, a una incompatibilidad o a un servicio externo.

### 4.4 Reglas de interpretación

- En este paso se define el plan de medición. No se presentan resultados reales.
- Si no existen unidades evaluadas para KPI-1, horas registradas para KPI-2 o actividades terminadas o vencidas para KPI-3, se registrará «No aplica», con su explicación.
- Si deberían existir datos, pero no se registraron, el resultado será «No calculable por datos incompletos». No se asumirá cumplimiento.
- En KPI-1, un resultado entre 80 % y menos de 90 % incumple la meta, pero todavía no cruza el umbral de alerta. En KPI-2, ocurre lo mismo cuando el resultado es mayor que 10 % y menor o igual que 20 %. Estos resultados requieren seguimiento.
- Un resultado que cruce el umbral exige analizar la desviación. No autoriza a omitir pruebas, reducir criterios de aceptación ni desplazar automáticamente las fechas.
- Los porcentajes se presentarán junto con sus cantidades originales: A y B para KPI-1; HR y HT para KPI-2. Esto permite interpretar resultados obtenidos con pocas unidades o pocas horas.
- Las metas y los umbrales porcentuales son propuestas iniciales para TechEdu. Al no contar con una serie histórica, deberán contrastarse con las primeras observaciones y revisarse mediante una decisión documentada, sin modificarlos únicamente para ocultar un incumplimiento.