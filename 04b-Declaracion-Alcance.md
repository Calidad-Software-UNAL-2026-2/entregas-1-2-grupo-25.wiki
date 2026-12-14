# Declaración de alcance y EDT

Base normativa. Tareas 1 (objetivos y restricciones), 2 (alcance) y 4 (EDT) de la actividad a) Definir el proyecto del proceso 6.3.1 Planificación del proyecto de la ISO/IEC/IEEE 12207:2017, con las prácticas SP 1.1 Estimar el alcance del proyecto y SP 1.2 Estimar atributos de las tareas y de los productos del área PP del CMMI (ver [[04a-Tailoring-Normativo-Planificacion-Proyecto]]). La tarea 3 (modelo de ciclo de vida) se documenta en [[04c-Modelo-Ciclo-Vida]].

Fuentes. Modelo verbal TechEdu, su extensión con la oferta mixta de cursos gratuitos y de pago ([[01-Extension-Modelo-Verbal]]) y los requisitos del Paso 2 (MOD-00 a MOD-08, RF-01 a RF-33, RNF-01 a RNF-15, RI-01 a RI-08, ver [[02e-Requisitos-Interfaz]]). Lo marcado como [supuesto] es una interpretación del equipo ante una ambigüedad del enunciado.

## 4.1 Objetivos del proyecto

| ID | Objetivo | Indicador de cumplimiento |
| --- | --- | --- |
| OBJ-01 | Lanzar la versión beta en el plazo acordado | Beta en producción a más tardar en la semana 34 y acta de cierre presentada a más tardar en la semana 36, con al menos 5 cursos publicados. El modelo verbal pedía seis meses; la estimación del Paso 6 mostró que el alcance no cabe en ese plazo ([[06a-Intro-Estimacion]], sección 7) y el plan adoptó 36 semanas ([[08a-PMP]], sección 1.1.1). |
| OBJ-02 | Favorecer la finalización de cursos (N-4) | Tasa de finalización ≥ 70 % entre los inscritos durante la beta. |
| OBJ-03 | Ofrecer una experiencia usable y accesible (RNF-05, RNF-06) | SUS ≥ 68 y conformidad con WCAG 2.1 nivel AA. |
| OBJ-04 | Asegurar una operación confiable y rápida (RNF-01 a RNF-04) | Disponibilidad ≥ 99,5 %, inactividad no programada < 0,5 % mensual, respuesta ≤ 2 s y carga de páginas principales < 3 s. |
| OBJ-05 | Proteger la información y los pagos (RNF-08, RNF-09, RNF-12 a RNF-15) | 2FA activa, datos sensibles cifrados, ningún dato de tarjeta en TechEdu y cero hallazgos críticos o altos en la auditoría externa de pagos. |
| OBJ-06 | Sostener la operación con la oferta mixta (N-6) | Flujo de compra completo en la beta: carrito, pago, inscripción automática, recibo, reembolso y registro de regalías. |
| OBJ-07 | Medir la satisfacción de los usuarios (N-5) | Encuesta aplicada en TechEdu (RF-33) y resultados consolidados por el equipo al cierre de la beta. |
| OBJ-08 | Cumplir el plan del proyecto | Índices de desempeño de costo y de cronograma dentro de los umbrales de control y costo final dentro del límite de costos reconocibles ([[08a-PMP]], secciones 5.2.4 y 6.4). |

## 4.2 Restricciones del proyecto

| Tipo | Restricción |
| --- | --- |
| Gestión | 36 semanas desde el inicio del proyecto: la beta en producción a más tardar en la semana 34 y el acta de cierre a más tardar en la semana 36. El modelo verbal fijaba seis meses; el plazo se amplió con la estimación del Paso 6. La operación asistida dura ocho días hábiles después de la puesta en producción ([[08a-PMP]] y [[08b-Contrato]]). Un equipo de cinco integrantes y un contrato de costo más honorario fijo con límite de costos, construido con el presupuesto del Paso 6. |
| Tecnología | React (frontend), Node.js (backend) y MongoDB en la nube (RI-02), fijados por el modelo verbal, con una arquitectura modular alineada con MOD-01 a MOD-08 (RNF-10, RNF-11). |
| Calidad | Los umbrales de rendimiento, disponibilidad, usabilidad y compatibilidad del Paso 2 (RNF-01 a RNF-07). [supuesto] Compatibilidad con las dos últimas versiones de Chrome, Firefox, Edge y Safari, de escritorio y móviles. |
| Servicios externos | Cobros y reembolsos por una pasarela de pagos (RI-01); contenido multimedia (RI-03) y correo transaccional (RI-04) mediante servicios externos. |
| Normativa | WCAG 2.1 (RNF-06); [supuesto] nivel AA, porque el enunciado no lo precisa. [supuesto] Tratamiento de datos personales según la Ley 1581 de 2012 (Colombia). |
| Seguridad | 2FA en el acceso y la compra (RF-03, RNF-08), cifrado en tránsito con TLS 1.2 o superior y en reposo (RNF-09, RNF-13, RNF-14). Los datos de tarjeta los gestiona solo la pasarela (RNF-12). |

