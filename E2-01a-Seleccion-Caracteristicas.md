# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | No | La correspondencia entre las funciones de TechEdu y las necesidades se contempla mediante los criterios de aceptación de los requisitos funcionales y las pruebas previstas por incremento. Para este ejercicio de medición se priorizan los compromisos de desempeño, facilidad de uso, disponibilidad y protección de la información. Esta decisión no elimina la verificación funcional prevista en el plan. | No aplica |
| Eficiencia de desempeño | Sí | Los estudiantes necesitan consultar cursos, acceder a contenidos y realizar actividades sin esperas que dificulten su aprendizaje. RNF-01 y RNF-02 establecen tiempos de carga y respuesta, y RNF-10 exige conservarlos ante una carga mayor. Se selecciona para definir medidas y condiciones con las que se evaluaría el cumplimiento de estos compromisos. | [CAR-01] Eficiencia de desempeño — pendiente de enlace |
| Compatibilidad | No | La interacción con la pasarela de pagos está definida en RI-01 y se contempla en las pruebas de integración previstas. No se seleccionan medidas adicionales de interoperabilidad o coexistencia para este ejercicio. RNF-07, aunque se denominó «Compatibilidad», se relaciona con la adaptabilidad de portabilidad al exigir funcionamiento en distintos navegadores y entornos. | No aplica |
| Usabilidad | Sí | TechEdu debe facilitar que estudiantes y educadores comprendan la interfaz y realicen sus tareas. RNF-05 establece una puntuación SUS mínima de 68 y RNF-06 exige accesibilidad conforme a WCAG 2.1 nivel AA. Se selecciona para planificar medidas sobre la facilidad de uso y la accesibilidad de los flujos definidos. | [CAR-02] Usabilidad — pendiente de enlace |
| Fiabilidad | Sí | El acceso a contenidos, evaluaciones y consultas de progreso requiere continuidad del servicio. RNF-03 exige una disponibilidad mínima del 99,5 % y RNF-04 limita la inactividad no programada mensual. Se selecciona para definir cómo se evaluaría la disponibilidad de la plataforma frente a estos compromisos. | [CAR-03] Fiabilidad — pendiente de enlace |
| Seguridad | Sí | TechEdu administra cuentas, información personal y operaciones de compra. RNF-08 y RNF-09 exigen autenticación y cifrado, mientras que RNF-12 a RNF-15 establecen condiciones de protección para los pagos. Se selecciona para planificar medidas sobre la protección del acceso y de los datos sensibles. | [CAR-04] Seguridad — pendiente de enlace |
| Mantenibilidad | No | RNF-11 establece una arquitectura modular y criterios para comprobar los efectos de un cambio. Su verificación permanece contemplada en las revisiones de arquitectura y pruebas previstas. Para este ejercicio se priorizan las cuatro características seleccionadas, vinculadas directamente con las condiciones de uso de la beta. | No aplica |
| Portabilidad | No | El funcionamiento en diferentes navegadores y dispositivos, definido en RNF-07, se relaciona con la adaptabilidad del producto. Su comprobación permanece prevista mediante la matriz de pruebas de entornos. No se seleccionan medidas adicionales de portabilidad dentro del alcance de este ejercicio de medición. | No aplica |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
