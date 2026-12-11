# Paso 2 — Calidad en Uso

La calidad en uso mide si los usuarios reales de TechEdu (estudiantes y educadores) logran completar sus tareas con éxito, rapidez, satisfacción y sin exponerse a riesgos en situaciones concretas de uso. Para definir este plan nos basamos en el modelo de calidad en uso de ISO/IEC 25010:2011 y en las medidas propuestas por ISO/IEC 25022:2016, conectándolas con los escenarios de la beta y las características de producto ya definidas en el Paso 1 (`CAR-01` a `CAR-04`).

---

## 1. Escenarios de uso

Para las pruebas de aceptación con usuarios piloto (paquete `1.8.3` de la EDT) y las revisiones al cierre de cada incremento, planteamos tres escenarios sobre una muestra piloto prevista de **15 participantes con rol de estudiante** y **5 participantes con rol de educador**:

| ID | Escenario | Actor | Tarea a realizar | Condiciones de ejecución |
| :--- | :--- | :--- | :--- | :--- |
| **ESC-01** | **Compra e inscripción en curso de pago con 2FA** | Estudiante (`NI-17`, `NI-18`) | Buscar un curso de pago en el catálogo, agregarlo al carrito, validar la autenticación de dos factores (2FA), realizar el pago a través de la pasarela externa en entorno *sandbox* y descargar el recibo electrónico (`RF-03`, `RF-04`, `RF-06`, `RF-22` a `RF-25`). | Navegador web de escritorio (Chrome o Firefox en sus dos últimas versiones estables) con conexión residencial estándar ($\ge 10\text{ Mbps}$), cuenta activa y teléfono móvil para recibir el segundo factor (`RNF-07`, `RNF-08`). **Muestra de flujo normal:** $15$ estudiantes piloto ejecutando $2$ intentos de compra válidos cada uno ($30$ intentos normales). **Muestra adicional de casos de borde (solo para `CU-04`):** $15$ transacciones controladas en *sandbox* divididas en tres lotes de $5$ casos (rechazos, notificaciones demoradas y *webhooks* repetidos) para verificar `RSG-02`. |
| **ESC-02** | **Estudio de lección y presentación de evaluación** | Estudiante (`NI-02`, `NI-04`, `NI-06`) | Entrar a un curso donde ya está inscrito, abrir una lección en video (`RF-09`), resolver un ejercicio práctico (`RF-10`), presentar una prueba de evaluación (`RF-15`) y revisar su calificación y porcentaje de avance (`RF-16`, `RF-32`). | Teléfono móvil o tableta con navegador móvil actualizado (Chrome en Android o Safari en iOS) desde un entorno doméstico. Muestra: $15$ estudiantes piloto sobre una prueba estandarizada de $5$ preguntas, verificando vista responsiva y tiempos de respuesta $\le 2\text{ s}$ (`RNF-02`, `RNF-07`). |
| **ESC-03** | **Publicación y edición de material del curso** | Educador (`NI-11`) | Iniciar sesión con perfil de educador (`RF-02`), entrar a uno de sus cursos asignados, subir un recurso multimedia nuevo y modificar el enunciado de un ejercicio práctico (`RF-07`, `RF-08`). | Computador portátil de escritorio con navegador actualizado y conexión estable. Muestra: $5$ educadores piloto (uno por cada curso inicial de la beta) con archivos multimedia preparados previamente para cargar desde el panel de contenidos (`MOD-03`). |

---

## 2. Selección de características de calidad en uso (ISO/IEC 25010:2011)

De las cinco características que define la norma ISO/IEC 25010:2011 para calidad en uso, seleccionamos cuatro que responden directamente a los riesgos y metas de TechEdu:

