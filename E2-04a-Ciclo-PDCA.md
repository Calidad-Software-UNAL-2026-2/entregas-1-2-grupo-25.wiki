z# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** 6.4.8 Integración. Su caracterización está en [[07e-Proceso-Integración]] y sus KPI en [[E2-03d-KPI-Integracion]]. Se elige porque concentra cuatro de las 22 actividades con holgura cero de la ruta crítica del Paso 6 (`[ACT-14], [ACT-22], [ACT-30] y [ACT-31]`), y porque origina el riesgo `[RSG-01]` (fallos de integración) y se relaciona con RSG-02 (confirmaciones de pago). Dentro del proceso se elige el **KPI-2 (proporción de esfuerzo de retrabajo de integración)**. Su umbral de alerta (más del 20 % de las horas) es tolerante frente a un KPI de unidades, y mide horas: cada hora de retrabajo cuenta una sola vez. Con 55 a 60 horas por periodo, una hora adicional mueve el resultado cerca de dos puntos; por eso el análisis se apoya en la concentración de las causas y no en la cifra aislada.
- **Momento del cronograma en que ocurre:** `[ACT-30] (#32)` Integración y pruebas del módulo de compras y pagos (MOD-08), semana S26 del cronograma (día 127 del proyecto). Está en su ventana de holgura cero (S25 a S27). Su predecesora `[ACT-28] (#30)`cerró en S25. Un retraso en ACT-30 desplaza de forma directa `[ACT-31] #33` y `[ACT-32]#34`, auditoría externa del módulo de pagos, con 6,5 días de holgura), y por la cadena `[ACT-34] #36`, `[ACT-37]` y `[ACT-39]`.
- **KPI que cruzó su umbral de alerta:** KPI-2. Proporción de esfuerzo de retrabajo de integración (ER). El KPI-1 (integraciones correctas al primer intento) también queda por debajo de su umbral de alerta (80 %), con 7 de 10 unidades correctas en el primer intento. Se analiza junto con el KPI-2 porque ambos se concentran en las mismas unidades.
- **Qué pasó:** durante la integración de MOD-08 en S26, el equipo registró 60 horas-persona de integración, de las cuales 17 se dedicaron a diagnosticar, corregir y repetir comprobaciones. Tres de las diez unidades (U2, U5 y U8) no superaron el primer intento sin modificar componentes, interfaces o configuración. U2 y U5 recibieron una confirmación de pago repetida que cambió dos veces el estado de la misma inscripción (`[RSG-02]`). U8 recibió una respuesta de la pasarela con un formato no previsto en la documentación consultada (`[RSG-01]`). Las horas de retrabajo se registraron por sesión en la bitácora del equipo y se clasificaron al cierre de S26 con el criterio de E2-03d, §4.2.
- **Valor observado del KPI (línea base del ciclo):** **ER = 17 / 60 × 100 = 28,3 %** (HR = 17 horas-persona de retrabajo; HT = 60 horas-persona de integración en S26).
- **Umbral de alerta del KPI:** ER > 20 % (meta: ER ≤ 10 %).
- **Por qué es una señal real de desviación y no una variación normal:** el 28,3 % supera el umbral de alerta. El retrabajo se concentra en dos causas identificables: confirmaciones repetidas en U2 y U5 (casos que 6.4.8 ya define en [[07e-Proceso-Integración]], actividad b) 3), que el diseño de la interfaz de pagos no resolvió antes de implementar) y un formato de respuesta no previsto en U8. Ambas están dentro de ACT-30, que tiene holgura cero, así que la concentración tiene efecto directo sobre el plazo. Según la regla de interpretación del KPI-2 (E2-03d, §4.4), un resultado mayor del 20 % exige analizar la desviación.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

_(Elabore el diagrama con una herramienta libre e incrústelo aquí arrastrando la imagen al editor. Como mínimo con las categorías personas, proceso y herramientas, más las que el equipo considere; explique cada causa en la tabla.)_

<img width="1024" height="768" alt="Diagrama2 0png" src="https://github.com/user-attachments/assets/40a576c2-e131-4548-83d5-a1df4b6145a7" />


| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Las confirmaciones de pago se revisan solo por el responsable del módulo | Las confirmaciones de pago se diseñaron y se probaron con el responsable de compras y pagos (`[RSG-02]`). La revisión de la colección de pruebas de `[ACT-30]` no la hizo un integrante distinto del autor, como exige el PMP. |
| Proceso (diseño, 6.4.5) | El diseño de la interfaz de pagos no resolvió los casos de error que 6.4.8 ya identifica | En [[07e-Proceso-Integración]] (actividad b) 3) el proceso ya incluye confirmaciones repetidas, demoradas y fuera de orden. El diseño de la interfaz (`[ACT-04]` y el detalle de `[ACT-25]`) no las resolvió antes de implementar, y la integración solo las detectó. |
| Herramientas | El sandbox de la pasarela no reproduce la repetición de confirmaciones | El entorno de pruebas (`[ACT-06]`) no replica la repetición de confirmaciones ni los reintentos de producción. Es una limitación que agrava el problema, pero no lo originó: los casos de error estaban definidos en el proceso y podían probarse con un simulador. |
| Requisitos e interfaces | La especificación de `[RI-01]` no se usó como fuente de la colección de pruebas | `[RI-01]` fija el envío de la compra y la confirmación. El paso de `[RI-01]` a los casos de prueba de cada unidad no tiene un responsable definido en el proceso de integración. |
| Dependencia externa | Cambio de formato de respuesta en la pasarela | El formato de respuesta de U8 no coincide con la documentación consultada al diseñar `[ACT-04]`. Es un cambio del proveedor, no un caso definido por el proceso; se trata como riesgo externo (`[RSG-10]`, definido en el PMP, sección 8.3, sin issue todavía). |
| Medición y registro | El retrabajo no se registraba por categoría desde el inicio de la actividad | Las horas de diagnóstico se registraban como integración general y se clasificaron al cierre de S26. Esto no causó la anomalía, pero reduce la precisión del dato, y se corrige con la acción 5 del plan. |

### 1.2 Cinco porqués

Causa o causas seleccionadas del Ishikawa: **«El diseño de la interfaz de pagos no resolvió los casos de confirmación repetida, demorada y fuera de orden que 6.4.8 ya identifica»**, causa de la categoría Proceso (diseño, 6.4.5). La causa de control de cobertura en integración y la de dependencia externa (U8) se analizan en la sección 1.3.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué 17 de 60 horas de integración fueron retrabajo? | Las unidades U2 y U5 recibieron confirmaciones repetidas que cambiaron dos veces el estado de la inscripción. Diagnosticarlas y repetir sus comprobaciones consumió esas horas. |
| 2 | ¿Por qué el módulo cambió dos veces el estado? | Porque el diseño de la interfaz de pagos (`[ACT-04]` y el detalle de `[ACT-25]`) asumió una sola confirmación por transacción y no definió cómo tratar una repetida. |
| 3 | ¿Por qué el diseño no lo definió? | Porque `[RI-01]` ([[02e-Requisitos-Interfaz]]) no tiene escenarios de error: solo describe el envío de la compra, la confirmación y el reembolso, y el diseño se apoyó en ese requisito. |
| 4 | ¿Por qué `[RI-01]` no tiene esos escenarios? | Porque la especificación de la interfaz se hizo con la documentación general de la pasarela, sin una revisión de escenarios de error en la fase de requisitos. |
| 5 | ¿Por qué no se detectó antes de implementar? | Porque la revisión de diseño no comprobaba que cada caso que 6.4.8 ya identifica (actividad b) 3) tuviera una regla de diseño, y los criterios de aceptación de la integración no los referencian. La integración fue la primera etapa que lo detectó. |

### 1.3 Hipótesis de causa raíz

_(Puede agrupar varias causas; justifique su elección.)_

**Causa raíz (6.4.5, diseño):** la interfaz de pagos se diseñó sin resolver los casos de confirmación repetida, demorada y fuera de orden que 6.4.8 ya identifica. `[RI-01]` no los contempla y la revisión de diseño no exigió esa cobertura, así que el módulo asumió una sola confirmación por transacción.

**Causa contribuyente (6.4.8, integración):** no existe un control de cobertura que verifique, antes de iniciar cada unidad de MOD-08, que cada caso del proceso tiene una prueba asignada. Por eso el defecto llegó a la integración en lugar de detectarse antes. Esta causa explica por qué el defecto no se atrapó, pero no lo originó.

Coherencia con el KPI-1 de diseño ([[E2-03c-KPI-Diseño]], §4.1): una ficha de interfaz que no resuelve una confirmación repetida ya identificada se cuenta como retrabajo de 6.4.5. Por eso el mismo caso aparece también en el KPI-1 de diseño de la cohorte de `[ACT-25]`. Los KPI de diseño e integración son complementarios: el de integración dispara y el análisis remonta a la etapa de origen.

