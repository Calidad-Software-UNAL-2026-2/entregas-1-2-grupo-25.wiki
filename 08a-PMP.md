# TechEdu: Plan de Gestión del Proyecto (PMP)

## Portada

| Campo | Valor |
| ----- | ----- |
| Proyecto | TechEdu: plataforma de cursos técnicos en línea, versión beta |
| Documento | Plan de Gestión del Proyecto (PMP) |
| Versión | 2.0 |
| Organización emisora | Consultora Grupo 25, Calidad de Software, UNAL 2026-2 |
| Normas de referencia | ISO/IEC/IEEE 16326:2009, cláusula 5 y figura 1 (estructura del plan); ISO/IEC 25010:2011, ISO/IEC 25023:2016 e ISO/IEC 25022:2016 (plan de calidad de la Entrega 2) |
| Documento asociado | Contrato de desarrollo de software ([[08b-Contrato]]) |

## Firmas

Cada parte firma con su nombre y la fecha cuando aprueba el plan. Una firma vacía significa que esa aprobación todavía no ocurrió; ninguna se da por hecha. El docente y el monitor reciben el plan en cada entrega y no lo firman.

| Rol | Nombre | Qué hace con el plan | Firma y fecha |
| --- | ------ | -------------------- | ------------- |
| Equipo de la consultora | Consultora Grupo 25 | Elabora el plan a partir de los Pasos 1 a 7 y del plan de calidad de la Entrega 2 | |
| Director del proyecto | Jerson Pemberthy Castaño | Mantiene el plan durante la ejecución (sección 1.2) | |
| Representante del cliente (TechEdu) | El que designe el cliente al firmar el contrato | Aprueba el plan como Anexo 3 del contrato | |

## Historial de cambios

| Versión | Fecha | Secciones que cambiaron | Por qué |
| ------- | ----- | ----------------------- | ------- |
| 1.0 | 2026-12-13 | Versión inicial | Entrega 1. Reúne los Pasos 1 a 7 en la estructura de la ISO/IEC/IEEE 16326:2009, con un plazo de 36 semanas y un contrato de costo más honorario fijo. El equipo la revisó y la validó el 13 de diciembre de 2026 |
| 2.0 | 2026-12-14 | Portada, prefacio, 2, 3, 4.2, 4.4, 6.1, 6.5, 8.1, 8.6, 8.7, 8.8, 8.9 y anexo B | Entrega 2. Se incorpora el plan de calidad: las medidas de calidad de producto y de calidad en uso, los KPI de los tres procesos críticos, el ciclo PDCA y las prácticas de mejora continua. La sección 4.2 deja de ser una brecha, la 8.7 describe el procedimiento de medición del retrabajo que pidió el PDCA, y las pruebas de pagos y la revisión cruzada adoptan lo que el PDCA estandarizó |

## Prefacio

**Qué es este documento.** Es el plan con el que la consultora del Grupo 25 propone ejecutar el proyecto TechEdu. El contexto es una licitación simulada: el modelo verbal de TechEdu hace de solicitud del cliente, y este plan, junto con el contrato ([[08b-Contrato]]), forma la oferta de la consultora. Ningún dato de este plan está aprobado por el cliente: todo es propuesta hasta la firma del contrato.

**Qué hicimos, cómo y qué obtuvimos.** En los Pasos 1 a 7 el equipo especificó los requisitos, seleccionó y adaptó los procesos de la ISO/IEC/IEEE 12207:2017, definió el alcance, la EDT y el ciclo de vida, identificó los riesgos, estimó esfuerzo, cronograma y presupuesto y caracterizó tres procesos críticos. Este plan reúne esos resultados en la estructura de la ISO/IEC/IEEE 16326:2009 y los vuelve a calcular donde no cuadraban (anexo A). El resultado principal es una oferta de **36 semanas** con contrato de **costo más honorario fijo**: el cliente reembolsa los costos reales soportados hasta un límite y paga a la consultora un honorario fijo de COP 29.760.800 por hitos verificables.

**A quién va dirigido.** Al **cliente** (TechEdu), que necesita saber qué recibe, cuánto puede costar y cómo acepta; al **equipo de la consultora**, que lo usa como guía de trabajo; y al **docente y el monitor**, que hacen de alta gerencia de la consultora.

**Versión 2.0.** En la Entrega 2 el equipo construyó un plan de calidad: seleccionó características de calidad de producto (ISO/IEC 25010:2011) con sus medidas (ISO/IEC 25023:2016), definió escenarios y medidas de calidad en uso (ISO/IEC 25022:2016), diseñó tres KPI por cada proceso crítico, simuló un ciclo PDCA y eligió tres prácticas de mejora continua. Esta versión los incorpora al plan: la mejora de procesos queda en la sección 4.2 y la medición, en la 8.7. El resto del plan de la versión 1.0 no cambia.

**Cómo leerlo.** Las secciones 1 a 9 siguen la figura 1 de la ISO/IEC/IEEE 16326:2009. Cada sección explica cuatro cosas: cómo se adaptó la norma al proyecto, con qué método se obtuvo el contenido, qué resultado hay y qué implica para el resto del plan, con enlaces al detalle en la wiki. Cada elemento lleva uno de los estados definidos en la sección 3: _resultado de la planificación_, _planificado para ejecución_, _pendiente de decisión_, _simulado_, _no documentado_ o _no aplica_. El anexo B reúne las decisiones que este plan tomó sobre los Pasos 1 a 7 y las brechas que el proyecto todavía no cubre.

### Contenido

- Portada, firmas, historial de cambios y prefacio
- 1 Visión general del proyecto: 1.1 Resumen (1.1.1 Propósito, alcance y objetivos; 1.1.2 Supuestos y restricciones; 1.1.3 Entregables; 1.1.4 Resumen de cronograma y presupuesto); 1.2 Evolución del plan
- 2 Referencias
- 3 Definiciones y estados
- 4 Contexto del proyecto: 4.1 Modelo de procesos; 4.2 Plan de mejora de procesos; 4.3 Plan de infraestructura; 4.4 Métodos, herramientas y técnicas; 4.5 Plan de aceptación del producto; 4.6 Organización del proyecto
- 5 Planificación del proyecto: 5.1 Inicio (estimación, personal, adquisición de recursos, capacitación); 5.2 Planes de trabajo (actividades, cronograma, recursos, presupuesto, adquisiciones)
- 6 Evaluación y control: 6.1 Requisitos; 6.2 Control de cambios de alcance; 6.3 Cronograma; 6.4 Presupuesto; 6.5 Aseguramiento de la calidad; 6.6 Subcontratistas; 6.7 Cierre
- 7 Entrega del producto
- 8 Planes de procesos de soporte: 8.1 Supervisión y entorno de trabajo; 8.2 Decisiones; 8.3 Riesgos; 8.4 Configuración; 8.5 Información; 8.6 Aseguramiento de la calidad; 8.7 Medición; 8.8 Revisiones y auditorías; 8.9 Verificación y validación
- 9 Planes adicionales
- Anexo A: conciliación de esfuerzo y costo, y tabla por actividad
- Anexo B: decisiones de este plan y brechas declaradas

### Lista de figuras

| Figura | Título | Sección |
| ------ | ------ | ------- |
| 1 | Modelo de ciclo de vida iterativo-incremental | 4.1 |
| 2 | EDT del proyecto TechEdu | 5.2.1 |

### Lista de tablas

| Tabla | Título | Sección |
| ----- | ------ | ------- |
| 1 | Objetivos y cómo se comprueban | 1.1.1 |
| 2 | Tres plazos que no se deben confundir | 1.1.1 |
| 3 | Restricciones | 1.1.2 |
| 4 | Entregables al cliente | 1.1.3 |
| 5 | Calendario de eventos del proyecto | 1.1.4 |
| 6 | Resumen económico del contrato de costo más honorario fijo | 1.1.4 |
| 7 | Comparación de tipos de contrato | 1.1.4 |
| 8 | Referencias | 2 |
| 9 | Definiciones | 3 |
| 10 | Estados de los elementos del plan | 3 |
| 11 | Elementos del modelo de procesos | 4.1 |
| 12 | Procesos del mapa y prácticas que no son procesos seleccionados | 4.1 |
| 13 | Infraestructura | 4.3 |
| 14 | Métodos y herramientas, previstos o comprobados | 4.4 |
| 15 | Condiciones de aceptación final | 4.5 |
| 16 | Medición de disponibilidad | 4.5 |
| 17 | Interfaces externas | 4.6.1 |
| 18 | Roles y responsabilidades | 4.6.3 |
| 19 | Cifras de esfuerzo del Paso 6 | 5.1.1 |
| 20 | Carga y costo por integrante | 5.1.2 |
| 21 | Recursos que se adquieren | 5.1.3 |
| 22 | Presupuesto bajo costo más honorario fijo | 5.2.4 |
| 23 | Escenarios de costo final | 5.2.4 |
| 24 | Flujo de caja y exposición de la consultora | 5.2.4 |
| 25 | Cuotas del honorario | 5.2.4 |
| 26 | Umbrales de control por valor ganado | 6.4 |
| 27 | Registros de seguimiento | 8.1 |
| 28 | Categorías de decisiones | 8.2 |
| 29 | Registro de riesgos | 8.3 |
| 30 | Comunicaciones | 8.5.2 |
| 31 | Medidas de gestión del proyecto | 8.7 |
| 32 | Revisiones y auditorías | 8.8 |
| 33 | KPI de los procesos críticos | 4.2 |
| 34 | Prácticas de mejora continua | 4.2 |
| 35 | Cambios que el ciclo PDCA estandarizó | 4.2 |
| 36 | Medidas de calidad de producto | 8.7 |
| 37 | Medidas de calidad en uso | 8.7 |
| 33 a 37 | Las tablas que agregó la versión 2.0 se numeraron al final para no cambiar la numeración de la versión 1.0 | — |
| A.1 a A.3 | Conciliación de esfuerzo, costo por paquete y tabla por actividad | Anexo A |
| B.1 y B.2 | Decisiones de este plan y brechas declaradas | Anexo B |

---

## 1. Visión general del proyecto

**Adaptación.** La norma pide un resumen que permita entender el proyecto sin leer el resto. Aquí se resume el propósito, el alcance, los objetivos, los supuestos, los entregables, el calendario y la economía del contrato. **Método.** Se tomaron los Pasos 1, 2 y 4 (necesidades, requisitos y alcance) y los Pasos 6 y 7 (estimación y procesos), y se recalcularon las cifras del Paso 6 que no cuadraban. **Resultado.** Las tablas 1 a 7. **Implicaciones.** El plazo y la economía de esta sección son los mismos del contrato; si cambian aquí, cambian allá.

### 1.1 Resumen del proyecto

#### 1.1.1 Propósito, alcance y objetivos

**Propósito.** TechEdu busca reducir la brecha entre la formación tradicional y las competencias técnicas que pide el mercado laboral, con cursos en línea flexibles que mejoren la empleabilidad (necesidades de negocio N-1 a N-3). El proyecto construye la plataforma y la sostiene con una oferta mixta de cursos gratuitos y de pago (N-6).

**Alcance.** El producto es la **versión beta** de la plataforma web con al menos cinco cursos publicados. Comprende los ocho módulos funcionales (MOD-01 Registro y acceso a MOD-08 Compras y pagos), los requisitos de calidad transversales (MOD-00), las integraciones RI-01 a RI-05 y RI-08, el aseguramiento de calidad con auditoría externa del módulo de pagos, el despliegue, una **operación asistida de ocho días hábiles** (ACT-40), la documentación de usuario y técnica y una **garantía de noventa días** sobre el software aceptado. El detalle de lo que entra y lo que no entra está en [[04b-Declaracion-Alcance]], secciones 4.3 y 4.4.

**Tabla 1. Objetivos y cómo se comprueban**

| ID | Objetivo | Cómo se comprueba | Estado |
| -- | -------- | ----------------- | ------ |
| OBJ-01 | Beta en producción en el plazo ofertado | Beta en producción a más tardar en la semana 34 y acta de cierre presentada a más tardar en la semana 36, con al menos 5 cursos publicados (tabla 2) | Planificado para ejecución |
| OBJ-02 | Finalización de cursos (N-4) | Tasa de finalización de al menos 70 % entre los inscritos. Es un indicador de negocio que mide el cliente durante la beta con los informes de RF-20, o con los registros de progreso de RF-16 si RF-20 se difiere (sección 6.3); no es condición del contrato | Planificado para ejecución (lo mide el cliente) |
| OBJ-03 | Experiencia usable y accesible | SUS de al menos 68 (RNF-05) y conformidad con WCAG 2.1 nivel AA (RNF-06) | Planificado para ejecución |
| OBJ-04 | Operación confiable y rápida | Respuesta de máximo 2 s y carga de páginas principales menor a 3 s (RNF-01, RNF-02); disponibilidad de al menos 99,5 % e inactividad no programada menor a 0,5 % en la ventana mensual de la sección 4.5 (RNF-03, RNF-04) | Planificado para ejecución |
| OBJ-05 | Información y pagos protegidos | 2FA, cifrado, ningún dato de tarjeta en TechEdu y cero hallazgos críticos o altos en el informe final de la auditoría externa (RNF-08, RNF-09, RNF-12 a RNF-15) | Planificado para ejecución |
| OBJ-06 | Oferta mixta operando | Flujo completo de compra, inscripción, recibo, reembolso y registro de regalías | Planificado para ejecución |
| OBJ-07 | Satisfacción medida (N-5) | Encuesta aplicada en la plataforma (RF-33) y resultados consolidados al cierre | Planificado para ejecución |
| OBJ-08 | Plan cumplido | Índices de desempeño de costo y de cronograma dentro de los umbrales de la tabla 26, y costo final dentro del límite de costos reconocibles (sección 5.2.4) | Planificado para ejecución |

**Por qué 36 semanas y no seis meses.** El modelo verbal pide la beta en seis meses (26 semanas). La estimación del Paso 6 muestra que no cabe: el esfuerzo requerido es de 4.767 h y la capacidad del equipo en 26 semanas es de 4.160 h (115 %); la cadena de incrementos es secuencial, así que agregar personas no acorta la ruta crítica; y el recorte de la política del Paso 4 (RF-28, RF-30 y RF-20) solo baja a 31,1 semanas; ni quitando además el certificado (RF-17) se baja de 29,2 ([[06a-Intro-Estimacion]], secciones 5 a 7). La red nivelada da una duración esperada de 166,1 días hábiles (33,2 semanas) con una desviación estándar de 7,73 días en la cadena crítica. Con la aproximación normal de PERT, la probabilidad de presentar el acta de cierre dentro de 26 semanas es prácticamente nula; dentro de 34 semanas, del 69 %; y dentro de 36 semanas, del 96 %. La beta en producción tiene una probabilidad del 96 % de estar lista en la semana 34. Por eso la oferta propone 36 semanas.

**Advertencia sobre esas probabilidades.** Dependen del factor de 6,8 horas productivas por día de la hoja del Paso 6, cuya nota explicativa tiene un error aritmético: 8 × 0,80 da 6,4 (sección 5.1.1). Con 6,4 h/día, la duración esperada sube a 173,0 días (34,6 semanas), la desviación a 8,16 días, y la probabilidad de presentar el acta de cierre en 36 semanas baja al 80 % (36 % en 34 semanas). Además, los porcentajes salen de una sola cadena crítica y no consideran cadenas paralelas casi críticas, así que son optimistas. Las 36 semanas siguen siendo la mejor opción con los datos que hay. Este plan mantiene la línea base del Paso 6 sin recalcularla y trata el 80 % como escenario de sensibilidad. En ese escenario, el margen casi se agota y el costo adicional cabe en la bolsa; si el plazo se supera sin incumplimiento de la consultora, aplica la regla de riesgos materializados del contrato (anexo B, decisión B1).

**Tabla 2. Tres plazos que no se deben confundir**

| Plazo | Valor | Origen | Estado |
| ----- | ----- | ------ | ------ |
| Solicitud original del cliente | Seis meses (26 semanas) | Modelo verbal; OBJ-01 de [[04b-Declaracion-Alcance]], sección 4.1 | Resultado de la planificación (registrado en el Paso 4) |
| Contrapropuesta del Paso 6 | 36 semanas para «el plazo de la beta», calculado sobre el fin del proyecto (incluye la operación asistida y el cierre) | [[06a-Intro-Estimacion]], secciones 6 y 7 | Resultado de la planificación |
| Plazo adoptado para la oferta simulada | 36 semanas, separadas en dos límites: beta en producción prevista en la semana 32 con límite en la semana 34, y acta de cierre presentada a más tardar en la semana 36 | Este plan y la cláusula 6 del contrato | Resultado de la planificación. Es la oferta: el cliente no lo ha aprobado y lo aprueba con la firma del contrato |

**Relación con otros proyectos.** TechEdu no se integra con otros proyectos del cliente. Usa servicios de terceros: pasarela de pagos (RI-01), base de datos en la nube (RI-02), contenido multimedia (RI-03), correo transaccional (RI-04), proveedor de identidad (RI-05) y generación de informes (RI-08), descritos en [[02e-Requisitos-Interfaz]]. La validación externa de certificados (RI-06) está excluida: la beta emite el certificado dentro de la plataforma (RF-17). La API para empresas (RI-07) queda como evolución futura.

**Versión de los requisitos que forma parte de la oferta.** Los requisitos son los issues RF-01 a RF-33 y RNF-01 a RNF-15, agrupados bajo los módulos MOD-00 a MOD-08 en la vista **Registro de Requisitos** del Project, junto con las páginas [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]] y [[02e-Requisitos-Interfaz]]. Al firmar el contrato, la consultora etiqueta esa versión en el repositorio y la archiva en PDF como Anexo 1. La etiqueta se llamará `anexo1-requisitos-v1.0`. En ACT-01 (semanas 1 y 2) los requisitos se refinan con el cliente, y la línea base de requisitos que él aprueba al terminar esa actividad reemplaza al Anexo 1 mediante un acta firmada (sección 6.1).

#### 1.1.2 Supuestos y restricciones

**Tabla 3. Restricciones**

| Factor | Restricción |
| ------ | ----------- |
| Cronograma | 36 semanas hasta la presentación del acta de cierre (tabla 2). Cada semana tiene cinco días hábiles; los festivos no cuentan |
| Recursos | Equipo de cinco integrantes de nivel junior, 40 h pagadas por semana, con un factor de utilización del 80 % ([[06a-Intro-Estimacion]], sección 4.1) |
| Presupuesto | Contrato de costo más honorario fijo: costos reconocibles con un límite de COP 297.608.000 y honorario fijo de COP 29.760.800, más IVA según la ley (sección 5.2.4) |
| Tecnología | React, Node.js y MongoDB en la nube, fijados por el modelo verbal; arquitectura modular (RNF-10, RNF-11) |
| Interfaces | Pasarela de pagos externa (RI-01) que captura los datos de tarjeta; servicios externos de multimedia, correo, identidad e informes |
| Entorno del usuario | Web responsiva en las dos últimas versiones de Chrome, Firefox, Edge y Safari, en escritorio y móvil (RNF-07) |
| Integridad y seguridad | 2FA en acceso y compra, TLS 1.2 o superior, cifrado en reposo y auditoría externa de pagos (RNF-08, RNF-09, RNF-12 a RNF-15) |
| Reutilización | El cliente no aporta software para incorporar; solo se usan bibliotecas de terceros y de código abierto, con sus licencias (cláusula 9 del contrato) |
| Normativa | WCAG 2.1 nivel AA; Ley 1581 de 2012 sobre datos personales |

**Supuestos.** Si alguno falla, se trata como riesgo (sección 8.3):

1. El cliente y sus educadores producen el contenido de los cursos y lo entregan de forma progresiva entre las semanas 9 y 13, con al menos un curso completo por semana; la consultora revisa los materiales en las semanas 14 a 17 (ACT-18), informa lo que falte y hace la carga inicial en la transición (RSG-07).
2. El cliente designa un representante con autoridad para aprobar y un grupo de usuarios piloto para las revisiones de cada incremento y la validación final.
3. La pasarela elegida ofrece un entorno de pruebas (*sandbox*) a más tardar en la semana 4, cuando empieza su prueba (ACT-05), y el cliente abre la cuenta comercial a más tardar en la semana 28. Si la abre después por causa propia, la aceptación final procede igual y la prueba controlada de pagos reales se hace durante la garantía (sección 4.5). El cliente aprueba por escrito la pasarela que recomiende la consultora en ACT-04, en dos días hábiles (tabla 28).
4. Los servicios de alojamiento y base de datos en la nube ofrecen la disponibilidad que exige RNF-03 (RSG-06).
5. El proveedor de identidad (RI-05) se usa en una modalidad sin costo, porque [[06b-Presupuesto-Curva-S]] no lo presupuesta.
6. El nivel AA de WCAG y la matriz de navegadores los fija la consultora, porque la solicitud del cliente no los precisa.
7. La tarifa de 40.000 COP/h de [[06b-Presupuesto-Curva-S]] se adopta como **tarifa horaria reconocible todo incluido**: una tarifa fija que cubre todo el costo de un integrante (salario, prestaciones, seguridad social, equipos y gastos generales) y no incluye utilidad. La utilidad de la consultora es el honorario fijo. El Paso 6 la llamaba «tarifa de cobro» porque la tomó de rangos de cobro de desarrolladores junior; con un contrato de costo más honorario, la misma cifra pasa a ser costo. A 40 h por semana equivale a unos COP 6,9 millones por integrante al mes (decisión B5).

**Exclusiones.** Según [[04b-Declaracion-Alcance]], sección 4.4, quedan fuera las aplicaciones móviles nativas, la producción del contenido de los cursos, la liquidación y el desembolso de regalías, la conversión de divisas, las clases en vivo, el portal, la bolsa de empleo o la API para empresas (RI-07), la integración con un servicio externo de certificados (RI-06), la integración con sistemas académicos, la facturación electrónica, la migración de datos, la operación y el mantenimiento después del cierre (salvo la garantía) y las funciones de inteligencia artificial. Este plan agrega dos exclusiones: las comisiones de la pasarela, que [[06b-Presupuesto-Curva-S]], sección 1.3, deja fuera del presupuesto, y la capacitación formal (cursos o talleres) de los usuarios del cliente. Lo que sí se entrega son los manuales y una sesión guiada con los administradores y educadores del cliente durante la operación asistida (sección 7).

