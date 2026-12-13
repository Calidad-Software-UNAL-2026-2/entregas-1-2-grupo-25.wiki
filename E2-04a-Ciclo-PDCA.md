# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** 6.4.8 Integración. Su caracterización está en [[07e-Proceso-Integración]] y sus KPI en [[E2-03d-KPI-Integracion]]. Se elige porque concentra cuatro de las 22 actividades con holgura cero de la ruta crítica del Paso 6 ([ACT-14], [ACT-22], [ACT-30] y [ACT-31]), y porque origina el riesgo RSG-01 (fallos de integración) y se relaciona con RSG-02 (confirmaciones de pago). Dentro del proceso se elige el **KPI-2 (proporción de esfuerzo de retrabajo de integración)** y no el KPI-1 (integraciones correctas al primer intento), por dos razones: su umbral de alerta (más del 20 % de las horas) no se cruza por variación normal, y mide horas, no unidades, así que no depende del tamaño de la muestra, que en MOD-08 es de diez unidades.
- **Momento del cronograma en que ocurre:** [ACT-30] (#32) Integración y pruebas del módulo de compras y pagos (MOD-08), semana S26 del cronograma (día 127 del proyecto). Está dentro de su ventana de holgura cero (S25 a S27), y su predecesora [ACT-28] cerró en S25. Un retraso aquí desplaza de forma directa [ACT-31] y la auditoría de RNF-15 ([ACT-34] y [ACT-37]).
- **KPI que cruzó su umbral de alerta:** KPI-2. Proporción de esfuerzo de retrabajo de integración (ER).
- **Qué pasó:** durante la integración de MOD-08 en S26, el equipo registró 60 horas-persona de integración, de las cuales 17 se dedicaron a diagnosticar, corregir y repetir comprobaciones por tres anomalías de interfaz. Dos anomalías fueron confirmaciones de pago repetidas que cambiaron dos veces el estado de la misma inscripción (RSG-02). La tercera fue una respuesta de la pasarela con un formato no previsto en el contrato de interfaz RI-01 (RSG-01). Las horas se registraron por sesión y se clasificaron como retrabajo en el issue de [ACT-30].
- **Valor observado del KPI (línea base del ciclo):** **ER = 17 / 60 × 100 = 28,3 %** (HR = 17 horas-persona de retrabajo; HT = 60 horas-persona de integración en el periodo).
- **Umbral de alerta del KPI:** ER > 20 % (meta: ER ≤ 10 %).
- **Por qué es una señal real de desviación y no una variación normal:** el 28,3 % supera el umbral de alerta, y el retrabajo no está repartido: se concentra en tres anomalías de dos causas conocidas, dentro de una actividad sin holgura. Las horas de retrabajo de esas tres anomalías suman el 100 % del retrabajo registrado en S26, así que no hay dispersión que explique el resultado como ruido. Según la regla de interpretación del KPI-2, un resultado mayor del 20 % exige analizar la desviación. Además, cada hora se contó una sola vez, con la clasificación del registro común de anomalías: el origen de las tres anomalías es el requisito de la interfaz RI-01, pero las horas se atribuyen a integración porque la detección y la corrección ocurrieron en esa actividad.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

_(Elabore el diagrama con una herramienta libre e incrústelo aquí arrastrando la imagen al editor. Como mínimo con las categorías personas, proceso y herramientas, más las que el equipo considere; explique cada causa en la tabla.)_
<img width="970" height="768" alt="Diagrama de Ishikawa" src="https://github.com/user-attachments/assets/2d2e77ab-4e6e-47ff-ad3b-5e120c642266" />

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Confirmaciones de la pasarela revisadas por un solo integrante antes de la integración | Las confirmaciones de pago se diseñaron y se probaron con el responsable de compras y pagos (RSG-02). No hubo revisión cruzada de los casos de error antes de integrar [ACT-30]. |
| Proceso | Los criterios de aceptación de la unidad de integración no incluyen escenarios de error de la pasarela | La caracterización de 6.4.8 (sección 2, actividad a) 2) de [[07e-Proceso-Integración]]) define criterios para ensamblar y verificar, pero no define los casos de error (duplicado, demorado, fuera de orden, formato no previsto). Por eso cada anomalía apareció durante la integración y no antes. |
| Herramientas | El sandbox de la pasarela no reproduce la repetición de confirmaciones | El entorno de pruebas ([ACT-06]) no replica la repetición de confirmaciones ni los reintentos de producción, y la colección de pruebas no contiene casos de duplicado. |
| Requisitos e interfaces | El contrato de interfaz RI-01 no define el manejo de confirmaciones repetidas ni el formato de respuestas | RI-01 fija el envío de la compra, pero no la idempotencia de la confirmación ni el formato y el orden de las respuestas. El módulo asumió una sola confirmación por transacción. |
| Medición y registro | El retrabajo no se registraba por categoría | Hasta S26 las horas de diagnóstico se registraban como integración general, sin separar el retrabajo. Esto no causó la anomalía, pero obligó a reconstruir el dato y reduce su precisión. |

