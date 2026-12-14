# Contrato de desarrollo de software: plataforma TechEdu

**Contrato de costo más honorario fijo para el desarrollo de la plataforma de cursos técnicos en línea TechEdu, versión beta**

## Identificación

**Lugar y fecha:** Medellín, diciembre de 2026.

**Partes:**

| Parte | Nombre | Domicilio | Representante |
| ----- | ------ | --------- | ------------- |
| **Cliente** | TechEdu, plataforma de cursos técnicos en línea | Medellín, Colombia | Su representante legal |
| **Proveedor** | Consultora Grupo 25 | Medellín, Colombia | Jerson Pemberthy Castaño, director del proyecto |

En este contrato, «Proveedor» es solo la Consultora Grupo 25. Los terceros que prestan servicios al proyecto (nube, pasarela, auditores) se llaman «prestadores».

**Preámbulo.** El Cliente necesita una plataforma web de cursos técnicos en línea que reduzca la brecha entre la formación tradicional y las competencias que pide el mercado laboral, y que se sostenga con una oferta mixta de cursos gratuitos y de pago. Para ello publicó una solicitud de propuesta con un plazo de seis meses. El Proveedor respondió con una oferta compuesta por la especificación de requisitos, la declaración de alcance, el modelo de ciclo de vida, el registro de riesgos, la estimación, el cronograma, el presupuesto y el Plan de Gestión del Proyecto (PMP). La estimación mostró que el alcance no cabe en seis meses, y el Proveedor ofreció un plazo de treinta y seis (36) semanas, justificado en el Anexo 3. Como el costo del proyecto depende de factores que no se pueden fijar antes de aprobar la línea base de requisitos (la pasarela de pagos no está elegida, ningún servicio externo está cotizado y el equipo no tiene datos históricos de productividad), las partes acuerdan un contrato de **costo más honorario fijo**, con un límite de costos, en los términos siguientes.

**Anexos que forman parte del contrato:**

| Anexo | Contenido | Versión que forma parte del contrato |
| ----- | --------- | ------------------------------------ |
| Anexo 1 | Especificación de requisitos: RF-01 a RF-33, RNF-01 a RNF-15 y los requisitos de interfaz RI-01 a RI-05 y RI-08, con sus criterios de aceptación | La etiquetada en el repositorio a la fecha de firma como `anexo1-requisitos-v1.0`. La reemplaza la línea base de requisitos que el Cliente aprueba al terminar ACT-01 (semana 2), identificada en su acta |
| Anexo 2 | Declaración de alcance, EDT y diccionario de la EDT ([[04b-Declaracion-Alcance]]) | La vigente a la fecha de firma, archivada en PDF |
| Anexo 3 | Plan de Gestión del Proyecto ([[08a-PMP]]) | La versión aprobada a la fecha de firma. Solo son contractuales: la sección 1.1.3; las tablas 5 y 6 de la sección 1.1.4; la sección 4.5; de la sección 5.2.4, la tabla 22, la tabla 25 y las reglas de costos reconocibles, facturación y anticipo; y de la sección 6.4, el informe de costos, el aviso de fondos y la tabla 26. Las demás tablas, entre ellas los escenarios y el flujo de caja, son de referencia |
| Anexo 4 | Registro de riesgos (vista *Registro de Riesgos* del Project) | La línea base RSG-01 a RSG-10 a la fecha de firma |

El Proveedor archiva cada anexo en PDF y con la etiqueta de versión en el repositorio. Los anexos solo cambian según las cláusulas 5 o 15. Si un anexo contradice el contrato, prevalece el contrato. Si el Anexo 1 contradice otro anexo, prevalece el Anexo 1. Donde un documento de la oferta indique un plazo de seis meses o un precio comprometido, prevalecen las cláusulas 6 y 7. El detalle de la estimación ([[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]]) es documento de referencia, no contractual.

---

## Qué se entrega

### Cláusula 1. Objeto

El Proveedor se obliga a desarrollar la **versión beta de la plataforma TechEdu** de acuerdo con el Anexo 1, a ponerla en producción, acompañar su operación durante ocho días hábiles y medir su disponibilidad durante su primer mes. El Cliente se obliga a reembolsar los costos reconocibles y a pagar el honorario fijo de la cláusula 7. El Anexo 1 es la base para decidir si el producto cumple.

### Cláusula 2. Alcance

El alcance comprende el diseño, el desarrollo, las pruebas, la implementación, una **operación asistida de ocho (8) días hábiles**, que empieza con la puesta en producción de la beta, la medición mensual de disponibilidad de la cláusula 4 y la garantía de la cláusula 11. En concreto incluye:

1. Los ocho módulos funcionales (MOD-01 Registro y acceso a MOD-08 Compras y pagos) y los requisitos de calidad transversales (MOD-00).
2. La integración con la pasarela de pagos, la base de datos en la nube, el servicio de contenido multimedia, el correo transaccional, el proveedor de identidad y el servicio de informes (RI-01 a RI-05 y RI-08).
3. Las pruebas de rendimiento, carga, seguridad, accesibilidad (WCAG 2.1 nivel AA), compatibilidad y usabilidad, una auditoría externa de seguridad del módulo de pagos con la verificación de sus correcciones, y una auditoría experta de accesibilidad.
4. El despliegue en producción y la carga y publicación de cinco cursos con el contenido que entregue el Cliente.
5. Los manuales de usuario y técnico, y una sesión guiada con los administradores y educadores del Cliente durante la operación asistida.
6. La contratación, durante el proyecto, de los servicios en la nube necesarios (base de datos, alojamiento, multimedia, correo, identidad e informes), cuyo costo el Cliente reembolsa según la cláusula 7, y su transferencia al Cliente en el acta de cierre. El dominio se registra a nombre del Cliente.