#### 1.1.3 Entregables del proyecto

**Tabla 4. Entregables al cliente.** Se entregan en el repositorio del proyecto y, en el caso del producto, en el entorno de producción en la nube. No hay medios físicos. Las semanas son las del cronograma nivelado del Paso 6, contadas desde la firma.

| Hito | Entregable | Paquete de la EDT y actividades | Semana prevista | Evidencia de cumplimiento |
| ---- | ---------- | ------------------------------- | --------------- | ------------------------- |
| H0 | Plan de gestión (este documento) y contrato | 1.1 | Firma | Contrato firmado y acta de inicio |
| H1 | Línea base de requisitos, arquitectura, modelo de datos, prototipo, diseño de integraciones, entornos y plan de pruebas | 1.1, 1.2, 1.3 y 1.7 (ACT-01 a ACT-09) | 5 | Acta de aprobación de la línea base; informe de la prueba de la pasarela en *sandbox* |
| H2 | Incremento 1: acceso y catálogo | 1.4 (ACT-10 a ACT-15) | 9 | Informe de pruebas y acta de aceptación parcial |
| H3 | Incremento 2: experiencia de aprendizaje | 1.5 (ACT-16 y ACT-19 a ACT-23) | 16 | Informe de pruebas y acta de aceptación parcial |
| H4 | Incremento 3: certificación, administración y pagos, con el primer informe de la auditoría externa | 1.6 y 1.7 (ACT-25 a ACT-33) | 29 | Informe de pruebas, acta de aceptación parcial e informe de auditoría entregado, aunque tenga hallazgos |
| H5 | Beta en producción con 5 cursos, manuales de usuario y técnico, código fuente y accesos | 1.1, 1.7 y 1.8 (ACT-34 a ACT-39) | 32 (puesta en producción) y 34 (acta de aceptación final) | Informe final de auditoría sin hallazgos críticos o altos antes de la puesta en producción, y acta de aceptación final |
| Cierre | Operación asistida de ocho días hábiles, transferencia de los servicios en la nube y acta de cierre | 1.8 y 1.1 (ACT-40 y ACT-41) | 34 | Informe de la operación asistida y acta de cierre |

El informe de auditoría de H4 puede tener hallazgos; lo que no puede tenerlos es el informe final que habilita la puesta en producción (sección 4.5). La recepción del contenido de los cursos (ACT-18) corre en paralelo entre las semanas 9 y 13.

**Entregables internos.** Pasan de una etapa a la siguiente: la línea base de requisitos (entrada del diseño), la arquitectura (entrada de cada incremento), los informes de verificación de cada incremento (entrada de la revisión con el cliente), las lecciones aprendidas de cada revisión (entrada del diseño del incremento siguiente; en el Incremento 1, la revisión ACT-15 corre en paralelo con el diseño del Incremento 2, ACT-16, y sus ajustes se incorporan durante ese incremento), los informes de los controles de avance (ACT-09, ACT-17, ACT-24 y ACT-35) y los informes de costos de cada periodo de facturación (sección 6.4).

#### 1.1.4 Resumen de cronograma y presupuesto

**Tabla 5. Calendario de eventos del proyecto.** La semana prevista sale del cronograma nivelado; el límite es el plazo contractual. Una semana son cinco días hábiles y los festivos no cuentan: el acta de inicio, firmada con el contrato, convierte las semanas en fechas, así que los festivos corren las fechas y no consumen el margen. Las fechas reales las fija el acta de inicio. El contrato se firma en Medellín en diciembre de 2026, y la columna de fecha es **de referencia**: supone que el acta de inicio fija el comienzo el lunes 1 de febrero de 2027, después de las vacaciones de fin de año, y descuenta los 11 festivos de Colombia que caen entre semana en ese periodo, incluido el de la Virgen de Chiquinquirá que creó la Ley 2578 de 2026 ([Ministerio del Interior](https://www.mininterior.gov.co/noticias/gobierno-sanciona-ley-que-convierte-el-9-de-julio-en-nuevo-festivo-nacional/)), que en 2027 se celebra el lunes 12 de julio. Con esa fecha, las 36 semanas del plazo van del 1 de febrero al 25 de octubre de 2027. Las fechas son el último día hábil de la semana indicada.

| Evento | Semana prevista | Fecha ilustrativa | Límite | Quién actúa | Regla |
| ------ | --------------- | ----------------- | ------ | ----------- | ----- |
| Firma del contrato y del acta de inicio | — | Diciembre de 2026 | — | Ambas partes | El acta fija la fecha de inicio y las fechas de cada semana |
| Inicio del proyecto | 0 | 2027-02-01 | — | Consultora | Desde aquí se cuentan las semanas |
| Aprobación de la línea base de requisitos (fin de ACT-01) | 2 | 2027-02-12 | — | Cliente | Desde aquí, un refinamiento que cambie el tamaño es un cambio (sección 6.2) |
| Presentación de los entregables de H1 | 5 | 2027-03-05 | — | Consultora | Seguimiento; no se penaliza por sí sola |
| Aprobación del paquete de H1 | 6 | 2027-03-12 | — | Cliente | Cinco días hábiles, en paralelo con ACT-10; los ajustes que pida entran en el diseño del Incremento 1 |
| Revisión y acta del Incremento 1 (ACT-15) | 9 | 2027-04-07 | — | Cliente y usuarios piloto | Tres días hábiles; tiene holgura |
| Entrega progresiva del contenido de los cursos (ACT-18) | 9 a 13 | 2027-04-01 a 2027-05-05 | — | Cliente | Al menos un curso completo por semana |
| Revisión de los contenidos recibidos (ACT-18) | 14 a 17 | 2027-05-06 a 2027-06-04 | — | I4 e I5, coordinados por I2 | Usa la holgura de ACT-18 (86,8 días): I4 e I5 tienen unas 96 h libres en esas semanas y la revisión necesita 41,7 h. El cliente completa lo que falte antes de la transición (semana 31) |
| Revisión y acta del Incremento 2 (ACT-23) | 16 | 2027-05-27 | — | Cliente y usuarios piloto | Tres días hábiles; está en la ruta crítica |
| Auditoría externa de pagos, primera ronda (ACT-32) | 27 y 28 | — | — | Auditor externo | El informe puede tener hallazgos |
| Revisión y acta del Incremento 3 (ACT-33) | 29 | 2027-09-03 | — | Cliente y usuarios piloto | Cuatro días hábiles; 0,7 días de holgura |
| Corrección de hallazgos y verificación del auditor (ACT-37) | 30 y 31 | 2027-09-17 | Antes de la puesta en producción | Consultora y auditor | Informe final sin hallazgos críticos o altos: condición de salida |
| Puesta en producción de la beta (fin de ACT-39) | 32 | 2027-09-24 | Semana 34 | Consultora | Plazo penalizable |
| Operación asistida (ACT-40) | 32 y 33 | — | — | Consultora | Ocho días hábiles; evidencia provisional de disponibilidad |
| Acta de aceptación final | 34 | 2027-10-08 | Diez días hábiles desde la puesta en producción | Cliente | Va antes del acta de cierre; con ella empieza la garantía |
| Presentación del acta de cierre (fin de ACT-41) | 34 | 2027-10-08 | Semana 36 | Consultora | Plazo penalizable; requiere el acta de aceptación final |
| Firma del acta de cierre | 35 | 2027-10-15 | Cinco días hábiles desde su presentación | Cliente | |
| Fin de la ventana mensual de disponibilidad | — | 2027-10-24 | 30 días calendario desde la puesta en producción | Consultora | |
| Informe de la ventana mensual | Hacia la semana 37 | 2027-10-29 | Cinco días hábiles después de la ventana | Consultora | Condición de una cuota del honorario (tabla 25) |
| Fin de la garantía | Hacia la semana 46 | 2028-01-06 | 90 días calendario desde el acta de aceptación final | Consultora | Condición de la última cuota del honorario |
| Sustentación académica de la entrega | Fuera del proyecto simulado | La fija el curso; no está en la wiki | — | Equipo, docente y monitor | Evento del curso, no del contrato |

**El margen y los ciclos de corrección.** Las semanas 35 y 36 son margen: diez días hábiles. Si el cliente rechaza un entregable, el ciclo es de cinco días hábiles de corrección más el plazo de revisión. El efecto depende de la holgura de cada revisión:

| Revisión | Ciclo de corrección | Holgura | Margen que consume |
| -------- | ------------------- | ------- | ------------------ |
| Paquete de H1 | 5 + 5 días | No está en la red: corre en paralelo con ACT-10 | Ninguno, si los ajustes caben en el diseño del Incremento 1 |
| Incremento 1 (ACT-15) | 5 + 3 días | 86,8 días | Ninguno |
| Incremento 2 (ACT-23) | 5 + 3 días | 0 | 8 días |
| Incremento 3 (ACT-33) | 5 + 4 días | 0,7 días | Unos 8,3 días |
| Aceptación final | 5 días de corrección + 5 de nueva revisión, solo de las condiciones no cumplidas | 0 | 10 días, todo el margen |

El margen alcanza para **un solo ciclo** en una revisión crítica. Dos ciclos, o un ciclo más otro retraso de la ruta crítica, lo superan; en ese caso aplica la sección 6.3. En el escenario de 6,4 h productivas por día (sección 5.1.1), la red consume unos 6,9 de los 10 días del margen y lo que queda no alcanza para un ciclo de corrección: ese retraso es un riesgo materializado (RSG-08) y sigue la regla de la cláusula 6 del contrato, sin penalización si no hay incumplimiento.

**Economía del contrato.** La oferta es de **costo más honorario fijo**: el cliente reembolsa los costos reales soportados del proyecto, sin superar un límite, y paga a la consultora un honorario fijado en pesos al firmar, que no cambia si el costo real sube o baja. La tabla 6 resume la estructura y la sección 5.2.4 da el detalle. Las cifras son las mismas de [[06b-Presupuesto-Curva-S]]; lo único que cambia es su clasificación.

**Tabla 6. Resumen económico del contrato de costo más honorario fijo (COP, sin IVA)**

| Concepto | Valor | Qué es | Cifra de 06b de la que sale | Quién lo aprueba o autoriza |
| -------- | ----- | ------ | --------------------------- | --------------------------- |
| Costo estimado | 268.308.000 | Costos laborales (235.248.000) y no laborales (33.060.000); son los fondos autorizados al firmar | Costos estimados | Ambas partes, al firmar |
| Bolsa de contingencia | 29.300.000 | Fondos del cliente que se liberan solo si un riesgo de RSG-01 a RSG-10 se materializa o si hay un retraso no atribuible a la consultora | Reserva de contingencia | El representante del cliente, a solicitud del director |
| **Límite de costos reconocibles** | **297.608.000** | Máximo de costos que el cliente reembolsa sin modificar el contrato | Línea base de costos | Ambas partes, por modificación escrita |
| **Honorario fijo** | **29.760.800** | Remuneración de la consultora: 11,1 % del costo estimado, fijo en pesos | Reserva de gestión | Ambas partes, al firmar; se paga por hitos (tabla 25) |
| **Máximo comprometido por el cliente** | **327.368.800** | Límite más honorario. No es un costo al que se le sume un honorario | Presupuesto total | Ambas partes, al firmar |

**Tabla 7. Comparación de tipos de contrato.** Se evaluaron los tipos del material del curso «Tipos de contrato» contra la situación del proyecto.

| Tipo | A favor en TechEdu | En contra en TechEdu | Decisión |
| ---- | ------------------ | -------------------- | -------- |
| Precio fijo | El cliente conoce el precio desde el inicio; el alcance está especificado en el Anexo 1 | Los requisitos se refinan hasta H1; el proveedor de la pasarela no está elegido; ningún costo externo está cotizado; la productividad no tiene datos históricos (si es 20 % peor, la construcción sube 658 h, unos COP 31 millones); la mayor incertidumbre está en ACT-28 (pagos, P/O = 2,67). La consultora tendría que cargar una prima de riesgo o asumir pérdidas | Descartado |
| **Costo más honorario fijo** | El cliente paga el costo real, sin primas por incertidumbre; el honorario no crece con el costo, así que la consultora no gana por gastar más; el límite de costos protege al cliente | Exige registrar y soportar costos, y que el cliente siga el gasto | **Elegido** |
| Costo más incentivos | Premia ahorrar frente a un costo objetivo | Sin datos históricos, el costo objetivo sería arbitrario y la fórmula de reparto daría disputas | Descartado; se puede revisar para un proyecto posterior con datos reales |
| Tiempo y materiales | Simple para alcances abiertos | El alcance sí está definido; el cliente asume todo el riesgo y la tarifa incluye la utilidad, sin incentivo a controlar el costo | Descartado |
| Costo más porcentaje del costo | — | Premia gastar más: la utilidad crece con el costo | Rechazado |

Los riesgos que justifican la elección son RSG-01 (integración entre módulos), RSG-02 (confirmaciones de pago), RSG-04 (cambios), RSG-06 (alojamiento y base de datos), RSG-07 (contenidos), RSG-08 (subestimación del esfuerzo) y la pasarela todavía sin elegir (RSG-10). Todos afectan el costo por causas que no se pueden cuantificar bien antes de la línea base de H1.

### 1.2 Evolución del plan

**Adaptación.** La norma pide decir cómo se actualiza el plan y cómo se controlan sus versiones. **Método.** Se definieron actualizaciones programadas y no programadas y quién las aprueba. **Resultado.** El plan se actualiza de forma **programada** en cada control de avance (ACT-09, ACT-17, ACT-24 y ACT-35) y en cada entrega académica (versiones 1.0 y 2.0), y de forma **no programada** cuando se aprueba un cambio de alcance (sección 6.2), cuando el cliente autoriza contingencia o fondos (sección 6.4) o cuando un riesgo se materializa y obliga a replanificar. **Implicaciones.** Son contractuales la sección 1.1.3, las tablas 5 y 6, la sección 4.5, la tabla 22, la tabla 25 y las reglas de costos, facturación y anticipo de la sección 5.2.4, y el informe de costos, el aviso de fondos y la tabla 26 de la sección 6.4: solo cambian con la firma de ambas partes. El resto lo actualiza el director e informa al cliente. Cada versión queda en la wiki con su autor y fecha, se registra en el historial de cambios y se comunica según la sección 8.5.2. _Estado: planificado para ejecución._

---

## 2. Referencias

**Adaptación.** Se listan solo los documentos que el plan usa. **Resultado.** Tabla 8.

**Tabla 8. Referencias**

| Documento | Versión, autor o fecha | Uso en el proyecto |
| --------- | ---------------------- | ------------------ |
| Modelo verbal *Plataforma de cursos técnicos online TechEdu* | Enunciado del curso, 2026-2 | Solicitud del cliente |
| Contrato de desarrollo de software TechEdu | [[08b-Contrato]], versión 1.0 | Acuerdo con el cliente |
| ISO/IEC/IEEE 12207, procesos del ciclo de vida del software | Edición 2017 | Selección y adaptación de procesos (Pasos 3 a 7) |
| ISO/IEC 12207, procesos del ciclo de vida del software | Edición 1995, material del curso | Verificación del contrato (tarea 6.4.2.1) |
| ISO/IEC/IEEE 16326, gestión de proyectos | Edición 2009 | Estructura de este plan; valor ganado en el control de cronograma y presupuesto |
| *Una introducción a CMMI* | Axentia, 2006 (CMMI v1.1), material del curso | Prácticas del CMMI usadas en los ejercicios de adaptación |
| «Tipos de contrato» y «Contenido de un contrato de desarrollo de software» | Diapositivas del curso | Tipo de contrato y estructura del contrato |
| BABOK, guía de análisis de negocio | Versión 3, IIBA, 2015 | Estructura de necesidades y requisitos (Paso 2) |
| WCAG, pautas de accesibilidad | Versión 2.1, W3C, 2018 | Accesibilidad (RNF-06) |
| Ley 1581 de 2012 (Colombia) | 2012 | Tratamiento de datos personales |
| Ley 23 de 1982 (Colombia); su artículo 183 fue modificado por el artículo 181 de la Ley 1955 de 2019 | 1982 y 2019 | Cesión de derechos patrimoniales sobre el software |
| ISO/IEC 25010, modelos de calidad de sistemas y software | Edición 2011 | Características de calidad de producto y de calidad en uso (Entrega 2) |
| ISO/IEC 25023, medición de la calidad de producto | Edición 2016 | Medidas MED-01 a MED-08 (sección 8.7) |
| ISO/IEC 25022, medición de la calidad en uso | Edición 2016 | Medidas CU-01 a CU-04 (sección 8.7) |
| *Mejora del Proceso de Software* | Diapositivas del curso | GQM, revisión por pares, medición con línea base, retrospectiva y PDCA (sección 4.2) |
| Páginas E2 de la wiki, issues `[CAR-XX]` y `[MED-XX]` y vista *Plan de Medición* del Project | Historial del repositorio a la fecha de esta versión | Detalle del plan de calidad |
| PCI DSS y cuestionarios de autoevaluación (SAQ) | PCI Security Standards Council, versión 4.0.1 | Seguridad del flujo de pagos (RNF-12 a RNF-15) |
| Páginas de la wiki 01 a 07, issues y vistas del Project | Historial del repositorio a la fecha de esta versión | Detalle de cada sección |
| Hoja `Paso6_Estimacion_Cronograma_Presupuesto.xlsx` | Wiki, versión vigente a la fecha de esta versión | Fuente de las cifras de esfuerzo, cronograma y costo; recalculada para el anexo A |

**Desviaciones respecto de las normas.** La ISO/IEC/IEEE 12207:2017 se adaptó en [[03a-Mapa-Procesos-Caracterizacion]]. Este plan no agrega procesos a esa selección: donde usa una práctica de un proceso no seleccionado, lo dice (tabla 12). La ISO/IEC/IEEE 16326:2009 se aplica a un equipo académico de cinco personas: la alta gerencia la ejercen el docente y el monitor, la wiki y los issues de GitHub hacen la función de gestión de configuración y de información, y el índice alfabético lo reemplazan la tabla de contenido, el glosario de la sección 3 y la búsqueda de la wiki.

## 3. Definiciones y estados

**Adaptación.** La norma pide definir los términos y acrónimos. Este plan agrega los estados que usa para no confundir lo hecho con lo previsto. **Resultado.** Tablas 9 y 10. **Implicaciones.** Los términos económicos de la tabla 9 son los mismos del contrato.

**Tabla 9. Definiciones**

| Término | Definición en este proyecto |
| ------- | --------------------------- |
| Beta | Primera versión de TechEdu en producción, con al menos 5 cursos, abierta a usuarios reales |
| Incremento | Parte del producto con módulos completos y desplegables que se agrega a la anterior |
| Hito (H0 a H5) | Punto de control del contrato que cierra una etapa, con su entregable y, desde H1, una cuota del honorario |
| Semana | Semana del cronograma, de cinco días hábiles, contada desde la fecha de inicio del acta de inicio. Los festivos no son días hábiles |
| Día hábil | Día de lunes a viernes que no es festivo en Colombia |
| Acta de aceptación parcial | Documento con el que el cliente aprueba un incremento |
| Acta de aceptación final | Documento con el que el cliente aprueba la beta en producción (H5) |
| Operación asistida | Ocho días hábiles en los que la consultora opera la beta después de su puesta en producción (ACT-40) |
| Ventana mensual de disponibilidad | 30 días calendario desde la puesta en producción en los que se mide RNF-03 y RNF-04 (sección 4.5) |
| Acta de cierre | Documento con el que el cliente da por terminado el proyecto después de la operación asistida |
| Costo reconocible | Costo real del proyecto que cumple las condiciones de la sección 5.2.4 y el cliente reembolsa. Es el único término que usa este plan para ese concepto |
| Prestador | Tercero que presta un servicio al proyecto (nube, pasarela, auditoría). En el contrato, «Proveedor» es solo la consultora |
| Fondos autorizados | Monto de costos que el cliente autoriza a gastar en un momento dado; empieza en el costo estimado |
| Límite de costos reconocibles | Máximo de costos que el cliente reembolsa sin modificar el contrato: costo estimado más la bolsa de contingencia |
| Honorario fijo | Remuneración de la consultora, fijada en pesos al firmar y pagada por hitos |
| Anticipo | Pago inicial del cliente a cuenta de costos futuros, que se descuenta de facturas posteriores |
| Periodo de facturación | Bloque de cuatro semanas del cronograma al final del cual la consultora factura los costos |
| Valor planificado (PV), valor ganado (EV), costo real (AC) | Medidas del control por valor ganado (sección 6.4) |
| CPI, SPI | Índice de desempeño de costo (EV/AC) e índice de desempeño de cronograma (EV/PV) |
| Usuario piloto | Persona designada por el cliente que usa la plataforma en las revisiones y la validación |
| *Sandbox* | Entorno de pruebas de la pasarela de pagos, sin dinero real |
| EDT | Estructura de desglose del trabajo |
| Línea base | Versión aprobada de un artefacto (requisitos, plan, riesgos, costos) que solo cambia por control de cambios |
| ACT, MOD, RF, RNF, RI | Actividad del cronograma, módulo, requisito funcional, requisito no funcional y requisito de interfaz, registrados como issues |
| N, NI, RSG | Necesidad de negocio, necesidad de los interesados y riesgo del registro |
| FTE | Fracción de jornada completa dedicada a una actividad |
| CAR, MED | Característica de calidad de producto y medida de calidad de producto, registradas como issues |
| ESC, CU | Escenario de uso y medida de calidad en uso (E2-02a) |
| KPI | Indicador de desempeño de un proceso: mide cómo trabaja el equipo, no el producto |
| GQM | Objetivo, pregunta y métrica: método para derivar los KPI de un objetivo |
| Meta y umbral de alerta | Valor que se espera de un KPI y valor a partir del cual se abre un ciclo PDCA |
| Retrabajo | Horas dedicadas a corregir un diseño ya presentado a revisión, o a diagnosticar y corregir una anomalía de integración, más las comprobaciones que hay que repetir, según los criterios de E2-03c (diseño) y E2-03d (integración) |
| PDCA | Ciclo planificar, hacer, verificar y actuar que se abre cuando un KPI cruza su umbral |
| Horas productivas y horas pagadas | Horas de trabajo efectivo en actividades y horas de jornada que se pagan; en el Paso 6, una persona-día son 8 h pagadas |
| SUS, WCAG, 2FA | Cuestionario de usabilidad de 0 a 100; pautas de accesibilidad; autenticación de dos factores |
| FPA, PERT | Análisis de puntos de función; estimación con tiempos optimista, más probable y pesimista |
| Ruta crítica | Secuencia de actividades sin holgura que determina la duración del proyecto |

**Tabla 10. Estados de los elementos del plan**

| Estado | Significado | Ejemplo |
| ------ | ----------- | ------- |
| Resultado de la planificación | Existe, se puede consultar y se obtuvo en los Pasos 1 a 7 o en este plan | El cronograma nivelado del Paso 6 |
| Planificado para ejecución | Está definido cómo se hará, pero todavía no se ha hecho porque el proyecto no ha empezado | El registro de horas por actividad |
| Pendiente de decisión | Hay alternativas y falta que el grupo o el cliente elija | Ninguno: las decisiones que quedaban abiertas se tomaron y están en la tabla B.1 |
| Simulado | Se ejecutó con datos ficticios para probar un procedimiento antes de la ejecución real | El ciclo PDCA de la Entrega 2 |
| No documentado | El proyecto lo necesita y no hay contenido que lo cubra | La capacitación formal del personal |
| No aplica | No corresponde al proyecto, con su justificación | La gestión de subcontratistas de desarrollo |


---

## 4. Contexto del proyecto

### 4.1 Modelo de procesos

**Adaptación.** La norma pide describir el flujo de trabajo, los hitos, las líneas base, las revisiones y las aprobaciones. En TechEdu eso lo fija el modelo de ciclo de vida del Paso 4 y la selección de procesos del Paso 3. **Método.** Se tomó el modelo de [[04c-Modelo-Ciclo-Vida]], se ubicaron en él las 41 actividades del cronograma y se contrastó cada proceso que el plan menciona con el mapa de [[03a-Mapa-Procesos-Caracterizacion]]. **Resultado.** El proyecto sigue un **modelo iterativo-incremental**. Una etapa inicial común define la línea base de requisitos, la arquitectura y el diseño global. Después, tres incrementos se construyen en secuencia; en cada uno se repite el detalle de requisitos, el diseño detallado, la implementación, la integración, la verificación y la revisión con el cliente y usuarios piloto. La etapa final verifica y valida el producto completo, corrige los hallazgos de la auditoría, despliega la beta y la opera durante ocho días hábiles. _Estado: resultado de la planificación._

![Figura 1. Modelo de ciclo de vida iterativo-incremental](images/04c-ciclo-vida.excalidraw.png)

*Figura 1. Modelo de ciclo de vida iterativo-incremental ([[04c-Modelo-Ciclo-Vida]]).*

**Tabla 11. Elementos del modelo de procesos**

| Elemento que pide la norma | Cómo lo define el proyecto |
| -------------------------- | -------------------------- |
| Inicio | Acuerdo con el cliente (6.1.2 Suministro, contrato) y planificación (6.3.1) |
| Etapa 0 (semanas 1 a 5) | Requisitos (6.4.1 a 6.4.3, ACT-01), arquitectura (6.4.4, ACT-02) y diseño global (6.4.5, ACT-03, ACT-04 y ACT-07); entornos (ACT-06) y plan de pruebas (ACT-08) |
| Diseño por etapa | Según [[07d-Proceso-Diseño]]: la Etapa 0 solo define la estructura modular, las relaciones principales y las decisiones técnicas que necesita el Incremento 1; el diseño detallado de cada incremento se hace al iniciarlo (ACT-10, ACT-16 y ACT-25). La excepción son las interfaces externas de pasarela, multimedia, correo e informes (RI-01, RI-03, RI-04 y RI-08), que se diseñan en ACT-04 porque el proveedor elegido puede condicionar la arquitectura y el presupuesto. RI-05 se detalla en ACT-10 |
| Incrementos (semanas 5 a 29) | Detalle de requisitos dentro de la línea base de H1; diseño detallado (6.4.5), implementación (6.4.7), integración (6.4.8), verificación (6.4.9) y revisión con el cliente (6.4.11) |
| Etapa final (semanas 29 a 34) | Verificación final de RNF (ACT-34), corrección de hallazgos de auditoría (ACT-37), validación (ACT-38), transición (6.4.10, ACT-39), operación (6.4.12 y 6.4.13, ACT-40) y cierre (ACT-41) |
| Líneas base | Requisitos y arquitectura en H1; producto acumulado y etiquetado al cierre de cada incremento; costos en la firma (sección 5.2.4) |
| Revisiones | Revisión con el cliente al cierre de cada incremento (ACT-15, ACT-23 y ACT-33); control de avance y reevaluación de riesgos (ACT-09, ACT-17, ACT-24 y ACT-35); auditoría externa de pagos (ACT-32) |
| Aprobaciones | Línea base de H1, actas de cada incremento, autorización de contingencia y fondos, acta de aceptación final y acta de cierre |
| Normas técnicas | Criterios de aceptación de cada RF; WCAG 2.1 AA; todo cambio de código entra por *pull request* revisado por un integrante distinto del autor; un requisito está terminado cuando pasa sus pruebas y queda integrado en la rama principal |

**Alineación de la auditoría con la salida a producción.** La auditoría externa revisa el módulo de pagos cuando ya pasó sus pruebas de integración (ACT-30) y antes de terminar la integración del resto del Incremento 3 (ACT-31). Por eso, cualquier cambio en el código de pagos posterior a la auditoría, incluidas las correcciones de ACT-37, entra en la verificación del auditor. La puesta en producción (ACT-39) solo empieza con el informe final del auditor sin hallazgos críticos o altos. La verificación de correcciones se hace dentro de ACT-37 y está cubierta por la tarifa de COP 15.000.000 de la auditoría, que según [[06b-Presupuesto-Curva-S]], sección 6, incluye el *retest*. Si el auditor necesita una segunda ronda completa, se usa la contingencia de RSG-09 (sección 8.3).

**Tabla 12. Procesos del mapa y prácticas que no son procesos seleccionados.** Mencionar una práctica no equivale a seleccionar un proceso. El plan usa solo los procesos de 03a; donde aplica una práctica de un proceso excluido o no seleccionado, lo declara.

| Proceso de la ISO/IEC/IEEE 12207:2017 | ¿Está en 03a? | Cómo lo usa este plan |
| ------------------------------------- | ------------- | --------------------- |
| 6.1.2 Suministro | Sí | Oferta, contrato, entrega y cierre |
| 6.1.1 Adquisición | No; 03a lo excluye porque la consultora es el proveedor | No se selecciona. Los servicios necesarios se definen con la tarea 5 de 6.3.1 b), que [[06a-Intro-Estimacion]] aplica. Su contratación (tablas 21 y de la sección 5.2.5) corresponde a la tarea 6 de 6.3.1 b), «planificar la adquisición de servicios suministrados desde fuera del proyecto», que 06a declaró «no se aplica» porque no había selección de proveedores ni administración de contratos. Con el contrato de costo más honorario fijo sí las hay: cada costo externo se factura y se soporta. Este plan aplica esa tarea como práctica adicional (anexo B, decisión B8) |
| 6.2.5 Gestión de la calidad | No | No se agrega al mapa. ACT-08, [[07a-Aplicacion-Normativa]] y [[06a-Intro-Estimacion]] mencionan 6.2.5 para el plan de pruebas y los criterios de calidad; este plan ubica ese trabajo en 6.3.8 Aseguramiento de la calidad y 6.4.9 Verificación, que sí están en 03a (decisión B8) |
| 6.3.3 Gestión de decisiones | No | Registro mínimo de decisiones (sección 8.2), sin seleccionar el proceso |
| 6.3.4 Gestión de riesgos | Sí, con exclusiones en [[05a-Intro-Gestion-Riesgos]] | Se aplica la adaptación del Paso 5. La reevaluación del registro en cada control de avance la agregó el cronograma del Paso 6; se declara como práctica adicional (sección 8.3) |
| 6.2.2, 6.2.4, 6.2.6, 6.3.1, 6.3.2, 6.3.5 a 6.3.8 y 6.4.1 a 6.4.13 (salvo 6.4.6) | Sí | Según las secciones de este plan que los citan |