### 1.2 Cinco porqués

Causa o causas seleccionadas del Ishikawa: **«Los criterios de aceptación de la unidad de integración y el contrato RI-01 no definen los casos de error de la pasarela (idempotencia, formato y orden de las confirmaciones)»**, causa de las categorías Proceso y Requisitos e interfaces.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué 17 de 60 horas de integración fueron retrabajo? | Tres unidades de MOD-08 fallaron en el primer intento: dos recibieron confirmaciones repetidas y una recibió un formato de respuesta no previsto. Diagnosticarlas y repetir sus comprobaciones consumió esas horas. |
| 2 | ¿Por qué el módulo no manejó esos casos? | El diseño de [ACT-04] (6.4.5) asumió una sola confirmación por transacción y un formato fijo de respuesta. |
| 3 | ¿Por qué el diseño asumió eso? | El contrato RI-01 no define la idempotencia de la confirmación, ni su formato, ni su orden de llegada. |
| 4 | ¿Por qué RI-01 no define esos casos? | En la Entrega 1 la interfaz se especificó con la documentación general de la pasarela y sin escenarios de error; la revisión de requisitos (6.4.3, actividad c) 4) no incluyó casos de reintento ni de duplicado. |
| 5 | ¿Por qué no se detectó antes de integrar? | Los criterios de aceptación de la unidad de integración (6.4.8, actividad a) 2) no tienen casos de error de la pasarela, así que las pruebas previas solo verificaron el flujo feliz. |

**Hipótesis de causa raíz:** la causa raíz es la falta de especificación de los casos de error en la interfaz RI-01 (idempotencia, formato y orden de las confirmaciones) y, en consecuencia, la ausencia de esos casos en los criterios de aceptación de la integración. Esta hipótesis agrupa las causas de proceso, de requisitos e interfaces, y de dependencia externa porque las tres producen lo mismo: el módulo no tiene una regla definida para una confirmación repetida o inesperada. Se acepta porque la causa es controlable por el equipo; la pasarela no lo es.

### 1.3 Hipótesis de causa raíz

_(Puede agrupar varias causas; justifique su elección.)_

La hipótesis de la sección 1.2 se mantiene: **la especificación incompleta de RI-01 y la falta de casos de error en los criterios de aceptación de la integración.** Se agrupan las causas de proceso y de interfaz porque se traducen en la misma ausencia: una regla explícita para confirmaciones repetidas, fuera de orden o con formato no previsto. La causa de medición no se incluye en la hipótesis, porque no produjo la anomalía; se atiende con la acción 5 del plan.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| 1. Especificar en RI-01 el manejo de confirmaciones repetidas, fuera de orden o con formato no previsto (qué estado se conserva, cómo se identifica una confirmación ya procesada). Se actualiza [[02e-Requisitos-Interfaz]]. | Responsable de compras y pagos (MOD-08), con revisión del responsable de integración | 3 días laborables |
| 2. Añadir a cada unidad de integración de MOD-08 seis casos de error: confirmación duplicada, demorada, fuera de orden, formato no previsto, rechazo y expiración. Se actualiza el criterio de aceptación de [[07e-Proceso-Integración]]. | Responsable de integración | 2 días laborables |
| 3. Repetir las comprobaciones de las tres unidades afectadas en el sandbox, con los casos nuevos, antes de continuar con las demás unidades. | Responsable de compras y pagos (MOD-08) | 5 días laborables |
| 4. Verificar la respuesta del sandbox contra la documentación de la pasarela y registrar cualquier diferencia como anomalía de integración (RSG-01). | Responsable de integración | 2 días laborables |
| 5. Registrar cada hora de diagnóstico y corrección de integración con categoría «retrabajo» en el issue de [ACT-30], y reportar el KPI-2 en la reunión semanal. Este registro se describe en el PMP. | Líder del proyecto | Desde el día siguiente y hasta el cierre de [ACT-30] (S27) |
| 6. Revisión cruzada de las confirmaciones de pago antes de cerrar [ACT-30], por dos integrantes distintos. | Líder del proyecto | Antes del cierre de [ACT-30] (S27) |

- **Valor del KPI que se espera alcanzar:** ER ≤ 10 % (meta) en la siguiente medición de integración de MOD-08.

## 2. Hacer

