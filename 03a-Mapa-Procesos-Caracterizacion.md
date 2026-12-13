name: "Paso 3 — Mapa de Procesos (flujo único)"

on:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  # =================================================================
  # ETAPA 0: BASE COMÚN (P-03 -> P-04)
  # =================================================================
  etapa0_p03:
    name: "Etapa 0 | P-03 Negocio y requisitos"
    runs-on: ubuntu-latest
    steps:
      - name: Crear documento
        run: |
          mkdir -p docs
          cat <<'EOF' > docs/mapa-procesos.md
          # Mapa de Procesos y Modelo de Ciclo de Vida

          > Generado con el workflow de flujo único. La definición formal del
          > modelo de ciclo de vida (justificación, orden, relación entre
          > procesos) se documenta en la wiki, página `04c-Modelo-Ciclo-Vida`,
          > no en este archivo.

          ## Etapa 0: Base común

          EOF
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
          - **Alcance en la etapa:** Base general del producto y distribución de funcionalidades entre los tres incrementos.
          - **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
          - **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
          - **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
          - **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

          EOF
      - name: Subir artifact
        uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  etapa0_p04:
    name: "Etapa 0 | P-04 Arquitectura y diseño"
    needs: etapa0_p03
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
          - **Alcance en la etapa:** Estructura modular inicial y decisiones técnicas necesarias para iniciar (incluye condición de pasarela en sandbox).
          - **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
          - **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
          - **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
          - **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  # =================================================================
  # INCREMENTO 1: ACCESO Y CATÁLOGO (P-03 -> P-04 -> P-05 -> P-06)
  # =================================================================
  inc1_p03:
    name: "Incremento 1 | P-03 Negocio y requisitos"
    needs: etapa0_p04
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ## Etapa 1: Incremento 1 — Acceso y catálogo

          ### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
          - **Alcance del incremento:** Detalle y revisión de requisitos para MOD-01 Registro y acceso (incluye autenticación externa RI-05), MOD-02 Catálogo e inscripción (cursos gratuitos) y gestión administrativa de cursos (RF-18).
          - **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
          - **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
          - **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
          - **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc1_p04:
    name: "Incremento 1 | P-04 Arquitectura y diseño"
    needs: inc1_p03
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
          - **Alcance del incremento:** Diseño detallado de vistas, flujos, estructuras de datos e interfaces para registro/acceso, catálogo e inscripción gratuita.
          - **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
          - **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
          - **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
          - **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc1_p05:
    name: "Incremento 1 | P-05 Implementación e integración"
    needs: inc1_p04
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-05 Implementación e integración (ISO 6.4.7 / 6.4.8)
          - **Alcance del incremento:** Construcción e integración de MOD-01, MOD-02 y RF-18 con base de datos y autenticación externa.
          - **Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.
          - **Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.
          - **Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.
          - **Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc1_p06:
    name: "Incremento 1 | P-06 Verificación y validación"
    needs: inc1_p05
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
          - **Alcance del incremento:** Verificación de requisitos y validación con usuarios piloto de acceso, catálogo e inscripción gratuita.
          - **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
          - **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
          - **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
          - **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  # =================================================================
  # INCREMENTO 2: EXPERIENCIA DE APRENDIZAJE (P-03 -> P-04 -> P-05 -> P-06)
  # =================================================================
  inc2_p03:
    name: "Incremento 2 | P-03 Negocio y requisitos"
    needs: inc1_p06
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ## Etapa 2: Incremento 2 — Experiencia de aprendizaje

          ### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
          - **Alcance del incremento:** Detalle y revisión de requisitos (incorporando ajustes del Incremento 1) para MOD-03 Contenidos y actividades, MOD-04 Interacción y retroalimentación y MOD-05 Evaluaciones y progreso.
          - **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
          - **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
          - **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
          - **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc2_p04:
    name: "Incremento 2 | P-04 Arquitectura y diseño"
    needs: inc2_p03
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
          - **Alcance del incremento:** Diseño detallado de contenidos multimedia, actividades, interacción, evaluaciones y seguimiento de progreso.
          - **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
          - **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
          - **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
          - **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc2_p05:
    name: "Incremento 2 | P-05 Implementación e integración"
    needs: inc2_p04
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-05 Implementación e integración (ISO 6.4.7 / 6.4.8)
          - **Alcance del incremento:** Construcción e integración de MOD-03, MOD-04 y MOD-05 sobre la base del Incremento 1 y servicios multimedia.
          - **Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.
          - **Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.
          - **Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.
          - **Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc2_p06:
    name: "Incremento 2 | P-06 Verificación y validación"
    needs: inc2_p05
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
          - **Alcance del incremento:** Verificación acumulada y validación con usuarios piloto de la experiencia de aprendizaje y evaluación.
          - **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
          - **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
          - **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
          - **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  # =================================================================
  # INCREMENTO 3: CERTIFICACIÓN, ADMINISTRACIÓN Y PAGOS (P-03 -> P-04 -> P-05 -> P-06)
  # =================================================================
  inc3_p03:
    name: "Incremento 3 | P-03 Negocio y requisitos"
    needs: inc2_p06
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ## Etapa 3: Incremento 3 — Certificación, administración y pagos

          ### Proceso: P-03 Negocio y requisitos (ISO 6.4.1 / 6.4.2 / 6.4.3)
          - **Alcance del incremento:** Detalle y revisión de requisitos (incorporando ajustes del Incremento 2) para MOD-06 Certificación, MOD-07 Administración e informes (incluida la encuesta RF-33) y MOD-08 Compras y pagos.
          - **Entradas:** Modelo verbal, extensión acordada, actores identificados y restricciones del proyecto.
          - **Actividades:** Precisar las necesidades de negocio; identificar actores y sus necesidades a partir de la información disponible; definir requisitos funcionales, no funcionales y de interfaz y registrar su origen y trazabilidad.
          - **Salidas:** Actores, necesidades de negocio y de interesados, y línea base de requisitos trazables.
          - **Recursos:** Equipo de análisis, modelo verbal, documentos de referencia, wiki e Issues.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc3_p04:
    name: "Incremento 3 | P-04 Arquitectura y diseño"
    needs: inc3_p03
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-04 Arquitectura y diseño (ISO 6.4.4 / 6.4.5)
          - **Alcance del incremento:** Diseño detallado de certificación, administración e informes, flujo de compras y contratos de integración con la pasarela de pagos.
          - **Entradas:** Requisitos, alcance, restricciones tecnológicas e interfaces previstas.
          - **Actividades previstas:** Definir componentes y sus relaciones; diseñar pantallas, flujos, estructuras de datos e interfaces, considerando React, Node.js, MongoDB Cloud y la pasarela de pagos.
          - **Salidas previstas:** Arquitectura documentada, diseño de componentes, modelo de datos y especificaciones de interfaz.
          - **Recursos previstos:** Equipo técnico, herramientas de diagramación y documentación de las tecnologías seleccionadas.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc3_p05:
    name: "Incremento 3 | P-05 Implementación e integración"
    needs: inc3_p04
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-05 Implementación e integración (ISO 6.4.7 / 6.4.8)
          - **Alcance del incremento:** Construcción e integración de MOD-06, MOD-07 y MOD-08, completando la integración con la pasarela de pagos externa.
          - **Entradas previstas:** Diseño, requisitos del incremento, especificaciones de interfaz y recursos de desarrollo.
          - **Actividades previstas:** Codificar componentes, realizar pruebas unitarias e integrar la aplicación, la base de datos y los servicios externos.
          - **Salidas previstas:** Componentes implementados, incrementos integrados y resultados de pruebas unitarias e integración.
          - **Recursos previstos:** Desarrolladores, entornos de desarrollo y pruebas, repositorio y servicios externos.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  inc3_p06:
    name: "Incremento 3 | P-06 Verificación y validación"
    needs: inc3_p05
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
          - **Alcance del incremento:** Verificación, auditoría de seguridad de pagos (RNF-15) y validación con usuarios piloto de certificación, administración y compras.
          - **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
          - **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
          - **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
          - **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  # =================================================================
  # ETAPA 4: ESTABILIZACIÓN, LANZAMIENTO Y OPERACIÓN (P-06 -> P-07)
  # =================================================================
  etapa4_p06:
    name: "Etapa 4 | P-06 Verificación y validación"
    needs: inc3_p06
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ## Etapa 4: Estabilización, lanzamiento y operación

          ### Proceso: P-06 Verificación y validación (ISO 6.4.9 / 6.4.11)
          - **Alcance en la etapa:** Verificación y validación integral del producto completo antes de la transición a producción.
          - **Entradas previstas:** Incrementos integrados, requisitos, criterios de aceptación y escenarios de uso.
          - **Actividades previstas:** Verificar el cumplimiento de los requisitos mediante pruebas y revisiones; validar los flujos frente a las necesidades y escenarios definidos; registrar defectos y ajustes antes de la transición.
          - **Salidas previstas:** Resultados de verificación y validación, defectos identificados y evidencias de cumplimiento.
          - **Recursos previstos:** Equipo de pruebas, herramientas de evaluación y participantes que se definan para la validación.

          EOF
      - uses: actions/upload-artifact@v4
        with: { name: mapa-procesos, path: docs/mapa-procesos.md, overwrite: true }

  etapa4_p07:
    name: "Etapa 4 | P-07 Transición, operación y mantenimiento"
    needs: etapa4_p06
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { ref: main }
      - uses: actions/download-artifact@v4
        with: { name: mapa-procesos, path: docs/ }
      - name: Agregar proceso
        run: |
          cat <<'EOF' >> docs/mapa-procesos.md
          ### Proceso: P-07 Transición, operación y mantenimiento (ISO 6.4.10 / 6.4.12 / 6.4.13)
          - **Alcance en la etapa:** Despliegue en producción, carga de los cinco cursos iniciales, comprobaciones de puesta en servicio y operación asistida hasta el cierre del proyecto.
          - **Entradas previstas:** Versión validada, cinco cursos iniciales, infraestructura prevista y requisitos operativos.
          - **Actividades previstas:** Preparar y desplegar la beta; comprobar su disponibilidad inicial; atender reportes de funcionamiento y realizar las correcciones correspondientes durante el periodo contemplado.
          - **Salidas previstas:** Beta puesta en servicio, registros de operación y actualizaciones verificadas.
          - **Recursos previstos:** Equipo técnico, infraestructura, herramientas de soporte y documentación de despliegue.

          EOF
      - name: Commit y push
        uses: stefanzweifel/git-auto-commit-action@v5
        with:
          commit_message: "docs(mapa-procesos): actualizar mapa de procesos (flujo único)"