# PMP + Contrato — Entrega 1

Bienvenido a la wiki del proyecto. Usa el menú lateral (`_Sidebar.md`)
para navegar entre secciones.

## Equipo y liderazgo de los ejercicios de *tailoring*

Cada uno de los cinco integrantes debe liderar y poder defender **un**
ejercicio completo de *tailoring* (ISO/IEC/IEEE 12207 y CMMI). Los
ejercicios son: Paso 5, Paso 6 y los tres procesos mínimos del Paso 7.
Registren aquí el reparto antes de empezar.

| Integrante (usuario de GitHub) | Ejercicio de *tailoring* que lidera |
|---|---|
| Brayan Uribe Sierra| Paso 5 — gestión de riesgos |
| Jerson Pemberthy Castaño | Paso 6 — estimación, cronograma y presupuesto |
| Luis Miguel Orozco Hincapie | Paso 7 — Planificación del proyecto |
| Daniel Steven de la Rosa Narváez | Paso 7 — Definición del diseño |
| Juan Sebastián Londoño Paniagua | Paso 7 — Integración |

## Estado de la entrega

| Paso | Contenido | Dónde vive | Estado |
|---|---|---|---|
| 1 | Extensión del modelo verbal | [[01-Extension-Modelo-Verbal]] | ✅ |
| 2 | Actores, necesidades, requisitos de interfaz | [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] | ✅ |
| 2 | Módulos y requisitos funcionales/no funcionales | Pestaña Issues + vista "Registro de Requisitos" del Project | ✅ |
| 3 | Caracterización del mapa de procesos | [[03a-Mapa-Procesos-Caracterizacion]] | ✅ |
| 3 | Mapa de procesos (clave) | `docs/mapa-procesos.md` (generado por Actions) | ✅ |
| 4 | Declaración de alcance, EDT y entregables | [[04b-Declaracion-Alcance]] | ✅ |
| 4 | Modelo de ciclo de vida | [[04c-Modelo-Ciclo-Vida]] | ✅ |
| 5 | Introducción y tailoring de gestión de riesgos | [[05a-Intro-Gestion-Riesgos]] | ✅ |
| 5 | Registro de riesgos | Pestaña Issues + vista "Registro de Riesgos" del Project | ✅ |
| 6 | Introducción, tailoring y estimación (FPA + Planning Poker) | [[06a-Intro-Estimacion]] | ✅ |
| 6 | Cronograma (hitos, PERT, ruta crítica) | Milestones + Issues + vista "Roadmap" del Project | ✅ |
| 6 | Presupuesto y curva S | [[06b-Presupuesto-Curva-S]] | ✅ |
| 7 | Aplicación normativa: selección | [[07a-Aplicacion-Normativa]] | ✅ |
| 7 | Caracterización de cada proceso | Páginas `07c-Proceso-<Nombre>`, ... (ver menú lateral) | ✅ |
| 8 | PMP | [[08a-PMP]] | ✅ |
| 8 | Contrato | [[08b-Contrato]] | ✅ |

> Marca ✅ cuando un artefacto esté listo. Recuerden que cualquier
> integrante debe poder explicar cualquier sección en la sustentación.

<!-- entrega-2 -->
## Entrega 2 — Plan de calidad + actualización del PMP

La Entrega 2 se trabaja en este mismo repositorio, en esta wiki y en el mismo Project. Las páginas nuevas tienen el prefijo `E2-` y están en la sección **Entrega 2** del menú lateral.

> **El repositorio cambió de nombre: ahora es `entregas-1-2-grupo-25`,** porque aquí se trabajan las Entregas 1 y 2, que se califican juntas. Todo el contenido, los issues, la wiki y el Project siguen igual, y GitHub redirige el nombre anterior. Cada integrante debe actualizar su clon local con:
>
> ```
> git remote set-url origin https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-25.git
> ```

| Paso | Contenido | Dónde vive | Estado |
|---|---|---|---|
| 1 | Selección de características de producto | [[E2-01a-Seleccion-Caracteristicas]] | ✅ |
| 1 | Características y medidas de producto | Issues `[CAR-XX]` y `[MED-XX]` + vista "Plan de Medición" del Project | ✅ |
| 2 | Escenarios, selección de características y medidas de calidad en uso | [[E2-02a-Calidad-En-Uso]] | ✅ |
| 3 | KPI de cada proceso crítico | Páginas `E2-03b-KPI-<Proceso>`, ... (molde: [[E2-03a-Molde-KPI-Proceso]]) | ✅ |
| 4 | Un ciclo PDCA | [[E2-04a-Ciclo-PDCA]] | ✅ |
| 5 | Prácticas de mejora continua | [[E2-05a-Practicas-Mejora-Continua]] | ✅ |
| 6 | PMP actualizado con historial de revisiones | [[08a-PMP]] (la misma página de la Entrega 1) | ✅ |

**Paso 6 — historial de revisiones.** Al inicio de [[08a-PMP]] agreguen una tabla como esta, en lenguaje natural. La versión de la Entrega 1 es la primera:

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 13/12/2026 | Versión inicial | Entrega 1 |
| 2.0 | 14/12/2026 | Portada, prefacio, 2, 3, 4.2, 4.4, 6.1, 6.5, 8.1, 8.6, 8.7, 8.8, 8.9 y anexo B | Entrega 2. Se incorporan las medidas de calidad de producto y de calidad en uso, los KPI de los tres procesos críticos, el ciclo PDCA y las prácticas de mejora continua. La sección 4.2 deja de ser una brecha, la 8.7 describe cómo se mide el retrabajo, y las pruebas de pagos y la revisión cruzada adoptan lo que estandarizó el PDCA |

**Paso 6 — revisión cruzada.** Antes de consolidar el PMP, cada artefacto lo revisa un integrante distinto de quien lo elaboró. Dejen evidencia de esa revisión: comentarios en los issues o commits de verificación en las páginas de la wiki.

> Marca ✅ cuando un artefacto esté listo. Recuerden que cualquier integrante debe poder explicar cualquier medida, KPI o parte del ciclo PDCA en la sustentación.
