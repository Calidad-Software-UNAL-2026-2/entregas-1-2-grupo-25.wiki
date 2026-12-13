La calidad en uso mide si los usuarios reales de TechEdu (estudiantes y educadores) logran completar sus tareas con éxito, rapidez, satisfacción y sin exponerse a riesgos en situaciones concretas de uso. Para definir este plan nos basamos en el modelo de calidad en uso de ISO/IEC 25010:2011 y en las medidas propuestas por ISO/IEC 25022:2016, conectándolas con los escenarios de la beta y las características de producto ya definidas en el Paso 1 (`CAR-01` a `CAR-04`).

---

## 1. Escenarios de uso

Para las pruebas de aceptación con usuarios piloto (paquete `1.8.3` de la EDT) y las revisiones al cierre de cada incremento, planteamos tres escenarios sobre una muestra piloto prevista de **15 participantes con rol de estudiante** y **5 participantes con rol de educador**:

| ID | Escenario | Actor | Tarea a realizar | Condiciones de ejecución |
| :--- | :--- | :--- | :--- | :--- |
| **ESC-01** | **Compra e inscripción en curso de pago con 2FA** | Estudiante (`NI-17`, `NI-18`) | Buscar un curso de pago en el catálogo, agregarlo al carrito, validar la autenticación de dos factores (2FA), realizar el pago a través de la pasarela externa en entorno *sandbox* y descargar el recibo electrónico (`RF-03`, `RF-04`, `RF-06`, `RF-22` a `RF-25`). | Computador de escritorio con navegador web actualizado (Chrome, Firefox o Edge en sus dos últimas versiones estables), conexión residencial estándar ($\ge 10\text{ Mbps}$), cuenta activa y teléfono móvil para recibir el segundo factor (`RNF-07`, `RNF-08`). **Muestra piloto de flujo normal:** $15$ estudiantes ejecutando $2$ intentos con medio de pago válido cada uno ($30$ intentos). **Muestra adicional de casos de borde (exclusiva para `CU-04`):** $15$ transacciones controladas en *sandbox* divididas en tres lotes de $5$ casos (rechazos, notificaciones demoradas y *webhooks* repetidos) para verificar `RSG-02`. |
| **ESC-02** | **Estudio de lección y presentación de evaluación** | Estudiante (`NI-02`, `NI-04`, `NI-06`) | Entrar a un curso donde ya está inscrito, abrir una lección en video (`RF-09`), reproducirla completa a velocidad normal ($1\times$), resolver un ejercicio práctico (`RF-10`), presentar una prueba de evaluación (`RF-15`) y revisar su calificación y porcentaje de avance (`RF-16`, `RF-32`). | Teléfono móvil o tableta con navegador móvil actualizado (Chrome en Android o Safari en iOS en sus dos últimas versiones estables) desde un entorno doméstico. **Muestra piloto:** $15$ estudiantes sobre una lección con video de duración nominal conocida y una prueba estandarizada de $5$ preguntas, verificando vista responsiva y tiempos de respuesta $\le 2\text{ s}$ (`RNF-02`, `RNF-07`). |
| **ESC-03** | **Publicación y edición de material del curso** | Educador (`NI-11`) | Iniciar sesión con perfil de educador (`RF-02`), entrar a uno de sus cursos asignados, subir un recurso multimedia nuevo y modificar el enunciado de un ejercicio práctico (`RF-07`, `RF-08`). | Computador portátil o de escritorio con navegador web actualizado (Chrome, Firefox, Edge o Safari en sus dos últimas versiones estables) y conexión estable. **Muestra piloto:** $5$ educadores (uno por cada curso inicial de la beta) con archivos multimedia preparados previamente para cargar desde el panel de contenidos (`MOD-03`). |

### Cobertura de navegadores, dispositivos y roles (`RNF-07`)

En las sesiones piloto (`1.8.3`), cada participante ejecuta las pruebas desde su propio dispositivo y navegador habitual dentro de los entornos soportados por cada escenario:

| Escenario | Rol evaluado | Dispositivo en sesión piloto | Navegadores admitidos en sesión piloto |
| :--- | :--- | :--- | :--- |
| **ESC-01** | Estudiante ($15$) | Escritorio (Windows / Linux / macOS) | Google Chrome, Mozilla Firefox o Microsoft Edge |
| **ESC-02** | Estudiante ($15$) | Móvil / Tableta (Android / iOS) | Google Chrome (Android) o Apple Safari (iOS) |
| **ESC-03** | Educador ($5$) | Portátil / Escritorio | Google Chrome, Mozilla Firefox, Microsoft Edge o Apple Safari |