## 4.3 Qué entra en el alcance

La versión beta de TechEdu, con los módulos del Paso 2:

- MOD-01 Registro y acceso: registro, autenticación mediante un proveedor externo (RI-05) y doble factor (RF-01 a RF-03, RNF-08).
- MOD-02 Catálogo e inscripción: catálogo con modalidad y precio, búsqueda e inscripción gratuita o tras el pago (RF-04 a RF-06).
- MOD-03 Contenidos y actividades: gestión de contenido por el educador, lecciones en video y ejercicios (RF-07 a RF-10).
- MOD-04 Interacción y retroalimentación: foros y retroalimentación a estudiantes y educadores (RF-11 a RF-14, RF-31).
- MOD-05 Evaluaciones y progreso: pruebas, resultados y avance (RF-15, RF-16, RF-32).
- MOD-06 Certificación: certificado al finalizar un curso (RF-17).
- MOD-07 Administración e informes: gestión de cursos, actividad estudiantil, informes y configuración de modalidad y precio (RF-18 a RF-21), y aplicación de la encuesta de satisfacción (RF-33).
- MOD-08 Compras y pagos: carrito, pasarela, recibos, transacciones, reembolsos, cupones y regalías (RF-22 a RF-30).
- MOD-00 Transversal: requisitos de calidad comunes (RNF-01 a RNF-07 y RNF-09 a RNF-11).
- Integraciones RI-01 a RI-05 y RI-08.
- Aseguramiento de calidad, incluida la auditoría externa del módulo de pagos (RNF-15).
- Despliegue de la beta, carga de los cinco cursos iniciales y entrega de la documentación técnica y de usuario. El alcance incluye la operación asistida de la beta durante ocho días hábiles, desde su puesta en producción hasta el cierre del proyecto. Sus criterios de cierre están en [[08a-PMP]], sección 4.5, y en [[08b-Contrato]], cláusula 4.

## 4.4 Qué no entra en el alcance

- Aplicaciones móviles nativas: se usa una web responsiva.
- Producción del contenido de los cursos [supuesto]: lo aportan el cliente y sus educadores; la consultora hace la carga inicial.
- Liquidación y desembolso de regalías: TechEdu solo las registra e informa (RF-29, RF-30).
- Conversión de divisas: cada curso se cobra en la moneda que tenga configurada (RF-21).
- Clases en vivo o videoconferencia.
- Portal, bolsa de empleo o API para empresas: no tienen requisitos funcionales asociados (RI-07 queda como evolución futura).
- Integración con un servicio externo de emisión o validación de certificados (RI-06). La beta incluye la emisión del certificado al completar el curso (RF-17).
- Integración con sistemas académicos externos: los certificados no tienen validez académica oficial.
- Facturación electrónica ante la DIAN: el recibo de RF-25 es un comprobante de compra.
- Migración de datos desde otras plataformas.
- La operación y el mantenimiento después del cierre requieren un acuerdo aparte, salvo la corrección de defectos cubierta por la garantía (ver [[08b-Contrato]], cláusula 11).
- Funcionalidades de inteligencia artificial.

Los criterios de terminación se identifican en el diccionario de la EDT. La aceptación de los entregables se detalla en [[08a-PMP]].

## 4.5 Estructura de desglose del trabajo (EDT)

La EDT descompone el proyecto TechEdu en paquetes de trabajo orientados a entregables. Incluye una base inicial del producto y una arquitectura y diseño inicial acotado, tres incrementos funcionales, el despliegue y la operación de la beta y las ramas transversales de gestión y aseguramiento de calidad. Cada incremento comprende la definición y revisión de sus requisitos, el diseño detallado, la implementación e integración y la verificación y validación de las funcionalidades correspondientes.

![EDT de TechEdu](images/04b-edt.excalidraw.png)

Figura 1. Estructura de desglose del trabajo (EDT) del proyecto TechEdu

### 4.5.1 Diccionario de la EDT (segundo nivel)