Los tres procesos críticos (6.3.1 Planificación del proyecto, 6.4.5 Definición del diseño y 6.4.8 Integración) se seleccionaron en [[07a-Aplicacion-Normativa]] y se caracterizan en [[07c-Proceso-Planificación]], [[07d-Proceso-Diseño]] y [[07e-Proceso-Integración]]. **Implicaciones.** El cronograma, la aceptación y los pagos del honorario dependen de este modelo: cada hito cierra una etapa del ciclo de vida.

### 4.2 Plan de mejora de procesos

**Adaptación.** La norma pide definir cómo se evalúan los procesos del proyecto y cómo se implementan las mejoras. En TechEdu se evalúan los tres procesos críticos que seleccionó [[07a-Aplicacion-Normativa]]: 6.3.1 Planificación del proyecto, 6.4.5 Definición del diseño y 6.4.8 Integración. Cada proceso tiene tres KPI; cada KPI tiene una meta y un umbral de alerta que abre un ciclo PDCA, y hay prácticas que mejoran los procesos en pasos pequeños.

**Método.** Los KPI se derivaron con GQM a partir de los riesgos y de la ruta crítica de cada proceso ([[E2-03b-KPI-Planificacion]], [[E2-03c-KPI-Diseño]] y [[E2-03d-KPI-Integracion]]). El ciclo PDCA se simuló sobre la integración del módulo de pagos ([[E2-04a-Ciclo-PDCA]]), y las prácticas se eligieron porque cada una impacta al menos un KPI ([[E2-05a-Practicas-Mejora-Continua]]). Las metas y los umbrales son criterios del equipo para TechEdu: no vienen de mediciones reales ni de las normas.

**Resultado.**

**Tabla 33. KPI de los procesos críticos.** Los responsables corresponden al punto de vista de cada objetivo GQM. La fórmula, los criterios de conteo y las reglas de interpretación están en la página de cada KPI.

| Proceso | KPI | Meta | Umbral de alerta | Cuándo se mide | Responsable |
| ------- | --- | ---- | ---------------- | -------------- | ----------- |
| 6.3.1 Planificación | KPI-1. Cobertura de planificación de los paquetes de trabajo | 100 % | Menos de 100 % | Antes de la línea base y al revisar la planificación de cada incremento (ACT-09, ACT-17 y ACT-24) | I1; en ACT-17 lo calcula I4, que ejecuta ese control |
| 6.3.1 Planificación | KPI-2. Asignaciones compatibles con la capacidad y la continuidad del equipo | 100 % | Menos de 100 % | Antes de cada incremento y cuando cambia la disponibilidad de un integrante | I1 |
| 6.3.1 Planificación | KPI-3. Cambios incorporados con evaluación previa de impacto | 100 % | Menos de 100 % | En cada cambio de alcance y al cierre de cada incremento | I1 |
| 6.4.5 Diseño | KPI-1. Proporción de esfuerzo de retrabajo de diseño | 10 % o menos | Más de 20 % | Por sesión de trabajo; se revisa en los controles de avance y al cierre de cada actividad de diseño | I3 |
| 6.4.5 Diseño | KPI-2. Detección temprana de fallos de diseño | 90 % o más | Menos de 80 % | En las revisiones de diseño, y se actualiza al cierre de la integración de cada incremento | I3 |
| 6.4.5 Diseño | KPI-3. Retraso máximo de las actividades críticas de diseño (ACT-04, ACT-10, ACT-16 y ACT-25) | 0 días | Más de 0 días | En los controles de avance y en la fecha comprometida de cada actividad | I3 |
| 6.4.8 Integración | KPI-1. Integraciones correctas al primer intento | 90 % o más | Menos de 80 % | Al terminar el primer intento de cada unidad de integración | I3 |
| 6.4.8 Integración | KPI-2. Proporción de esfuerzo de retrabajo de integración | 10 % o menos | Más de 20 % | Registro por sesión, revisión semanal y consolidación al cierre de cada actividad de integración (sección 8.7) | I3 |
| 6.4.8 Integración | KPI-3. Retraso máximo de las actividades de integración (ACT-14, ACT-22, ACT-30 y ACT-31) | 0 días | Más de 0 días | Cada semana mientras haya integración en curso | I3 |

**Cómo se usan los KPI.** Un valor entre la meta y el umbral pasa a seguimiento en la reunión semanal. Un valor que cruza el umbral abre un ciclo PDCA: el responsable del KPI lo registra en un issue, el equipo analiza la causa con un diagrama de Ishikawa y cinco porqués, prueba un plan de acción a pequeña escala, verifica el KPI y estandariza lo que funcionó. El director decide si el ciclo afecta el cronograma o el costo y, si es así, aplica las secciones 6.3 y 6.4. Los KPI se calculan con los registros que el equipo ya genera (sección 8.1) y miden el proceso, no a las personas. Los retrasos tienen dos niveles: el KPI-3 de diseño y de integración se alerta con cualquier día de retraso, para analizar la causa dentro del proceso, y el umbral del proyecto de la tabla 26 (cinco días en la ruta crítica) obliga a tomar acciones sobre el cronograma.

**Ciclo PDCA simulado.** Para probar el mecanismo, el equipo simuló un ciclo en la integración de pagos (ACT-30, semana 26). El KPI-2 de integración llegó a 28,3 % (17 de 60 horas-persona fueron retrabajo), por encima del umbral del 20 %. La causa raíz fue que el diseño de la interfaz de pagos no resolvía las confirmaciones repetidas, demoradas y fuera de orden que el proceso de integración ya identificaba. Con el plan de acción, la medición de la semana 27 bajó a 9,1 % y cumplió la meta; el acumulado de las dos semanas quedó en 19,1 %. Los datos son ficticios: el ciclo demuestra cómo funciona el procedimiento, no es un resultado del proyecto. _Estado: simulado._

**Tabla 34. Prácticas de mejora continua**

| Práctica | Tipo | Cómo se aplica | KPI que impacta |
| -------- | ---- | -------------- | --------------- |
| PR-1. Revisión cruzada con lista de verificación | Técnica | Antes de cerrar ACT-04, ACT-10, ACT-16 y ACT-25, un integrante distinto del autor revisa el diseño o la ficha de interfaz con una lista de verificación que incluye los seis casos de error de la pasarela (sección 8.6). En ACT-30 revisan dos integrantes distintos del autor | Diseño KPI-1 y KPI-2; integración KPI-1 |
| PR-2. Registro del retrabajo por categoría y revisión de los KPI | Gestión | Cada integrante registra sus horas como trabajo previsto o retrabajo, y los KPI se revisan en la reunión semanal y en los controles de avance (sección 8.7) | Diseño KPI-1 y KPI-3; integración KPI-2 y KPI-3 |
| PR-3. Retrospectiva de cierre de incremento y revisión de la planificación del siguiente | Gestión | En cada control de avance (ACT-09, ACT-17, ACT-24 y ACT-35) el equipo revisa los KPI, acuerda de una a tres acciones con responsable y fecha, y reestima el trabajo restante con las horas reales | Planificación KPI-1, KPI-2 y KPI-3 |

Las tres prácticas no agregan horas al presupuesto. La revisión de pares (PR-1) y el cálculo de los KPI caben en la parte de la jornada que no es trabajo directo, que el factor de utilización del Paso 6 ya descuenta para reuniones y revisiones de pares. El registro por categoría (PR-2) es una columna más del registro de horas. La retrospectiva (PR-3) ocupa la reunión semanal de la semana de cada control de avance, en la que participa todo el equipo.

**Tabla 35. Cambios que el ciclo PDCA estandarizó.** El equipo decidió aplicarlos desde la planificación, sin esperar a que el problema ocurra en la ejecución.

| Cambio | Dónde queda en este plan |
| ------ | ------------------------ |
| El diseño de la interfaz de pagos (ACT-04 y ACT-25) define cómo tratar una confirmación repetida, demorada o fuera de orden | Secciones 8.6 (lista de verificación del diseño) y 8.9. Las pruebas de esos casos son la obligación P5 del contrato; este plan les agrega el formato no previsto y la expiración |
| La lista de verificación de integración exige que cada caso de error tenga una prueba asignada antes de iniciar cada unidad | Secciones 8.6 y 8.9 |
| RI-01 incluye los escenarios de error: confirmación repetida, demorada y fuera de orden, rechazo, formato no previsto y expiración | Se incorporan al refinar los requisitos en ACT-01. Como agregan trabajo de diseño y de pruebas, se evalúan con el procedimiento de la sección 6.2 antes de aprobar la línea base, igual que en el ciclo simulado (sección 6.1) |
| El retrabajo se registra por categoría desde el inicio de cada actividad; se consolida cada semana en integración y en cada control de avance en diseño, y se informa en la reunión semanal | Sección 8.7 |
| La colección de pruebas de cada unidad de integración la revisa un integrante distinto del autor | Sección 8.6 (PR-1) |

_Estado: resultado de la planificación para los KPI y las prácticas; planificado para ejecución para la medición y para aplicar los cambios de la tabla 35; simulado para el ciclo PDCA._

**Implicaciones.** Los KPI necesitan que cada hora se registre con su actividad y su categoría (sección 8.1). Un ciclo PDCA que afecte el cronograma o el costo se trata con las reglas de las secciones 6.3 y 6.4. Si un ciclo corresponde a un riesgo materializado, su costo se paga con la bolsa de contingencia, con autorización del cliente (sección 6.4), como cualquier otro riesgo.

### 4.3 Plan de infraestructura

**Adaptación.** La norma pide describir los entornos, las herramientas y las instalaciones. **Método.** Se tomaron los servicios de [[06b-Presupuesto-Curva-S]], sección 1.2, y las actividades de entornos del cronograma. **Resultado.** Tabla 13.

**Tabla 13. Infraestructura**

| Entorno o recurso | Uso | Cuándo | Estado |
| ----------------- | --- | ------ | ------ |
| Entorno de desarrollo | Equipos de los integrantes con Node.js, React y un editor de código | Desde la semana 1 | Planificado para ejecución |
| Entorno de pruebas e integración continua | Servidor en la nube, *sandbox* de la pasarela, integración continua con GitHub Actions, plataforma de pruebas en dispositivos y navegadores (RNF-07) y herramienta de carga (RNF-10) | ACT-06, semanas 4 y 5; herramientas de prueba según 06b | Planificado para ejecución |
| Entorno de producción | Alojamiento en la nube con MongoDB (RI-02), multimedia (RI-03), correo (RI-04) e informes (RI-08), dominio y certificados TLS | Desde la semana 3 según 06b; puesta en producción en la semana 32 | Planificado para ejecución |
| Monitoreo de disponibilidad | Servicio externo de monitoreo con comprobaciones por flujo cada cinco minutos (sección 4.5), en un plan sin costo | Desde la puesta en producción hasta el fin de la ventana mensual | Planificado para ejecución: I5 lo elige y lo configura en ACT-39 |
| Gestión del proyecto | GitHub: repositorio, wiki, issues, Project (registros y Roadmap) y Milestones | Ya en uso | Resultado de la planificación |
| Comunicación | Canal de mensajería del equipo y reuniones virtuales | Ya en uso | Resultado de la planificación |

El responsable de infraestructura (I5) prepara y mantiene los entornos. La consultora contrata los servicios en la nube durante el proyecto, el cliente los reembolsa como costo reconocible y, en el cierre, la consultora le transfiere las cuentas. El dominio se registra a nombre del cliente; 06b lo presupuesta en las semanas 30 y 31. Durante la ventana mensual de disponibilidad, que termina después del acta de cierre, la consultora conserva el acceso de administración y sigue operando la plataforma como parte de la garantía; el cliente paga los servicios desde el acta de cierre. El equipo trabaja de forma remota y no necesita instalaciones físicas. **Implicaciones.** Las cuentas son un costo reconocible con factura (sección 5.2.4) y su transferencia es parte del cierre (sección 6.7).

### 4.4 Métodos, herramientas y técnicas

**Adaptación.** La norma pide los métodos y herramientas de desarrollo, gestión y documentación. Aquí se distingue lo que ya se usó de lo que se usará y aún no está configurado. **Resultado.** Tabla 14.

**Tabla 14. Métodos y herramientas, previstos o comprobados.** «Comprobado» quiere decir que se revisó en el repositorio para esta versión.