Dado que la muestra de usuarios piloto ($15$ estudiantes y $5$ educadores) no garantiza por sí sola una distribución uniforme entre todas las versiones, la compatibilidad sistemática de las **dos últimas versiones estables de los cuatro navegadores principales** (Google Chrome, Mozilla Firefox, Microsoft Edge y Apple Safari) exigida en `RNF-07` se verifica previamente mediante una matriz de pruebas técnicas de compatibilidad ejecutada por el equipo en la actividad de verificación final de RNF (`ACT-34`, paquete `1.8.2` de la EDT), aparte de las sesiones con usuarios.

---

## 2. Selección de características de calidad en uso (ISO/IEC 25010:2011)

De las cinco características que define la norma ISO/IEC 25010:2011 para calidad en uso, seleccionamos cuatro y excluimos una aplicando el criterio de adaptación (*tailoring*) conforme al alcance de TechEdu:

| Característica | Selección | Justificación |
| :--- | :---: | :--- |
| **Efectividad** | **Sí** | Necesitamos comprobar que los estudiantes completan sin bloqueos tanto la compra con 2FA (`ESC-01`) como el estudio y evaluación (`ESC-02`), y que los educadores publican y editan material sin errores (`ESC-03`). Esto respalda la meta de alcanzar al menos un $70\%$ de finalización de cursos (`N-4`, `OBJ-02`). |
| **Eficiencia** | **Sí** | Una plataforma de aprendizaje flexible (`N-2`, `NI-02`) pierde utilidad si el usuario invierte tiempo excesivo navegando pantallas confusas o repitiendo pasos al estudiar o presentar una prueba. Con esta característica verificamos que los tiempos técnicos (`RNF-01` $< 3\text{ s}$ y `RNF-02` $\le 2\text{ s}$) se reflejen en una interacción ágil. |
| **Satisfacción** | **Sí** | Responde directamente a la necesidad de negocio `N-5` (medir la satisfacción mediante encuestas, `OBJ-07`, `RF-33`) y al requisito `RNF-05`, que fija una puntuación mínima de $68$ puntos en el cuestionario SUS. |
| **Ausencia de riesgo** | **Sí** | Al incluir cursos de pago con pasarela externa (`MOD-08`, `RI-01`), debemos asegurar que una falla en las notificaciones de pago o un error de sesión no genere cobros duplicados ni deje al estudiante sin acceso después de pagar (`RSG-02`, `RNF-12` a `RNF-15`). |
| **Cobertura del contexto** | **No** | Conforme al criterio de *tailoring* de ISO/IEC 25022:2016, las medidas `CU-01` a `CU-04` evalúan la calidad en uso dentro de los contextos de uso especificados para TechEdu (roles de estudiante y educador, escritorio y móvil, y navegadores soportados en `RNF-07`). Dado que el alcance del proyecto excluye aplicaciones móviles nativas, modo sin conexión (*offline*) y entornos operativos fuera de la web estándar (sección `4.4` de exclusiones), no se medirá por separado la cobertura más allá de dichos contextos especificados. |

---

## 3. Plan de medición de calidad en uso (ISO/IEC 25022:2016)

Para cada característica seleccionada definimos una medida de **ISO/IEC 25022:2016** utilizando la plantilla GQM. Dado que la norma establece que los rangos aceptables deben fijarse según el producto, el contexto y los usuarios, todos los umbrales y parámetros operativos corresponden a criterios justificados por el equipo para TechEdu:

| ID | Característica | Medida ISO/IEC 25022:2016 | Escenarios | Características de producto relacionadas |
| :--- | :--- | :--- | :---: | :--- |
| **CU-01** | Efectividad | `Ef-1-G` — *Tasks completed* (apartado 8.2, tabla 1) | `ESC-01`, `ESC-02`, `ESC-03` | `CAR-02` Usabilidad, `CAR-03` Fiabilidad |
| **CU-02** | Eficiencia | `Ey-1-G` — *Task time* (apartado 8.3, tabla 2) | `ESC-02` | `CAR-01` Eficiencia de desempeño, `CAR-02` Usabilidad |
| **CU-03** | Satisfacción | `SUs-1-G` — *Overall satisfaction* (apartado 8.4, tabla 3) | `ESC-01`, `ESC-02`, `ESC-03` | `CAR-01` Eficiencia de desempeño, `CAR-02` Usabilidad |
| **CU-04** | Ausencia de riesgo | `REc-8-G` — *Errors with economic consequences* (apartado 8.5.2, tabla 5) | `ESC-01` | `CAR-03` Fiabilidad, `CAR-04` Seguridad |

