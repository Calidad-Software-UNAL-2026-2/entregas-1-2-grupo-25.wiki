# 06b-Presupuesto-Curva-S

**TechEdu · Grupo 25 · Entrega 1 · Paso 6: presupuesto, reservas y curva S**

> Moneda: pesos colombianos (COP). Todas las tarifas y precios de servicios son **supuestos del equipo** y se declaran en la hoja `Supuestos`. Los precios de los servicios externos son **valores de referencia**; en un proyecto real se obtendría una cotización de cada proveedor. Cifras idénticas a la hoja `Paso6_Estimacion_Cronograma_Presupuesto.xlsx`.

## 1. Línea base de costos

### 1.1 Costos laborales: COP 235.248.000
Costo de cada actividad = FTE × TE (días) × 8 h × tarifa promedio de sus responsables. Los roles son los de los Pasos 3 y 5 (integración, compras y pagos, autenticación y permisos, planificación, infraestructura y despliegue, contenidos, estimación y cronograma, coordinación). Los cinco integrantes son de **nivel junior** y se les aplica una tarifa de cobro de **40.000 COP/h**. Fuente: los rangos de cobro por hora de desarrolladores en Colombia, junior 30.000 a 50.000 COP/h, mid 50.000 a 80.000 y senior 80.000 a 150.000 ([Andre Design Marketing](https://andredesignmarketing.com/cuanto-cobra-un-desarrollador-web/)); [El Sasto](https://elsasto.com/blog/tarifas-desarrollo-web-colombia-2026) coincide en el rango junior. Se toma el centro del rango junior. **Es un supuesto**, no una cotización ni un dato oficial.

| Concepto | COP |
|---|---|
| Actividades de la red `[ACT-XX]` (718 personas-día) | 229.808.000 |
| Gestión continua del líder (10 % × 40 h × 34 semanas) | 5.440.000 |

| Hito (EDT) | Costo laboral de la red | % |
|---|---|---|
| 1.1 Gestión del proyecto | 3.520.000 | 1.5 % |
| 1.2 Requisitos | 6.080.000 | 2.6 % |
| 1.3 Diseño | 20.693.333 | 9.0 % |
| 1.4 Incremento 1: acceso y catálogo | 27.994.667 | 12.2 % |
| 1.5 Incremento 2: experiencia de aprendizaje | 52.120.000 | 22.7 % |
| 1.6 Incremento 3: certificación, administración y pagos | 93.360.000 | 40.6 % |
| 1.7 Aseguramiento de calidad | 10.240.000 | 4.5 % |
| 1.8 Despliegue y operación de la beta | 15.800.000 | 6.9 % |

### 1.1.1 Supuesto: gestión continua del líder (4 h por semana)

Las actividades `[ACT-XX]` son trabajo con inicio y fin. La gestión del proyecto también incluye tareas que se repiten toda la semana y no caben en una sola actividad: se miden aparte como **esfuerzo continuo** y se asignan a Jerson Pemberthy Castaño (I1), que es el líder. Se asumen **4 horas por semana** (136 h en 34 semanas), el 10 % de sus 40 h, repartidas así:

| Tarea continua | Horas por semana | Por qué existe en este proyecto |
|---|---|---|
| Reunión semanal de seguimiento con el equipo | 1 | Control de avance de los Issues `[ACT-XX]` y de los Milestones |
| Informe y actualización del cronograma, el costo y los Issues | 1 | Medidas de la tabla de §4.7 de `06a` (ISO 6.3.7) |
| Revisión del registro de riesgos y de los cambios | 1 | Registro del Paso 5, RSG-09 y RSG-10, y control de cambios (GP 2.6) |
| Coordinación con el docente y el monitor | 1 | Revisión del estado con la alta gerencia (GP 2.10) |

**Por qué 4 horas.** El equipo es de cinco personas y el seguimiento se apoya en herramientas que ya existen (Issues, Project y wiki). Los controles de avance del hito 1.1 tienen actividades propias (75 h), aparte de este esfuerzo continuo. Sumando ambos, la gestión del proyecto es de 211 h, el **4,4 % del esfuerzo total** (4.767 h). Referencias de práctica profesional para proyectos pequeños de software ubican la gestión entre un 5 y un 10 % del esfuerzo ([ProjectManagement.com](https://www.projectmanagement.com/discussion-topic/160796/what-is-the-estimation-of-effort--percentage--you-put-on-a-project-for-project-management-activities-when-you-provide-high-level-estimates-at-project-initiation-); [Gartner Peer Community](https://www.gartner.com/peer-community/post/percentage-overall-project-effort-budget-program-management), que acepta 5 a 10 % o menos cuando no se exige un seguimiento formal). El valor adoptado queda en el extremo bajo del rango, adecuado para un equipo pequeño con herramientas compartidas.

**Por qué no 20 %.** Con 8 horas por semana, las actividades de Jerson más su gestión continua superaban el 100 % de su capacidad, lo que no es realista. Estas referencias son valores de práctica profesional, no fuentes oficiales. Si el equipo adopta otra dedicación, el modelo se recalcula.

### 1.2 Costos no laborales: COP 33.060.000

| Concepto | COP | Semanas | Cálculo |
|---|---|---|---|
| Base de datos en la nube MongoDB (RI-02) | 1.920.000 | S3–S34 | USD 60/mes × 8 meses |
| Hosting de frontend y backend | 2.560.000 | S3–S34 | USD 80/mes × 8 meses |
| Almacenamiento y reproducción de video (RI-03) | 2.400.000 | S9–S34 | USD 100/mes × 6 meses (desde Inc. 2) |
| Correo transaccional (RI-04) | 700.000 | S5–S34 | USD 25/mes × 7 meses |
| Servicio de generación de informes (RI-08) | 800.000 | S17–S34 | USD 50/mes × 4 meses (Inc. 3) |
| Dominio y certificados TLS | 400.000 | S30–S31 | Pago único |
| Auditoría externa del módulo de pagos (RNF-15) | 15.000.000 | S27–S28 | Tarifa del auditor |
| Auditoría experta de accesibilidad WCAG 2.1 AA (RNF-06) | 3.500.000 | S29–S30 | Tarifa del consultor |
| Plataforma de pruebas en dispositivos y navegadores (RNF-07) | 800.000 | S14–S34 | USD 40/mes × 5 meses |
| Herramienta de pruebas de carga (RNF-10) | 480.000 | S29–S30 | USD 60/mes × 2 meses |
| Usuarios piloto y encuestas SUS (RNF-05, RF-33) | 1.500.000 | S9–S29 | Incentivos, 3 sesiones |
| Asesoría de cumplimiento Ley 1581 de 2012 | 3.000.000 | S3–S6 | Consultoría puntual |

### 1.3 Fuera del presupuesto (coherente con el Paso 4 §4.4)
Producción de contenido de los cursos, comisiones de la pasarela (costo operativo de la plataforma), operación posterior al cierre, servicios RI-05 a RI-07 (el Paso 4 §4.3 solo incluye RI-01 a RI-04 y RI-08), liquidación de regalías y facturación electrónica DIAN.

## 2. Reservas

### 2.1 Reserva de contingencia (riesgos identificados): COP 29.300.000
Se deriva del Registro de Riesgos del Paso 5 (RSG-01 a RSG-08) más dos riesgos que el Paso 6 hace evidentes (RSG-09 y RSG-10, ver `Riesgos_RSG-09_RSG-10.md`). Para cada riesgo se calcula su **valor monetario esperado (VME)**: costo si ocurre × probabilidad. La probabilidad cualitativa del Paso 5 se convierte a porcentaje con un **mapeo de 5 niveles** definido por el equipo:

| Nivel | Muy baja | Baja | Media | Alta | Muy alta |
|---|---|---|---|---|---|
| Probabilidad usada | 10 % | 30 % | 50 % | 70 % | 90 % |

Los riesgos del Paso 5 están valorados como «Media» (50 %), salvo que el equipo los reclasifique. El impacto se expresa directamente como **costo si ocurre** (días × personas × tarifa, más costos externos). La reserva de contingencia forma parte de la línea base de costos. El costo de retrabajo usa la tarifa promedio del equipo (40.000 COP/h × 8 h).

| Riesgo | Descripción | Prob. | Impacto | Costo si ocurre | % | Reserva | Supuesto de costo |
|---|---|---|---|---|---|---|---|
| RSG-01 | Fallos de integración entre módulos | Media | Alto | 5.760.000 | 50 % | 2.880.000 | 6 d de retrabajo con 3 integrantes |
| RSG-02 | Procesamiento incorrecto de confirmaciones de pago | Media | Alto | 5.120.000 | 50 % | 2.560.000 | 8 d de corrección y nuevas pruebas con 2 integrantes |
| RSG-03 | Acceso sin autorización | Media | Alto | 3.200.000 | 50 % | 1.600.000 | 5 d de corrección y pruebas de roles |
| RSG-04 | Cambios no evaluados que amplían el trabajo | Media | Alto | 7.680.000 | 50 % | 3.840.000 | 8 d de trabajo adicional con 3 integrantes |
| RSG-05 | Ausencia temporal de un integrante | Media | Medio | 2.240.000 | 50 % | 1.120.000 | 7 d de trabajo no cubierto, 1 persona-equivalente |
| RSG-06 | Interrupción de servicios externos | Media | Alto | 2.560.000 | 50 % | 1.280.000 | 4 d de recuperación y repetición de pruebas |
| RSG-07 | Contenidos incompletos para los 5 cursos | Media | Alto | 3.840.000 | 50 % | 1.920.000 | 6 d de recarga y verificación de contenidos |
| RSG-08 | Subestimación del esfuerzo | Media | Alto | 9.600.000 | 50 % | 4.800.000 | 10 d de pruebas y correcciones adicionales |
| RSG-09 (nuevo) | Hallazgos críticos o altos en la auditoría externa | Media | Alto | 14.120.000 | 50 % | 7.060.000 | 8 d de corrección y nueva ronda de auditoría (50 % de la tarifa) |
| RSG-10 (nuevo) | Proveedor de pasarela por definir o cambiado | Media | Alto | 4.480.000 | 50 % | 2.240.000 | 7 d de nueva integración y sandbox con 2 integrantes |
| **Total** | | | | | | **29.300.000** | |

El Paso 5 valoró casi todos los riesgos como «Media / Alto», por lo que la reserva varía por el costo si ocurre y no por la probabilidad. Se conserva la valoración del Paso 5. Si el equipo la diferencia más adelante (por ejemplo, RSG-02 y RSG-07 en «Alta», 70 %), deja un comentario con el motivo en cada issue y la hoja recalcula la reserva con el mapeo de 5 niveles.

### 2.2 Reserva de gestión (riesgos no identificados): COP 29.760.800 (10 % de la línea base)
Se usa el extremo alto del rango habitual (5 % a 10 %). Razones: (a) la probabilidad de cerrar en 26 semanas es de < 1 %; (b) el proveedor de la pasarela aún no está definido (RI-01); (c) cambios no evaluados (RSG-04) que no entren en la contingencia.

**Quién autoriza.** La contingencia la usa el líder del proyecto cuando se materializa un riesgo del registro, y debe dejar un comentario en su issue. La reserva de gestión **no forma parte de la línea base** y solo la libera el patrocinador (docente y monitor, que representan la alta gerencia), con una solicitud de cambio documentada (GP 2.6 y 2.10). Cierra OBJ-08 del Paso 4: «desviaciones dentro de las reservas».

## 3. Consolidación

| Concepto | COP |
|---|---|
| Costos estimados (laborales + no laborales) | 268.308.000 |
| Reserva de contingencia | 29.300.000 |
| **Línea base de costos** | **297.608.000** |
| Reserva de gestión (10 %) | 29.760.800 |
| **Presupuesto total** | **327.368.800** |

## 4. Curva S

![Curva S](curva_s.png)

*(Arrastre `curva_s.png` al editor de la wiki.)*

| Semana | Costo semanal (línea base) | Acumulado | % acumulado |
|---|---|---|---|
| 1 | 5.501.646 | 5.501.646 | 1.8 % |
| 2 | 7.453.843 | 12.955.489 | 4.4 % |
| 3 | 7.967.774 | 20.923.263 | 7.0 % |
| 4 | 9.387.554 | 30.310.817 | 10.2 % |
| 5 | 7.342.923 | 37.653.740 | 12.7 % |
| 6 | 10.064.167 | 47.717.907 | 16.0 % |
| 7 | 9.232.265 | 56.950.172 | 19.1 % |
| 8 | 8.605.196 | 65.555.368 | 22.0 % |
| 9 | 9.007.174 | 74.562.542 | 25.1 % |
| 10 | 7.446.895 | 82.009.437 | 27.6 % |
| 11 | 9.857.563 | 91.867.000 | 30.9 % |
| 12 | 9.857.563 | 101.724.563 | 34.2 % |
| 13 | 9.850.168 | 111.574.732 | 37.5 % |
| 14 | 8.701.879 | 120.276.611 | 40.4 % |
| 15 | 9.456.137 | 129.732.748 | 43.6 % |
| 16 | 4.353.804 | 134.086.552 | 45.1 % |
| 17 | 8.041.287 | 142.127.839 | 47.8 % |
| 18 | 9.505.435 | 151.633.274 | 51.0 % |
| 19 | 9.505.435 | 161.138.710 | 54.1 % |
| 20 | 9.505.435 | 170.644.145 | 57.3 % |
| 21 | 9.505.435 | 180.149.580 | 60.5 % |
| 22 | 9.505.435 | 189.655.015 | 63.7 % |
| 23 | 9.505.435 | 199.160.450 | 66.9 % |
| 24 | 9.505.435 | 208.665.885 | 70.1 % |
| 25 | 8.470.179 | 217.136.064 | 73.0 % |
| 26 | 7.730.711 | 224.866.775 | 75.6 % |
| 27 | 17.439.933 | 242.306.707 | 81.4 % |
| 28 | 17.809.667 | 260.116.375 | 87.4 % |
| 29 | 10.751.440 | 270.867.814 | 91.0 % |
| 30 | 10.509.528 | 281.377.342 | 94.5 % |
| 31 | 6.320.438 | 287.697.780 | 96.7 % |
| 32 | 4.486.556 | 292.184.337 | 98.2 % |
| 33 | 4.102.033 | 296.286.369 | 99.6 % |
| 34 | 1.321.631 | 297.608.000 | 100.0 % |

**Interpretación.**
- La curva es **casi lineal con una S suave**, y no una S pronunciada. La razón es real: el equipo es de tamaño fijo (5 personas, 40 h/semana) y gasta a un ritmo parecido todas las semanas. Las semanas 1 a 5 (requisitos y diseño) acumulan 13 % de la línea base, frente a 15 % que daría una recta.
- El gasto sube de pendiente en las semanas 27 a 30, que acumulan 19 % de la línea base: coinciden la integración y pruebas de compras y pagos, la auditoría externa (COP 15.000.000), la verificación final de RNF y la herramienta de carga.
- La cola se aplana: las semanas 32 a 34 (transición, operación y cierre) acumulan 3 %.
- Entre las semanas 9 y 29 (incrementos 2 y 3) se gasta 69 %.
- Si la ruta crítica se desplaza (por ejemplo, dos semanas por la pasarela), la curva se corre a la derecha. El costo laboral se alarga por los servicios en la nube y la gestión continua, y se consume parte de la contingencia. El presupuesto total sigue siendo la referencia para la reserva de gestión.

## 5. Consistencia
- Las horas de construcción coinciden con `06a`: 3.289 h.
- El costo laboral sale de las mismas actividades y semanas que el Gantt.
- La auditoría (RNF-15) y la prueba en sandbox (1.3.4) están en el cronograma y en el presupuesto.

## 6. Fuentes de los supuestos

Ninguna es una cotización ni un dato oficial de la consultora. Son referencias públicas para sustentar cada valor.

| Supuesto | Valor adoptado | Referencia | Lectura |
|---|---|---|---|
| Tarifa por hora | 40.000 COP/h, nivel junior | [Andre Design Marketing](https://andredesignmarketing.com/cuanto-cobra-un-desarrollador-web/): junior 30.000 a 50.000 COP/h; [El Sasto](https://elsasto.com/blog/tarifas-desarrollo-web-colombia-2026) coincide | Centro del rango junior |
| Dedicación semanal | 40 h/semana | [Actualícese](https://actualicese.com/jornada-laboral-semanal-2026-en-colombia/): la Ley 2101 de 2021 fija un máximo de 42 h/semana desde julio de 2026 | Por debajo del máximo legal |
| Factor de utilización | 80 % | Fuentes de utilización en equipos de software: 70 a 80 % ([Asana](https://asana.com/resources/utilization-rate); [SPI Research 2026](https://www.theslidefactory.com/post/agency-utilization-rate): 66 % de promedio y 75 % en las firmas de mejor desempeño) | Extremo alto del rango publicado |
| Productividad | 7,9 h/FP y 14,8 h/punto | [ISBSG, 2023](https://isbsg.org/wp-content/uploads/2023/11/Short-Paper-2023-10-How-to-use-ISBSG-data-for-Software-Project-Estimation.pdf): mediana 7,9 h/FP | Mediana publicada (ver `06a` §5) |
| Reserva de gestión | 10 % | [Contingency vs. management reserve](https://pmstudycircle.com/contingency-reserve-vs-management-reserve/) y fuentes afines: 5 a 10 % como convención | Extremo alto del rango habitual |
| Servicios en la nube | USD 315 al mes en total (MongoDB 60, hosting 80, video 100 desde el Inc. 2, correo 25, informes 50) | [Dotsquares](https://www.dotsquares.com/press-and-events/tech/cost-of-hosting-a-web-app-on-aws): una tienda pequeña cuesta USD 50 a 500 al mes en AWS | Dentro del rango; falta cotizar |
| Auditoría externa de pagos | COP 15.000.000 | [TI Rescue](https://tirescue.com/precio-de-un-pentest-en-colombia/): COP 5 a 7 M por una aplicación web estándar y 5 a 15 M para empresas medianas; [Rootbash](https://rootbash.co/): desde 3 M | Tope del rango publicado, por el alcance del módulo de pagos y el retest; falta cotización |