**Exclusiones.** No hacen parte del contrato: las aplicaciones móviles nativas, la producción del contenido de los cursos, la liquidación y el pago de regalías a los educadores, la conversión de divisas, las clases en vivo, el portal, la bolsa de empleo o la API para empresas (RI-07), la integración con un servicio externo de emisión o validación de certificados (RI-06), la integración con sistemas académicos externos, la facturación electrónica, la migración de datos, las funciones de inteligencia artificial, las comisiones de la pasarela de pagos, la capacitación formal (cursos o talleres) de los usuarios del Cliente y la operación y el mantenimiento después del acta de cierre, salvo la medición mensual y la garantía. Cualquiera de ellas requiere un acuerdo aparte. La beta emite el certificado de finalización (RF-17) dentro de la plataforma.

### Cláusula 3. Entregables

Las semanas se cuentan desde la fecha de inicio que fija el acta de inicio, que las partes firman junto con el contrato, y son de cinco días hábiles; los festivos no son días hábiles. El acta de inicio convierte las semanas en fechas calendario.

| Hito | Entregable | Semana prevista | Evidencia |
| ---- | ---------- | --------------- | --------- |
| H0 Inicio | PMP aprobado y acta de inicio | Firma | Contrato y acta de inicio firmados |
| H1 Base común | Línea base de requisitos (aprobada en la semana 2), arquitectura, modelo de datos, prototipo validado, diseño de integraciones, pasarela probada en *sandbox*, entornos y plan de pruebas | 5 | Acta de aprobación de requisitos, aprobación del paquete de H1 e informe de la prueba en *sandbox* |
| H2 Incremento 1 | Registro y acceso con 2FA y proveedor de identidad (MOD-01), catálogo, búsqueda e inscripción gratuita (MOD-02) y gestión administrativa de cursos (RF-18) | 9 | Informe de pruebas y aceptación parcial |
| H3 Incremento 2 | Contenidos y actividades (MOD-03), interacción y retroalimentación (MOD-04) y evaluaciones y progreso (MOD-05) | 16 | Informe de pruebas y aceptación parcial |
| H4 Incremento 3 | Certificación (MOD-06), administración e informes con la encuesta de satisfacción (MOD-07) y compras y pagos con inscripción tras el pago, reembolsos y regalías (MOD-08) | 29 | Informe de pruebas, aceptación parcial y primer informe de la auditoría externa, que puede tener hallazgos |
| H5 Entrega final | Beta en producción con cinco cursos, manuales, código fuente y accesos | 32 (puesta en producción) y 34 (acta de aceptación final) | Informe final de auditoría sin hallazgos críticos o altos, previo a la puesta en producción, y acta de aceptación final |
| Cierre | Operación asistida, transferencia de los servicios en la nube y acta de cierre | 34 | Informe de la operación asistida y acta de cierre |

Las semanas previstas son las del cronograma del Anexo 3. Los plazos contractuales están en la cláusula 6.

### Cláusula 4. Aceptación

**Requisitos, H1 e incrementos.** El Cliente aprueba la línea base de requisitos al terminar ACT-01 (semana 2). Aprueba o comenta el paquete de H1 dentro de los cinco (5) días hábiles siguientes a su presentación; los ajustes que pida se incorporan en el diseño del Incremento 1 y, si cambian el tamaño del trabajo, se tramitan por la cláusula 5. Al terminar cada incremento, el Proveedor lo presenta en el entorno de pruebas con su informe de pruebas. El Cliente lo revisa con usuarios piloto durante **tres (3) días hábiles** para los incrementos 1 y 2 y **cuatro (4) días hábiles** para el Incremento 3 y, si las pruebas de los criterios de aceptación de sus requisitos están superadas, firma un acta de aceptación parcial. Si encuentra defectos, los comunica por escrito; el Proveedor los corrige dentro de los cinco (5) días hábiles siguientes y el Cliente revisa la nueva entrega en el mismo plazo de revisión.

**Condiciones críticas para la puesta en producción.** Exigen una evidencia expresa y nunca se entienden cumplidas por el silencio del Cliente: informe final del auditor externo sin hallazgos críticos o altos, emitido después de verificar las correcciones y cualquier otro cambio al código de pagos posterior a la auditoría (RNF-15); ningún dato de tarjeta almacenado en TechEdu, 2FA y cifrado en tránsito y en reposo, verificados en las pruebas de seguridad y en la auditoría (RNF-08, RNF-09, RNF-12 a RNF-14); y prueba de respaldo y recuperación aprobada (riesgo RSG-06).

**Pagos reales.** Los pagos reales se habilitan cuando, además, la cuenta comercial del Cliente está abierta y configurada y las partes firman una prueba controlada en producción (un pago y su reembolso). Esta condición no bloquea el acta de aceptación final: si la cuenta no está lista por causa del Cliente, la aceptación final procede y el Proveedor hace la prueba controlada dentro de los cinco (5) días hábiles siguientes a que la cuenta quede configurada, como parte de la garantía.

**Aceptación final.** El Cliente revisa la beta dentro de los **diez (10) días hábiles** siguientes a su puesta en producción, en paralelo con la operación asistida, y firma el acta de aceptación final cuando se cumplen las condiciones críticas y estas otras, con los métodos del Anexo 3, sección 4.5:

