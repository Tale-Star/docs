# Sprint 1 de Tale Star

[Volver al Sprint 1 en el informe](README.md#721-sprint-1).

<a id="7211-sprint-planning-1"></a>
## 7.2.1.1. Sprint Planning 1

Nuestro objetivo fue entregar un MVP web conectado a una API para que el adulto pudiera crear su cuenta, editar un cuento, solicitar imágenes y música y recuperar material desde la Biblioteca. La landing debía presentar Tale Star a familias y docentes. Para la revisión usamos como criterio recorrer estos flujos con datos de prueba y comprobar que la landing estuviera publicada. Las [capturas de ejecución](README.md#7215-execution-evidence-for-sprint-review) muestran los recorridos de autoría, imagen, música y Biblioteca del entorno local.

| Dato | Registro del incremento |
| --- | --- |
| Periodo documentado | **30/09/2026–30/10/2026, hora de Lima**. Entre el commit del MVP de la API y el corte que usamos para registrar la revisión del primer incremento. |
| Reunión de planificación | El registro versionado del sprint no incluye acta con fecha, hora, lugar o asistentes. El tablero y las tareas recogen el trabajo que quedó documentado en los repositorios. |
| Revisión del incremento | El 30 de octubre incorporamos el objetivo, el tablero, las capturas de ejecución y la documentación de la API. [Planificación y tablero](https://github.com/Tale-Star/docs/commit/b3dee2c) · [Evidencia de ejecución](https://github.com/Tale-Star/docs/commit/c058b6b). |
| Suma de Story Points | **247 SP** en las 96 historias de usuario del tablero, al sumar sus valores del [Product Backlog](README.md#34-product-backlog). Las nueve historias técnicas aportan otros 63 SP al inventario general del producto. |
| Puntos en Done | **170 SP** en 70 historias. La suma describe el estado del tablero al corte. La capacidad y velocidad comprometidas al inicio requieren el registro de planificación original. |

| Fecha (Lima) | Hito | Evidencia |
| --- | --- | --- |
| 30/09/2026 | MVP de la API y contenedores de API y worker. | [MVP `59bcb49`](https://github.com/Tale-Star/backend/commit/59bcb49) · [Contenedores `efecb87`](https://github.com/Tale-Star/backend/commit/efecb87). |
| 01/10/2026 | Integración de cuenta, imágenes, cuentos, música y Biblioteca en la web. | [Autenticación `5596456`](https://github.com/Tale-Star/frontend-web/commit/5596456) · [Web integrada `a176967`](https://github.com/Tale-Star/frontend-web/commit/a176967). |
| 02/10/2026 | Implementación y primera publicación registrada de la landing. | [Landing `49daf24`](https://github.com/Tale-Star/landing-page/commit/49daf24a) · [Ejecución del workflow](https://github.com/Tale-Star/landing-page/actions/runs/37080846978). |
| 26/10/2026 | Integración de los términos y del consentimiento en el registro web. | [PR #1](https://github.com/Tale-Star/frontend-web/pull/1) · [Merge `d48b11d`](https://github.com/Tale-Star/frontend-web/commit/d48b11d). |
| 30/10/2026 | Corte de revisión del MVP y registro del tablero. | [Informe `b3dee2c`](https://github.com/Tale-Star/docs/commit/b3dee2c) · [Capturas y API `c058b6b`](https://github.com/Tale-Star/docs/commit/c058b6b). |

<a id="7212-sprint-backlog-1"></a>
## 7.2.1.2. Sprint Backlog 1

El tablero del corte conserva la prioridad y las estimaciones del Product Backlog. Jorge registró la primera versión en SVG el 30 de octubre y el 13 de noviembre enlazó la versión Kanban en PNG. Ambas imágenes están versionadas. [Primera versión](https://github.com/Tale-Star/docs/blob/b3dee2c/imgs/diagrams/sprint1-evidence-board.svg) · [Versión Kanban](https://github.com/Tale-Star/docs/blob/6ec39d9/imgs/diagrams/sprint1-board.png).

![Tablero del Sprint 1 con los estados del corte del 30 de octubre de 2026](imgs/diagrams/sprint1-board.png)

| Estado al corte | Historias | SP | Alcance |
| --- | ---: | ---: | --- |
| Done | **70** | **170** | Cuenta, elementos creativos, generación de imagen y música, autoría, Biblioteca y contenido de la landing. |
| In Review | 5 | 19 | Guardado de configuraciones, reordenamiento y modificación o regeneración desde la Biblioteca. |
| In Progress | 8 | 16 | Accesos desde la landing, perfil, PIN y modo infantil. |
| To Do | 13 | 42 | Recuperación de acceso, preferencias y planes, y lectura AR, cuyo diseño se documentó en el primer incremento. |
| **Total** | **96** | **247** | Historias del tablero al 30/10/2026. |

Las 70 historias en Done se distribuyen en cuenta (US01–US02, 6 SP), elementos reutilizables (US05–US08, 10 SP), imágenes (US09–US17 y US19–US25, 38 SP), cuentos (US26–US41, 40 SP), música (US42–US62, 49 SP), Biblioteca (US63–US65, US67–US69 y US73, 19 SP) y landing (US91–US94, 8 SP). El desglose usa los estados del tablero y los puntos de cada historia del Product Backlog.

La matriz vincula cada tarea con su responsable de ejecución y una entrega en Git. Las horas son estimaciones retrospectivas de cada tarea. Se estiman según el alcance del cambio, su integración y su comprobación, de forma independiente de los Story Points.

| Historia | Tarea | Responsable y fecha (Lima) | Estimación (h) | Evidencia y estado |
| --- | --- | --- | ---: | --- |
| US01–US02, TS01 | S1-T01. Publicar el MVP de la API e integrar registro y acceso en la web. | Mariano Moises Oblitas Davila, 30/09–01/10 | 10 | Done. [API](https://github.com/Tale-Star/backend/commit/59bcb49) · [Web](https://github.com/Tale-Star/frontend-web/commit/5596456). |
| US19, US26–US41, TS03–TS04 | S1-T02. Conectar la solicitud de imágenes y la edición de cuentos. | Mariano Moises Oblitas Davila, 01/10 | 12 | Done. [Integración](https://github.com/Tale-Star/frontend-web/commit/9e57878). |
| US42–US62, TS05 | S1-T03. Conectar la configuración y solicitud de música desde la web. | Mariano Moises Oblitas Davila, 01/10 | 8 | Done. [Integración](https://github.com/Tale-Star/frontend-web/commit/b6ea032). |
| US63–US65, US67–US69, US73 | S1-T04. Integrar la consulta y recuperación de recursos en la Biblioteca. | Mariano Moises Oblitas Davila, 01/10 | 6 | Done. [Web integrada](https://github.com/Tale-Star/frontend-web/commit/a176967). |
| US91–US94 | S1-T05. Implementar la landing en Vue y configurar su publicación en GitHub Pages. | Jorge Luis Diaz Fiestas, 02/10 | 8 | Done. [Implementación](https://github.com/Tale-Star/landing-page/commit/49daf24a) · [Workflow](https://github.com/Tale-Star/landing-page/commit/e49631b0). |
| US01 | S1-T06. Añadir términos y consentimiento al formulario de registro. | Ricardo Fernando Cardenas Minaya, 26/10 | 4 | Done. [PR #1](https://github.com/Tale-Star/frontend-web/pull/1). |
| Transversal | S1-T07. Documentar la guía de estilo general, web y móvil. | Diego Antonio Seijas Vasquez, 02/10 | 4 | Done. [Guía de estilo](https://github.com/Tale-Star/docs/commit/ca549f7). |
| US85–US90 | S1-T08. Documentar recorridos y prototipo de lectura AR para apoyar el desarrollo posterior. | Ricardo Fernando Cardenas Minaya, 30/10 | 6 | Diseño entregado. [Flujos y prototipo](https://github.com/Tale-Star/docs/commit/7f75b8f). |
| Transversal | S1-T09. Registrar cambios, inventario de pruebas, capturas locales y evidencia de Swagger. | Ariana Huapaya Buitron, 30/10 | 5 | Done. [Evidencias](https://github.com/Tale-Star/docs/commit/c058b6b). |
| Transversal | S1-T10. Documentar la publicación de la landing, el estado de los servicios y los aportes del equipo. | Fabiola Dayane Becerra Llempen, 30/10 | 4 | Done. [Despliegue y colaboración](https://github.com/Tale-Star/docs/commit/33f9f13). |
| Transversal | S1-T11. Actualizar el registro de versiones y los aportes del Student Outcome. | Diego Antonio Seijas Vasquez, 30/10 | 3 | Done. [Registro](https://github.com/Tale-Star/docs/commit/5487061). |
| Transversal | S1-T12. Documentar la configuración del proyecto y los estados del tablero. | Jorge Luis Diaz Fiestas, 30/10 | 4 | Done. [SCM y tablero](https://github.com/Tale-Star/docs/commit/b3dee2c). |

La [colaboración del Sprint 1](README.md#7218-team-collaboration-insights-during-sprint) reúne los aportes por integrante. En el segundo incremento se verificaron la publicación de la web y la API, el APK conectado y la lectura AR en un teléfono compatible.