| Característica | Selección | Justificación |
| :--- | :---: | :--- |
| **Efectividad** | **Sí** | Necesitamos comprobar que los estudiantes terminan sin bloqueos el flujo de compra con 2FA (`ESC-01`) y las evaluaciones (`ESC-02`), y que los educadores cargan su material sin errores (`ESC-03`). Esto respalda la meta de alcanzar al menos un $70\%$ de finalización de cursos (`N-4`, `OBJ-02`). |
| **Eficiencia** | **Sí** | Una plataforma de aprendizaje flexible (`N-2`, `NI-02`) pierde utilidad si el usuario pierde tiempo navegando pantallas confusas o repitiendo pasos al estudiar o presentar una prueba. Con esta característica verificamos que los tiempos técnicos (`RNF-01` $< 3\text{ s}$ y `RNF-02` $\le 2\text{ s}$) se reflejen en una navegación ágil. |
| **Satisfacción** | **Sí** | Responde directamente a la necesidad de negocio `N-5` (medir la satisfacción mediante encuestas, `OBJ-07`, `RF-33`) y al requisito `RNF-05`, que fija una puntuación mínima de $68$ puntos en el cuestionario SUS. |
| **Ausencia de riesgo** | **Sí** | Al incluir cursos de pago con pasarela externa (`MOD-08`, `RI-01`), debemos asegurar que una falla en las notificaciones de pago o un error de sesión no genere cobros duplicados ni deje al estudiante sin acceso después de pagar (`RSG-02`, `RNF-12` a `RNF-15`). |
| **Cobertura del contexto** | **No** | El alcance de la beta está acotado a una aplicación web responsiva probada en las dos últimas versiones de los cuatro navegadores principales (`RNF-07` y sección `4.4` de exclusiones). No tenemos apps nativas, modo sin conexión ni entornos de campo variables que justifiquen medir adaptación a contextos fuera de lo previsto. |

---

## 3. Plan de medición de calidad en uso (ISO/IEC 25022:2016)

Para cada característica seleccionada definimos una medida de **ISO/IEC 25022:2016** utilizando la plantilla GQM. Dado que la norma establece que los rangos aceptables deben fijarse según el producto, el contexto y los usuarios, todos los umbrales y parámetros operativos presentados corresponden a criterios justificados por el equipo para TechEdu:

| ID | Característica | Medida ISO/IEC 25022:2016 | Escenario | Características de producto relacionadas |
| :--- | :--- | :--- | :---: | :--- |
| **CU-01** | Efectividad | `Ef-1-G` — *Tasks completed* (apartado 8.2, tabla 1) | `ESC-01` | `CAR-02` Usabilidad, `CAR-03` Fiabilidad |
| **CU-02** | Eficiencia | `Ey-1-G` — *Task time* (apartado 8.3, tabla 2) | `ESC-02` | `CAR-01` Eficiencia de desempeño, `CAR-02` Usabilidad |
| **CU-03** | Satisfacción | `SUs-1-G` — *Overall satisfaction* (apartado 8.4, tabla 3) | `ESC-01`, `ESC-02`, `ESC-03` | `CAR-01` Eficiencia de desempeño, `CAR-02` Usabilidad |
| **CU-04** | Ausencia de riesgo | `REc-8-G` — *Errors with economic consequences* (apartado 8.5.2, tabla 5) | `ESC-01` | `CAR-03` Fiabilidad, `CAR-04` Seguridad |

### 3.1 [CU-01] Efectividad — Tareas completadas (`Ef-1-G`)

* **Objetivo GQM:** Analizar el flujo normal de compra e inscripción de cursos de pago (`MOD-02` y `MOD-08`) con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del estudiante, en el contexto de la plataforma TechEdu.
* **Medida de referencia (ISO/IEC 25022:2016):** `Ef-1-G` — *Tasks completed* (apartado 8.2, tabla 1), definida como la proporción de tareas completadas correctamente respecto al total de tareas intentadas.
* **Escenario aplicable:** `ESC-01` (exclusivamente intentos de compra con medios de pago válidos, separando los casos de rechazo simulado que se evalúan en `CU-04`), medido en dos periodos independientes:
  1. **Periodo A — Pruebas piloto en *sandbox*:** $B_{\text{piloto}} = 30$ intentos normales ($15$ estudiantes piloto $\times 2$ intentos válidos cada uno).
  2. **Periodo B — Operación de la versión beta:** $B_{\text{beta}}$ intentos de compra reales iniciados por estudiantes durante el mes 6.