| Condición | Origen |
| --------- | ------ |
| RF-01 a RF-33 cumplen sus criterios de aceptación | Anexo 1 |
| Carga de páginas principales menor a 3 s y respuesta de máximo 2 s, también con 20 cursos y 50 usuarios concurrentes | RNF-01, RNF-02, RNF-10 |
| SUS de al menos 68 con usuarios piloto | RNF-05 |
| Conformidad con WCAG 2.1 nivel AA en los flujos definidos en H1 | RNF-06 |
| Funcionamiento de los flujos críticos en la matriz de navegadores | RNF-07 |
| Prueba de un cambio representativo, hecha en una rama que no se integra ni se despliega | RNF-11 |
| Cinco cursos publicados | Modelo verbal |

Si la beta no cumple una condición, el Cliente lo comunica por escrito, el Proveedor la corrige dentro de los cinco (5) días hábiles siguientes y el Cliente revisa de nuevo, en cinco (5) días hábiles, solo las condiciones no cumplidas. El acta de aceptación final precede al acta de cierre.

**Silencio del Cliente.** Si el Cliente no se pronuncia en un plazo de revisión, el Proveedor le envía un aviso escrito. Si en los dos (2) días hábiles siguientes no responde, el entregable se entiende aprobado o aceptado, con los mismos efectos del acta, también para las cuotas del honorario. Esta regla no aplica a las condiciones críticas y solo aplica si el Proveedor entregó la evidencia de cada condición.

**Disponibilidad.** La disponibilidad se mide con un servicio de monitoreo externo que cada cinco (5) minutos comprueba la página principal, el catálogo y la búsqueda, la reproducción de un recurso multimedia, la conexión de la API con la base de datos, el servicio de autenticación (su conexión con el proveedor de identidad y con la base de usuarios), la carga de la página de pago de TechEdu y el estado del servicio de la pasarela. Ninguna comprobación inicia sesión ni crea órdenes. Un intervalo de cinco minutos es indisponible si falla cualquiera de esas comprobaciones. El mantenimiento programado y acordado por escrito con el Cliente no cuenta. Hay dos mediciones:

1. **Evidencia provisional:** los ocho días hábiles de la operación asistida. Se informa con el acta de cierre y no es base de penalización.
2. **Medición mensual:** treinta (30) días calendario desde la puesta en producción. Durante esa ventana el Proveedor conserva el acceso de administración y opera la plataforma como parte de la garantía, aunque el acta de cierre ya se haya firmado; el servicio de monitoreo y las horas de la medición los paga el Proveedor. Comprueba RNF-03 (disponibilidad de al menos 99,5 %) y RNF-04 (inactividad no programada menor a 0,5 %). El Proveedor entrega su informe, con los datos del servicio de monitoreo, dentro de los cinco (5) días hábiles siguientes al fin de la ventana. La medición cuenta toda la indisponibilidad; para la penalización de la cláusula 12 solo cuenta la atribuible al Proveedor. No lo es la causada por la pasarela, por cambios del Cliente o de terceros, ni la caída de un prestador documentada por él y por fuera de su nivel de servicio, cuando el Proveedor aplicó el procedimiento de recuperación.

**Acta de cierre.** Después del acta de aceptación final y al terminar la operación asistida, el Proveedor presenta el acta de cierre con el informe provisional de disponibilidad y la evidencia de la transferencia de cuentas. El Cliente la firma dentro de los cinco (5) días hábiles siguientes o comunica por escrito lo que falta.

### Cláusula 5. Control de cambios

Esta cláusula responde al riesgo RSG-04 (cambios no evaluados que amplían el trabajo).

1. Durante ACT-01 las partes refinan el Anexo 1 y el Cliente aprueba la línea base de requisitos (semana 2). Desde entonces, un refinamiento que cambie el tamaño del trabajo se trata como un cambio.
2. Todo cambio a la línea base o al alcance se pide por escrito como solicitud de cambio.
3. El Proveedor la analiza dentro de los **cinco (5) días hábiles** siguientes e informa su efecto sobre los entregables, el esfuerzo, el cronograma, el costo estimado, los fondos autorizados, el límite de costos y los riesgos. Las horas de este análisis son costo reconocible.
4. El Cliente aprueba o rechaza dentro de los cinco (5) días hábiles siguientes. El cambio solo se ejecuta si ambas partes firman su aprobación, que ajusta el anexo, el costo estimado y, si hace falta, el límite y el plazo. **El honorario fijo solo cambia si la aprobación lo dice de forma expresa.**
5. Los cambios que entren después del cierre de un incremento se programan, como regla general, en el incremento siguiente o en un acuerdo aparte, para no mover la fecha de la beta.
6. Si la fecha de la beta o el límite de costos están en riesgo, el Proveedor puede proponer por este procedimiento diferir los descuentos y cupones (RF-28), el informe de ingresos del educador (RF-30) y la generación de informes (RF-20). Sin la aprobación del Cliente, el alcance no se reduce.

---

## Tiempo y dinero

### Cláusula 6. Plazo

El contrato empieza en la fecha de firma y los plazos se cuentan desde la fecha de inicio del acta de inicio. La beta debe estar en producción a más tardar al final de la **semana treinta y cuatro (34)** y el acta de cierre debe presentarse a más tardar al final de la **semana treinta y seis (36)**. Estos plazos incluyen dos semanas de margen sobre el cronograma, que alcanzan para un solo ciclo de corrección en una revisión de la ruta crítica (Anexo 3, sección 1.1.4). Las semanas de H1 a H4 son de seguimiento: su retraso se informa y se gestiona según el Anexo 3, y solo cuenta si afecta los plazos de esta cláusula.