Se descartan como causa principal la limitación del sandbox, que agrava el problema pero no lo originó, y el cambio de formato de U8, que es una causa externa tratada como riesgo RSG-10 con la acción 4 del plan. Por tanto, la hipótesis se confirma solo para las confirmaciones repetidas.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| 1. (a) Incorporar al diseño de la interfaz de pagos (`[ACT-04]` y el detalle de `[ACT-25]`) la regla para confirmación repetida, demorada y fuera de orden que 6.4.8 ya identifica (actividad b) 3). No cambia el contrato. (b) Solicitar el cambio de RI-01 ([[02e-Requisitos-Interfaz]]), que hoy no tiene escenarios de error, con los casos nuevos de rechazo, formato no previsto y expiración, por el control de cambios del PMP (sección 6.2). | (a) Responsable de arquitectura, integración y seguridad de acceso (diseño), con revisión del responsable de compras y pagos. (b) Responsable de compras y pagos propone; director del proyecto y cliente deciden. | (a) 3 días laborables. (b) 5 días hábiles de análisis, más la decisión |
| 2. (Causa contribuyente) Añadir a la lista de verificación de integración un control de cobertura: cada caso definido en 6.4.8 tiene una prueba asignada en cada unidad antes de iniciarla. Se añaden tres casos nuevos: rechazo, formato no previsto y expiración (el comportamiento esperado de la expiración aún no está definido en `[RI-01]`. | Responsable de arquitectura, integración y seguridad de acceso | 2 días laborables |
| 3. Repetir las comprobaciones de U2 y U5 en el sandbox con los casos de la acción 1. Esta repetición es retrabajo y se registra como tal. | Responsable de compras y pagos | 5 días laborables |
| 4. Contener la anomalía de U8: registrarla como anomalía de integración, comparar la respuesta del sandbox con la documentación de la pasarela y notificar la diferencia al proveedor. Se registra en `[RSG-10]`. | Responsable de arquitectura, integración y seguridad de acceso | 2 días laborables |
| 5. Registrar cada hora de diagnóstico y corrección de integración con categoría «retrabajo» desde el inicio de `[ACT-30]`, y reportar el KPI-2 en la reunión semanal. Se describirá en el PMP 2.0, sección 8.7 (brecha abierta). | Director del proyecto | Desde el día siguiente y hasta el cierre de `[ACT-30]` (S27) |
| 6. Revisión de la colección de pruebas de `[ACT-30]` por un integrante distinto del autor (PMP, sección 8.8), con control de cobertura de la acción 2, antes de cerrar la actividad. | Director del proyecto | Antes del cierre de `[ACT-30]` (S27) |

- **Valor del KPI que se espera alcanzar:** ER ≤ 10 % (meta) en la medición de `[ACT-30]` de S27.

## 2. Hacer

_(Narre cómo se ejecutó el plan, preferiblemente a pequeña escala o como piloto, y qué desviaciones ocurrieron.)_

El plan se ejecutó como piloto antes de tocar las demás unidades. El equipo tomó dos unidades con confirmación repetida (U2 y U5) y aplicó sobre ellas las acciones 1 y 3. La parte (a) de la acción 1 tomó cuatro días laborables en lugar de tres, porque la regla de diseño se revisó con el responsable de compras y pagos y con el responsable de arquitectura, integración y seguridad de acceso. La parte (b) no se aplicó en el piloto: RI-01 es un requisito de la línea base y su cambio sigue el control de cambios del PMP (sección 6.2), que decide el director del proyecto y el cliente. La acción 3 se atrasó un día porque el sandbox tardó un día en habilitar el caso de confirmación duplicada.

Desviaciones que ocurrieron:

- La parte (a) de la acción 1 tomó un día más de lo previsto (ver arriba). Esa demora se registró en el issue de `[ACT-30]`, que tiene holgura cero, y se informó al líder del proyecto.
- Las horas de la acción 3 (repetición de comprobaciones de U2 y U5) se registraron como retrabajo. Las horas de diagnóstico de la unidad bloqueada por tiempo de espera del entorno no se contaron como fallo de primer intento, sino como unidad bloqueada, según la regla 4.1 del KPI-1.
- La acción 4 confirmó que el formato de respuesta de U8 cambió respecto de la documentación consultada al diseñar `[ACT-04]`. Esta diferencia se registró en `[RSG-10]` y no se incluyó en la hipótesis.
- `[RSG-02]` tiene impacto alto en el PMP (sección 8.3). Como el retrabajo de confirmaciones repetidas es su materialización, el director del proyecto informa al cliente, según el mismo apartado.

El piloto confirmó la causa para U2 y U5: con la regla de confirmación repetida incorporada al diseño de la interfaz de pagos, sus comprobaciones no volvieron a repetirse. U8 no se corrigió en este ciclo, porque depende del proveedor. El resto del plan (acciones 2, 5 y 6) se ejecutó sobre las unidades pendientes de MOD-08.

**Efecto en el cronograma.** `[ACT-30]` tiene holgura cero, así que cada día adicional se traslada a `[ACT-31]` y al fin del proyecto. Con la acción 1 (+1 día), el sandbox (+1 día) y la repetición de comprobaciones de U2 y U5 (+2 días laborables), `[ACT-30]` se extiende 4 días laborables: su fin pasa del día 131,1 al 135,1. Esto desplaza `[ACT-31]` (del 140,2 al 144,2), `[ACT-34]` (del 146,4 al 150,4), `[ACT-37]`, `[ACT-39]` y `[ACT-41]`, y el fin del proyecto pasa de 166,1 a 170,1 días laborables. La auditoría (`[ACT-32]`) absorbe el desplazamiento dentro de su holgura de 6,5 días. El nuevo fin queda dentro del margen de la propuesta de 36 semanas del Paso 6 (06a, sección 7), pero supera el cronograma de 34 semanas. El umbral del PMP (sección 6.3) es un retraso de cinco días laborables o más en la cadena crítica, o cualquier retraso que consuma el margen de dos semanas del plazo. Los 4 días quedan por debajo del primer criterio, pero el control de avance debe verificar el segundo. Además, el KPI-3 de integración se activa en cualquier retraso de `[ACT-30]`. Esta estimación es un cálculo de la simulación; debe confirmarse con los registros reales al cierre de `[ACT-30]`.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| ER = 28,3 % (17 de 60 horas-persona de retrabajo en S26) | ER ≤ 10 % | ER = 9,1 % (5 de 55 horas-persona de retrabajo en S27, medidas sobre todas las unidades de `[ACT-30]`, incluidas las repeticiones de comprobaciones de U2 y U5) |

- **Comparación con la línea base y con la meta:** en S27, la medición de `[ACT-30]` (todas las unidades, mismo criterio de horas) baja de 28,3 % a 9,1 %. Cumple la meta (≤ 10 %) y queda por debajo del umbral de alerta (20 %). Como el periodo de S27 incluye las repeticiones de comprobaciones de U2 y U5, la reducción no oculta el retrabajo del piloto.
- **Corte acumulado S26 a S27:** (17 + 5) / (60 + 55) = 19,1 %. Este corte no cumple la meta, aunque queda por debajo del umbral de alerta. Se reporta junto con el corte de S27 para que el resultado no dependa de un solo periodo.
- **¿Se confirma la hipótesis?** Sí para las confirmaciones repetidas (U2 y U5): sus comprobaciones dejaron de repetirse después de incorporar la regla al diseño de la interfaz de pagos. No se confirma para U8: su anomalía depende del proveedor y sigue abierta en `[RSG-10]`. La reducción de retrabajo de S27 se explica por la causa de proceso, por lo que no es suficiente para descartar otras causas hasta la siguiente medición de `[ACT-31]`.

## 4. Actuar

**Si la mejora es suficiente**, indique qué se **estandariza**:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| Caracterización del proceso 6.4.5 ([[07d-Proceso-Diseño]], Entrega 1, Paso 7) | Se incorpora al diseño de la interfaz de pagos la regla para confirmación repetida, demorada y fuera de orden que 6.4.8 ya identifica. |
| Caracterización del proceso 6.4.8 ([[07e-Proceso-Integración]], Entrega 1, Paso 7) | Se añade a la lista de verificación de integración un control de cobertura: cada caso definido en la actividad b) 3) tiene una prueba asignada en cada unidad antes de iniciarla. |
| Especificación de interfaz RI-01 ([[02e-Requisitos-Interfaz]], Entrega 1, Paso 2) | En `[RI-01]` ([[02e-Requisitos-Interfaz]]) no hay hoy escenarios de error; se añaden los casos de confirmación repetida, demorada y fuera de orden, y los nuevos de rechazo, formato no previsto y expiración. |
| PMP ([[08a-PMP]], sección 8.7, brecha abierta) | Se describirá en la versión 2.0 el procedimiento de medición del KPI-2: horas de retrabajo con categoría desde el inicio de la actividad, consolidación semanal y reporte en la reunión semanal. |
| Práctica del equipo (E2-05a-Practicas-Mejora-Continua) | Revisión de la colección de pruebas de cada unidad de integración por un integrante distinto del autor, con control de cobertura, antes de iniciar la unidad. |

**Si no lo es**, registre la lección aprendida y describa el siguiente ciclo propuesto (no es necesario simularlo):

- **Lección aprendida:** No aplica, porque la mejora alcanzó la meta en la medición simulada.
- **Siguiente ciclo propuesto:** no aplica en este ciclo. Como seguimiento, el KPI-2 se medirá en la integración del resto del Incremento 3 (`[ACT-31]`, #33`), que es la siguiente actividad de integración con holgura cero. Si supera el 20 %, se abrirá un nuevo ciclo sobre el KPI-1 (integraciones correctas al primer intento), con su propio umbral.