* **Pregunta:** ¿Qué proporción de los intentos normales de compra iniciados por los estudiantes logra completarse exitosamente (desde seleccionar el curso en el catálogo hasta ver habilitada la inscripción y descargar el recibo) sin requerir asistencia ni abandonar el flujo?
* **Métrica y definición operativa (calculada y reportada por separado para cada periodo $p \in \{\text{piloto}, \text{beta}\}$):**
  $$X_{p} = \frac{A_{p}}{B_{p}} \times 100\%$$
  * $A_{p}$: Cantidad de intentos normales de compra en el periodo $p$ que finalizan correctamente con la matrícula activada y el recibo disponible (`RF-25`) sin intervención del facilitador ni errores de flujo.
  * $B_{p}$: Cantidad total de intentos normales de compra iniciados en el periodo $p$ ($B_{\text{piloto}} = 30$ intentos válidos en pruebas piloto; $B_{\text{beta}}$ total de intentos reales registrados en la beta).
  * **Recolección:** En el periodo piloto, mediante bitácora de observación en las pruebas de aceptación (`1.8.3`) cruzada con las transacciones confirmadas en MongoDB (`RI-02`); en la beta, mediante eventos de inicio de *checkout* frente a inscripciones activadas en el backend.
  * **Escala:** Razón, expresada en porcentaje de $0\%$ a $100\%$ junto con el tamaño de muestra $B_{p}$ (mayor es mejor).