### 3.1 [CU-01] Efectividad — Tareas completadas (`Ef-1-G`)

- **Objetivo GQM:** Analizar los flujos principales de compra (`ESC-01`), estudio/evaluación (`ESC-02`) y publicación de contenidos (`ESC-03`) con el propósito de evaluarlos con respecto a la efectividad, desde el punto de vista de estudiantes y educadores, en el contexto de la plataforma TechEdu.
- **Medida de referencia (ISO/IEC 25022:2016):** `Ef-1-G` — *Tasks completed* (apartado 8.2, tabla 1), definida como la proporción de tareas completadas correctamente respecto al total de tareas intentadas.
- **Escenarios aplicables y regla uniforme de inclusión:** Se calcula y reporta por separado para cada escenario $s \in \{\text{ESC-01}, \text{ESC-02}, \text{ESC-03}\}$ y en dos periodos independientes ($p = \text{piloto}$ o $\text{beta}$), evaluando exclusivamente las tareas normales de usuario (los $15$ casos de borde técnicos de pasarela se evalúan por separado en `CU-04` para no distorsionar la tasa de éxito funcional):
  1. **Periodo A — Pruebas piloto controladas (`1.8.3`):**
     - `ESC-01` (Compra con 2FA): $B_{\text{piloto,ESC-01}} = 30$ intentos normales ($15$ estudiantes $\times 2$ intentos con medio de pago válido).
     - `ESC-02` (Estudio y evaluación): $B_{\text{piloto,ESC-02}} = 15$ intentos ($15$ estudiantes $\times 1$ intento).
     - `ESC-03` (Publicación/edición de material): $B_{\text{piloto,ESC-03}} = 5$ intentos ($5$ educadores $\times 1$ intento).
  2. **Periodo B — Operación de la versión beta (Mes 6):** $B_{\text{beta},s}$ intentos reales registrados por los usuarios activos de la beta en cada escenario $s$ bajo la misma condición de inclusión (en `ESC-01`, intentos iniciados con medio de pago válido, excluyendo rechazos externos por fondos insuficientes o bloqueo del banco emisor).
- **Pregunta:** ¿Qué proporción de las tareas normales intentadas por estudiantes y educadores en cada escenario logra completarse hasta su estado final esperado sin requerir asistencia ni abandonar por error del sistema?
- **Métrica y definición operativa (para $p = \text{piloto}$ o $\text{beta}$ en cada escenario $s$):**

$$
X_{p,s} = \frac{A_{p,s}}{B_{p,s}} \times 100
$$

- $A_{p,s}$: Intentos que completan la tarea con su resultado final esperado (matrícula activada y recibo disponible en `ESC-01`; calificación y avance actualizado en `ESC-02`; recurso publicado y ejercicio editado en `ESC-03`) sin intervención del facilitador.
- $B_{p,s}$: Todos los intentos normales de la tarea que cumplen la misma condición de inclusión en ambos periodos ($B_{\text{piloto,ESC-01}} = 30$, $B_{\text{piloto,ESC-02}} = 15$, $B_{\text{piloto,ESC-03}} = 5$; $B_{\text{beta},s}$ según registros reales de la beta).
- **Reglas de reporte según el tamaño de muestra en beta ($B_{\text{beta},s}$):**
  - Si $B_{\text{beta},s} = 0$: se reporta como `No evaluable: sin intentos registrados`.
  - Si $1 \le B_{\text{beta},s} < 10$: se calcula y reporta el porcentaje observado $X_{\text{beta},s}$ junto con $B_{\text{beta},s}$ con carácter **preliminar**, sin clasificar cumplimiento frente al umbral hasta alcanzar la muestra mínima operativa de $10$ intentos.
  - Si $B_{\text{beta},s} \ge 10$: se evalúa formalmente el cumplimiento del umbral ($X_{\text{beta},s} \ge 90\%$).