| Actividad | Método o herramienta | Estado |
| --------- | -------------------- | ------ |
| Requisitos | Estructura del BABOK v3; criterios de aceptación por RF; issues de GitHub | Resultado de la planificación, comprobado: los issues existen |
| Diseño | Arquitectura por módulos MOD-01 a MOD-08 (RNF-11); diagramas en Excalidraw; prototipo UX/UI; decisiones de diseño y fichas de interfaz ([[07d-Proceso-Diseño]]) | Planificado para ejecución: el diseño se hace en ACT-02 a ACT-07 |
| Construcción | React, Node.js, MongoDB en la nube; Git con rama principal protegida y *pull requests* | Planificado para ejecución. El repositorio del curso ya tiene una regla activa que impide borrar la rama principal y reescribir su historial; falta exigir *pull request* con revisión |
| Integración continua | GitHub Actions con pruebas automáticas en cada *pull request* | Planificado para ejecución en ACT-06. El repositorio ya tiene flujos de GitHub Actions para la documentación, no para el producto |
| Pruebas | Unitarias, de integración, de rendimiento y carga (RNF-01, RNF-02, RNF-10), de accesibilidad (WCAG 2.1 AA), de compatibilidad por matriz de navegadores, de seguridad y auditoría externa | Planificado para ejecución |
| Estimación y cronograma | Puntos de función (346,5 FP), Planning Poker (216 puntos), PERT, ruta crítica y nivelación ([[06a-Intro-Estimacion]]) | Resultado de la planificación, comprobado: hoja del Paso 6 recalculada (anexo A) |
| Control de costos | Valor ganado con la curva S como valor planificado (sección 6.4) | Planificado para ejecución |
| Registro de horas | Registro por integrante, por actividad ACT y por categoría (trabajo previsto o retrabajo) (sección 8.1) | Planificado para ejecución: I1 crea el formato en la semana 1 |
| Medición de calidad y de procesos | GQM; medidas de ISO/IEC 25023:2016 y 25022:2016; KPI con meta y umbral; Ishikawa y cinco porqués en los ciclos PDCA; vista *Plan de Medición* del Project para las medidas de producto | Resultado de la planificación, comprobado: los issues CAR y MED y la vista existen |
| Documentación | Wiki en Markdown y diagramas | Resultado de la planificación, comprobado |

### 4.5 Plan de aceptación del producto

**Adaptación.** La norma pide los criterios objetivos de aceptación, los métodos y quién aprueba. **Método.** Se tomaron los criterios de cada requisito del Anexo 1 y los tiempos de revisión del cronograma (ACT-15 y ACT-23 duran 3,17 días; ACT-33, 4,33 días), y se separaron las condiciones que no admiten aceptación tácita. **Resultado.** Las reglas de esta sección y las tablas 15 y 16. _Estado: planificado para ejecución._

**Aprobación de requisitos, de H1 y de cada incremento.** El cliente aprueba la línea base de requisitos al terminar ACT-01 (semana 2), como dice esa actividad en el Paso 6. El paquete completo de H1 lo revisa en cinco días hábiles desde su presentación, en paralelo con el diseño detallado del Incremento 1; si pide ajustes, la consultora los incorpora en ese diseño y, si cambian el tamaño del trabajo, se tratan como cambio (sección 6.2). Al cierre de cada incremento, el cliente revisa la versión funcional con usuarios piloto: **tres días hábiles** para los incrementos 1 y 2 y **cuatro** para el Incremento 3. Firma el acta de aceptación parcial si las pruebas de los criterios de aceptación de sus RF están superadas. Si hay defectos, la consultora los corrige en cinco días hábiles y el cliente revisa de nuevo en el mismo plazo de revisión. Si el cliente no se pronuncia en el plazo, la consultora le envía un aviso escrito y, si en dos días hábiles más no responde, el entregable se entiende aceptado. Una aceptación tácita tiene los mismos efectos que el acta, también para las cuotas del honorario.

**Un informe y dos condiciones que no son lo mismo.** (1) El informe de pruebas de cada incremento y el primer informe de auditoría pueden tener hallazgos: se entregan con su hito y los hallazgos se corrigen según su severidad. (2) La **condición previa a la producción** es el informe final del auditor sin hallazgos críticos o altos, emitido después de verificar las correcciones y cualquier otro cambio al código de pagos posterior a la auditoría. (3) La **condición para habilitar pagos reales** es, además de la anterior, la cuenta comercial del cliente abierta y configurada, y una prueba controlada en producción acordada con el cliente (un pago y su reembolso).

**Tabla 15. Condiciones de aceptación final.** El cliente revisa la beta en **diez días hábiles** desde su puesta en producción, en paralelo con la operación asistida. Las condiciones críticas exigen una evidencia expresa: el silencio del cliente no las reemplaza.