**Ampliación del plazo.** El plazo se amplía por el tiempo del retraso cuando este se debe a:

1. Una obligación del Cliente de la cláusula 8 no cumplida, o revisiones y aprobaciones del Cliente que superen los plazos de las cláusulas 4, 5 y 8.
2. La entrega tardía del contenido de los cursos (riesgo RSG-07), solo si impide iniciar la transición en la semana prevista.
3. Fuerza mayor, o la caída de un prestador documentada por él y por fuera de su nivel de servicio, cuando el Proveedor aplicó el procedimiento de recuperación. Para el alojamiento y la base de datos en la nube, este es el riesgo RSG-06.
4. Un cambio aprobado según la cláusula 5 que mueva el plazo.
5. La suspensión decidida por el Cliente o la detención del trabajo al alcanzar el límite de costos sin modificación (cláusula 7.5), por el tiempo que dure.

**Riesgos materializados.** Si un riesgo del Anexo 4 se materializa sin que el Proveedor haya incumplido una obligación, el retraso consume primero el margen. Si aun así supera un plazo de esta cláusula, las partes acuerdan por la cláusula 5 el nuevo plazo y los fondos necesarios, y no hay penalización.

La ampliación del plazo no amplía por sí sola el límite de costos. Los costos de un retraso no atribuible al Proveedor son reconocibles con cargo a la bolsa de la cláusula 7.6; si la superan, se aplica la cláusula 7.5.

### Cláusula 7. Tipo de contrato, costos, honorario y forma de pago

**7.1 Tipo de contrato.** Este es un contrato de **costo más honorario fijo**: el Cliente reembolsa los costos reconocibles reales del proyecto, sin superar el límite de la cláusula 7.2, y paga al Proveedor un honorario fijo. El honorario no es un porcentaje del costo real y no aumenta si el costo sube. Las partes lo eligen porque el costo depende de riesgos que no se pueden cuantificar antes de la línea base: integración entre módulos (RSG-01), confirmaciones de pago (RSG-02), cambios (RSG-04), alojamiento y base de datos (RSG-06), contenidos (RSG-07), subestimación del esfuerzo (RSG-08) y la pasarela todavía sin elegir. Un **precio fijo** obligaría al Proveedor a cobrar una prima por esa incertidumbre o a asumir pérdidas; un contrato de **costo más incentivos** necesitaría un costo objetivo confiable, que no existe sin datos históricos; **tiempo y materiales** dejaría todo el riesgo al Cliente con una tarifa que incluye utilidad; y **costo más porcentaje del costo** premiaría gastar más, por lo que se rechaza. La comparación completa está en el Anexo 3, tabla 7.

**7.2 Valores del contrato** (pesos colombianos, sin IVA):

| Concepto | Valor (COP) | Regla |
| -------- | ----------- | ----- |
| Costo estimado | 268.308.000 | Fondos autorizados al firmar |
| Bolsa de contingencia | 29.300.000 | Se usa según la cláusula 7.6 |
| **Límite de costos reconocibles** | **297.608.000** | Solo cambia por modificación escrita |
| **Honorario fijo** | **29.760.800** | Se paga por hitos (cláusula 7.9) |
| **Máximo comprometido por el Cliente** | **327.368.800** | Límite más honorario |

**7.3 Costos reconocibles.** Son los costos reales que cumplen tres condiciones: corresponden a una actividad del cronograma del Anexo 3, a un cambio aprobado o a un uso autorizado de la bolsa; están soportados; y caben en los fondos autorizados. Las categorías son:

1. **Personal:** horas de jornada registradas por integrante e imputadas a la actividad en curso, incluida la parte de la jornada que no es trabajo directo (reuniones, revisiones de pares, ausencias cortas), multiplicadas por una tarifa horaria reconocible de cuarenta mil pesos (COP 40.000), fija durante el contrato. La tarifa incluye todo el costo de un integrante (salario, prestaciones, seguridad social, equipos y gastos generales) y no incluye utilidad, que es el honorario. Por eso no se reconoce ningún costo indirecto aparte y el Cliente revisa las horas, no la composición de la tarifa. Las horas por encima de cuarenta (40) semanales por persona requieren autorización previa del Cliente y nunca pueden superar el máximo legal de la jornada. La gestión continua del director se reconoce hasta cuatro (4) horas por semana dentro de ese máximo.
2. **Servicios en la nube, herramientas de prueba y dominio:** al valor de la factura del prestador, sin recargo.
3. **Auditorías, asesoría en protección de datos y usuarios piloto:** al valor de la factura del prestador, sin recargo.
4. **Otros costos:** solo con autorización escrita previa del Cliente.

**7.4 Costos no reconocibles.** No se reembolsan: la garantía, incluida la medición mensual de disponibilidad y su servicio de monitoreo; las penalizaciones; los costos sin soporte o sin autorización cuando esta se exige; los costos adicionales de un retraso causado por un incumplimiento del Proveedor; los gastos generales fuera de la tarifa; la preparación de la oferta; y los costos de corregir un incumplimiento de las cláusulas 9 o 10. El sobreesfuerzo causado por un riesgo materializado del Anexo 4 sí es reconocible, con cargo a la bolsa.