| Código | Elemento | Grupos de procesos del Paso 3 | Entregable principal | Criterio de terminación |
| --- | --- | --- | --- | --- |
| 1.1 | Gestión del proyecto | P-01 Planificación y control del proyecto; P-02 Riesgos, medición y aseguramiento; P-08 Infraestructura y recursos humanos; P-09 Configuración, información y conocimiento. | PMP, contrato, informes de avance, acta de cierre | Acta de cierre firmada por el cliente |
| 1.2 | Base inicial del producto | P-03 Negocio y requisitos. | Alcance general, requisitos de referencia y distribución de funcionalidades entre incrementos. | Funcionalidades asignadas a los tres incrementos, con sus principales dependencias identificadas. |
| 1.3 | Arquitectura y diseño inicial acotado | P-04 Arquitectura y diseño. | Estructura modular, relaciones principales entre componentes y decisiones técnicas necesarias para iniciar el primer incremento. | Base técnica suficiente para desarrollar el primer incremento, con el diseño detallado restante distribuido entre los incrementos correspondientes. |
| 1.4 | Incremento 1: acceso y catálogo | P-03 Negocio y requisitos; P-04 Arquitectura y diseño; P-05 Implementación e integración; P-06 Verificación y validación. | Versión funcional (RF-01 a RF-05, RF-06 inscripción gratuita, RF-18 y RI-05) | Pruebas superadas y revisión aprobada por el cliente |
| 1.5 | Incremento 2: experiencia de aprendizaje | P-03 Negocio y requisitos; P-04 Arquitectura y diseño; P-05 Implementación e integración; P-06 Verificación y validación. | Versión funcional (RF-07 a RF-16, RF-31, RF-32) | Pruebas superadas y revisión aprobada por el cliente |
| 1.6 | Incremento 3: certificación, administración y pagos | P-03 Negocio y requisitos; P-04 Arquitectura y diseño; P-05 Implementación e integración; P-06 Verificación y validación. | Versión funcional (RF-17, RF-19 a RF-30, RF-33 y RF-06 inscripción tras confirmar el pago) | Pruebas superadas y revisión aprobada por el cliente |
| 1.7 | Aseguramiento de calidad | P-02 Riesgos, medición y aseguramiento; P-06 Verificación y validación. | Plan de pruebas, informes de calidad, informe de auditoría | Requisitos no funcionales verificados sobre la versión final |
| 1.8 | Despliegue y operación de la beta | P-06 Verificación y validación; P-07 Transición, operación y mantenimiento; P-08 Infraestructura y recursos humanos; P-09 Configuración, información y conocimiento. | Beta en producción con 5 cursos, manuales | Aceptación de la beta y operación asistida completada según los criterios de cierre del Paso 8. |

Las pruebas de cada incremento (1.4.4, 1.5.4, 1.6.5) verifican los criterios de aceptación de sus RF; la rama 1.7 verifica las características de calidad que atraviesan todo el sistema.

### 4.5.2 Trazabilidad entre módulos, requisitos y EDT

| Módulo (Paso 2) | Requisitos | Paquete de la EDT | Incremento |
| --- | --- | --- | --- |
| MOD-01 Registro y acceso | RF-01 a RF-03, RNF-08, RI-05 | 1.4.1 | 1 |
| MOD-02 Catálogo e inscripción | RF-04 a RF-06 | 1.4.2 (gratuita) y 1.6.3 (tras el pago) | 1 y 3 |
| MOD-03 Contenidos y actividades | RF-07 a RF-10 | 1.5.1 | 2 |
| MOD-04 Interacción y retroalimentación | RF-11 a RF-14, RF-31 | 1.5.2 | 2 |
| MOD-05 Evaluaciones y progreso | RF-15, RF-16, RF-32 | 1.5.3 | 2 |
| MOD-06 Certificación | RF-17 | 1.6.1 | 3 |
| MOD-07 Administración e informes | RF-18 a RF-21, RF-33 | 1.4.3 (RF-18), 1.6.2 (RF-19 a RF-21) y 1.6.4 (RF-33) | 1 y 3 |
| MOD-08 Compras y pagos | RF-22 a RF-30, RNF-12 a RNF-15 | 1.6.3 | 3 |
| MOD-00 Transversal | RNF-01 a RNF-07 y RNF-09 a RNF-11 | 1.7 | Todos |

RF-18 se adelanta al Incremento 1 porque el catálogo necesita cursos creados; la inscripción en cursos de pago (RF-06) se completa en el Incremento 3, cuando existe el módulo de compras y pagos.

La especificación de requisitos de cada incremento comprende las funcionalidades asignadas a este en la tabla. El diseño detallado se desarrolla dentro de los paquetes funcionales correspondientes, tomando como referencia la arquitectura inicial del producto.