* **Umbral y justificación:** **$X_{\text{piloto}} \ge 90\%$ ($27/30$ intentos exitosos)** y **$X_{\text{beta}} \ge 90\%$** (criterio propio del equipo para TechEdu). Como contexto empírico, estudios de usabilidad en comercio electrónico reportan que un **$17\%$** de los compradores en EE. UU. abandona su compra debido a un proceso de *checkout* demasiado largo o complicado, excluyendo a quienes solo están navegando (Baymard Institute, *49 Cart Abandonment Rate Statistics*, disponible en: https://baymard.com/lists/cart-abandonment-rate). Aunque ese dato no determina matemáticamente nuestro umbral, respalda la decisión del equipo de exigir al menos un $90\%$ de efectividad para asegurar que el paso de 2FA y la redirección a la pasarela no bloqueen los ingresos previstos en `N-6`.
* **Características de producto que influyen:** `CAR-02` Usabilidad (`MED-03` consistencia operacional) y `CAR-03` Fiabilidad (`MED-05` disponibilidad del sistema).

---

### 3.2 [CU-02] Eficiencia — Tiempo de tarea (`Ey-1-G`)

* **Objetivo GQM:** Analizar el entorno de aprendizaje y evaluación (`MOD-03` y `MOD-05`) con el propósito de evaluarlo con respecto a la eficiencia, desde el punto de vista del estudiante, en el contexto de la plataforma TechEdu.
* **Medida de referencia (ISO/IEC 25022:2016):** `Ey-1-G` — *Task time* (apartado 8.3, tabla 2).
* **Escenario aplicable:** `ESC-02` (muestra de $15$ estudiantes piloto).
* **Pregunta:** ¿Cuánto tiempo efectivo de interacción requiere un estudiante para localizar una lección, iniciar su reproducción, desplazarse hacia la evaluación corta de diagnóstico, responderla y revisar su avance actualizado?
* **Métrica y definición operativa:**
  $$T_{\text{prom}} = \frac{\sum_{i=1}^{n} \left[(t_{\text{pausa},i} - t_{\text{inicio},i}) + (t_{\text{fin},i} - t_{\text{reanuda},i})\right]}{n}$$
  * **Protocolo de cronometraje:**
    * $t_{\text{inicio},i}$: Instante (en segundos) en que el estudiante $i$ hace clic para ingresar al panel del curso inscrito.
    * $t_{\text{pausa},i}$: Instante en que inicia la reproducción del video de la lección (`RF-09`), momento en el que se pausa el cronómetro para excluir únicamente la duración fija del contenido audiovisual.
    * $t_{\text{reanuda},i}$: Instante exacto en que finaliza o se detiene el video, de modo que el tiempo que emplea el estudiante en navegar desde el reproductor hasta abrir el ejercicio/evaluación de $5$ preguntas (`RF-10`, `RF-15`) sí queda contabilizado.
    * $t_{\text{fin},i}$: Instante en que se despliega en pantalla su calificación y porcentaje de progreso actualizado (`RF-16`, `RF-32`).
    * $n$: Total de estudiantes piloto que completan `ESC-02` ($n = 15$ participantes).
  * **Recolección:** Mediante cronometraje con protocolo unificado en las sesiones de prueba con usuarios piloto (`1.8.3`) y marcas de tiempo (*timestamps*) de eventos en el backend Node.js durante las pruebas del Incremento 2 y de la beta.
  * **Escala:** Razón, expresada en segundos con $T_{\text{prom}} > 0\text{ s}$ (menor es mejor).
* **Umbral y justificación:** **$T_{\text{prom}} \le 300\text{ s}$ ($5\text{ minutos}$)** (criterio propio del equipo para TechEdu), manteniendo tiempos de navegación entre vistas $\le 15\text{ s}$. Este límite permite comprobar que el desempeño técnico (`RNF-01` $< 3\text{ s}$ de carga y `RNF-02` $\le 2\text{ s}$ por acción) se traduzca en una experiencia ágil para estudiantes con tiempo limitado (`NI-02`), destinando el margen principal a la lectura y respuesta de las $5$ preguntas.
* **Características de producto que influyen:** `CAR-01` Eficiencia de desempeño (`MED-01` tiempo medio de respuesta y `MED-02` finalización de carga) y `CAR-02` Usabilidad (`MED-03` consistencia operacional).

---

### 3.3 [CU-03] Satisfacción — Satisfacción general (`SUs-1-G`)

* **Objetivo GQM:** Analizar la plataforma TechEdu con el propósito de evaluarla con respecto a la satisfacción general, desde el punto de vista de estudiantes y educadores por separado, en el contexto de la operación de la versión beta.
* **Medida de referencia (ISO/IEC 25022:2016):** `SUs-1-G` — *Overall satisfaction* (apartado 8.4, tabla 3).
* **Instrumento complementario del proyecto:** Cuestionario *System Usability Scale* (SUS), incorporado para verificar directamente el umbral de usabilidad exigido en `RNF-05` sin mezclar su puntuación con la medida directa de satisfacción general.
* **Escenarios aplicables:** `ESC-01` y `ESC-02` ($15$ estudiantes piloto); `ESC-03` ($5$ educadores piloto).
* **Pregunta:** ¿Cuál es el nivel de satisfacción general reportado por los estudiantes y por los educadores respecto a su experiencia global usando TechEdu después de completar sus tareas principales?
* **Métrica y definición operativa:**
  1. **Medida principal (`SUs-1-G` — Satisfacción general directa por rol):**
     $$\text{Sat}_{g} = \frac{\sum_{j=1}^{N_{g}} S_{j}}{N_{g}}$$
     * $g \in \{\text{Estudiantes}, \text{Educadores}\}$: Grupo de rol evaluado por separado para evitar que la valoración de un rol oculte problemas en el panel del otro.
     * $S_{j}$: Calificación otorgada por el participante $j$ a la pregunta directa de satisfacción global (*"En general, ¿qué tan satisfecho está con su experiencia al completar sus tareas en TechEdu?"*) en escala Likert de $1$ (*Muy insatisfecho*) a $5$ (*Muy satisfecho*).
     * $N_{g}$: Total de participantes del rol $g$ ($N_{\text{Estudiantes}} = 15$; $N_{\text{Educadores}} = 5$).
  2. **Medida complementaria (Cuestionario SUS por rol para `RNF-05`):**
     $$\text{SUS}_{g} = \frac{1}{N_{g}} \sum_{j=1}^{N_{g}} \left( 2,5 \times \left[ \sum_{k \in \{1,3,5,7,9\}} (P_{j,k} - 1) + \sum_{k \in \{2,4,6,8,10\}} (5 - P_{j,k}) \right] \right)$$
     * $P_{j,k}$: Puntuación de $1$ a $5$ asignada por el participante $j$ a cada uno de los $10$ ítems del cuestionario estándar SUS.
  * **Recolección:** Mediante la encuesta integrada en la plataforma (`RF-33`) aplicada al cierre de las pruebas piloto (`1.8.3`) y durante el mes 6 de operación beta, segmentando las respuestas por rol.
  * **Escala:** Para `SUs-1-G`, escala ordinal tratada como intervalo de $1,0$ a $5,0$ puntos por rol (mayor es mejor). Para el instrumento complementario SUS, escala normalizada de $0$ a $100$ puntos por rol (mayor es mejor).
* **Umbral y justificación:** **$\text{Sat}_{\text{Estudiantes}} \ge 4,0$** y **$\text{Sat}_{\text{Educadores}} \ge 4,0$** sobre $5,0$ en `SUs-1-G` (criterio del equipo equivalente al $80\%$ de satisfacción favorable en ambos grupos), acompañado de **$\text{SUS}_{\text{Estudiantes}} \ge 68$** y **$\text{SUS}_{\text{Educadores}} \ge 68$** para cumplir el requisito `RNF-05` y `OBJ-03` según el referente estándar de Brooke.
* **Características de producto que influyen:** `CAR-02` Usabilidad (`MED-03` consistencia operacional y `MED-04` accesibilidad WCAG 2.1 AA) y `CAR-01` Eficiencia de desempeño (`MED-01` y `MED-02`).

---

### 3.4 [CU-04] Ausencia de riesgo — Errores con consecuencias económicas (`REc-8-G`)

* **Objetivo GQM:** Analizar el módulo de compras y pagos (`MOD-08`) junto con la integración de la pasarela externa (`RI-01`) con el propósito de evaluarlos con respecto a la ausencia de riesgo económico, desde el punto de vista del estudiante comprador, en el contexto de las pruebas de validación y operación de TechEdu.
* **Medida de referencia (ISO/IEC 25022:2016):** `REc-8-G` — *Errors with economic consequences* (apartado 8.5.2, tabla 5 — *Economic risk mitigation measures*), operacionalizada por el equipo de TechEdu mediante la **tasa de transacciones con inconsistencias económicas** ($R_{\text{econ}}$). En TechEdu, la venta de cursos de pago (`MOD-08`) constituye el núcleo operativo de ingresos del modelo mixto (`N-6`, `NI-18`) y depende directamente de la pasarela externa (`RI-01`); medir la proporción de transacciones afectadas por errores de sincronización o idempotencia (`RSG-02`) cuantifica directamente la incidencia de errores con consecuencias económicas sobre el flujo de compra.
* **Escenario aplicable:** `ESC-01`, evaluado en dos contextos separados:
  1. **Contexto A — Pruebas controladas en *sandbox*:** $n_{\text{sandbox}} = 45$ transacciones piloto en total, compuestas por los $30$ intentos normales de compra de `ESC-01` más una batería reproducible de **$15$ casos de borde** ($1$ caso por cada estudiante piloto) dividida en tres lotes de $5$ transacciones cada uno:
     * **Lote 1 ($5$ casos — Pagos rechazados):** simulación de rechazo bancario por fondos insuficientes o validación fallida en `RI-01`, verificando que no se active la matrícula ni se emita recibo.
     * **Lote 2 ($5$ casos — Notificaciones demoradas):** retardo simulado $> 30\text{ s}$ en la entrega del *webhook* de aprobación, verificando transición limpia de estado pendiente a matrícula única activa. **Plazo operativo de activación (criterio del equipo):** una vez recibido el *webhook* de confirmación en el backend de TechEdu, el sistema dispone de un límite operativo interno definido por el equipo de **$5\text{ segundos}$** (no un umbral fijado por ISO/IEC 25022:2016) para activar la matrícula (`RF-06`) y generar el recibo (`RF-25`); si transcurridos $5\text{ s}$ desde la recepción de la notificación la inscripción sigue inactiva, se registra como inconsistencia en $E_{\text{trans},c}$.
     * **Lote 3 ($5$ casos — *Webhooks* repetidos):** envío intencional de $3$ notificaciones idénticas con el mismo identificador de transacción (`RSG-02`), verificando idempotencia (una sola inscripción y un único cobro registrado en `RF-26`).
  2. **Contexto B — Operación de la versión beta:** $n_{\text{beta}} = T_{\text{beta}}$ transacciones reales procesadas durante el mes 6 de operación.
* **Pregunta:** ¿Qué porcentaje de transacciones de compra presenta errores con consecuencias económicas para el comprador o que bloqueen su acceso al curso pagado (cobros aprobados sin activación de matrícula dentro del plazo operativo de $5\text{ s}$ tras recibir la confirmación, activación tras pago rechazado o activaciones/cargos duplicados)?
* **Métrica y definición operativa (calculada y reportada por separado para cada contexto $c \in \{\text{sandbox}, \text{beta}\}$):**
  $$R_{\text{econ},c} = \frac{E_{\text{trans},c}}{T_{\text{tot},c}} \times 100\% \quad \text{(reportado siempre junto con } n = T_{\text{tot},c}\text{)}$$
  * $E_{\text{trans},c}$: Número de transacciones de compra únicas en el contexto $c$ donde ocurre al menos uno de estos errores con consecuencias económicas: (a) pago confirmado como aprobado por la pasarela cuya inscripción en TechEdu no queda activada dentro del límite operativo de **$5\text{ segundos}$** (definido por el equipo) posterior a la recepción del *webhook* de confirmación, (b) activación de matrícula tras un pago rechazado, o (c) doble activación o registro duplicado de cobro por procesamiento repetido de notificaciones (`RSG-02`). **Regla de conteo único:** Si una misma transacción presenta más de un fallo simultáneo o secuencial, se contabiliza **una sola vez** en $E_{\text{trans},c}$ para mantener la correspondencia $1:1$ con el denominador y asegurar la reproducibilidad del porcentaje.
  * $T_{\text{tot},c}$: Número total de transacciones de compra procesadas en el contexto $c$ ($T_{\text{tot,sandbox}} = 45$ en validación controlada; $T_{\text{tot,beta}}$ variable según la demanda real durante la beta).
  * **Condición previa independiente (fuera de esta fórmula):** La verificación de cero captura de datos de tarjeta (`RNF-12`) y cero hallazgos críticos o altos en la auditoría externa de pagos (`RNF-15`) se evalúan a nivel de arquitectura y auditoría de sistema como requisito obligatorio antes de habilitar transacciones reales, sin mezclarse en la unidad de conteo por transacción.
  * **Recolección:** Cruzando el historial de transacciones de TechEdu (`RF-26`) con los reportes de conciliación de la pasarela externa (`RI-01`) al cierre del Incremento 3 (para el contexto *sandbox*) y durante el monitoreo mensual de la beta (para el contexto producción).
  * **Escala:** Razón, expresada en porcentaje de $0\%$ a $100\%$ acompañada obligatoriamente del tamaño de muestra $n$ (menor es mejor).
* **Umbral y justificación:** **$R_{\text{econ,sandbox}} = 0\%$ ($0/45$ transacciones)** y **$R_{\text{econ,beta}} = 0\%$ ($0/T_{\text{beta}}$ transacciones)** (criterio estricto definido por el equipo para TechEdu; cero transacciones con consecuencias económicas toleradas). Se deja explícito que obtener $0\%$ en la muestra controlada de *sandbox* ($n = 45$) comprueba el funcionamiento de las reglas de idempotencia ante `RSG-02` bajo condiciones de prueba, pero **no demuestra por sí solo riesgo nulo en producción**; por ello se reporta por separado frente a los datos reales de la beta y se respalda con la auditoría externa previa (`RNF-15`) y la conciliación continua (`RF-26`) para proteger la sostenibilidad del modelo mixto (`N-6`, `NI-18`).
* **Características de producto que influyen:** `CAR-04` Seguridad (`MED-07` control del acceso a datos y `MED-08` conformidad con reglas de autenticación 2FA) y `CAR-03` Fiabilidad (`MED-05` disponibilidad del sistema).