**7.5 Fondos autorizados, aviso y límite.** Los fondos autorizados empiezan en el costo estimado y aumentan con los usos de la bolsa que autorice el Cliente y con los cambios aprobados. El Proveedor avisa por escrito al Cliente, con el costo estimado para terminar, cuando ocurra cualquiera de estas dos cosas: (a) el costo estimado para terminar supera los fondos autorizados, o (b) el costo real acumulado más el costo planificado de los dos periodos de facturación siguientes supera los fondos autorizados. El Cliente decide dentro de los cinco (5) días hábiles siguientes si autoriza el uso de la bolsa, reduce el alcance según la cláusula 5 o suspende el trabajo. Ninguna parte está obligada a superar el límite de costos sin una modificación escrita: el Proveedor no está obligado a seguir trabajando al alcanzarlo y el Cliente no está obligado a reembolsar costos por encima de él. Si el Cliente suspende el trabajo, avisa por escrito con cinco (5) días hábiles de anticipación, el plazo se amplía por el tiempo de la suspensión y los costos razonables de suspensión y de reinicio son reconocibles.

**7.6 Bolsa de contingencia.** La diferencia entre el costo estimado y el límite es una sola bolsa de dinero del Cliente. Cubre los riesgos del Anexo 4 que se materialicen y los costos de retrasos no atribuibles al Proveedor. Para cada uso, el Proveedor pide por escrito el monto, con el hecho que lo justifica y su costo estimado; el representante del Cliente autoriza o niega en tres (3) días hábiles. Lo que no se usa no se factura.

**7.7 Anticipo.** El Cliente paga al firmar un anticipo de **cincuenta y nueve millones ciento un mil trescientos treinta y dos pesos (COP 59.101.332)**, igual al costo estimado de los periodos de facturación 1 y 2, a cuenta de costos reconocibles. El Proveedor lo maneja en una cuenta exclusiva del proyecto, lo usa solo en costos del proyecto, informa su saldo en cada informe de costos y lo descuenta así: COP 35.460.799 en la factura de costos del periodo 7 y COP 23.640.533 en la del periodo 8. Si el contrato termina antes, el saldo no amortizado se descuenta de lo que el Cliente deba o el Proveedor lo devuelve en treinta (30) días calendario.

**7.8 Facturación y pago de costos.** El Proveedor factura los costos cada cuatro (4) semanas del cronograma, dentro de los cinco (5) días hábiles siguientes al fin de cada periodo, con el registro de horas aprobado, las facturas de los prestadores y el informe de costos y valor ganado del Anexo 3, sección 6.4. El Cliente paga dentro de los treinta (30) días calendario siguientes. Si objeta una partida, lo dice por escrito dentro de los diez (10) días hábiles siguientes a la factura y paga el resto; la partida objetada se resuelve según la cláusula 14. El Cliente puede revisar los soportes hasta la liquidación del contrato.

**7.9 Honorario fijo.** El honorario se paga por hitos verificables, en una factura aparte de la de costos:

| Hito | % del honorario | Valor (COP) | Condición |
| ---- | --------------- | ----------- | --------- |
| H1 | 10 % | 2.976.080 | Aprobación del paquete de H1 e informe de la prueba en *sandbox* |
| H2 | 15 % | 4.464.120 | Aceptación parcial del Incremento 1 |
| H3 | 15 % | 4.464.120 | Aceptación parcial del Incremento 2 |
| H4 | 20 % | 5.952.160 | Aceptación parcial del Incremento 3 y primer informe de auditoría entregado |
| H5 | 20 % | 5.952.160 | Acta de aceptación final, con las condiciones críticas cumplidas |
| Cierre | 10 % | 2.976.080 | Acta de cierre firmada e informe de la medición mensual de disponibilidad |
| Fin de la garantía | 10 % | 2.976.080 | Vencimiento de la garantía sin defectos críticos o altos pendientes de corregir |
| **Total** | **100 %** | **29.760.800** | |

Las aprobaciones y aceptaciones pueden ser expresas o tácitas según la cláusula 4. El Cliente paga cada factura del honorario dentro de los treinta (30) días calendario siguientes. Las penalizaciones se descuentan de las cuotas pendientes.

**7.10 Impuestos.** Los valores no incluyen IVA. Cada factura lleva el IVA y las retenciones que establezca la ley vigente en su fecha.

**7.11 Liquidación.** Cuando el Proveedor entrega el informe de la medición mensual, presenta también el informe final de costos, que concilia el anticipo, los costos reembolsados y las penalizaciones. Las partes firman la liquidación dentro de los diez (10) días hábiles siguientes. La última cuota del honorario se liquida al vencer la garantía.

### Cláusula 8. Obligaciones de las partes

**El Proveedor se obliga a:**