| Condición | Método | Evidencia | ¿Crítica? |
| --------- | ------ | --------- | --------- |
| Informe final de la auditoría externa sin hallazgos críticos o altos (RNF-15) | Inspección del auditor | Informe firmado por el auditor | Sí |
| Ningún dato de tarjeta en TechEdu; 2FA; cifrado en tránsito y en reposo (RNF-08, RNF-09, RNF-12 a RNF-14) | Pruebas de seguridad y auditoría | Informes de pruebas y de auditoría | Sí |
| Respaldo y recuperación verificados (RSG-06) | Prueba de restauración (ACT-36) | Informe de la prueba | Sí |
| RF-01 a RF-33 cumplen sus criterios de aceptación | Prueba y demostración | Informes de pruebas | No |
| Carga de páginas principales menor a 3 s y respuesta de máximo 2 s, también con 20 cursos y 50 usuarios concurrentes (RNF-01, RNF-02, RNF-10) | Prueba de rendimiento y carga (ACT-34) | Informe de carga | No |
| SUS de al menos 68 (RNF-05) | Prueba con usuarios piloto (ACT-33) | Resultados de la encuesta | No |
| WCAG 2.1 AA en los flujos definidos en H1 (RNF-06) | Auditoría experta y pruebas | Informe del consultor de accesibilidad | No |
| Flujos críticos en la matriz de navegadores (RNF-07) | Prueba | Informe de compatibilidad | No |
| Prueba de un cambio representativo (RNF-11) | Prueba en una rama de prueba que no se integra ni se despliega, para no tocar el código auditado. El issue RNF-11 (#95) propone modificar la integración de pagos | Informe | No |
| Cinco cursos publicados | Demostración | Acta | No |

Si la beta no cumple una condición, la consultora la corrige en cinco días hábiles y el cliente revisa de nuevo, en cinco días hábiles, solo las condiciones no cumplidas. La aceptación tácita solo aplica a las condiciones no críticas y solo si la consultora entregó la evidencia de cada una.

**Pagos reales.** La habilitación de pagos reales no condiciona el acta de aceptación final. Si la cuenta comercial del cliente está lista, la prueba controlada se hace durante la operación asistida. Si no lo está por causa del cliente, la aceptación final procede igual, la cuota del honorario de H5 se causa, y la consultora hace la prueba controlada dentro de los cinco días hábiles siguientes a que la cuenta quede configurada, como parte de la garantía.

**Tabla 16. Medición de disponibilidad.** Ocho días hábiles de operación asistida no son un mes, y consultar una sola página no prueba que los flujos funcionen. Por eso se separan dos mediciones.

| Elemento | Evidencia provisional | Medición mensual |
| -------- | --------------------- | ---------------- |
| Periodo | Los ocho días hábiles de la operación asistida (ACT-40) | 30 días calendario desde la puesta en producción; empieza antes de la garantía y termina dentro de ella |
| Para qué sirve | Detectar problemas antes del cierre e informarlos con el acta de cierre; no es base de penalización | Comprobar RNF-03 (disponibilidad de al menos 99,5 %) y RNF-04 (inactividad no programada menor a 0,5 % al mes); base de la penalización por disponibilidad y de una cuota del honorario |
| Qué se mide | Cada cinco minutos: página principal, catálogo y búsqueda, reproducción de un recurso multimedia, un punto de salud de la API que consulta la base de datos, un punto de salud del servicio de autenticación que comprueba la conexión con el proveedor de identidad y con la base de usuarios, la carga de la página de pago de TechEdu y el estado del servicio de la pasarela. Ninguna comprobación inicia sesión ni crea órdenes, para no debilitar el 2FA ni ensuciar los datos de producción | Lo mismo |
| Cuándo un intervalo es indisponible | Un intervalo de cinco minutos cuenta como indisponible si falla cualquiera de esas comprobaciones | Lo mismo |
| Fórmula | Disponibilidad = intervalos disponibles ÷ (intervalos del periodo − intervalos de mantenimiento programado). Con 99,5 % se admiten unos 216 minutos de indisponibilidad al mes, es decir, unos 43 intervalos | Lo mismo |
| Exclusiones | Mantenimiento programado acordado por escrito con el cliente | Lo mismo. La medición cuenta toda la indisponibilidad; para la penalización solo cuenta la atribuible a la consultora. No es atribuible la causada por la pasarela, por cambios del cliente o de terceros, ni la caída de un prestador externo documentada por él y por fuera de su nivel de servicio, cuando la consultora aplicó el procedimiento de recuperación de ACT-36. Este es el mismo criterio de la ampliación del plazo (cláusula 6 del contrato) |
| Fuente | Datos exportados del servicio de monitoreo y registro de incidentes | Lo mismo; el cliente puede pedir los datos sin procesar |
| Responsable | I5 mide; I1 revisa y envía al cliente | Lo mismo; informe dentro de los cinco días hábiles siguientes al fin de la ventana |
| Financiación | Las horas están en ACT-40. El servicio usa un plan sin costo: por ejemplo, el plan gratuito de UptimeRobot incluye 50 monitores con comprobaciones cada cinco minutos y admite uso comercial ([UptimeRobot](https://help.uptimerobot.com/en/articles/11604710-who-should-use-uptimerobot-s-free-plan)) | Lo paga la consultora con su honorario, como parte de la garantía: el servicio sigue en el plan sin costo y el informe toma unas 8 h de I5. No es costo reconocible |
| Estado | Planificado para ejecución | Planificado para ejecución |

**Acta de cierre.** Después del acta de aceptación final y al terminar la operación asistida, la consultora presenta el acta de cierre con el informe provisional de disponibilidad y la evidencia de la transferencia de cuentas. El cliente la firma en cinco días hábiles. La medición mensual termina después del acta de cierre, con la consultora todavía operando la plataforma, y su informe es condición de una cuota del honorario (tabla 25). **Implicaciones.** Estas condiciones son las de la cláusula 4 del contrato. Los plazos de revisión ya están en el cronograma; un ciclo de corrección no lo está y consume el margen como muestra la sección 1.1.4.

### 4.6 Organización del proyecto

**Adaptación.** La norma pide las interfaces externas e internas y las autoridades. **Método.** Se tomaron los roles y la matriz RACI de [[06a-Intro-Estimacion]], sección 4.1, y las responsabilidades de riesgo de la hoja del Paso 6. **Resultado.** Tablas 17 y 18. _Estado: resultado de la planificación._

#### 4.6.1 Interfaces externas

**Tabla 17. Interfaces externas**

| Entidad | Relación con el proyecto |
| ------- | ------------------------ |
| Cliente TechEdu (representante) | Adquiriente: aprueba requisitos, revisa incrementos, autoriza contingencia y fondos, acepta la beta y paga |
| Educadores del cliente | Aportan el contenido de los cursos |
| Usuarios piloto | Participan en las revisiones y en la validación final |
| Proveedor de la pasarela de pagos | Procesa cobros y reembolsos (RI-01); la cuenta comercial es del cliente |
| Proveedores de nube, multimedia, correo, identidad e informes | Prestan los servicios de RI-02 a RI-05 y RI-08 |
| Auditor externo de pagos y consultor de accesibilidad | Evalúan la seguridad del módulo de pagos (RNF-15) y la conformidad con WCAG 2.1 AA (RNF-06) |
| Asesor en protección de datos | Revisa el cumplimiento de la Ley 1581 de 2012 |
| Docente y monitor del curso | Alta gerencia de la consultora: reciben el plan y sus actualizaciones en cada entrega (GP 2.10) |

#### 4.6.2 Interfaces internas

El equipo de cinco integrantes trabaja con un director que coordina y responsables por área (tabla 18). La información fluye por el Project de GitHub (requisitos, riesgos y actividades), la wiki (documentación) y el canal de mensajería. Las decisiones se toman en la reunión semanal y en los controles de avance (sección 8.1).

#### 4.6.3 Autoridades y responsabilidades

**Tabla 18. Roles y responsabilidades**

| Rol | Responsabilidades | Riesgos | Integrante |
| --- | ----------------- | ------- | ---------- |
| Director del proyecto | Suministro (6.1.2), planificación y control (6.3.1, 6.3.2), recursos humanos (6.2.4), relación con el cliente, informes de costos y solicitudes de fondos; responde por los requisitos (1.2) y el aseguramiento de calidad (1.7) | RSG-04, RSG-05, RSG-08 | Jerson Pemberthy Castaño (I1) |
| Responsable de contenidos y del Incremento 2 | Coordinación de los contenidos con el cliente; Incremento 2 (1.5) | RSG-07 | Juan Sebastián Londoño Paniagua (I2) |
| Responsable de arquitectura, integración y seguridad de acceso | Arquitectura y diseño (6.4.4, 6.4.5), integración (6.4.8), autenticación y permisos; Incremento 1 (1.4) | RSG-01, RSG-03 | Brayan Uribe Sierra (I3) |
| Responsable de compras y pagos | Integración con la pasarela; responde por la auditoría externa (alcance técnico y corrección de hallazgos); Incremento 3 (1.6) | RSG-02, RSG-09, RSG-10 | Daniel Steven de la Rosa Narváez (I4) |
| Responsable de infraestructura y despliegue | Infraestructura (6.2.2), configuración (6.3.5), información (6.3.6), transición, operación y mantenimiento (6.4.10, 6.4.12, 6.4.13); despliegue y operación (1.8); medición de disponibilidad | RSG-06 | Luis Miguel Orozco Hincapié (I5) |

Todos estiman, implementan (6.4.7) y verifican (6.4.9). La gestión de riesgos la coordina el director, y cada riesgo tiene el responsable de la tabla 29. En la auditoría de pagos, la matriz RACI del Paso 6 da a I4 la responsabilidad y la rendición de cuentas; la hoja del Paso 6 carga a I1 las horas de ACT-32 (0,5 FTE) porque I4 está a 1,0 FTE en ACT-30 y ACT-31 durante esas semanas. Este plan conserva las dos cosas: I4 responde por el alcance técnico y la corrección, e I1 hace el seguimiento administrativo del contrato con el auditor (agenda, accesos y entregables) (decisión B2). **Implicaciones.** El director concentra la relación con el cliente, los informes de costos y la gestión continua; la sección 5.1.2 explica cómo cabe en 40 h por semana.


---

## 5. Planificación del proyecto

### 5.1 Inicio del proyecto

#### 5.1.1 Plan de estimación

**Adaptación.** La norma pide los métodos de estimación, las fuentes y cómo se reestiman. **Método.** El tamaño se estimó con dos técnicas sobre los 33 RF: puntos de función (346,5 FP ajustados) y Planning Poker con todo el equipo (216 puntos). Con una productividad de 7,9 h/FP (mediana del ISBSG), se adoptó por incremento la mayor de las dos estimaciones: 3.289 h de construcción. El trabajo no derivado de puntos de función (gestión, requisitos, diseño global, calidad y despliegue) se estimó con PERT directo ([[06a-Intro-Estimacion]], sección 5). Para este plan se recalculó la hoja del Paso 6, porque sus fórmulas no tenían valores guardados, y se conciliaron sus cifras de esfuerzo. _Estado: resultado de la planificación._

**Resultado: las cifras de esfuerzo del Paso 6 no se contradicen; miden cosas distintas.** La tabla 19 las concilia y el anexo A da el detalle por actividad.

**Tabla 19. Cifras de esfuerzo del Paso 6**

| Cifra | Valor | Qué mide | Cómo se obtiene |
| ----- | ----- | -------- | --------------- |
| Construcción adoptada | 3.289 h | Horas productivas de los tres incrementos, con el valor más probable | Mayor estimación por incremento entre FPA y Planning Poker |
| Esfuerzo requerido | 4.767 h | Horas productivas para comparar con la capacidad | 3.289 + 136 de gestión continua + 1.342,2 de actividades estimadas con PERT directo |
| Esfuerzo de la red | 4.883,4 h | Horas productivas con la duración esperada PERT de cada actividad | En las actividades derivadas, la duración esperada supera a la más probable porque las estimaciones pesimistas están más lejos (241,3 h), y el redondeo de las duraciones agrega 11 h: 3.289 + 252,3 = 3.541,3 h derivadas, más 1.342,2 h directas |
| Carga por persona | 4.984 h (la hoja muestra 4.983 por redondeo) | Horas asignadas a los cinco integrantes | 4.883,4 h de la red + 136 h de gestión continua − 35,4 h de ACT-18, que la hoja no asigna a nadie. Este plan se las asigna a I4 e I5 (sección 5.1.2): con ellas son 5.019 h |
| Horas pagadas | 5.745,2 h, es decir, 718,15 personas-día | Horas de jornada que se pagan en las actividades | Duración × FTE × 8 h. Equivale a las horas productivas ÷ 6,8 × 8 |
| Costo laboral | COP 235.248.000 | Costo de personal | 5.745,2 h × 40.000 = 229.808.000, más 136 h de gestión continua × 40.000 = 5.440.000 |

La diferencia entre 718 × 8 × 40.000 = 229.760.000 y 229.808.000 son COP 48.000, que corresponden a las 0,15 personas-día que se pierden al redondear 718,15. La diferencia hasta 235.248.000 es la gestión continua. No hay error en esas cifras.

**Dos observaciones sobre la hoja del Paso 6 y qué decide este plan:**

1. **Horas productivas por día.** La hoja dice «6,80 h/día, resultado de 8 h × 0,80», pero 8 × 0,80 = 6,40. El valor 6,8 equivale a una utilización del 85 % en las actividades, mientras la capacidad (4.160 h y 5.440 h) usa el 80 %. **Decisión:** se mantiene la línea base del Paso 6, porque es la estimación publicada y todas las páginas, issues y cifras dependen de ella; volver a calcularla ahora rompería la coherencia con 06a, 06b y los 41 issues ACT. El 80 % se trata como escenario de sensibilidad: con 6,4, la ruta crítica sube unos 6,9 días hábiles (a unos 173, sin volver a nivelar), la probabilidad de cerrar en 36 semanas baja al 80 % y el costo laboral sube unos COP 10,4 millones, que caben en la bolsa de contingencia (tabla 23, escenario G). El control por valor ganado (sección 6.4) detecta esa desviación en el primer periodo de facturación, porque compara horas reales con horas planificadas (decisión B1).
2. **Gestión continua.** La hoja cuenta las 136 h de gestión del director igual como horas productivas y como horas pagadas, encima de su dedicación en actividades. **Decisión:** se conserva como cifra del presupuesto, y la sección 5.1.2 explica cómo cabe en 40 h por semana (decisión B4).

**Reestimación.** En cada control de avance se comparan las horas reales con las estimadas por actividad, como prevé el plan de acción de RSG-08. Al cierre de cada incremento, la conversión de puntos a horas se reemplaza por la velocidad real del equipo, porque no hay velocidad histórica. _Estado: planificado para ejecución._ **Implicaciones.** Bajo costo más honorario fijo, la reestimación no cambia el honorario: cambia el costo estimado para terminar, que se compara con los fondos autorizados (sección 6.4).

#### 5.1.2 Plan de personal

**Adaptación.** La norma pide el número de personas, sus competencias y cuándo se necesitan. **Método.** La asignación por actividad está en cada issue `[ACT-XX]` y resulta de la nivelación de recursos del Paso 6, que limita a cada persona a 1,0 FTE simultáneo en la red. Se recalculó la carga y el costo por integrante desde la hoja. **Resultado.** El proyecto cuenta con cinco integrantes durante las 34 semanas del cronograma, con los roles de la tabla 18. _Estado: resultado de la planificación._

**Tabla 20. Carga y costo por integrante**

| Integrante | Horas productivas asignadas | Capacidad en 34 semanas | Uso de la capacidad | Horas pagadas | Costo laboral (COP) |
| ---------- | --------------------------- | ----------------------- | ------------------- | ------------- | ------------------- |
| Jerson Pemberthy Castaño (I1), con 136 h de gestión continua | 1.086 | 1.088 | 100 % | 1.254,0 | 50.160.000 |
| Juan Sebastián Londoño Paniagua (I2) | 1.007 | 1.088 | 93 % | 1.185,2 | 47.408.000 |
| Brayan Uribe Sierra (I3) | 1.045 | 1.088 | 96 % | 1.228,9 | 49.157.333 |
| Daniel Steven de la Rosa Narváez (I4) | 886 | 1.088 | 81 % | 1.042,7 | 41.709.333 |
| Luis Miguel Orozco Hincapié (I5) | 959 | 1.088 | 88 % | 1.128,7 | 45.146.667 |
| ACT-18, revisión de contenidos (I4 e I5, sección 5.1.2) | 35,4 | — | — | 41,7 | 1.666.667 |
| **Total** | **5.019** | **5.440** | **92 %** | **5.881,2** | **235.248.000** |

Las 1.254 h pagadas de I1 son un techo: con la regla de 40 h por semana registra unas 82,9 h menos (decisión B2).

**La capacidad total no prueba que cada persona pueda.** Que 5 × 34 × 32 = 5.440 h supere el esfuerzo no basta. Por eso se revisó la carga de cada integrante semana por semana, con las fechas de inicio y fin de cada actividad en la red nivelada. Salieron tres situaciones, y este plan toma una decisión en cada una:

1. **I1 en semanas de 44 h.** I1 está a 1,0 FTE en la red durante unos 137 de los 166 días hábiles, y la hoja le suma 4 h semanales de gestión continua. Así contada, su semana llega a 44 h en 23 de las 34 semanas (82,9 h en total), por encima de 40 h y del máximo legal de 42 h (Ley 2101 de 2021). Pasar ese trabajo a otros no alcanza: en 14 de esas 23 semanas ningún otro integrante tiene 4 h libres. **Decisión:** nadie registra más de 40 h por semana. Las 4 h de gestión continua (reunión de seguimiento, informe de avance, revisión de riesgos y cambios, y coordinación con el docente y el monitor, según [[06b-Presupuesto-Curva-S]], sección 1.1.1) son el mismo tipo de trabajo que el factor de utilización ya descuenta de la jornada: con 6,8 h productivas por día, cada semana de 40 h tiene 6 h que no son trabajo directo en actividades. I1 hace su gestión en esas horas, y las 2 h restantes le sirven para consolidar el registro de horas y preparar el informe de costos y la factura de cada periodo. El trabajo productivo en actividades no cambia. El costo estimado queda como un techo: como solo se reembolsan horas registradas, el costo real de I1 puede quedar hasta unos COP 3,3 millones por debajo (82,9 h × 40.000). El riesgo es que I1 queda sin horas para ausencias cortas; eso es RSG-05 (decisión B2).
2. **ACT-18 sin responsable.** La hoja no asigna a nadie a la recepción y revisión de contenidos (0,25 FTE, 41,7 h pagadas), y entre las semanas 11 y 13 todos los integrantes están a 40 h. **Decisión:** I2 es el responsable, porque responde por RSG-07, y coordina las entregas con el cliente en la parte de su jornada que no es trabajo directo en actividades, como el director con su gestión. La revisión de los materiales la hacen I4 e I5 en las semanas 14 a 17, cuando tienen unas 96 h libres. Esto usa la holgura de ACT-18 (86,8 días) y deja al cliente hasta la semana 31 para completar lo que falte (decisión B3).
3. **ACT-32 cargada a I1.** Se resolvió en la sección 4.6.3: I4 responde por la auditoría e I1 hace su seguimiento administrativo, como dice la hoja.

Para reducir la dependencia de una persona (RSG-05), las actividades críticas con un solo responsable, como ACT-06 y ACT-08, se documentan en su issue para que otro integrante pueda continuarlas. _Estado: resultado de la planificación._ **Implicaciones.** Bajo costo más honorario fijo, el cliente reembolsa horas registradas, con un máximo de 40 por persona y por semana salvo autorización previa del cliente, y nunca por encima del máximo legal (sección 5.2.4).

#### 5.1.3 Plan de adquisición de recursos

**Adaptación.** La norma pide cómo se obtienen los recursos distintos del personal. **Método.** Se tomaron los servicios y las semanas de [[06b-Presupuesto-Curva-S]], sección 1.2. **Resultado.** Tabla 21. _Estado: planificado para ejecución._ Los proveedores se eligen y cotizan en las semanas que indica la tabla 21; mientras tanto, los valores de 06b son precios de lista. Como el contrato es de costo más honorario fijo, al cliente se le factura el precio real de cada prestador, no el de lista.

**Tabla 21. Recursos que se adquieren**

| Recurso | Quién lo contrata | Cuándo se necesita | Tratamiento económico |
| ------- | ----------------- | ------------------ | --------------------- |
| Cuenta de pruebas de la pasarela (*sandbox*) | La consultora | Semana 4 (ACT-05) | Sin costo previsto |
| Cuenta comercial de la pasarela | El cliente, a su nombre | A más tardar en la semana 28 | Las comisiones son costo operativo del cliente, fuera del proyecto |
| Base de datos, alojamiento, multimedia, correo e informes | La consultora, con transferencia al cliente en el cierre | Desde la semana 3, según 06b | Costo reconocible con factura, sin recargo |
| Proveedor de identidad (RI-05) | La consultora, en modalidad sin costo | Incremento 1 | Sin costo previsto (supuesto 5) |
| Auditoría externa de pagos, con su nueva verificación | La consultora | Semanas 27 y 28 (ACT-32); verificación en ACT-37 | Costo reconocible: COP 15.000.000 |
| Auditoría de accesibilidad | La consultora | Semanas 29 y 30 | Costo reconocible: COP 3.500.000 |
| Plataforma de pruebas en dispositivos, herramienta de carga, usuarios piloto y asesoría en Ley 1581 | La consultora | Según 06b | Costo reconocible con factura |
| Servicio de monitoreo de disponibilidad | La consultora | Desde la puesta en producción hasta el fin de la ventana mensual | Plan sin costo; si hiciera falta uno pago, lo paga la consultora con su honorario. No es costo reconocible |

#### 5.1.4 Plan de capacitación del personal

**Adaptación y resultado.** La práctica GP 2.5 (entrenar al personal) quedó excluida en los ejercicios de adaptación ([[02a-Tailoring-Normativo-Requisitos]], [[04a-Tailoring-Normativo-Planificacion-Proyecto]], [[05a-Intro-Gestion-Riesgos]] y [[06a-Intro-Estimacion]]), así que no hay plan formal. _Estado: no documentado._ Dos necesidades se cubren con estudio autónomo dentro del cronograma: la integración con la pasarela y sus requisitos de seguridad (I4, durante ACT-04) y las pruebas de accesibilidad con WCAG 2.1 (I3, durante ACT-08). **Implicaciones.** Ese estudio está dentro de las horas de esas actividades; no es un costo aparte.

### 5.2 Planes de trabajo

#### 5.2.1 Actividades

**Adaptación.** La norma pide la descomposición del trabajo. **Resultado.** El trabajo se organiza con la EDT de [[04b-Declaracion-Alcance]], sección 4.5, que tiene ocho elementos de segundo nivel: gestión del proyecto, base inicial del producto (requisitos), arquitectura y diseño inicial acotado, los tres incrementos, aseguramiento de calidad y despliegue y operación de la beta. Cada elemento de segundo nivel es un Milestone de GitHub y se descompone en las 41 actividades `[ACT-01]` a `[ACT-41]`. La tabla A.3 del anexo A lista cada actividad con su paquete, semanas, duración, dedicación, responsables, horas y costo. _Estado: resultado de la planificación._

![Figura 2. EDT del proyecto TechEdu](images/04b-edt.excalidraw.png)

*Figura 2. EDT del proyecto TechEdu ([[04b-Declaracion-Alcance]]).*

#### 5.2.2 Asignación del cronograma

**Método.** Cada actividad tiene duración PERT, predecesoras, holgura y semanas en su issue. La red se niveló para que ninguna persona supere 1,0 FTE, lo que llevó la duración esperada de 162,6 a 166,1 días hábiles. **Resultado.** La cadena crítica es:

ACT-01 → ACT-02 → ACT-04 → ACT-06 → ACT-08 → ACT-10 → ACT-13 → ACT-14 → ACT-16 → ACT-19 → ACT-22 → ACT-23 → ACT-24 → ACT-25 → ACT-28 → ACT-30 → ACT-31 → ACT-34 → ACT-37 → ACT-39 → ACT-40 → ACT-41.

El Gantt está en la vista Roadmap del Project y en [[06a-Intro-Estimacion]], sección 6. La auditoría externa (ACT-32) tiene 6,5 días de holgura, pero la corrección de sus hallazgos (ACT-37) está en la cadena crítica. La recepción de contenidos (ACT-18) tiene 86,8 días de holgura. La auditoría de accesibilidad, que 06b presupuesta en las semanas 29 y 30, no tiene actividad propia en la hoja. Este plan la ubica dentro de ACT-34, que en esas mismas semanas hace la verificación final de WCAG 2.1 AA con I3 a 1,0 FTE: I3 coordina al consultor y recibe su informe. El consultor entrega su informe al final de la semana 30, y sus hallazgos se corrigen en las semanas 30 y 31, en paralelo con ACT-37 y antes de la transición (ACT-39). Los corrigen I4 e I5 con sus horas libres en esas semanas (unas 56 h) e I3 revisa. Esas horas no están en el costo estimado: son sobreesfuerzo de RSG-08 y se pagan con la bolsa, con autorización del cliente (decisión B9). _Estado: resultado de la planificación._ **Implicaciones.** Con el factor de 6,4 h/día (sección 5.1.1), esta red sería unos 6,9 días más larga.

#### 5.2.3 Asignación de recursos

**Resultado.** Cada issue `[ACT-XX]` indica quién trabaja y con qué dedicación (FTE). La carga por integrante está en la tabla 20 y los responsables por entregable, en la matriz RACI de [[06a-Intro-Estimacion]], sección 4.1. Los servicios externos y su periodo están en la tabla 21. _Estado: resultado de la planificación, con las decisiones de la sección 5.1.2._ **Implicaciones.** La asignación por actividad es la base del registro de horas y del valor ganado.

#### 5.2.4 Asignación del presupuesto

**Adaptación.** La norma pide repartir el presupuesto por elemento de trabajo y definir cómo se controla. Con costo más honorario fijo, además hay que separar lo que se reembolsa de lo que remunera a la consultora. **Método.** Se tomaron los costos y reservas de [[06b-Presupuesto-Curva-S]] sin cambiar ninguna cifra y se reclasificaron: los costos estimados pasan a ser los fondos autorizados al firmar, la reserva de contingencia pasa a ser fondos del cliente que se liberan por riesgo materializado, y la antigua reserva de gestión pasa a ser el honorario fijo. No se toman los COP 327.368.800 como costo para sumarles un honorario: esa cifra es el máximo comprometido y ya incluye el honorario. **Resultado.** Tablas 22 a 25. _Estado: resultado de la planificación; el cliente lo acepta con la firma del contrato._

**Tabla 22. Presupuesto bajo costo más honorario fijo (COP, sin IVA)**

| Concepto | Valor | Cálculo o fuente |
| -------- | ----- | ---------------- |
| Costos laborales de las actividades | 229.808.000 | 5.745,2 h de jornada × 40.000 (anexo A) |
| Gestión continua del director | 5.440.000 | 4 h × 34 semanas × 40.000 |
| Costos no laborales | 33.060.000 | 12 partidas de 06b, sección 1.2 |
| **Costo estimado (fondos autorizados al firmar)** | **268.308.000** | |
| Bolsa de contingencia, RSG-01 a RSG-10 | 29.300.000 | Valor monetario esperado de cada riesgo (tabla 29) |
| **Límite de costos reconocibles** | **297.608.000** | Costo estimado más la bolsa; es la línea base de costos de 06b |
| **Honorario fijo** | **29.760.800** | Igual a la antigua reserva de gestión (10 % de la línea base de 06b); fijado en pesos |
| **Máximo comprometido** | **327.368.800** | Límite más honorario; es el presupuesto total de 06b |

El costo laboral por paquete de la EDT está en la tabla A.2. El Incremento 3 concentra el 40,6 % del costo laboral de las actividades y las semanas 27 y 28 son las de mayor gasto, por la auditoría. La diferencia entre el costo estimado y el límite es **una sola bolsa** de COP 29.300.000: cubre la contingencia de los riesgos materializados y los costos de retrasos no atribuibles a la consultora (causados por el cliente, por fuerza mayor o por un prestador). El valor de cada riesgo en la tabla 29 sirve para dimensionar la bolsa, no es un tope por riesgo. Lo que se use de esa bolsa lo autoriza el cliente caso por caso; si se agota, hay que modificar el límite.

**Qué costos se reembolsan.** Son costos reconocibles los que cumplen tres condiciones: corresponden a una actividad del cronograma, a un cambio aprobado o a un uso autorizado de la bolsa; están soportados; y caben en los fondos autorizados. Las categorías son:

1. **Personal:** horas de jornada registradas por integrante e imputadas a la actividad en curso, a 40.000 COP/h. Se registran las horas pagadas, incluida la parte de la jornada que no es trabajo directo (reuniones, revisiones de pares, ausencias cortas), porque esa es la base del costo estimado (FTE × duración × 8 h). Así el costo real y el valor planificado se comparan en la misma unidad. La tarifa es una tarifa horaria reconocible todo incluido, fija durante el contrato: cubre salario, prestaciones, seguridad social, equipos y gastos generales, sin utilidad (supuesto 7). Por eso no se reembolsa ningún costo indirecto aparte y el cliente no audita la composición de la tarifa, solo las horas. Nadie registra más de 40 h por semana sin autorización previa del cliente, y nunca por encima del máximo legal.
2. **Servicios y herramientas de 06b:** al valor de la factura del prestador, sin recargo.
3. **Auditorías, asesoría y usuarios piloto:** al valor de la factura, sin recargo.
4. **Otros costos:** solo con autorización escrita previa del cliente.

**Qué costos no se reembolsan:** la garantía, incluida la medición mensual de disponibilidad y su servicio de monitoreo; las penalizaciones; los costos sin soporte o sin autorización; los costos adicionales de un retraso causado por un incumplimiento de la consultora; los gastos generales fuera de la tarifa; la preparación de la oferta; y los costos de corregir un incumplimiento de las cláusulas de confidencialidad o propiedad intelectual. El sobreesfuerzo causado por un riesgo materializado del registro sí es reconocible, con autorización del cliente: eso es lo que distingue este contrato de uno de precio fijo.

**Facturación y soportes.** La consultora factura los costos cada cuatro semanas del cronograma (nueve periodos: semanas 1 a 4, 5 a 8, … 29 a 32 y 33 y 34), dentro de los cinco días hábiles siguientes al fin de cada periodo. Cada factura lleva el registro de horas aprobado por el director, las facturas de terceros y el informe de costos y valor ganado de la sección 6.4. El cliente paga en treinta días calendario, puede objetar partidas concretas sin retener el resto y puede revisar los soportes hasta la liquidación del contrato. El honorario se factura aparte, por hitos (tabla 25).

**Tabla 23. Escenarios de costo final (COP, sin IVA).** Son estimaciones de referencia, no valores contractuales.

| Escenario | Costo real | Honorario | Total para el cliente | Qué pasa |
| --------- | ---------- | --------- | --------------------- | -------- |
| A. Ningún riesgo se materializa; techo del costo estimado | 268.308.000 | 29.760.800 | 298.068.800 | La bolsa no se usa. Es un techo, porque supone que I1 registra 44 h en 23 semanas |
| B. Se usa toda la bolsa | 297.608.000 | 29.760.800 | 327.368.800 | Cada uso lo autoriza el cliente; se llega al límite y al máximo comprometido |
| C. Ningún riesgo se materializa y se aplica la regla de 40 h (decisión B2) | Unos 265.000.000 | 29.760.800 | Unos 294.800.000 | Es el costo esperado si todo sale según el plan: I1 registra unos 3,3 millones menos que el techo |
| D. Productividad de construcción 20 % peor (RSG-08), sin otros riesgos | Unos 299.272.706 | 29.760.800 | Hasta 327.368.800 | Supera el límite en unos 1,66 millones. El aviso de fondos de la sección 6.4 se dispara meses antes y el cliente decide si amplía el límite, difiere RF-28, RF-30 y RF-20 o suspende el trabajo |
| E. Retraso de dos semanas no atribuible a la consultora, con el equipo completo trabajando | Unos 284.889.986 | 29.760.800 | Unos 314.650.786 | 2 × 8.000.000 de equipo (cinco personas a 40 h) más 581.986 de servicios en la nube; la gestión del director va dentro de esas 40 h (decisión B2). Se paga con la bolsa, que queda en unos 12,7 millones |
| F. Por un incumplimiento de la consultora, la beta sale dos semanas después del límite de la semana 34 | 268.308.000 | 29.760.800 − 2.976.080 | 295.092.720 | Los costos del retraso los asume la consultora y la penalización se descuenta del honorario |
| G. Las actividades rinden 6,4 h productivas por día y no 6,8 (sección 5.1.1) | Unos 278.723.500 | 29.760.800 | Unos 308.484.300 | Cabe en el límite; usa algo más de un tercio de la bolsa |

Los escenarios C a G son estimaciones de este plan con las reglas de la hoja del Paso 6, no datos de 06b. El escenario D usa las 3.947 h de construcción de la sensibilidad de [[06a-Intro-Estimacion]], sección 5 (658 h productivas más, convertidas a horas de jornada con 8 ÷ 6,8).

**Anticipo y financiación.** Entre el gasto y el cobro pasan de cinco a nueve semanas: hasta cuatro del periodo y cinco de facturación y pago. La tabla 24 muestra lo que la consultora tendría que financiar.

**Tabla 24. Flujo de caja y exposición de la consultora.** Exposición = costo acumulado pagado por la consultora − dinero recibido del cliente. Supuestos: el costo semanal es el de la hoja CURVAS del Paso 6; cada periodo se cobra cinco semanas después de terminar; el honorario se cobra cinco semanas después de cada hito; el anticipo se paga en la firma y se descuenta el 60 % en la factura del periodo 7 y el 40 % en la del periodo 8, para que ninguna factura quede negativa. Es una tabla de referencia.

| Opción | Anticipo | Exposición máxima sin usar la bolsa | Exposición máxima usando toda la bolsa | Semana del máximo |
| ------ | -------- | ---------------------------------- | ------------------------------------------------- | ----------------- |
| Sin anticipo | 0 | 68.759.219 | 77.567.908 | 28 |
| Anticipo del periodo 1 | 27.326.666 | 41.432.553 | 50.241.242 | 28 |
| **Anticipo de los periodos 1 y 2 (el de la oferta)** | **59.101.332** | **9.657.887** | **18.466.576** | 28 |

La oferta incluye un anticipo de COP 59.101.332, igual al costo estimado de los periodos 1 y 2 sin contingencia. Se descuentan 35.460.799 en el periodo 7 y 23.640.533 en el periodo 8. Sin anticipo, un equipo de cinco personas junior tendría que financiar hasta 69 a 78 millones, lo que es poco realista. La semana 28 es el máximo en todos los casos porque coincide con el pago de la auditoría. El anticipo no es un pago adicional: se descuenta de las facturas de costos. La consultora lo maneja en una cuenta exclusiva del proyecto y cada informe de costos muestra su saldo, en lugar de una póliza de buen manejo, que tendría un costo no presupuestado.

**Tabla 25. Cuotas del honorario**

| Hito | % | Valor (COP) | Condición verificable |
| ---- | - | ----------- | --------------------- |
| H1 | 10 % | 2.976.080 | Aprobación del paquete de H1 e informe de la prueba en *sandbox* |
| H2 | 15 % | 4.464.120 | Aceptación parcial del Incremento 1 |
| H3 | 15 % | 4.464.120 | Aceptación parcial del Incremento 2 |
| H4 | 20 % | 5.952.160 | Aceptación parcial del Incremento 3 y primer informe de auditoría entregado |
| H5 | 20 % | 5.952.160 | Acta de aceptación final, con las condiciones críticas de la tabla 15 cumplidas |
| Cierre | 10 % | 2.976.080 | Acta de cierre firmada e informe de la ventana mensual de disponibilidad |
| Fin de la garantía | 10 % | 2.976.080 | Vencimiento de la garantía sin defectos críticos o altos pendientes de corregir |
| **Total** | **100 %** | **29.760.800** | |

Las aprobaciones y aceptaciones pueden ser expresas o tácitas (sección 4.5). Las penalizaciones se descuentan de las cuotas pendientes. La última cuota queda retenida hasta el fin de la garantía para respaldar la corrección de defectos.

**Impuestos.** Los valores no incluyen IVA. Cada factura lleva el IVA y las retenciones que establezca la ley vigente en su fecha. Este plan no fija una tarifa de impuestos, porque depende de la ley y no del contrato.

**Implicaciones.** Las tablas 22 y 25 y las reglas de costos reconocibles, facturación y anticipo de esta sección son las de la cláusula 7 del contrato; las tablas 23 y 24 son de referencia. Como los costos se reembolsan, las penalizaciones de la cláusula 12 se calculan sobre el honorario: 5 % por semana de retraso por incumplimiento de la consultora y 10 % por punto de disponibilidad por debajo de 99,5 %, con un tope del 50 % del honorario (COP 14.880.400). Sin reserva de gestión, la consultora no tiene un colchón propio: los riesgos no identificados se pagan con la bolsa del cliente hasta el límite, y por encima del límite se necesita una modificación escrita. Del honorario salen la garantía y la medición mensual: unas 72 h de I3 e I5 (COP 2.880.000 a la tarifa del proyecto, el 9,7 % del honorario); el servicio de monitoreo usa un plan sin costo (sección 9). El trabajo administrativo del contrato (registro de horas, informes de costos y facturas) cabe en la jornada del director (sección 5.1.2).

#### 5.2.5 Plan de adquisiciones

**Adaptación.** La cláusula 5.5.2.5 de la norma pide especificar los tipos de contrato de cada adquisición. **Resultado.** No se subcontrata desarrollo: se adquieren servicios (tabla 21).

| Adquisición | Tipo de contrato previsto | Criterio de selección |
| ----------- | ------------------------- | --------------------- |
| Contrato principal con TechEdu | Costo más honorario fijo (tabla 7) | — |
| Pasarela de pagos | Contrato de adhesión del proveedor, a nombre del cliente | Captura los datos de tarjeta (RNF-12), tiene *sandbox* y confirma el resultado del pago (RF-24); [[06a-Intro-Estimacion]] recomienda un *checkout* alojado por la pasarela |
| Servicios en la nube y herramientas | Suscripción mensual a precio de lista | Disponibilidad compatible con RNF-03 (RSG-06); transferibles al cliente |
| Auditoría de pagos, auditoría de accesibilidad y asesoría en Ley 1581 | Precio fijo con alcance, fecha y entregable definidos | Informe con hallazgos clasificados por severidad; en la auditoría de pagos, incluye la nueva verificación |

_Estado: planificado para ejecución._ Cada proveedor se elige y cotiza antes de la semana en que se necesita (tabla 21); hasta entonces, los valores de 06b son referencias públicas. El riesgo de elegir o cambiar la pasarela es RSG-10.


---

## 6. Evaluación y control del proyecto

**Adaptación.** La norma pide planes de control para requisitos, alcance, cronograma, presupuesto, calidad, subcontratistas y cierre, y recomienda el valor ganado para cronograma y presupuesto. Con costo más honorario fijo, el control del presupuesto es también una obligación del contrato: el cliente necesita saber cuánto se gastó y cuánto falta. **Método.** Se tomaron las medidas de [[06a-Intro-Estimacion]], sección 4.7, y se les agregaron umbrales, responsables y escalamiento. La wiki no tenía umbrales; los fija este plan. **Resultado.** Secciones 6.1 a 6.7. _Estado: planificado para ejecución._

### 6.1 Plan de gestión de requisitos

**Adaptación y método.** Se usa la trazabilidad del Paso 4 y el momento de aprobación que fija ACT-01. **Resultado.** Los requisitos se gestionan como issues de GitHub, agrupados bajo su módulo en la vista Registro de Requisitos, con trazabilidad hacia las necesidades (N y NI) y hacia el paquete de la EDT que los implementa ([[04b-Declaracion-Alcance]], sección 4.5.2). Durante la Etapa 0 los requisitos de la oferta (Anexo 1) se refinan con el cliente y se aprueba la línea base (ACT-01, hito H1). En ese refinamiento, RI-01 incorpora los escenarios de error de la pasarela que estandarizó el ciclo PDCA (tabla 35): confirmación repetida, demorada y fuera de orden, rechazo, formato no previsto y expiración. Como cambian el tamaño del trabajo, se evalúan con la sección 6.2 antes de aprobar la línea base. El acta de aprobación de H1 identifica la versión etiquetada que reemplaza al Anexo 1. Un refinamiento que cambie el tamaño del trabajo, y cualquier cambio posterior a la línea base, sigue la sección 6.2. Responsable: I1, con I2 e I3 en ACT-01. **Implicaciones.** Desde la semana 2, todo cambio de tamaño pasa por la sección 6.2 y puede mover el costo estimado.

### 6.2 Plan de control de cambios de alcance

**Adaptación y método.** Se toma el plan de acción de RSG-04 y la medida de alcance de 06a. **Resultado.** Toda solicitud que modifique la línea base se registra como issue y la consultora la analiza en cinco días hábiles: efecto sobre los entregables, las dependencias, el esfuerzo, el cronograma, el costo estimado, los fondos autorizados, el límite y los riesgos. La medida del cambio es el tamaño en FP y puntos agregados o retirados ([[06a-Intro-Estimacion]], sección 4.7). El cliente aprueba o rechaza en cinco días hábiles; si aprueba, ambas partes firman y se actualizan los requisitos, la EDT, el cronograma, la curva S y este plan. Un cambio aprobado ajusta el costo estimado y, si hace falta, el límite. El honorario solo se revisa si las partes lo acuerdan de forma expresa en el mismo documento. Las horas de análisis de una solicitud son costo reconocible. Este procedimiento responde a RSG-04 y está en la cláusula 5 del contrato. **Implicaciones.** Un cambio aprobado puede ampliar el límite de costos, pero no el honorario, salvo acuerdo expreso.

### 6.3 Plan de control del cronograma

**Adaptación y método.** La norma recomienda el valor ganado; se combina con la ruta crítica del Paso 6. **Resultado.** En la reunión semanal y en cada control de avance (ACT-09, ACT-17, ACT-24 y ACT-35) se comparan las actividades cerradas con el Gantt, con atención a la cadena crítica, y se calcula el SPI con el valor ganado de la sección 6.4. El SPI pierde sentido al final del proyecto, porque tiende a 1 cuando todo el trabajo se termina; por eso se combina con una regla sobre la ruta crítica. Los umbrales están en la tabla 26. La primera acción es redistribuir tareas dentro del equipo. Si la fecha de la beta sigue en riesgo, el director propone al cliente, por el control de cambios, diferir RF-28, RF-30 y RF-20 a un acuerdo posterior; sin esa aprobación el alcance no se reduce. El director registra en cada informe cuánto del margen de dos semanas se ha consumido. Si el retraso viene de un riesgo del registro materializado sin incumplimiento de la consultora, consume primero el margen y, si lo supera, las partes acuerdan un nuevo plazo por el control de cambios, sin penalización (cláusula 6 del contrato). **Implicaciones.** Si RF-20 se difiere, OBJ-02 se mide con los registros de progreso de RF-16.

### 6.4 Plan de control del presupuesto

**Valor ganado.** El valor planificado (PV) es la columna «Costos estimados» de la hoja CURVAS del Paso 6, que suma COP 268.308.000 en la semana 34. La tabla publicada en [[06b-Presupuesto-Curva-S]], sección 4, es otra: incluye la contingencia y suma 297.608.000. La contingencia no entra en el PV; solo se agrega cuando el cliente autoriza su uso para un riesgo materializado. El costo real (AC) son las horas de jornada registradas por 40.000 COP/h más las facturas de costos no laborales, con la misma base del PV (sección 5.2.4). El valor ganado (EV) de cada actividad es su costo planificado (tabla A.3) multiplicado por su avance, medido así:

- Actividades de hasta dos semanas: 0 % hasta que su issue se cierra con la evidencia de terminado y 100 % después.
- Actividades de construcción más largas (ACT-19 a ACT-21 y ACT-26 a ACT-29): proporción de los FP de sus RF terminados. Un RF está terminado cuando pasa sus pruebas y queda integrado en la rama principal.
- Prototipo (ACT-03): pantallas validadas con usuarios sobre el total de pantallas del prototipo.
- ACT-18: cursos recibidos sobre cinco. La revisión de las semanas 14 a 17 no suma valor ganado, así que en esos periodos el CPI baja un poco sin que haya sobrecosto; el informe de costos lo explica.

Con esos datos se calculan el CPI (EV/AC), el SPI (EV/PV) y el costo estimado para terminar: EAC = AC + (costo estimado − EV) ÷ CPI.

**Frecuencia.** El director calcula estas medidas al final de cada periodo de facturación de cuatro semanas, las incluye en el informe de costos que acompaña la factura y las revisa en cada control de avance.

**Aviso de fondos.** Un aviso basado en el porcentaje gastado se dispararía aunque el proyecto vaya según el plan: con el plan exacto, el gasto llega al 80 % de los fondos en la semana 27 y al 90 % en la 29. Por eso el aviso se basa en proyecciones. La consultora avisa al cliente cuando ocurra cualquiera de estas dos cosas: (a) el EAC supera los fondos autorizados, o (b) el costo real acumulado más el valor planificado de los dos periodos siguientes supera los fondos autorizados. Con el plan exacto, ninguna de las dos se cumple. El cliente decide en cinco días hábiles. Cada informe de costos muestra además el porcentaje gastado, solo como dato.

**Tabla 26. Umbrales de control por valor ganado**

| Medida | Normal | Análisis | Escalamiento |
| ------ | ------ | -------- | ------------ |
| CPI o SPI | 0,95 o más | Entre 0,90 y 0,95: el director analiza la causa y propone una acción en la reunión semanal; se informa en el informe de costos | Menos de 0,90: el director informa al cliente en dos días hábiles con el EAC y opciones; el cliente decide |
| Retraso en una actividad de la ruta crítica | Menos de 5 días hábiles | 5 días hábiles o más: análisis de causa y acción | Retraso que consumiría más de una semana del margen: el director propone al cliente las medidas de la sección 6.3 |
| EAC frente a los fondos autorizados | EAC dentro de los fondos | Proyección (b) del aviso de fondos: la consultora avisa y, si un riesgo lo explica, pide usar la bolsa | EAC mayor que los fondos: el cliente decide en cinco días hábiles si autoriza la bolsa, reduce alcance o suspende |
| EAC frente al límite | EAC dentro del límite | — | EAC mayor que el límite: modificación escrita del límite o reducción de alcance por control de cambios |

**Quién autoriza.** El director pide; el representante del cliente autoriza o niega por escrito, en tres días hábiles, el uso de la bolsa para un riesgo materializado o para un retraso no atribuible a la consultora, y la decisión se registra en el issue correspondiente. Ampliar el límite exige una modificación del contrato firmada por ambas partes. Si se alcanza el límite sin esa modificación, la consultora no está obligada a seguir trabajando y el cliente no está obligado a reembolsar costos por encima del límite; el plazo se amplía por el tiempo de la suspensión. No hay fondos ilimitados. La alta gerencia (docente y monitor) revisa los informes de costos en cada entrega, pero no autoriza fondos del cliente.

### 6.5 Plan de aseguramiento de la calidad

**Adaptación.** Se usa el proceso 6.3.8 seleccionado en 03a, no 6.2.5 (tabla 12). **Resultado.** El aseguramiento de la calidad (6.3.8) revisa los entregables y sus registros contra los criterios de aceptación, documenta hallazgos y sigue su corrección. Cada incremento termina con su informe de verificación (6.4.9), y la rama 1.7 de la EDT verifica los requisitos de calidad transversales (ACT-08, ACT-34 y ACT-37). Los procesos críticos se ejecutan con la adaptación de [[07c-Proceso-Planificación]], [[07d-Proceso-Diseño]] y [[07e-Proceso-Integración]] y se evalúan con los KPI de la sección 4.2. El plan de calidad de la Entrega 2 completa este aseguramiento: las medidas de calidad de producto y de calidad en uso (sección 8.7) dicen con qué datos se comprueba cada RNF, y la revisión cruzada con lista de verificación (sección 8.6) busca los fallos antes de que lleguen a la integración. Responde I1 (paquete 1.7). El detalle de quién revisa y cómo se escalan las no conformidades está en la sección 8.6. **Implicaciones.** Las evidencias de calidad son las mismas que condicionan las actas y las cuotas del honorario.

### 6.6 Plan de gestión de subcontratistas

**Adaptación y resultado.** **No aplica** para el desarrollo: no se subcontrata software. Para los proveedores de servicios de la tabla 21, la consultora firma un acuerdo con alcance, fecha y entregable. I4 coordina la auditoría de pagos (alcance: módulo de pagos; semanas 27 y 28; informe con hallazgos por severidad y nueva verificación dentro de ACT-37). I3, que prepara el plan de pruebas de accesibilidad (ACT-08), coordina la auditoría de accesibilidad (semanas 29 y 30). La asesoría en Ley 1581 (semanas 3 a 6) la coordina I3, que responde por la seguridad de acceso (RSG-03) y tiene unas 35 h libres en las semanas 3 y 4. Ninguna de las dos asignaciones estaba en el Paso 6; las fija este plan. I5 verifica que las condiciones de servicio de la nube sean compatibles con RNF-03 antes de contratar. _Estado: planificado para ejecución; ningún proveedor está elegido._ **Implicaciones.** Cada factura de estos prestadores es un soporte de costo reconocible (sección 5.2.4).

### 6.7 Plan de cierre del proyecto

**Adaptación y método.** Se separa el cierre técnico del cierre económico, porque la medición mensual y la garantía terminan después del acta de cierre. **Resultado.** El cierre técnico ocurre después del acta de aceptación final y de la operación asistida, con el acta de cierre (ACT-41). Incluye la verificación de lo entregado en H5 (código, accesos y manuales), la transferencia al cliente de las cuentas de los servicios en la nube, el registro de lecciones aprendidas y el archivo de la documentación en el repositorio. El cierre económico es posterior: cuando termina la ventana mensual de disponibilidad, la consultora presenta el informe final de costos, que concilia el anticipo, los costos reembolsados y las penalizaciones, y factura la cuota del cierre. La garantía de noventa días sigue vigente después del cierre y la última cuota del honorario se factura cuando vence; la operación posterior requiere un acuerdo aparte. _Estado: planificado para ejecución._ **Implicaciones.** Hasta el fin de la garantía, la consultora debe tener disponibles a I5 e I3 para los tiempos de respuesta de la sección 9.

---

## 7. Entrega del producto

**Adaptación.** La norma pide cómo se entrega el producto. **Método.** Se tomó la rama 1.8 de la EDT y las actividades ACT-38 y ACT-39. **Resultado.** La entrega sigue el proceso 6.4.10 Transición, después de la validación final del producto completo (ACT-38) y del informe final de la auditoría. Comprende el despliegue en producción, la carga y publicación de los cinco cursos (ACT-39), las comprobaciones de puesta en servicio, la habilitación de pagos reales con la prueba controlada de la sección 4.5, y la entrega al cliente del código fuente (repositorio), los accesos a los servicios configurados y los manuales de usuario y técnico, todo en formato digital. Corresponde a la rama 1.8 de la EDT y al hito H5. _Estado: planificado para ejecución._ Durante la operación asistida (ACT-40), I5 e I3 hacen una sesión guiada con los administradores y educadores del cliente, con los manuales como material, dentro de las horas de esa actividad. No hay capacitación formal (cursos o talleres). **Implicaciones.** La entrega es la condición de la cuota de H5 y del inicio de la garantía.

---

## 8. Planes de procesos de soporte

### 8.1 Supervisión del proyecto y entorno de trabajo

**Adaptación.** La norma pide cómo se supervisa el trabajo y qué normas tiene el entorno. **Método.** Se tomaron las prácticas que el equipo ya usa en GitHub y se agregaron los registros que exige el contrato de costo más honorario fijo. **Resultado.** El equipo trabaja de forma remota con GitHub como espacio compartido y estas normas: una reunión semanal de seguimiento de una hora, que dirige el director; cada artefacto se trabaja en su issue o página y lo revisa un integrante distinto del autor antes de integrarlo; y los acuerdos de la reunión quedan escritos en la wiki. La reunión semanal sigue siempre el mismo orden: avance de las actividades frente al Gantt, bloqueos, KPI de los procesos críticos que se midieron en la semana (sección 8.7), riesgos que cambiaron y acuerdos con responsable y fecha. Esa hora es parte de las 4 h semanales de gestión continua del director ([[06b-Presupuesto-Curva-S]], sección 1.1.1). La tabla 27 define quién registra cada dato, con qué frecuencia, dónde queda y a quién se escala. _Estado: planificado para ejecución._ I1 crea en la semana 1 los tres formatos que exige el contrato, con estos campos mínimos: el **registro de horas** (fecha, integrante, actividad ACT, horas de jornada, categoría «trabajo previsto» o «retrabajo», anomalía o fallo que originó el retrabajo y descripción breve); el **informe de costos** (periodo, horas por integrante y actividad, facturas de prestadores, PV, EV, AC, CPI, SPI, EAC, bolsa usada y saldo del anticipo); y la **solicitud de cambio** (quién la pide, descripción, efecto en alcance, esfuerzo, cronograma, costo y riesgos, y decisión firmada). **Implicaciones.** Sin el registro de horas no hay soporte de costos ni factura.

**Tabla 27. Registros de seguimiento**

| Registro | Quién registra | Frecuencia | Dónde queda la evidencia | Quién decide y a quién se escala |
| -------- | -------------- | ---------- | ------------------------ | -------------------------------- |
| Avance de actividades | Responsable de cada ACT | Semanal, antes de la reunión | Estado del issue `[ACT-XX]` y Roadmap del Project | El director; si se cruza un umbral de la tabla 26, el cliente |
| Horas de jornada por integrante, imputadas a la actividad en curso y clasificadas como trabajo previsto o retrabajo | Cada integrante | Por sesión de trabajo, consolidada cada semana | Hoja de registro de horas en el repositorio, aprobada por el director o, en las horas del director, por otro integrante; resumen semanal por actividad en su issue | El director; las horas por encima de 40 semanales las autoriza el cliente, sin superar el máximo legal |
| Costos no laborales | Director | Cuando llega cada factura | Carpeta de soportes del periodo en el repositorio | El director; los costos fuera de 06b los autoriza el cliente |
| Informe de costos y valor ganado | Director | Cada cuatro semanas, con la factura | Informe en PDF en el repositorio, enviado al cliente | El cliente, con la tabla 26 |
| Solicitudes de cambio | Quien la pide; el director registra el análisis | Cuando ocurre | Issue de la solicitud, con el análisis y la decisión firmada | El cliente y el director |
| Riesgos | Responsable de cada riesgo | En cada control de avance y cuando ocurre algo | Comentario en el issue `[RSG-XX]` | El director; el uso de contingencia lo autoriza el cliente |
| Decisiones | Quien la propone | Cuando ocurre | Issue de la actividad o página de la wiki (sección 8.2) | Según la tabla 28 |
| No conformidades y defectos | Quien los encuentra | Cuando ocurre | Issue con severidad, responsable y fecha | El director; los críticos se informan al cliente |
| Disponibilidad | I5 | Continua en producción; informe al final de cada medición | Datos del servicio de monitoreo e informe en el repositorio | El director; el cliente recibe el informe |
| KPI de los procesos críticos | Responsable de cada KPI (tabla 33) | La de cada KPI | Comentario en el issue de la actividad medida, con los valores del numerador y el denominador | El director; un umbral cruzado abre un ciclo PDCA en un issue propio |
| Fallos de diseño y unidades de integración | Quien revisa el diseño o hace la integración | Cuando ocurre | Issue de la anomalía, con la fecha de la primera observación y el elemento afectado | El responsable del proceso |
| Medidas de calidad de producto y en uso | La ejecuta quien hace la prueba o la medición (por ejemplo, I5 la disponibilidad); la consolida el asignado del issue CAR de su característica | En el momento de cada medida (tablas 36 y 37) | Comentario en el issue MED y anexo del informe de pruebas | El director; un incumplimiento se registra como defecto (sección 8.7) |

### 8.2 Gestión de decisiones

**Adaptación.** El proceso 6.3.3 no se seleccionó en el Paso 3. **Método y resultado.** Este plan aplica una práctica mínima, sin seleccionar el proceso: las decisiones importantes se registran con las alternativas, el criterio usado y el resultado. Los criterios generales son el cumplimiento de los requisitos, el costo, el plazo, el riesgo y si la decisión se puede revertir. _Estado: planificado para ejecución._ **Implicaciones.** Las decisiones económicas y comerciales son del cliente, aunque las proponga la consultora.

**Tabla 28. Categorías de decisiones**

| Categoría | Ejemplos | Quién decide | Dónde se registra |
| --------- | -------- | ------------ | ----------------- |
| Técnica | Decisiones de arquitectura, forma de pago, comprobaciones del monitoreo | El responsable del área (I3 en arquitectura, I4 en pagos, I5 en monitoreo), revisado por otro integrante | Issue de la actividad, con la decisión de diseño de [[07d-Proceso-Diseño]] |
| Comercial | Elección de la pasarela, cuya cuenta y comisiones son del cliente | La consultora entrega su recomendación, con los criterios de 07d, a más tardar el segundo día hábil de ACT-04; el cliente la aprueba por escrito en dos días hábiles, antes de que termine ACT-04 (4,33 días) y empiece ACT-05 | Issue de ACT-04 y aprobación escrita del cliente |
| Alcance | Cambios a la línea base; diferir RF-28, RF-30 y RF-20 | Cliente y director | Solicitud de cambio (sección 6.2) |
| Económica | Uso de contingencia, ampliación de fondos o del límite, horas extra | Cliente, a solicitud del director | Issue del riesgo o modificación del contrato |
| Personal | Redistribución de tareas, reemplazo por ausencia | Director | Acta de la reunión semanal |
| Aceptación | Aprobar H1, actas de incremento, aceptación final y cierre | Cliente | Actas firmadas en el repositorio |

### 8.3 Gestión de riesgos

**Adaptación.** La gestión de riesgos adapta el proceso 6.3.4 de la ISO/IEC/IEEE 12207:2017 y el área RSKM del CMMI ([[05a-Intro-Gestion-Riesgos]]): se identifican los riesgos, se valoran cualitativamente su probabilidad y su impacto, se elige una respuesta y se prepara un plan de acción. El Paso 5 excluyó los umbrales de aceptación, la gestión del perfil y el seguimiento continuo. El cronograma del Paso 6 agregó una reevaluación del registro en cada control de avance; este plan la mantiene como práctica adicional. **Método.** Cada riesgo es un issue `[RSG-XX]` en la vista Registro de Riesgos. La reserva de cada riesgo es su valor monetario esperado ([[06b-Presupuesto-Curva-S]], sección 2.1). **Resultado.** Tabla 29.

**Tabla 29. Registro de riesgos**

| ID | Riesgo (título del issue) | Prob. | Impacto | Responsable | Contingencia (COP) | Cláusula del contrato |
| -- | ------------------------- | ----- | ------- | ----------- | ------------------ | --------------------- |
| RSG-01 | Fallos de integración que impidan completar los flujos entre módulos | Media | Alto | I3 | 2.880.000 | 4 y 8 (P4) |
| RSG-02 | Procesamiento incorrecto de confirmaciones de pago | Media | Alto | I4 | 2.560.000 | 4, 8 (P5), 11 y 12 |
| RSG-03 | Acceso a información o funciones sin autorización | Media | Alto | I3 | 1.600.000 | 4 y 10 |
| RSG-04 | Incorporación de cambios no evaluados que amplíen el trabajo comprometido | Media | Alto | I1 | 3.840.000 | 5 |
| RSG-05 | Ausencia temporal de un integrante que retrase tareas dependientes | Media | Medio | I1 | 1.120.000 | 8 (P6) |
| RSG-06 | Interrupción de servicios externos que impida utilizar la beta (la causa del issue son el alojamiento y la base de datos en la nube) | Media | Alto | I5 | 1.280.000 | 4, 6 y 8 (P11) |
| RSG-07 | Contenidos incompletos que impidan publicar los cinco cursos previstos | Media | Alto | I2 | 1.920.000 | 6 y 8 (C3 y P7) |
| RSG-08 | Subestimación del esfuerzo que reduzca el tiempo de pruebas y correcciones | Media | Alto | I1 | 4.800.000 | 6 (margen y riesgos materializados), 7.1, 7.5 y 7.6 |
| RSG-09 | Hallazgos críticos o altos en la auditoría externa | Media | Alto | I4 | 7.060.000 | 4, 7.6 y 12 |
| RSG-10 | Proveedor de pasarela por definir o cambiado | Media | Alto | I4 | 2.240.000 | 4 (pagos reales), 7.6 y 8 (P8, C2 y C5) |
| | **Bolsa de contingencia** | | | | **29.300.000** | |

RSG-01 a RSG-08 son los riesgos del Paso 5. RSG-09 y RSG-10 los identificó el Paso 6 al construir la reserva de contingencia: su valoración (probabilidad media, impacto alto) y su costo están en la hoja del Paso 6, y la matriz RACI ya los incluía en la gestión de riesgos. La versión 1.0 del plan los incorporó a la línea base de riesgos, con el mismo formulario de issue que los demás y con I4 como responsable, porque los dos vienen del módulo de pagos (decisión B6). Su significado no cambia el de RSG-02, que sigue siendo el procesamiento de confirmaciones de pago: RSG-09 trata el resultado de la auditoría y RSG-10, la elección de la pasarela. El responsable de cada riesgo es el asignado de su issue.

**Seguimiento.** Cada responsable revisa su riesgo en cada control de avance (ACT-09, ACT-17, ACT-24 y ACT-35) y comenta en el issue si cambió. Cuando un riesgo de impacto alto se materializa, el director avisa al cliente en dos días hábiles y, si hace falta, pide el uso de su contingencia (sección 6.4). _Estado: planificado para ejecución._ **Implicaciones.** Con costo más honorario fijo, la contingencia es dinero del cliente: no se gasta sin su autorización, y lo que no se usa no se factura.

### 8.4 Gestión de la configuración

**Adaptación y método.** Se usa el proceso 6.3.5 con Git y GitHub, que el equipo ya usa. **Resultado.** Los requisitos, el código, la configuración y la documentación se versionan en Git y GitHub (6.3.5). En el repositorio del curso, una regla activa ya impide borrar la rama principal y reescribir su historial; en ACT-06 se agregará la exigencia de *pull request* aprobado. Cada incremento entregado se identifica con una etiqueta de versión (v0.1 a v0.3 para los incrementos y v1.0 para la beta), y los anexos del contrato con la etiqueta de la firma. Las líneas base de requisitos y riesgos se mantienen en los issues, cuyo historial registra cada cambio; un cambio a una línea base solo se aplica si fue aprobado (sección 6.2). I5 revisa en cada hito que lo desplegado coincida con la versión etiquetada. _Estado: planificado para ejecución._ **Implicaciones.** Las etiquetas identifican qué versión de los anexos y del producto se aceptó.

### 8.5 Gestión de la información

#### 8.5.1 Documentación

**Adaptación y resultado.** La documentación vive en la wiki y los registros en los issues y el Project (6.3.6). Cada página tiene historial con autor y fecha. Los documentos contractuales (contrato, actas, informes de costos y versiones aprobadas de este plan) se archivan además en PDF en el repositorio. Acceden el equipo, el docente y el monitor; el cliente recibe los documentos según la tabla 30. _Estado: resultado de la planificación para la wiki; planificado para ejecución para los documentos contractuales._

#### 8.5.2 Comunicación y difusión

**Tabla 30. Comunicaciones**

| Interesado | Qué recibe | Frecuencia | Canal | Responsable |
| ---------- | ---------- | ---------- | ----- | ----------- |
| Cliente (representante) | Informe de avance: hitos, riesgos, cambios y margen consumido | Cada dos semanas | Correo e informe en PDF | Director |
| Cliente (representante) | Informe de costos y valor ganado, con la factura del periodo | Cada cuatro semanas | Correo e informe en PDF | Director |
| Cliente (representante) | Aviso de riesgo materializado, de umbral cruzado de la tabla 26 o de fondos (sección 6.4) | Cuando ocurre, en dos días hábiles | Correo | Director |
| Cliente y usuarios piloto | Revisión del incremento y acta | Cierre de cada incremento | Reunión virtual y entorno de pruebas | Director y responsable del incremento |
| Equipo | Avance, bloqueos y decisiones | Semanal | Reunión virtual y wiki | Director |
| Docente y monitor | Plan, contrato, registros e informes de costos | Cada entrega y cuando se requiera | Repositorio y wiki | Director |
| Auditor externo | Alcance y acceso al entorno de pruebas | Antes de la auditoría | Correo | I4 |

La comunicación pública del lanzamiento de la beta la hace el cliente. **Implicaciones.** Los avisos de la tabla 30 corresponden a las obligaciones P1 a P3 del contrato.

### 8.6 Aseguramiento de la calidad

**Adaptación y resultado.** I1 responde por el aseguramiento de la calidad (paquete 1.7) y todos los integrantes ejecutan revisiones. Nadie revisa un entregable del que sea autor. Las no conformidades se registran como issues con un responsable y una fecha; si no se corrigen antes del hito siguiente, se escalan al director y se informan al cliente. El plan está en la sección 6.5.

**Revisión cruzada con lista de verificación (PR-1).** Antes de cerrar una actividad de diseño (ACT-04, ACT-10, ACT-16 y ACT-25), un integrante distinto del autor revisa el diseño o la ficha de interfaz con una lista de verificación: completitud frente a los requisitos de interfaz y a los RNF, y los seis casos de error de la pasarela (confirmación repetida, demorada y fuera de orden, rechazo, formato no previsto y expiración). En la integración, cada unidad tiene una prueba asignada para cada caso de error antes de iniciarla, y su colección de pruebas la revisa un integrante distinto del autor. En ACT-30, que integra las confirmaciones de pago, revisan dos integrantes distintos del autor. Los hallazgos quedan como comentarios en el issue o en el *pull request*, y cada fallo que se descubra después se agrega a la lista. _Estado: planificado para ejecución._ **Implicaciones.** Como I1 no tiene holgura (sección 5.1.2), las revisiones se reparten entre los demás integrantes.

### 8.7 Medición

**Adaptación.** La medición (6.3.7) tiene cuatro partes: el avance y el costo del proyecto frente al plan, las medidas de calidad de producto, las de calidad en uso y los KPI de los procesos críticos. **Método.** Las medidas de gestión son las de [[06a-Intro-Estimacion]], sección 4.7, más el CPI, el SPI y el uso de los fondos. Las de producto y de calidad en uso son las de la Entrega 2 ([[E2-01a-Seleccion-Caracteristicas]], issues `[MED-XX]` y [[E2-02a-Calidad-En-Uso]]). Los KPI están en la sección 4.2. Todo sale de registros que el equipo ya genera (sección 8.1). **Resultado.** Tablas 31, 36 y 37 y el procedimiento de medición del retrabajo. _Estado: resultado de la planificación para el plan de medición; planificado para ejecución para la recolección de datos, que empieza con el proyecto._

**Tabla 31. Medidas de gestión del proyecto**

| Pregunta | Medida | Línea base | Fuente |
| -------- | ------ | ---------- | ------ |
| ¿Se cumple el cronograma? | Actividades cerradas por Milestone; SPI; días de retraso en la ruta crítica; margen consumido | 41 actividades; 166,1 días | Issues, Project y registro de horas |
| ¿Alcanzan los fondos? | Costo real frente al valor planificado; CPI; EAC frente a fondos y límite | Costo estimado 268.308.000; límite 297.608.000 | Registro de horas y facturas |
| ¿Se estimó bien el tamaño? | Horas reales por incremento frente a las estimadas | 3.289 h de construcción | Registro de horas |
| ¿Se mantiene el alcance? | FP o puntos agregados o retirados | 346,5 FP y 216 puntos | Solicitudes de cambio |
| ¿Se consume la contingencia? | Bolsa autorizada y usada por riesgo | 29.300.000 | Issues de riesgo |
| ¿La calidad es suficiente? | Pruebas superadas por incremento; medidas de las tablas 36 y 37 | 100 % de los criterios de aceptación | Informes de pruebas e issues MED |
| ¿Los procesos críticos funcionan? | KPI de la tabla 33 | Metas de la tabla 33 | Registro de horas, issues de actividades y de anomalías |

**Medidas de calidad de producto.** El equipo seleccionó cuatro características de la ISO/IEC 25010:2011 a partir de los RNF: eficiencia de desempeño, usabilidad, fiabilidad y seguridad. Excluyó adecuación funcional, compatibilidad, mantenibilidad y portabilidad porque sus requisitos ya se verifican con los criterios de aceptación y las pruebas de la sección 8.9. Cada característica es un issue `[CAR-XX]` con sus dos medidas `[MED-XX]` como sub-issues, y la vista *Plan de Medición* del Project las agrupa.

**Tabla 36. Medidas de calidad de producto (ISO/IEC 25023:2016)**

| Característica | Medida | Umbral | RNF | Cuándo se mide |
| -------------- | ------ | ------ | --- | -------------- |
| CAR-01 Eficiencia de desempeño | MED-01 Tiempo medio de respuesta (PTb-1-G) | Media de 2 s o menos, y ninguna respuesta por encima de 2 s | RNF-02, RNF-10 | Pruebas de cada incremento que incorpore las funciones y verificación final (ACT-34), con 20 cursos y 50 usuarios concurrentes durante 30 minutos |
| CAR-01 Eficiencia de desempeño | MED-02 Tiempo medio de finalización de carga (PTb-3-G) | Media menor a 3 s, y cada carga menor a 3 s | RNF-01, RNF-10 | Igual que MED-01 |
| CAR-02 Usabilidad | MED-03 Consistencia operacional (UOp-1-G) | 1 en las tareas incluidas | RNF-05 | Revisiones de diseño y pruebas de cada incremento |
| CAR-02 Usabilidad | MED-04 Accesibilidad para usuarios con discapacidad (UAc-1-G) | 1 para cada perfil evaluado, además del 100 % de los criterios WCAG A y AA aplicables | RNF-06 | Pruebas de los incrementos y verificación final (ACT-34), con la auditoría de accesibilidad |
| CAR-03 Fiabilidad | MED-05 Disponibilidad del sistema (RAv-1-G) | 0,995 o más | RNF-03 | Ventana mensual de disponibilidad (tabla 16) |
| CAR-03 Fiabilidad | MED-06 Tiempo medio de inactividad (RAv-2-G) | Menos de 0,005 × T ÷ B por interrupción, y la inactividad total menor a 0,5 % del mes | RNF-04 | Ventana mensual de disponibilidad (tabla 16) |
| CAR-04 Seguridad | MED-07 Control del acceso a datos (SCo-1-G) | 1: ningún dato accesible sin autorización | RNF-09 | Pruebas de seguridad de cada incremento y antes de la aceptación |
| CAR-04 Seguridad | MED-08 Conformidad con las reglas de autenticación (SAu-2-S) | 1: todas las reglas de RF-03 y RNF-08 verificadas | RNF-08 | Pruebas del Incremento 1 (ACT-14) y de la integración del flujo de compra (ACT-30) |

Un resultado que no cumple su umbral se registra como defecto y se corrige según su severidad. Las medidas no crean condiciones de aceptación nuevas: las que corresponden a RNF de la tabla 15 siguen las reglas de la sección 4.5, y MED-05 y MED-06 se miden con el procedimiento de la tabla 16 durante la ventana mensual, que termina después del acta de aceptación final. MED-06 usa T, los minutos del mes, y B, el número de interrupciones no programadas; si no hubo interrupciones, se registra «No aplica» y se comprueba directamente que la inactividad total sea menor al 0,5 %.

**Medidas de calidad en uso.** El equipo seleccionó cuatro de las cinco características de calidad en uso de la ISO/IEC 25010:2011: efectividad, eficiencia, satisfacción y ausencia de riesgo. Excluyó la cobertura del contexto porque el alcance solo incluye la web en los navegadores de RNF-07. Las medidas se aplican sobre tres escenarios de uso: ESC-01, compra e inscripción en un curso de pago con 2FA (estudiante, escritorio); ESC-02, estudio de una lección y presentación de una evaluación (estudiante, móvil); y ESC-03, publicación y edición de material (educador). La muestra piloto es de 15 estudiantes y 5 educadores.

**Tabla 37. Medidas de calidad en uso (ISO/IEC 25022:2016)**

| Medida | Escenarios | Umbral | Periodo piloto | Periodo de la beta |
| ------ | ---------- | ------ | -------------- | ------------------ |
| CU-01 Efectividad: tareas completadas (Ef-1-G) | ESC-01, ESC-02 y ESC-03 | 90 % o más en cada escenario (piloto: 27 de 30 en ESC-01, 14 de 15 en ESC-02 y 5 de 5 en ESC-03) | ACT-33 | Con al menos 10 intentos por escenario |
| CU-02 Eficiencia: tiempo de tarea (Ey-1-G) | ESC-02 | Tiempo promedio de 300 s o menos, con al menos 14 de 15 participantes | ACT-33 | No se mide |
| CU-03 Satisfacción: satisfacción general (SUs-1-G), con SUS | ESC-01, ESC-02 y ESC-03 | 4,0 o más sobre 5 para estudiantes y para educadores, y SUS de 68 o más en cada grupo | ACT-33 | Encuesta de la plataforma (RF-33) |
| CU-04 Ausencia de riesgo: errores con consecuencias económicas (REc-8-G) | ESC-01 | 0 % (0 de 45 transacciones en *sandbox*; 0 % en producción con al menos 10 transacciones) | ACT-33 | Historial de transacciones (RF-26) frente al reporte de la pasarela |

**Quién mide cada periodo.** El periodo piloto lo mide la consultora en las pruebas de aceptación con usuarios piloto, que son el paquete 1.8.3 de la EDT (figura 2). En el cronograma, esa sesión es la revisión del Incremento 3 con usuarios piloto (ACT-33, semana 29): es la tercera sesión con usuarios que presupuesta [[06b-Presupuesto-Curva-S]] y la primera en la que existen los tres escenarios. Ahí se miden CU-01 a CU-03, y también CU-04, porque sus 45 transacciones en *sandbox* son los 30 intentos de compra de los estudiantes piloto más 15 casos de borde (rechazos, confirmaciones demoradas y confirmaciones repetidas). La validación final (ACT-38) usa esos resultados. Los eventos de inicio y fin de flujo y del reproductor de video que necesitan CU-01 y CU-02 se preparan dentro de las horas de pruebas de ACT-31 y ACT-33.

El periodo de la beta ocurre después del cierre del proyecto. E2-02a lo llama «mes 6», un nombre que viene del plazo original de seis meses; en este plan es el primer mes completo de operación después del acta de cierre. Lo mide el cliente con los registros que la plataforma ya ofrece: la encuesta (RF-33), el historial de transacciones (RF-26) y los informes (RF-20). Es el mismo tratamiento que OBJ-02. Con menos datos que la muestra mínima, el resultado se informa como preliminar y no se clasifica frente al umbral (E2-02a, sección 3).

**Procedimiento de medición del retrabajo (KPI-1 de diseño y KPI-2 de integración).** El ciclo PDCA pidió describirlo en esta versión (tabla 35):

1. Desde el primer día de cada actividad de diseño o de integración, cada integrante registra sus horas en la hoja de registro de horas con la categoría «trabajo previsto» o «retrabajo». Si es retrabajo, anota el fallo o la anomalía que lo originó. Los criterios para clasificar una hora son los de [[E2-03c-KPI-Diseño]], sección 4.1, y [[E2-03d-KPI-Integracion]], sección 4.2.
2. El responsable del KPI (I3) revisa las horas de integración cada semana y las consolida al cierre de cada actividad de integración; las de diseño, en cada control de avance y al cierre de cada actividad de diseño. Deja el resultado en el issue de la actividad, con el numerador y el denominador.
3. El KPI se informa en la reunión semanal de seguimiento (sección 8.1). Si el valor está entre la meta y el umbral, pasa a seguimiento. Si cruza el umbral, se abre un ciclo PDCA (sección 4.2).
4. Si no hubo horas de diseño o de integración en el periodo, el KPI se registra como «No aplica», con la causa. Si faltan horas por registrar, se informa como «No calculable por datos incompletos» y no se da por cumplido.

Como el registro de horas es el mismo que soporta las facturas de costos (sección 5.2.4), la categoría no agrega un registro aparte. **Implicaciones.** Las medidas de producto y las del periodo piloto se toman dentro de actividades que ya están en el cronograma, así que no cambian el costo estimado. MED-05 y MED-06 se miden en la ventana mensual, que paga la consultora como parte de la garantía (sección 9), y el periodo de la beta lo mide el cliente. Las horas de retrabajo entran al costo real como las demás horas registradas, dentro de los fondos autorizados. Si superan lo previsto por un riesgo materializado, la consultora pide usar la bolsa (sección 6.4); si vienen de un incumplimiento de la consultora, no son reconocibles (cláusula 7.4 del contrato).

### 8.8 Revisiones y auditorías

**Adaptación y método.** Se reunieron las revisiones del cronograma, las del contrato y las de la alta gerencia. **Resultado.** Tabla 32. **Implicaciones.** Las dos auditorías externas terminan antes de la transición, y sus hallazgos se corrigen en las semanas 30 y 31, antes de ACT-39.

**Tabla 32. Revisiones y auditorías**

| Revisión o auditoría | Momento | Participantes | Estado |
| -------------------- | ------- | ------------- | ------ |
| Revisión de incremento | ACT-15, ACT-23 y ACT-33 | Cliente, usuarios piloto y equipo | Planificado para ejecución |
| Control de avance, reevaluación de riesgos y retrospectiva (PR-3) | ACT-09, ACT-17, ACT-24 y ACT-35 | Equipo, dirigido por el director | Planificado para ejecución |
| Revisión de los KPI | Reunión semanal y controles de avance | Equipo; cada responsable de KPI presenta los suyos | Planificado para ejecución |
| Revisión del informe de costos | Cada cuatro semanas | Director y representante del cliente | Planificado para ejecución |
| Revisión cruzada de artefactos | Antes de integrar cada artefacto y de cada entrega | Un integrante distinto del autor. En este plan, cada sección la revisa un integrante distinto de quien la redactó | Planificado para ejecución |
| Presentación a la alta gerencia | En cada entrega | Docente y monitor, que reciben la entrega (GP 2.10) | Planificado para ejecución |
| Auditoría externa del módulo de pagos | Semanas 27 y 28 (ACT-32), con nueva verificación en ACT-37 | Auditor externo | Planificado para ejecución |
| Auditoría de accesibilidad | Semanas 29 y 30, dentro de ACT-34; corrección de hallazgos en las semanas 30 y 31 | Consultor de accesibilidad, coordinado por I3 | Planificado para ejecución |

### 8.9 Verificación y validación

**Adaptación.** Se aplican 6.4.9 y 6.4.11 de forma acumulada, como dice el Paso 4. **Resultado.** Cada incremento se verifica (6.4.9) contra los criterios de aceptación de sus RF y contra los RNF aplicables, de forma acumulada. En cada incremento, las pruebas de integración cubren los flujos completos entre módulos (inscripción, acceso a contenidos, progreso y certificación), como pide RSG-01. Las pruebas de pagos (ACT-30) cubren pagos aprobados y pendientes, y los seis casos de error de la pasarela: confirmación repetida, demorada y fuera de orden, rechazo, formato no previsto y expiración, como piden RSG-02 y el ciclo PDCA (tabla 35). El diseño de la interfaz de pagos (ACT-04 y ACT-25) define cómo se trata cada caso, y cada unidad de integración tiene una prueba asignada para cada uno antes de iniciarla. La verificación final de RNF-01, RNF-02, RNF-06, RNF-07 y RNF-10 se hace en ACT-34; los RNF de seguridad, en las pruebas de cada incremento y en la auditoría; RNF-11, con la prueba de un cambio representativo. La validación (6.4.11) es parcial en cada revisión con usuarios piloto y completa antes de la transición (ACT-38); en la revisión del Incremento 3 (ACT-33) se miden además las medidas de calidad en uso del periodo piloto (tabla 37). _Estado: planificado para ejecución._ **Implicaciones.** Estas pruebas son la evidencia de las obligaciones P4 y P5 del contrato.

---

## 9. Planes adicionales

**Adaptación.** La norma deja aquí los planes que el proyecto necesita y que no caben en las secciones anteriores. **Resultado.** Dos planes.

**Seguridad y protección de datos.** El tratamiento de datos personales sigue la Ley 1581 de 2012: el cliente es el responsable y la consultora actúa como encargada. La pasarela captura los datos de tarjeta, de modo que TechEdu no los almacena (RNF-12); el acceso y la compra exigen 2FA; las comunicaciones de pago usan TLS 1.2 o superior y los datos sensibles se cifran en reposo (RNF-08, RNF-09, RNF-13, RNF-14). PCI DSS aplica a TechEdu como comercio que acepta tarjetas. El cuestionario de autoevaluación depende de la integración: SAQ A si la página de pago la sirve por completo la pasarela, o SAQ A-EP si la página de TechEdu interviene en la captura. Se define al elegir la pasarela; lo diligencia el cliente con apoyo de I4. _Estado: planificado para ejecución._

**Soporte y garantía.** Durante noventa días calendario después del acta de aceptación final, la consultora corrige sin costo para el cliente los defectos del software frente al Anexo 1, con los tiempos de la cláusula 11 del contrato: 4 horas hábiles de respuesta y 2 días hábiles de corrección para defectos críticos (pagos, acceso no autorizado o plataforma caída), 1 y 5 días hábiles para los altos, y la siguiente versión acordada para los medios y bajos. La garantía la paga la consultora con su honorario: no es costo reconocible. Para respaldarla, la última cuota del honorario (10 %, COP 2.976.080) se paga al vencer la garantía. **Esfuerzo estimado:** 64 h, 32 de I3 y 32 de I5 (unas 2,5 h por persona y por semana durante las trece semanas de la garantía), más 8 h de I5 para el informe de la medición mensual. Las 64 h incluyen la operación de la plataforma durante la ventana mensual. El servicio de monitoreo usa un plan sin costo. A la tarifa del proyecto, las 72 h son COP 2.880.000, el 9,7 % del honorario. Es una estimación de este plan: el proyecto no tiene datos históricos de defectos, y si la garantía consume más, la diferencia la asume la consultora. I3 e I5 están disponibles en horario hábil durante los noventa días. _Estado: planificado para ejecución._ **Implicaciones.** Es la cláusula 11 del contrato.


---

## Anexo A. Conciliación de esfuerzo y costo

**Qué se hizo.** La hoja `Paso6_Estimacion_Cronograma_Presupuesto.xlsx` de la wiki guarda fórmulas sin valores calculados. Para este anexo se recalculó con una herramienta que evalúa sus fórmulas, sin cambiar ningún dato, y se compararon los totales con [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]]: la duración (166,1 días), la desviación (7,73 días), el costo de la red (229.808.000), el costo no laboral (33.060.000), la contingencia (29.300.000) y el presupuesto total (327.368.800) coinciden con lo publicado.

**Tabla A.1. Reglas de la hoja del Paso 6**

| Cifra | Fórmula de la hoja |
| ----- | ------------------ |
| Duración esperada de una actividad | (O + 4M + P) ÷ 6, en días hábiles |
| Horas productivas de una actividad | FTE × duración esperada × 6,8 h |
| Horas pagadas y costo de una actividad | FTE × duración esperada × 8 h × 40.000 COP/h |
| Duraciones de las actividades derivadas de puntos de función | Horas adoptadas ÷ (FTE × 6,8 h), escritas como valores, no como fórmulas |
| Capacidad | 5 integrantes × 40 h × semanas × 0,80 |
| Gestión continua | 136 h × 40.000 COP/h, fuera de la red |

**Tabla A.2. Esfuerzo y costo por paquete de la EDT**

| Paquete | Horas productivas | Horas pagadas | Costo laboral (COP) | % |
| ------- | ----------------- | ------------- | ------------------- | - |
| 1.1 Gestión del proyecto (actividades) | 74,8 | 88,0 | 3.520.000 | 1,5 % |
| 1.2 Base inicial del producto (requisitos) | 129,2 | 152,0 | 6.080.000 | 2,6 % |
| 1.3 Arquitectura y diseño inicial acotado | 439,7 | 517,3 | 20.693.333 | 9,0 % |
| 1.4 Incremento 1 | 594,9 | 699,9 | 27.994.667 | 12,2 % |
| 1.5 Incremento 2 | 1.107,5 | 1.303,0 | 52.120.000 | 22,7 % |
| 1.6 Incremento 3 | 1.983,9 | 2.334,0 | 93.360.000 | 40,6 % |
| 1.7 Aseguramiento de calidad | 217,6 | 256,0 | 10.240.000 | 4,5 % |
| 1.8 Despliegue y operación | 335,8 | 395,0 | 15.800.000 | 6,9 % |
| **Total de la red** | **4.883,4** | **5.745,2** | **229.808.000** | **100 %** |
| Gestión continua del director | 136,0 | 136,0 | 5.440.000 | |
| **Total laboral** | **5.019,4** | **5.881,2** | **235.248.000** | |

**Tabla A.3. Actividades del cronograma.** Duración, dedicación y costo según la hoja recalculada. Las semanas son de inicio y fin; la holgura está en días hábiles.

| ACT | Actividad | Paquete | Semanas | Duración esperada (días) | FTE | Responsables (FTE) | Horas productivas | Horas pagadas | Costo (COP) | Holgura (días) |
| --- | --------- | ------- | ------- | ------------------------ | --- | ------------------ | ----------------- | ------------- | ----------- | -------------- |
| ACT-01 | Consolidar, corregir y aprobar la línea base de requisitos | 1.2 | 1 a 2 | 6,33 | 3,00 | I1 (1,0), I2 (1,0), I3 (1,0) | 129,2 | 152,0 | 6.080.000 | 0 (crítica) |
| ACT-02 | Definir la arquitectura modular (MOD-01…08, integraciones) | 1.3 | 2 a 3 | 5,33 | 3,00 | I3 (1,0), I4 (1,0), I5 (1,0) | 108,8 | 128,0 | 5.120.000 | 0 (crítica) |
| ACT-03 | Prototipo UX/UI validado con usuarios | 1.3 | 2 a 4 | 10,33 | 1,50 | I1 (1,0), I2 (0,5) | 105,4 | 124,0 | 4.960.000 | 1,3 |
| ACT-04 | Diseño de integraciones (pasarela, correo, multimedia, informes) | 1.3 | 3 a 4 | 4,33 | 2,00 | I4 (1,0), I5 (1,0) | 58,9 | 69,3 | 2.773.333 | 0 (crítica) |
| ACT-05 | Prueba de la pasarela en sandbox (1.3.4) | 1.3.4 | 4 a 5 | 5,83 | 2,00 | I4 (1,0), I5 (1,0) | 79,3 | 93,3 | 3.733.333 | 0,5 |
| ACT-06 | Preparar entornos de desarrollo, pruebas y CI | 1.3 | 4 a 5 | 4,17 | 1,00 | I3 (1,0) | 28,3 | 33,3 | 1.333.333 | 0 (crítica) |
| ACT-07 | Modelo de datos y diseño global de componentes | 1.3 | 4 a 5 | 4,33 | 2,00 | I2 (1,0), I1 (1,0) | 58,9 | 69,3 | 2.773.333 | 1,3 |
| ACT-08 | Plan de pruebas y matriz de compatibilidad | 1.7 | 5 a 5 | 4,17 | 1,00 | I3 (1,0) | 28,3 | 33,3 | 1.333.333 | 0 (crítica) |
| ACT-09 | Cierre de Etapa 0: control de avance y reevaluación de riesgos | 1.1 | 5 a 5 | 2,00 | 2,00 | I1 (1,0), I2 (1,0) | 27,2 | 32,0 | 1.280.000 | 0,5 |
| ACT-10 | Diseño detallado del Incremento 1 | 1.4 | 5 a 6 | 2,50 | 5,00 | I1 (1,0), I2 (1,0), I3 (1,0), I4 (1,0), I5 (1,0) | 85,0 | 100,0 | 4.000.000 | 0 (crítica) |
| ACT-11 | Acceso: registro, autenticación y 2FA (MOD-01) | 1.4.1 | 6 a 8 | 9,58 | 1,70 | I3 (1,0), I2 (0,7) | 110,8 | 130,3 | 5.213.333 | 0,3 |
| ACT-12 | Catálogo, búsqueda e inscripción gratuita (MOD-02) | 1.4.2 | 6 a 8 | 9,25 | 1,80 | I2 (0,3), I5 (0,5), I1 (1,0) | 113,2 | 133,2 | 5.328.000 | 0,7 |
| ACT-13 | Administración de cursos (RF-18) | 1.4.3 | 6 a 8 | 9,92 | 1,50 | I4 (1,0), I5 (0,5) | 101,2 | 119,0 | 4.760.000 | 0 (crítica) |
| ACT-14 | Integración y pruebas del Incremento 1 | 1.4.4 | 8 a 9 | 4,17 | 5,00 | I3 (1,0), I2 (1,0), I4 (1,0), I5 (1,0), I1 (1,0) | 141,7 | 166,7 | 6.666.667 | 0 (crítica) |
| ACT-15 | Revisión con cliente y usuarios piloto (Incremento 1) | 1.4.4 | 9 a 9 | 3,17 | 2,00 | I4 (1,0), I5 (1,0) | 43,1 | 50,7 | 2.026.667 | 86,8 |
| ACT-16 | Diseño detallado del Incremento 2 | 1.5 | 9 a 10 | 7,75 | 3,00 | I1 (1,0), I2 (1,0), I3 (1,0) | 158,1 | 186,0 | 7.440.000 | 0 (crítica) |
| ACT-17 | Control de avance y reevaluación de riesgos (cierre Inc. 1) | 1.1 | 9 a 10 | 2,00 | 0,50 | I4 (0,5) | 6,8 | 8,0 | 320.000 | 118,0 |
| ACT-18 | Recepción y revisión de materiales de los 5 cursos | 1.8 | 9 a 13 | 20,83 | 0,25 | Sin responsable en la hoja; este plan: I2 coordina, I4 e I5 revisan | 35,4 | 41,7 | 1.666.667 | 86,8 |
| ACT-19 | Contenidos y actividades (MOD-03) | 1.5.1 | 10 a 14 | 19,08 | 1,60 | I2 (1,0), I3 (0,6) | 207,6 | 244,3 | 9.770.667 | 0 (crítica) |
| ACT-20 | Foros y retroalimentación (MOD-04) | 1.5.2 | 10 a 14 | 18,17 | 1,70 | I5 (1,0), I4 (0,7) | 210,0 | 247,1 | 9.882.667 | 0,9 |
| ACT-21 | Evaluaciones, resultados y progreso (MOD-05) | 1.5.3 | 10 a 14 | 18,75 | 1,70 | I3 (0,4), I4 (0,3), I1 (1,0) | 216,8 | 255,0 | 10.200.000 | 0,3 |
| ACT-22 | Integración y pruebas del Incremento 2 | 1.5.4 | 14 a 16 | 8,00 | 5,00 | I3 (1,0), I2 (1,0), I4 (1,0), I5 (1,0), I1 (1,0) | 272,0 | 320,0 | 12.800.000 | 0 (crítica) |
| ACT-23 | Revisión con cliente y usuarios piloto (Incremento 2) | 1.5.4 | 16 a 16 | 3,17 | 2,00 | I1 (1,0), I2 (1,0) | 43,1 | 50,7 | 2.026.667 | 0 (crítica) |
| ACT-24 | Control de avance y reevaluación de riesgos (cierre Inc. 2) | 1.1 | 16 a 17 | 2,00 | 0,50 | I1 (0,5) | 6,8 | 8,0 | 320.000 | 0 (crítica) |
| ACT-25 | Diseño detallado del Incremento 3 | 1.6 | 17 a 18 | 8,42 | 5,00 | I1 (1,0), I2 (1,0), I3 (1,0), I4 (1,0), I5 (1,0) | 286,2 | 336,7 | 13.466.667 | 0 (crítica) |
| ACT-26 | Certificación (MOD-06) | 1.6.1 | 18 a 25 | 32,42 | 0,50 | I1 (0,5) | 110,2 | 129,7 | 5.186.667 | 9,3 |
| ACT-27 | Administración e informes y configuración de modalidad (MOD-07) | 1.6.2 | 18 a 22 | 18,75 | 1,00 | I2 (0,5), I1 (0,5) | 127,5 | 150,0 | 6.000.000 | 8,0 |
| ACT-28 | Compras y pagos con pasarela e inscripción tras el pago (MOD-08) | 1.6.3 | 18 a 25 | 34,42 | 3,50 | I4 (1,0), I3 (1,0), I5 (1,0), I2 (0,5) | 819,1 | 963,7 | 38.546.667 | 0 (crítica) |
| ACT-29 | Encuesta de satisfacción (RF-33) | 1.6.4 | 22 a 25 | 15,00 | 1,00 | I2 (0,5), I1 (0,5) | 102,0 | 120,0 | 4.800.000 | 8,0 |
| ACT-30 | Integración y pruebas del módulo de compras y pagos (MOD-08) | 1.6.5 | 25 a 27 | 7,33 | 4,00 | I4 (1,0), I3 (1,0), I5 (1,0), I2 (1,0) | 199,5 | 234,7 | 9.386.667 | 0 (crítica) |
| ACT-31 | Integración y pruebas del resto del Incremento 3 | 1.6.5 | 27 a 29 | 9,17 | 4,50 | I3 (1,0), I2 (1,0), I4 (1,0), I5 (1,0), I1 (0,5) | 280,5 | 330,0 | 13.200.000 | 0 (crítica) |
| ACT-32 | Auditoría externa del módulo de pagos | 1.7 | 27 a 28 | 8,83 | 0,50 | I1 (0,5) | 30,0 | 35,3 | 1.413.333 | 6,5 |
| ACT-33 | Revisión con cliente, usuarios piloto y medición SUS (Incremento 3) | 1.6.5 | 29 a 29 | 4,33 | 2,00 | I1 (1,0), I2 (1,0) | 58,9 | 69,3 | 2.773.333 | 0,7 |
| ACT-34 | Verificación final de RNF: rendimiento, escalabilidad, accesibilidad (WCAG 2.1 AA) y compatibilidad | 1.7 | 29 a 30 | 6,17 | 2,50 | I5 (1,0), I3 (1,0), I4 (0,5) | 104,8 | 123,3 | 4.933.333 | 0 (crítica) |
| ACT-35 | Control de avance y reevaluación de riesgos (cierre Inc. 3) | 1.1 | 29 a 30 | 2,00 | 0,50 | I1 (0,5) | 6,8 | 8,0 | 320.000 | 19,5 |
| ACT-36 | Verificar procedimiento de respaldo y recuperación | 1.8 | 29 a 30 | 2,17 | 1,00 | I2 (1,0) | 14,7 | 17,3 | 693.333 | 0,7 |
| ACT-37 | Corrección de hallazgos de la auditoría (margen previsto) | 1.7 | 30 a 31 | 5,33 | 1,50 | I4 (1,0), I3 (0,5) | 54,4 | 64,0 | 2.560.000 | 0 (crítica) |
| ACT-38 | Validación final del producto completo | 1.8 | 30 a 31 | 4,33 | 3,00 | I1 (1,0), I2 (1,0), I3 (0,5), I5 (0,5) | 88,4 | 104,0 | 4.160.000 | 0,7 |
| ACT-39 | Transición: despliegue en producción y carga de los 5 cursos | 1.8 | 31 a 32 | 4,33 | 3,00 | I5 (1,0), I2 (1,0), I3 (1,0) | 88,4 | 104,0 | 4.160.000 | 0 (crítica) |
| ACT-40 | Operación y mantenimiento de la beta | 1.8 | 32 a 33 | 8,00 | 2,00 | I5 (1,0), I3 (1,0) | 108,8 | 128,0 | 5.120.000 | 0 (crítica) |
| ACT-41 | Cierre del proyecto y acta de entrega de la beta | 1.1 | 33 a 34 | 2,00 | 2,00 | I1 (1,0), I2 (1,0) | 27,2 | 32,0 | 1.280.000 | 0 (crítica) |
| **Total** | | | | | | | **4.883,4** | **5.745,2** | **229.808.000** | |

## Anexo B. Decisiones de este plan y brechas declaradas

### B.1 Decisiones sobre lo que dejaron abierto los Pasos 1 a 7 y la Entrega 2

Al consolidar los Pasos 1 a 7 (versión 1.0) y el plan de calidad de la Entrega 2 (versión 2.0) aparecieron cifras que no cuadraban, actividades sin responsable y temas que ninguna página resolvía. Este plan los resolvió con lo que ya estaba en la wiki. La última columna dice qué cambia frente a las páginas anteriores; donde haya diferencia, prevalecen este plan y el contrato.

**Tabla B.1. Decisiones de este plan**

| ID | Tema | Decisión | Por qué | Qué cambia frente a los Pasos 1 a 7 |
| -- | ---- | -------- | ------- | ----------------------------------- |
| B1 | Horas productivas por día | Se mantiene la línea base del Paso 6 (6,8 h/día); el 80 % se trata como sensibilidad (sección 5.1.1, tabla 23, escenario G) | Recalcular rompería la coherencia con 06a, 06b y los 41 issues ACT; la diferencia cabe en el margen y en la bolsa | La nota de la hoja «6,80 = 8 × 0,80» debe leerse como utilización del 85 % en actividades |
| B2 | Jornada de I1 y auditoría de pagos | Nadie registra más de 40 h por semana; la gestión continua del director va dentro de su jornada. I4 responde por la auditoría e I1 hace su seguimiento administrativo (secciones 4.6.3 y 5.1.2) | La hoja sumaba 44 h en 23 semanas y no hay a quién pasar ese trabajo | El costo estimado de I1 queda como techo |
| B3 | Responsable de ACT-18 | I2 coordina con el cliente; I4 e I5 revisan los materiales en las semanas 14 a 17 (sección 5.1.2) | La hoja no tenía responsable y en las semanas 11 a 13 nadie tiene horas libres | Usa la holgura de ACT-18 |
| B4 | Gestión continua | Se conserva en el presupuesto (136 h, COP 5.440.000) | Cubre el trabajo de dirección que el contrato exige | Ninguno |
| B5 | Tarifa de 40.000 COP/h | Tarifa horaria reconocible todo incluido, fija y sin utilidad; la utilidad es el honorario (supuesto 7) | El contrato de costo más honorario reembolsa costos; la cifra ya estaba en 06b | 06b la llamaba «tarifa de cobro» |
| B6 | RSG-09 y RSG-10 | Entran a la línea base de riesgos con I4 como responsable; la bolsa es de COP 29.300.000 (sección 8.3) | Ya estaban valorados en el Paso 6 y la matriz RACI los incluía | Se registran como issues con el formulario de riesgo |
| B7 | Responsables de los riesgos | Los de la tabla 29, que vienen de la hoja del Paso 6 | Los issues RSG no tenían asignado | Se asignan en GitHub |
| B8 | Procesos 6.2.5 y 6.1.1 | No se agregan al mapa. El trabajo que ACT-08, 07a y 06a atribuyen a 6.2.5 va en 6.3.8 y 6.4.9; la contratación de servicios aplica la tarea 6 de 6.3.1 b) como práctica adicional (tabla 12) | Mencionar una práctica no es seleccionar un proceso | 06a declaraba la tarea 6 «no se aplica» |
| B9 | Auditorías | La auditoría de accesibilidad va dentro de ACT-34 y sus hallazgos los corrigen I4 e I5 en las semanas 30 y 31, con cargo a la bolsa; la nueva verificación de la auditoría de pagos está en su tarifa (secciones 4.1 y 5.2.2) | 06b presupuesta las dos, pero la hoja no tenía actividad para la de accesibilidad | Ninguno en cifras |
| B10 | Medición de disponibilidad | Puntos de salud por flujo, sin iniciar sesión ni crear órdenes; la paga la consultora con su honorario; la consultora opera la plataforma hasta el fin de la ventana mensual (tabla 16) | Ocho días no son un mes y un ping a una página no prueba flujos | No cambia el presupuesto de 06b |
| B11 | Garantía | 72 h estimadas de I3 e I5, pagadas con el honorario; el último 10 % del honorario se paga al vencer la garantía (sección 9) | La garantía no tenía esfuerzo ni financiación | No cambia el presupuesto de 06b |
| B12 | Anticipo | COP 59.101.332, en una cuenta exclusiva del proyecto y sin póliza (tabla 24) | Sin anticipo, la consultora financiaría hasta 78 millones | Ninguno |
| B13 | Impuestos | IVA y retenciones según la ley vigente en cada factura | La tarifa la fija la ley, no el contrato | Ninguno |
| B14 | Versión de los requisitos | Etiqueta `anexo1-requisitos-v1.0` al firmar; la reemplaza la línea base que el cliente aprueba al terminar ACT-01 | El contrato necesita una versión identificable | Ninguno |
| B15 | Elaboración y revisión del plan | Lo elabora el equipo de la consultora; cada sección la revisa un integrante distinto de quien la redactó; lo mantiene el director | El plan consolida el trabajo de todos los integrantes, y la revisión debe hacerla alguien distinto de quien redactó cada parte | Ninguno |
| B16 | Capacitación de usuarios del cliente | Manuales más una sesión guiada en ACT-40; sin capacitación formal (sección 7) | 04b no la incluía ni la excluía | Nueva exclusión de este plan |
| B17 | Elección de la pasarela | La consultora la recomienda a más tardar el segundo día de ACT-04 y el cliente la aprueba en dos días hábiles, dentro de ACT-04 (tabla 28) | La cuenta y las comisiones son del cliente | Ninguno |
| B18 | Prueba de mantenibilidad (RNF-11) | Se hace en una rama que no se integra ni se despliega (tabla 15) | El issue #95 propone tocar la integración de pagos, que ya estaría auditada | Ninguno |
| B19 | Coordinación de asesorías | I3 coordina la asesoría en Ley 1581 y la auditoría de accesibilidad (sección 6.6) | La hoja no las asignaba | Ninguno |
| B20 | Plazo y precio en las páginas anteriores | Prevalece el plazo de 36 semanas y el contrato de costo más honorario fijo | Así lo pidió el monitor y lo anunció 06a, sección 7 | 04b (OBJ-01), 04c, 05a, 07c y el issue RSG-04 hablan de seis meses; 04c y 06a, sección 2, de un precio comprometido; 06a, secciones 7 y 8, dice «cercana al 90 %», y su tabla da 96 %; y [[E2-02a-Calidad-En-Uso]] llama «mes 6» al periodo de la beta (sección 8.7) |
| B21 | Momento de las medidas de calidad en uso | El periodo piloto, que E2-02a ubica en el paquete 1.8.3 de la EDT, se mide en ACT-33, semana 29 (sección 8.7) | Es la tercera sesión con usuarios piloto que presupuesta 06b y la primera en la que existen los tres escenarios | El paquete 1.8.3 queda asociado a ACT-33 en el cronograma |
| B22 | Periodo de la beta de la calidad en uso | Lo mide el cliente con los registros de RF-20, RF-26 y RF-33 | Ocurre después del cierre del proyecto, como OBJ-02 | E2-02a no decía quién mide ese periodo; este plan se lo asigna al cliente |
| B23 | Lo que estandarizó el ciclo PDCA | Se adopta desde la planificación: escenarios de error en RI-01 durante ACT-01, evaluados con la sección 6.2 como pedía el ciclo, regla de confirmaciones en el diseño de pagos, prueba por caso de error en cada unidad y revisión de la colección de pruebas (tabla 35) | El ciclo es simulado; aplicar sus lecciones antes evita el retrabajo que mostró | RI-01, 07d y 07e quedan descritos así en este plan |
| B24 | Registro del retrabajo | Se registra en la misma hoja de horas que soporta las facturas, con una columna de categoría, y cada semana se deja un resumen en el issue de la actividad (sección 8.7) | Un solo registro sirve para los costos y para los KPI | E2-05a registraba las horas directamente en el issue; el issue queda con el resumen |
| B25 | Responsables de los KPI | I1 para planificación; I3 para diseño e integración (tabla 33) | Son los puntos de vista de cada objetivo GQM y los roles de la tabla 18 | Ninguno |

### B.2 Brechas declaradas

Son secciones de la norma que el proyecto todavía no cubre. Se declaran en lugar de omitirlas.

**Tabla B.2. Brechas declaradas**

| Sección | Brecha | Por qué | Cómo se cubrirá |
| ------- | ------ | ------- | --------------- |
| 5.1.4 Plan de capacitación del personal | No hay plan formal; dos necesidades se cubren con estudio autónomo en ACT-04 y ACT-08 | GP 2.5 se excluyó en los ejercicios de adaptación de los Pasos 2, 4, 5 y 6, y las prácticas de la Entrega 2 tampoco exigen capacitación formal | Se mantiene el estudio autónomo dentro de las actividades |
| 8.2 Gestión de decisiones | Solo hay una práctica mínima de registro (tabla 28) | El proceso 6.3.3 no se seleccionó en el Paso 3 | Se mantiene la práctica mínima; no se planea seleccionar el proceso |