- **Recolección:** En el periodo piloto, mediante bitácora de observación en `1.8.3` cruzada con registros en MongoDB (`RI-02`); en la beta, mediante eventos de inicio y cierre de flujo registrados en el backend Node.js.
- **Escala:** Razón, expresada en porcentaje de $0\%$ a $100\%$ acompañado siempre del tamaño de muestra $B_{p,s}$ (mayor es mejor).
- **Umbral y justificación:** **$X_{p,s} \ge 90\%$** en todos los escenarios (en piloto: $\ge 27/30$ en `ESC-01`, $\ge 14/15$ en `ESC-02` y $5/5$ en `ESC-03`), y **$X_{\text{beta},s} \ge 90\%$** en operación beta cuando $B_{\text{beta},s} \ge 10$ (criterio propio del equipo para TechEdu). Como referencia externa que contextualiza este criterio, estudios de usabilidad en comercio electrónico reportan que un **$17\%$** de los compradores en EE. UU. indicó haber abandonado recientemente una compra debido a un proceso de *checkout* demasiado largo o complejo (Baymard Institute, *49 Cart Abandonment Rate Statistics*, disponible en: https://baymard.com/lists/cart-abandonment-rate); exigir al menos un $90\%$ de efectividad busca evitar que el paso de 2FA y la redirección a la pasarela afecten la conversión esperada en `N-6`.
- **Características de producto que influyen:** `CAR-02` Usabilidad (`MED-03` consistencia operacional) y `CAR-03` Fiabilidad (`MED-05` disponibilidad del sistema).

---

### 3.2 [CU-02] Eficiencia — Tiempo de tarea (`Ey-1-G`)

- **Objetivo GQM:** Analizar el entorno de aprendizaje y evaluación (`MOD-03` y `MOD-05`) con el propósito de evaluarlo con respecto a la eficiencia, desde el punto de vista del estudiante, en el contexto de las pruebas piloto de TechEdu.
- **Medida de referencia (ISO/IEC 25022:2016):** `Ey-1-G` — *Task time* (apartado 8.3, tabla 2).
- **Escenario y periodo aplicable:** `ESC-02` en **Periodo A — Pruebas piloto controladas** ($15$ estudiantes piloto). *(Nota: esta métrica de cronometraje controlado aplica únicamente a las pruebas piloto con observación directa sobre una misma lección y prueba de $5$ preguntas; en la beta no se mezcla con navegación libre de duración variable).*
- **Pregunta:** ¿Cuánto tiempo efectivo de interacción requiere un estudiante para localizar una lección, reproducirla completa a velocidad normal, desplazarse hacia la evaluación corta de diagnóstico, responderla y revisar su avance actualizado?
- **Métrica y definición operativa:**

$$
T_i = (t_{\text{fin},i} - t_{\text{inicio},i}) - D_{\text{nominal},i}
$$

$$
T_{\text{prom}} = \frac{1}{n} \sum_{i=1}^{n} T_i
$$

- **Definición de variables, telemetría de reproducción y tratamiento de abandonos:**
  - $t_{\text{inicio},i}$: Instante (en segundos) de entrada al panel del curso inscrito por el participante $i$.
  - $t_{\text{fin},i}$: Instante en que se muestra en pantalla la calificación y el porcentaje de avance actualizado (`RF-16`, `RF-32`).
  - $D_{\text{nominal},i}$: **Duración nominal fija del archivo de video vista una sola vez** a velocidad normal ($1\times$), obtenida de los metadatos del recurso en `RI-03`. **Condición de validez mediante telemetría HTML5:** mediante los eventos `play`, `pause`, `ended`, `seeking`, `seeked` y `ratechange` junto con el mapa de rangos reproducidos (`played`), se verifica que los rangos cubran la duración nominal completa del video sin omitir segmentos y que la velocidad permanezca constante. Si `playbackRate` registra cualquier valor distinto de $1\times$, o si el participante omite el video o adelanta segmentos sin verlos, el intento se clasifica como **tarea incompleta** y no entra en el cálculo de $T_{\text{prom}}$. Al restar únicamente $D_{\text{nominal},i}$ (vista una sola vez), se descuenta exclusivamente la duración intrínseca del contenido y **todo tiempo adicional por pausas, retrocesos, repetición de segmentos, esperas de carga y navegación hacia los ejercicios/evaluación de $5$ preguntas (`RF-10`, `RF-15`) queda contabilizado dentro de $T_i$**.
  - $n$: Número de estudiantes piloto que completan válidamente `ESC-02` ($n \le 15$). Si $n = 0$, no se calcula promedio y se reporta `No evaluable: 0 tareas completadas`.
  - **Reporte de tareas no completadas:** Se reporta obligatoriamente cuántas personas no completaron válidamente la tarea ($n_{\text{no completadas}} = 15 - n$), indicando el motivo (abandono, error técnico o reproducción incompleta/alterada del video) y el paso donde ocurrió, de modo que $T_{\text{prom}}$ no oculte fallos.
- **Recolección:** Mediante eventos de telemetría del reproductor (`play`, `pause`, `ended`, `seeking`, `seeked`, `ratechange`) y marcas de tiempo (*timestamps*) en el backend Node.js durante las sesiones de prueba piloto (`1.8.3`).
- **Escala:** Razón, expresada en segundos con $T_{\text{prom}} > 0\text{ s}$, reportada junto con $n$ y $n_{\text{no completadas}}$ (menor es mejor).
- **Umbral y justificación:** **$T_{\text{prom}} \le 300\text{ s}$ ($5\text{ minutos}$)** con $n \ge 14/15$ (criterio propio del equipo para TechEdu), manteniendo tiempos de navegación entre vistas $\le 15\text{ s}$. Este límite permite comprobar que el desempeño técnico (`RNF-01` $< 3\text{ s}$ de carga y `RNF-02` $\le 2\text{ s}$ por acción) se traduzca en una experiencia ágil para estudiantes con tiempo limitado (`NI-02`), destinando el margen principal a la lectura y respuesta de las $5$ preguntas.
- **Características de producto que influyen:** `CAR-01` Eficiencia de desempeño (`MED-01` tiempo medio de respuesta y `MED-02` finalización de carga) y `CAR-02` Usabilidad (`MED-03` consistencia operacional).

---

### 3.3 [CU-03] Satisfacción — Satisfacción general (`SUs-1-G`)

- **Objetivo GQM:** Analizar la plataforma TechEdu con el propósito de evaluarla con respecto a la satisfacción general, desde el punto de vista de estudiantes y educadores por separado, en las pruebas piloto y en la operación de la versión beta.
- **Medida de referencia (ISO/IEC 25022:2016):** `SUs-1-G` — *Overall satisfaction* (apartado 8.4, tabla 3).
- **Instrumento complementario del proyecto:** Cuestionario *System Usability Scale* (SUS), incorporado para verificar directamente el umbral de usabilidad exigido en `RNF-05` sin mezclar su puntuación con la medida directa de satisfacción general.
- **Escenarios, cobertura de participantes y periodos separados:** La encuesta (`RF-33`) se aplica a **todos los participantes que intentaron los escenarios** (`ESC-01` y `ESC-02` para rol Estudiantes; `ESC-03` para rol Educadores), **incluyendo tanto a quienes completaron las tareas como a quienes experimentaron bloqueos o no lograron terminarlas**, evitando así el sesgo de supervivencia en la valoración. Se calcula por separado para cada periodo $p \in \{\text{piloto}, \text{beta}\}$ (reportando el total global del rol junto con $N_{p,g}$ y desglosando aparte el subgrupo que no completó alguna tarea, si lo hubiera):
  1. **Periodo A — Pruebas piloto (`1.8.3`):** Muestra prevista de $N_{\text{prevista,Estudiantes}} = 15$ y $N_{\text{prevista,Educadores}} = 5$; el denominador real $N_{\text{piloto,Estudiantes}} \le 15$ y $N_{\text{piloto,Educadores}} \le 5$ corresponde únicamente a los cuestionarios válidos y completos efectivamente recibidos.
  2. **Periodo B — Operación de la versión beta (Mes 6):** $N_{\text{beta,Estudiantes}}$ y $N_{\text{beta,Educadores}}$ correspondientes a las respuestas válidas y completas efectivamente recibidas por cada rol en la encuesta integrada (`RF-33`) durante el mes 6, con una muestra mínima operativa de $N_{\text{mín,beta,Estudiantes}} = 10$ y $N_{\text{mín,beta,Educadores}} = 5$.
- **Reglas de reporte y clasificación según el tamaño de muestra ($N_{p,g}$) en piloto y beta:**
  - Si $N_{p,g} = 0$ (en piloto o en beta): **no se calcula promedio** y se reporta explícitamente como `No evaluable: sin respuestas completas`.
  - Si $1 \le N_{\text{piloto},g} < N_{\text{prevista},g}$ (menos de $15$ estudiantes o menos de $5$ educadores con encuesta completa en el piloto): se reporta el promedio observado junto con $N_{\text{piloto},g}$ y la tasa de respuesta con carácter **preliminar**, sin clasificar cumplimiento formal del umbral piloto hasta completar la muestra prevista o documentar la excepción.
  - Si $1 \le N_{\text{beta},g} < N_{\text{mín,beta},g}$: se reporta el promedio observado junto con $N_{\text{beta},g}$ con carácter **preliminar**, sin clasificar cumplimiento frente al umbral beta.
  - Si $N_{\text{piloto},g} = N_{\text{prevista},g}$ (en piloto) o $N_{\text{beta},g} \ge N_{\text{mín,beta},g}$ (en beta): se clasifica formalmente el cumplimiento del umbral.
- **Pregunta:** ¿Cuál es el nivel de satisfacción general reportado por los estudiantes y por los educadores respecto a su experiencia global usando TechEdu después de intentar sus tareas principales?
- **Métrica y definición operativa (calculada por rol $g \in \{\text{Estudiantes}, \text{Educadores}\}$ y periodo $p \in \{\text{piloto}, \text{beta}\}$, cuando $N_{p,g} > 0$):**

1. **Medida principal (`SUs-1-G` — Satisfacción general directa por rol y periodo):**

$$
\text{Sat}_{p,g} = \frac{1}{N_{p,g}} \sum_{j=1}^{N_{p,g}} S_j
$$

- $g$: Estudiantes o educadores, calculados por separado.
- $S_j$: Respuesta de satisfacción de la persona $j$ a la pregunta directa global (*"En general, ¿qué tan satisfecho está con su experiencia al usar TechEdu?"*), en escala de $1$ a $5$.
- $N_{p,g}$: Número de respuestas válidas y completas efectivamente recibidas de ese rol en el periodo $p$ (no se incluyen cuestionarios incompletos ni participantes sin respuesta en $N_{p,g}$).

2. **Medida complementaria (Cuestionario SUS por participante y promedio por rol para `RNF-05`):**

$$
\text{SUS}_j = 2.5 \left[ \sum_{k \in \{1,3,5,7,9\}} (P_{j,k} - 1) + \sum_{k \in \{2,4,6,8,10\}} (5 - P_{j,k}) \right]
$$

$$
\text{SUS}_{p,g} = \frac{1}{N_{p,g}} \sum_{j=1}^{N_{p,g}} \text{SUS}_j
$$

- $P_{j,k}$: Puntuación de $1$ a $5$ asignada por el participante $j$ a cada uno de los $10$ ítems del cuestionario estándar SUS (excluyendo cuestionarios incompletos de $N_{p,g}$).
- **Recolección:** Mediante la encuesta integrada en la plataforma (`RF-33`) aplicada al cierre de las pruebas piloto (`1.8.3`) y durante el mes 6 de operación beta, segmentando las respuestas por rol y periodo.
- **Escala:** Para `SUs-1-G`, escala ordinal tratada como intervalo de $1,0$ a $5,0$ puntos por rol (mayor es mejor). Para el instrumento complementario SUS, escala normalizada de $0$ a $100$ puntos por rol (mayor es mejor).
- **Umbral y justificación:** **$\text{Sat}_{p,\text{Estudiantes}} \ge 4,0$** y **$\text{Sat}_{p,\text{Educadores}} \ge 4,0$** sobre $5,0$ en `SUs-1-G` (criterio del equipo equivalente al $80\%$ de satisfacción favorable en ambos grupos), acompañado de **$\text{SUS}_{p,\text{Estudiantes}} \ge 68$** y **$\text{SUS}_{p,\text{Educadores}} \ge 68$** en ambos periodos (cuando se cumpla la condición de muestra completa/mínima operativa). Este umbral de $68$ puntos cumple el requisito obligatorio **`RNF-05`** y **`OBJ-03`** del proyecto, y se respalda en el promedio empírico de referencia de $68$ puntos reportado en estudios de *benchmarking* sobre el cuestionario SUS de Brooke (Brooke, J., *SUS: A "Quick and Dirty" Usability Scale*, 1996; promedio de referencia documentado en Sauro, J., *A Practical Guide to the System Usability Scale*, 2011).
- **Características de producto que influyen:** `CAR-02` Usabilidad (`MED-03` consistencia operacional y `MED-04` accesibilidad WCAG 2.1 AA) y `CAR-01` Eficiencia de desempeño (`MED-01` y `MED-02`).

---

### 3.4 [CU-04] Ausencia de riesgo — Errores con consecuencias económicas (`REc-8-G`)

- **Objetivo GQM:** Analizar el módulo de compras y pagos (`MOD-08`) junto con la integración de la pasarela externa (`RI-01`) con el propósito de evaluarlos con respecto a la ausencia de riesgo económico, desde el punto de vista del estudiante comprador, en el contexto de las pruebas de validación y operación de TechEdu.
- **Medida de referencia (ISO/IEC 25022:2016):** `REc-8-G` — *Errors with economic consequences* (apartado 8.5.2, tabla 5 — *Economic risk mitigation measures*), operacionalizada por el equipo de TechEdu mediante la **tasa de transacciones con inconsistencias económicas** ($R_{\text{econ}}$). En TechEdu, la venta de cursos de pago (`MOD-08`) constituye el núcleo operativo de ingresos del modelo mixto (`N-6`, `NI-18`) y depende directamente de la pasarela externa (`RI-01`); medir la proporción de transacciones afectadas por errores de sincronización o idempotencia (`RSG-02`) cuantifica directamente la incidencia de errores con consecuencias económicas sobre el flujo de compra.
- **Escenario aplicable:** `ESC-01`, evaluado en dos contextos separados:
  1. **Contexto A — Pruebas controladas en *sandbox*:** $T_{\text{tot,sandbox}} = 45$ transacciones piloto en total, compuestas por los $30$ intentos normales de compra de `ESC-01` más una batería reproducible de **$15$ casos de borde** ($1$ caso por cada estudiante piloto) dividida en tres lotes de $5$ transacciones cada uno:
     - **Lote 1 ($5$ casos — Pagos rechazados):** simulación de rechazo bancario por fondos insuficientes o validación fallida en `RI-01`, verificando que no se active la matrícula ni se emita recibo.
     - **Lote 2 ($5$ casos — Notificaciones demoradas):** retardo simulado $> 30\text{ s}$ en la entrega del *webhook* de aprobación, verificando transición limpia de estado pendiente a matrícula única activa. **Plazo operativo de activación (criterio del equipo):** una vez recibido el *webhook* de confirmación en el backend de TechEdu, el sistema dispone de un límite operativo interno definido por el equipo de **$5\text{ segundos}$** (no un umbral fijado por ISO/IEC 25022:2016) para activar la matrícula (`RF-06`) y generar el recibo (`RF-25`); si transcurridos $5\text{ s}$ desde la recepción de la notificación la inscripción sigue inactiva, se registra como inconsistencia en $E_{\text{trans},c}$.
     - **Lote 3 ($5$ casos — *Webhooks* repetidos):** envío intencional de $3$ notificaciones idénticas con el mismo identificador de transacción (`RSG-02`), verificando idempotencia (una sola inscripción y un único cobro registrado en `RF-26`).
  2. **Contexto B — Operación de la versión beta:** $T_{\text{tot,beta}}$ transacciones reales procesadas durante el mes 6 de operación.
- **Pregunta:** ¿Qué porcentaje de transacciones de compra presenta errores con consecuencias económicas para el comprador o que bloqueen su acceso al curso pagado (cobros aprobados sin activación de matrícula dentro del plazo operativo de $5\text{ s}$ tras recibir la confirmación, activación tras pago rechazado o activaciones/cargos duplicados)?
- **Métrica y definición operativa (para $c = \text{sandbox}$ o $\text{beta}$, cuando $T_{\text{tot},c} > 0$):**

$$
R_{\text{econ},c} = \frac{E_{\text{trans},c}}{T_{\text{tot},c}} \times 100
$$

- **Reglas de reporte según el tamaño de muestra en beta ($T_{\text{tot,beta}}$):**
  - Si $T_{\text{tot,beta}} = 0$: **no se reporta $0\%$**; la métrica se reporta explícitamente como `No evaluable: sin transacciones`, manteniendo como evidencia de validación los resultados de *sandbox* ($T_{\text{tot,sandbox}} = 45$).
  - Si $1 \le T_{\text{tot,beta}} < 10$: se informa el porcentaje observado $R_{\text{econ,beta}}$ junto con $T_{\text{tot,beta}}$ con carácter **preliminar** y se difiere la evaluación formal del umbral hasta alcanzar la muestra mínima operativa de $10$ transacciones reales.
  - Si $T_{\text{tot,beta}} \ge 10$: se evalúa formalmente el cumplimiento del umbral ($R_{\text{econ,beta}} = 0\%$), extendiendo la ventana de observación de pagos si al cierre del mes 6 no se alcanza ese mínimo. Se aclara explícitamente que el mínimo de $10$ transacciones es un criterio operativo interno de seguimiento y **no constituye una demostración estadística de riesgo nulo** (bajo la regla de tres, observar $0$ incidentes en $10$ ensayos corresponde todavía a un límite superior aproximado del $30\%$ con un $95\%$ de confianza).
- $E_{\text{trans},c}$: Transacciones únicas en el contexto $c$ con al menos una inconsistencia económica: (a) pago confirmado como aprobado por la pasarela cuya inscripción en TechEdu no queda activada dentro del límite operativo de **$5\text{ segundos}$** (definido por el equipo) posterior a la recepción del *webhook* de confirmación, (b) activación de matrícula tras un pago rechazado, o (c) doble activación o registro duplicado de cobro por procesamiento repetido de notificaciones (`RSG-02`). **Regla de conteo único:** Si una misma transacción presenta más de un fallo simultáneo o secuencial, se contabiliza **una sola vez** en $E_{\text{trans},c}$ para mantener la correspondencia $1:1$ con el denominador y asegurar la reproducibilidad del porcentaje.
- $T_{\text{tot},c}$: Total de transacciones de compra procesadas en el contexto $c$ ($T_{\text{tot,sandbox}} = 45$ en validación controlada; $T_{\text{tot,beta}}$ variable según la demanda real durante la beta).
- **Condición previa independiente (fuera de esta fórmula):** La verificación de cero captura de datos de tarjeta (`RNF-12`) y cero hallazgos críticos o altos en la auditoría externa de pagos (`RNF-15`) se evalúan a nivel de arquitectura y auditoría de sistema como requisito obligatorio antes de habilitar transacciones reales, sin mezclarse en la unidad de conteo por transacción.
- **Recolección:** Cruzando el historial de transacciones de TechEdu (`RF-26`) con los reportes de conciliación de la pasarela externa (`RI-01`) al cierre del Incremento 3 (para el contexto *sandbox*) y durante el monitoreo mensual de la beta (para el contexto producción).
- **Escala:** Razón, expresada en porcentaje de $0\%$ a $100\%$ acompañada obligatoriamente del total de transacciones procesadas $T_{\text{tot},c}$ (menor es mejor).
- **Umbral y justificación:** **$R_{\text{econ,sandbox}} = 0\%$ ($0/45$ transacciones)** y **$R_{\text{econ,beta}} = 0\%$ ($0/T_{\text{tot,beta}}$ transacciones cuando $T_{\text{tot,beta}} \ge 10$)** (criterio estricto definido por el equipo para TechEdu; cero transacciones con consecuencias económicas toleradas). Se deja explícito que obtener $0\%$ en la muestra controlada de *sandbox* ($T_{\text{tot,sandbox}} = 45$) comprueba el funcionamiento de las reglas de idempotencia ante `RSG-02` bajo condiciones de prueba, pero **no demuestra por sí solo riesgo nulo en producción**; por ello se reporta por separado frente a los datos reales de la beta y se respalda con la auditoría externa previa (`RNF-15`) y la conciliación continua (`RF-26`) para proteger la sostenibilidad del modelo mixto (`N-6`, `NI-18`).
- **Características de producto que influyen:** `CAR-04` Seguridad (`MED-07` control del acceso a datos y `MED-08` conformidad con reglas de autenticación 2FA) y `CAR-03` Fiabilidad (`MED-05` disponibilidad del sistema).