| # | Obligación | Evidencia |
| - | ---------- | --------- |
| P1 | Ejecutar el proyecto según el PMP (Anexo 3) y enviar al Cliente un informe de avance cada dos semanas | Informes de avance |
| P2 | Registrar las horas de jornada por integrante y actividad, y enviar con cada factura el informe de costos y valor ganado | Registro de horas e informes de costos |
| P3 | Mantener el registro de riesgos, revisarlo en cada control de avance y avisar al Cliente en dos (2) días hábiles cuando se materialice un riesgo de impacto alto | Comentarios en los issues de riesgo y avisos |
| P4 | Acordar y documentar las interfaces entre módulos antes de desarrollarlos, y probar en cada incremento los flujos completos de inscripción, acceso a contenidos, progreso y certificación (RSG-01) | Fichas de interfaz e informe de pruebas de integración de cada incremento |
| P5 | Probar el módulo de pagos con pagos aprobados, rechazados y pendientes, y con notificaciones repetidas, demoradas o fuera de orden, validando la autenticidad de cada notificación y sin procesar dos veces una misma transacción (RSG-02) | Informe de pruebas de ACT-30 e informe de auditoría |
| P6 | Asignar a los integrantes clave. Si uno se ausenta, reemplazarlo con alguien de perfil equivalente o redistribuir sus tareas dentro de los cinco (5) días hábiles siguientes e informarlo (RSG-05) | Informe de avance |
| P7 | Revisar las entregas de contenido del Cliente e informar por escrito lo que falte a más tardar al final de la semana 17 (RSG-07) | Informe de revisión de contenidos |
| P8 | Recomendar la pasarela a más tardar el segundo día hábil de ACT-04, con criterios escritos (captura de datos de tarjeta, *sandbox*, confirmación del pago) | Recomendación escrita |
| P9 | Contratar y coordinar la auditoría externa de pagos, con la verificación de las correcciones, y la auditoría de accesibilidad | Contratos e informes de los auditores |
| P10 | Contratar y operar durante el proyecto los servicios en la nube, el proveedor de identidad y las herramientas de prueba, y transferir al Cliente sus cuentas y accesos en el acta de cierre | Facturas y acta de transferencia |
| P11 | Verificar el procedimiento de respaldo y recuperación antes de la transición (RSG-06) | Informe de la prueba de restauración |
| P12 | No almacenar datos de tarjetas: la captura la hace la pasarela (RNF-12) | Informe de auditoría |
| P13 | Contratar el servicio de monitoreo, en un plan sin costo o a su cargo, y medir la disponibilidad según la cláusula 4 | Informes de disponibilidad |
| P14 | Atender la garantía de la cláusula 11 con personal disponible en horario hábil, y dar en la operación asistida la sesión guiada de la cláusula 2 | Registro de incidencias y acta de la sesión |

**El Cliente se obliga a:**

| # | Obligación | Evidencia |
| - | ---------- | --------- |
| C1 | Designar al firmar un representante con autoridad para aprobar, autorizar fondos y firmar actas, y un grupo de usuarios piloto | Comunicación escrita |
| C2 | Aprobar por escrito la pasarela recomendada dentro de los dos (2) días hábiles siguientes a la recomendación, antes de su prueba en *sandbox* (ACT-05) | Aprobación escrita |
| C3 | Entregar, por medio de su representante, el contenido de los cinco cursos producido por sus educadores, con los contenidos mínimos y formatos acordados en H1, de forma progresiva entre las semanas 9 y 13, con al menos un curso completo por semana (RSG-07) | Actas de entrega de contenido |
| C4 | Revisar los entregables y responder las solicitudes de cambio y de uso de la bolsa en los plazos de las cláusulas 4, 5 y 7 | Actas y respuestas escritas |
| C5 | Abrir a su nombre, con apoyo del Proveedor, la cuenta comercial de la pasarela aprobada, a más tardar en la semana 28; pagar sus comisiones; y diligenciar, con apoyo del Proveedor, el cuestionario de autoevaluación de PCI DSS que corresponda | Contrato con la pasarela y cuestionario |
| C6 | Asumir, desde el acta de cierre, el pago de los servicios en la nube transferidos | Acta de transferencia |
| C7 | Pagar el anticipo, los costos reconocibles y el honorario en la forma acordada | Comprobantes de pago |

---

## Propiedad

### Cláusula 9. Propiedad intelectual

Cuando el Cliente haya pagado los costos reconocibles y las cuotas del honorario causadas, netos de las penalizaciones aplicadas, el Proveedor le cede de forma total y exclusiva, **por todo el término de protección legal** y para todo el mundo, los **derechos patrimoniales** sobre el software desarrollado, el código fuente y la documentación, en estas modalidades de explotación conocidas a la fecha de firma: reproducción, transformación, distribución, comunicación pública, puesta a disposición en línea y uso en servicios de software. La cesión consta en este contrato escrito, como exige el artículo 183 de la Ley 23 de 1982, modificado por el artículo 181 de la Ley 1955 de 2019, y las partes la inscribirán en el Registro Nacional del Derecho de Autor para que sea oponible a terceros. Mientras se completa el pago, el Cliente tiene una licencia no exclusiva y gratuita para usar el software en producción. El Proveedor declara que los integrantes de su equipo le cedieron los derechos patrimoniales sobre su trabajo y responde ante reclamos de terceros por infracción de derechos de autor en el software que desarrolló. Los **derechos morales** quedan con sus autores, según el Convenio de Berna, la Decisión Andina 351 de 1993 y la Ley 23 de 1982. Las bibliotecas de terceros y de código abierto siguen sujetas a sus licencias. El contenido de los cursos pertenece al Cliente y a sus educadores.

### Cláusula 10. Confidencialidad y protección de datos

El Proveedor no divulgará la información comercial y técnica del Cliente durante el contrato ni durante **dos (2) años** después de terminado. La reserva sobre los datos personales de los usuarios no vence, como exige la Ley 1581 de 2012 (artículo 4, literal h). En el tratamiento de datos personales el Cliente es el responsable y el Proveedor actúa como encargado: solo trata los datos para ejecutar el contrato; aplica las medidas de seguridad del Anexo 1 (autenticación de dos factores, control de acceso por rol y cifrado en tránsito y en reposo); solo usa subencargados (los prestadores de servicios en la nube) con autorización del Cliente y con las mismas obligaciones; y, al terminar, devuelve o elimina los datos, a elección del Cliente. Si los servicios en la nube almacenan datos fuera de Colombia, las partes firman el contrato de transmisión de datos personales que exige la normativa colombiana. Esta cláusula responde al riesgo RSG-03 (acceso no autorizado).