_(Narre cómo se ejecutó el plan, preferiblemente a pequeña escala o como piloto, y qué desviaciones ocurrieron.)_

El plan se ejecutó como piloto antes de tocar las demás unidades. El equipo tomó dos de las tres unidades afectadas (la de confirmación repetida y la de formato no previsto) y aplicó las acciones 1 y 2 solo sobre ellas, con los seis casos de error. La acción 1 tomó cuatro días laborables en lugar de tres, porque RI-01 tuvo que revisarse con el responsable de compras y pagos y con el responsable de integración. Esta demora consumió holgura de [ACT-30], que es cero; se registró en el issue de la actividad y se informó al docente y al monitor.

Desviaciones que ocurrieron:

- El sandbox tardó un día en habilitar el caso de confirmación duplicada, por lo que la acción 3 se ejecutó con un día de atraso.
- Durante el piloto, las horas de diagnóstico de la unidad de expiración no se registraron como retrabajo sino como integración general, porque la categoría se activó después de iniciar el piloto. Esas horas se reclasificaron a partir de la bitácora de sesiones, y se registró la corrección en el issue.
- La revisión de la respuesta del sandbox (acción 4) confirmó que el formato de respuesta cambió respecto de la documentación consultada al diseñar [ACT-04]. Esta diferencia no estaba en el plan original y se incorporó a RSG-01.

El piloto confirmó la causa para las dos unidades corregidas: con el caso de duplicado y el formato definidos, sus comprobaciones dejaron de repetirse. El resto del plan (acciones 3 a 6) se ejecutó sobre las unidades pendientes.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| ER = 28,3 % (17 de 60 horas-persona de retrabajo) | ER ≤ 10 % | ER = 9,1 % (5 de 55 horas-persona de retrabajo, en las seis unidades restantes de MOD-08 con el mismo alcance) |

- **Comparación con la línea base y con la meta:** el retrabajo baja de 28,3 % a 9,1 %, lo que cumple la meta (≤ 10 %) y queda por debajo del umbral de alerta (20 %). La comparación se hace con el mismo alcance (integración de MOD-08) y con el mismo criterio de horas, por lo que es válida. Como el KPI-2 mide horas y no unidades, la muestra pequeña no cambia de categoría con un solo fallo, pero el resultado debe confirmarse en la siguiente integración de MOD-08 antes de darlo por estable.
- **¿Se confirma la hipótesis?** Sí. Las unidades que tenían el caso de duplicado y el formato no previsto dejaron de repetir comprobaciones después de definir esos casos en RI-01 y en el criterio de aceptación. La reducción de retrabajo se explica por el mismo mecanismo que causó la desviación, lo que indica que la causa principal estaba en la especificación y no en la capacidad del equipo.

## 4. Actuar

**Si la mejora es suficiente**, indique qué se **estandariza**:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| Caracterización del proceso 6.4.8 ([[07e-Proceso-Integración]], Entrega 1, Paso 7) | Se incorporan a los criterios de aceptación de la unidad de integración los seis casos de error de la pasarela (duplicado, demorado, fuera de orden, formato no previsto, rechazo y expiración). |
| Especificación de interfaz RI-01 ([[02e-Requisitos-Interfaz]], Entrega 1, Paso 2) | Se define el manejo de la idempotencia, el formato y el orden de las confirmaciones de pago. |
| PMP (sección de medición y análisis, en la Entrega 1 en [[08a-PMP]] y en la Entrega 2 en su actualización) | Se registra el procedimiento de medición del KPI-2: horas de retrabajo con categoría en el issue de la actividad, consolidación semanal y reporte en la reunión semanal. Todas las mediciones del proyecto se documentan en el PMP. |
| Práctica del equipo (E2-05a-Practicas-Mejora-Continua) | Revisión cruzada de las confirmaciones de pago por dos integrantes antes de cerrar una actividad de integración que las involucre. |

**Si no lo es**, registre la lección aprendida y describa el siguiente ciclo propuesto (no es necesario simularlo):

- **Lección aprendida:** no aplica, porque la mejora alcanzó la meta en la medición simulada. Queda como lección que un contrato de interfaz con servicios externos debe especificar los casos de error antes de diseñar, y no solo el flujo feliz, y que el retrabajo debe registrarse por categoría desde el inicio de la actividad.
- **Siguiente ciclo propuesto:** no aplica en este ciclo. Como control de seguimiento, el equipo medirá el KPI-2 en la integración de MOD-08 del Incremento 3 y, si supera el 20 %, abrirá un nuevo ciclo sobre el KPI-1 (integraciones correctas al primer intento), que es el indicador más directamente afectado por la misma causa.
