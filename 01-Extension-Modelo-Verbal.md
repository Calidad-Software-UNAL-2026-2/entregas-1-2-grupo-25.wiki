# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

## Funcionalidad adicional propuesta por el equipo

El equipo propone una oferta mixta de cursos gratuitos y de pago. El administrador configura la modalidad de cada curso y, si es de pago, indica el precio y la moneda. El estudiante consulta esta información en el catálogo y se inscribe directamente en los cursos gratuitos. Para comprar cursos de pago, puede agregarlos a un carrito, revisar el total y pagar mediante una pasarela externa. TechEdu activa la inscripción cuando se confirma el pago y genera un recibo electrónico disponible en el perfil del comprador.

El administrador consulta el historial de transacciones, tramita reembolsos y configura descuentos o cupones. Cuando una venta genera una regalía, TechEdu la registra y permite al educador consultar un informe consolidado de sus ingresos por ese concepto.

## Requisito de calidad asociado

La pasarela captura y procesa los datos de las tarjetas de pago. TechEdu conserva las referencias de transacción para asociar el resultado del pago con la compra. La comunicación del flujo de pago utiliza TLS 1.2 o superior. Los datos personales de facturación que TechEdu almacene se cifran en reposo y la compra exige autenticación de dos factores. Antes de lanzar la beta, una auditoría externa del módulo de pagos debe reportar cero hallazgos críticos o altos. La aplicabilidad de PCI DSS y SAQ A se confirmará según la integración elegida.

## Justificación de la decisión

La modalidad mixta permite mantener cursos sin costo y generar ingresos que contribuyan al sostenimiento de TechEdu. La decisión precisa la información que debe mostrarse antes de comprar y el momento en que cada inscripción habilita el acceso al curso.

prueba de acceso