---

## Calidad

### Cláusula 11. Garantía y soporte

Durante **noventa (90) días** calendario después del acta de aceptación final, el Proveedor garantiza que el software funciona según el Anexo 1 sin defectos de severidad crítica o alta, y corrige los defectos que el Cliente reporte por el canal de soporte que designe el Proveedor (correo y registro de incidencias). **La garantía la paga el Proveedor**, con su honorario: sus costos, incluidos la operación durante la ventana mensual y el servicio de monitoreo, no son reconocibles y no cuentan para el límite. La última cuota del honorario (cláusula 7.9) se paga al vencer la garantía. Los tiempos se cuentan desde el reporte, en horas y días hábiles:

| Severidad | Ejemplo | Respuesta | Corrección |
| --------- | ------- | --------- | ---------- |
| Crítica | Cobros o reembolsos incorrectos, acceso sin autorización, plataforma caída | 4 horas hábiles | 2 días hábiles |
| Alta | Una función principal no sirve y no hay alternativa | 1 día hábil | 5 días hábiles |
| Media o baja | Defecto con alternativa o de presentación | 3 días hábiles | Siguiente versión acordada, a más tardar al vencer la garantía |

La garantía cubre defectos del software frente al Anexo 1 y la prueba controlada de pagos de la cláusula 4 si quedó pendiente. No cubre fallas causadas por cambios hechos por el Cliente o por terceros, por el uso indebido o por servicios de prestadores que el Proveedor no controle, ni nuevas funciones.

### Cláusula 12. Penalizaciones

**Base.** En un contrato de costo más honorario fijo los costos se reembolsan, así que las penalizaciones se calculan sobre el **honorario fijo** y se descuentan de sus cuotas pendientes. Además, los costos adicionales de un retraso causado por un incumplimiento del Proveedor no son reconocibles (cláusula 7.4).

| Situación causada por un incumplimiento del Proveedor | Penalización | Riesgo o requisito |
| ----------------------------------------------------- | ------------ | ------------------ |
| La beta no está en producción al final de la semana 34, o el acta de cierre no se presenta al final de la semana 36 | Cinco por ciento (5 %) del honorario (COP 1.488.040) por cada semana de retraso; cada semana se penaliza una sola vez aunque afecte a los dos plazos | OBJ-01 |
| En la medición mensual, la disponibilidad atribuible al Proveedor queda por debajo de 99,5 % | Diez por ciento (10 %) del honorario (COP 2.976.080) por cada punto porcentual por debajo, proporcional en fracciones de punto | RNF-03 |
| La auditoría encuentra hallazgos críticos o altos | No hay penalización propia: la beta no se pone en producción hasta el informe final sin esos hallazgos (cláusula 4). Si eso la lleva más allá de la semana 34, se aplica la regla de riesgos materializados de la cláusula 6, salvo que haya incumplimiento de P5 | RSG-09, RNF-15 |

**Tope.** La suma de las penalizaciones no supera el **cincuenta por ciento (50 %) del honorario** (COP 14.880.400). Si las cuotas pendientes no alcanzan, el Proveedor paga la diferencia dentro de los treinta (30) días calendario siguientes a la cuenta de cobro. Las penalizaciones son la estimación anticipada de los perjuicios por retraso y por baja disponibilidad, y sustituyen la indemnización por esas mismas causas. Alcanzar el tope por retraso (diez semanas) habilita la terminación de la cláusula 13.

**Riesgos no son incumplimientos.** Que un riesgo del Anexo 4 se materialice no es por sí mismo un incumplimiento: su costo se paga con la bolsa (cláusula 7.6) y su efecto en el plazo sigue la cláusula 6. Hay incumplimiento solo cuando una parte no cumple una obligación verificable de la cláusula 8 o un plazo de las cláusulas 4, 5 o 7, por causa que le es imputable.

| Causa | De quién es |
| ----- | ----------- |
| No aplicar las pruebas de P4 o P5; no corregir defectos en los plazos de las cláusulas 4 y 11; no registrar horas o no enviar informes (P1 a P3); ausencia de personal no cubierta según P6; no avisar un riesgo materializado (P3) | Incumplimiento del Proveedor |
| Contenido entregado tarde o incompleto (C3); aprobaciones o revisiones fuera de plazo (C2, C4); cuenta comercial tardía (C5); falta de pago (C7) | Incumplimiento del Cliente |
| Fuerza mayor; caída de un prestador documentada y fuera de su nivel de servicio; un riesgo del Anexo 4 materializado sin incumplimiento de una obligación, incluidos los errores de estimación y los defectos que se corrigen dentro de los plazos | De ninguna de las partes: el plazo sigue la cláusula 6 y el costo se paga con la bolsa |

---

## Conflictos

### Cláusula 13. Terminación anticipada

Cualquiera de las partes puede terminar el contrato ante un incumplimiento importante de la otra que no se corrija dentro de los quince (15) días hábiles siguientes a su aviso por escrito. Es incumplimiento importante: no pagar una factura vencida hace más de treinta (30) días; incumplir las cláusulas 9 o 10; o un retraso del Proveedor que alcance el tope de la cláusula 12. Al terminar:

1. El Proveedor entrega el código y la documentación producidos, transfiere las cuentas de los servicios en la nube y presenta un informe final de costos.
2. El Cliente reembolsa los costos reconocibles causados hasta el aviso de terminación y los de un cierre ordenado acordado por escrito, descontando el saldo del anticipo.
3. Las cuotas del honorario de los hitos ya cumplidos se pagan. Si la terminación se debe al Cliente, la cuota del hito en curso se paga en proporción al avance verificado frente a la EDT; si se debe al Proveedor, no se paga y se descuentan las penalizaciones causadas.
4. Los derechos patrimoniales de lo entregado se ceden al Cliente una vez hechos esos pagos.

### Cláusula 14. Resolución de disputas

Las diferencias, incluidas las partidas de costo objetadas, se tratan primero entre los representantes de las partes. Si no se resuelven en quince (15) días hábiles desde el aviso escrito de una de ellas, se acude a **conciliación** ante el Centro de Conciliación, Arbitraje y Amigable Composición de la Cámara de Comercio de Medellín para Antioquia. Si la conciliación fracasa, la controversia se decide por **arbitraje** en derecho ante el mismo centro, con un (1) árbitro designado de común acuerdo o, a falta de acuerdo en diez (10) días hábiles, por el mismo centro, según la Ley 1563 de 2012. El laudo es obligatorio para las partes.

### Cláusula 15. Ley aplicable y disposiciones generales

1. El contrato se rige por las leyes de la República de Colombia.
2. Toda modificación del contrato o de sus anexos se hace por escrito y la firman ambas partes. Del Anexo 3 solo son contractuales las partes indicadas en la tabla de anexos. La obligación P1 se refiere a la versión vigente del PMP, que el Proveedor actualiza según su sección 1.2 e informa al Cliente.
3. Si una cláusula resulta inválida, las demás siguen vigentes.
4. El Proveedor no puede ceder el contrato sin autorización escrita del Cliente.

## Firmas

| Parte | Nombre | Cargo | Firma | Fecha |
| ----- | ------ | ----- | ----- | ----- |
| Cliente | | Representante legal de TechEdu | | |
| Proveedor | Jerson Pemberthy Castaño | Director del proyecto, Consultora Grupo 25 | | |

---

## Verificación del contrato

La ISO/IEC 12207:1995 incluye en el proceso de verificación la tarea de verificación del contrato (6.4.2.1). El Proveedor revisó el contrato con esta lista. Es una verificación interna y no crea obligaciones adicionales.

| Aspecto que se revisa | Cláusula | Evidencia | Resultado |
| --------------------- | -------- | --------- | --------- |
| El Proveedor tiene la capacidad de cumplir | 6, 8 (P6) | PMP 5.1.2, tabla 20: revisión semanal de la carga de cada integrante, nadie por encima de 40 h y ACT-18 con responsable; 5.019 h asignadas frente a 5.440 h de capacidad en 34 semanas. Probabilidad de presentar el acta de cierre en 36 semanas: 96 % con la línea base y 80 % en el escenario de 6,4 h productivas por día | Cumple. El escenario de 6,4 h/día cabe en el margen y en la bolsa |
| Los requisitos son coherentes y cubren las necesidades | Anexos 1 y 2 | Trazabilidad del Anexo 1 a las necesidades N y NI; versión identificada con la etiqueta `anexo1-requisitos-v1.0` | Cumple |
| El tipo de contrato está justificado y su economía es coherente con el plan | 7.1 y 7.2 | PMP 1.1.4 (tablas 6 y 7) y 5.2.4 (tablas 22 a 25); las cifras son las de 06b reclasificadas | Cumple |
| Los fondos tienen límite y una regla de aviso que no se dispara si el plan se cumple | 7.5 | PMP 6.4, aviso de fondos y tabla 26 | Cumple |
| Hay procedimientos para cambios y para escalar problemas | 5, 7.6, 14 | PMP 6.2 y tabla 27 | Cumple |
| Están definidas la cooperación, la propiedad, la garantía y la confidencialidad | 8, 9, 10, 11 | Tablas de obligaciones con evidencia; esfuerzo de la garantía estimado en PMP 9 | Cumple |
| Existen criterios y procedimientos de aceptación | 4 | PMP 4.5, tablas 15 y 16 | Cumple |
| Las penalizaciones tienen una base compatible con el tipo de contrato y separan riesgos de incumplimientos | 12 | Base en el honorario y tabla de causas | Cumple |

## Relación de las cláusulas con los riesgos

| Riesgo | Cláusula que lo trata |
| ------ | --------------------- |
| RSG-01 Fallos de integración que impidan completar los flujos entre módulos | 4, 7.1, 8 (P4) |
| RSG-02 Procesamiento incorrecto de confirmaciones de pago | 4 (condiciones críticas), 7.1, 8 (P5), 11 (severidad crítica), 12 |
| RSG-03 Acceso a información o funciones sin autorización | 4 (condiciones críticas), 10 |
| RSG-04 Incorporación de cambios no evaluados | 5, 7.1 |
| RSG-05 Ausencia temporal de un integrante | 8 (P6) |
| RSG-06 Interrupción de servicios externos (alojamiento y base de datos) | 4 (respaldo y recuperación; criterio de la medición), 6 (ampliación), 7.1, 8 (P11) |
| RSG-07 Contenidos incompletos | 6 (ampliación), 7.1, 8 (C3 y P7) |
| RSG-08 Subestimación del esfuerzo | 6 (margen y riesgos materializados), 7.1, 7.5 y 7.6 |
| RSG-09 Hallazgos críticos o altos en la auditoría externa | 4 (condición crítica), 7.6, 12 |
| RSG-10 Proveedor de pasarela por definir o cambiado | 4 (pagos reales), 7.6, 8 (P8, C2 y C5) |
