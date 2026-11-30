# 7.2.2. Sprint 2

Este corte del Sprint 2 reúne evidencia de desarrollo, pruebas locales y validación de la demo pública en Azure al 29 de noviembre de 2026.

## 7.2.2.1. Sprint Planning 2

El objetivo reconstruido fue preparar una demo pública con registro, inicio de sesión, PIN parental, edición de cuentos y biblioteca persistente. La demo usa un catálogo de muestras para las solicitudes de imagen y música. La evidencia disponible corresponde a código y pruebas. Quedan sin documentar fechas, asistentes, capacidad y estimaciones de la planificación original.

## 7.2.2.2. Sprint Backlog 2

El alcance técnico se reconstruyó con los cambios publicados y los flujos ejecutados. Los estados de la tabla describen el corte actual.

| Trabajo observado | Evidencia al cierre del corte |
| :--- | :--- |
| Registro, acceso y PIN parental | Verificados por API y en la web. La salida del modo infantil rechaza un PIN incorrecto y acepta el PIN configurado. |
| Cuentos y biblioteca | Creación, edición y guardado verificados en Azure. Se recuperaron el cuento editado, la biblioteca y los medios después de reiniciar API y worker. |
| Catálogo y trabajos de medios | Se consultaron cuatro cuentos de cuatro páginas y se descargaron las 17 imágenes PNG y cuatro canciones FLAC de la cuenta de presentación por HTTPS. |
| Clientes web y Android | Web validada en navegador. APK 1.0.4+5 descargado desde el dominio público, conectado a la API pública y abierto en un Pixel 8 emulado. |
| Publicación | VM en Azure for Students, dominio HTTPS y Supabase Free migrado. |

## 7.2.2.3. Development Evidence for Sprint Review

Los cambios están publicados en GitHub en la rama `deploy` de cada repositorio.

| Repositorio | Commit | Cambio |
| :--- | :--- | :--- |
| Backend | [879847f](https://github.com/Tale-Star/backend/commit/879847f3804cac6fc3d6c39c32e739c223f00958) | Conexión PostgreSQL, migración Alembic, worker de muestras y configuración Caddy. |
| Web | [6efb29f](https://github.com/Tale-Star/frontend-web/commit/6efb29f) | Publicación en Vercel y proxy `/api/v1` hacia la API de Azure. |
| Móvil | [07b8322](https://github.com/Tale-Star/frontend-mobile/commit/07b83225b31eab80771cfa4706b4ada2108b191f) | Origen de API configurable e identificador propio para el APK conectado. |

### Optimizaciones de ejecución

El backend confirma la solicitud de creación con `202 Accepted` después de registrar el trabajo. El Worker reclama el pendiente más antiguo con una actualización condicional y el índice de estado y fecha de creación. Si el proceso se interrumpe, el Worker recupera los trabajos abandonados al tomar el bloqueo de cola. La descarga de archivos transmite bloques de 64 KiB. [Repositorio de trabajos](https://github.com/Tale-Star/backend/blob/879847f3804cac6fc3d6c39c32e739c223f00958/app/generative_media/infrastructure/generation_job_repository.py) · [Rutas de medios](https://github.com/Tale-Star/backend/blob/879847f3804cac6fc3d6c39c32e739c223f00958/app/generative_media/interfaces/routes.py).

La web evita un segundo envío de imagen mientras solicita o consulta un trabajo. El cliente Android aumenta el intervalo de consulta en reintentos y conserva una caché de medios autenticada por cuenta. ComfyUI mantiene el modelo de imagen cargado entre solicitudes, lo que evita repetir la carga de pesos en cada generación. [Seguimiento web](https://github.com/Tale-Star/frontend-web/blob/6efb29f/src/composables/useImageGeneration.ts) · [Caché móvil](https://github.com/Tale-Star/frontend-mobile/blob/07b83225b31eab80771cfa4706b4ada2108b191f/lib/core/storage/authenticated_cache.dart) · [Adaptador ComfyUI](https://github.com/Tale-Star/backend/blob/59bd8afd49e1b5b65caf9a11eaa69869184d68e2/app/generative_media/infrastructure/comfyui_adapter.py).

## 7.2.2.4. Testing Suite Evidence for Sprint Review

La suite local del backend aprobó 98 pruebas y omitió tres pruebas opcionales de modelos reales. Una ejecución adicional aprobó 42 pruebas contra PostgreSQL 17 desechable. Ruff y Mypy pasaron. El frontend web compiló y pasó ESLint. Flutter aprobó el análisis y 372 pruebas. En Azure se comprobó el registro, acceso, PIN válido e inválido, creación de cuentos, edición de páginas, trabajos de muestra, descarga autenticada y guardado en biblioteca.

## 7.2.2.5. Execution Evidence for Sprint Review

La navegación local con Caddy permitió iniciar sesión, guardar una imagen de muestra, reproducir audio y consultar la biblioteca. La comprobación por HTTP incluyó registro, PIN correcto e incorrecto y la edición de una página. Tras reiniciar API y worker, se recuperaron el cuento editado y el contenido de la biblioteca. Los medios conservaron sus hashes SHA-256.

| Flujo | Captura de la prueba local |
| :--- | :--- |
| Inicio de sesión web | <img src="imgs/evidence/sprint2-local-login.png" alt="Inicio de sesión de Tale Star en navegador" width="660" /> |
| Imagen de muestra guardada | <img src="imgs/evidence/sprint2-local-images.png" alt="Interfaz local con imagen preexistente devuelta como muestra por el backend" width="660" /> |
| Reproductor de audio de muestra | <img src="imgs/evidence/sprint2-local-music.png" alt="Reproductor de Tale Star con audio de muestra" width="660" /> |
| Biblioteca con contenido persistido | <img src="imgs/evidence/sprint2-local-library.png" alt="Biblioteca de la cuenta de prueba con imágenes y cuentos" width="660" /> |
| Inicio del APK en emulador | <img src="imgs/evidence/sprint2-local-android.png" alt="Pantalla de inicio de sesión en emulador Android Pixel 8" width="270" /> |

<a id="sprint2-image-inference-local"></a>
**Caso de prueba: inferencia de imagen en local.** El equipo envía una instrucción desde Tale Star y graba la pantalla mientras se procesa la solicitud. La prueba muestra la actividad de los procesos de generación en el Administrador de tareas y la imagen resultante en la interfaz. El resultado esperado es que el trabajo pase de la solicitud a una imagen visible mientras el procesamiento se ejecuta en el equipo. La grabación reúne ambos momentos de la prueba. [Video de generación local · 1 min 27 s](https://youtu.be/VP7V8xh58Mg).

<a id="sprint2-ar-demo"></a>
**Demostración de realidad aumentada.** El equipo grabó el flujo de lectura con AR en un dispositivo Android físico. Esta evidencia complementa la prueba de instalación, inicio de sesión y consulta de Biblioteca con el APK conectado en el emulador. [Video de la demostración móvil · 3 min 7 s](https://youtu.be/b3CzHCrduWg).

En el entorno público se completaron trabajos de imagen y música con el catálogo de muestras. Después de reiniciar API y worker, se inició sesión con la misma cuenta y se recuperaron el texto editado, las tres clases de recursos guardados y archivos PNG y FLAC con los mismos hashes SHA-256. En la web se comprobó la reproducción del audio y la carga de las vistas de biblioteca.

| Flujo público en Azure | Captura |
| :--- | :--- |
| Inicio de sesión web | <img src="imgs/evidence/sprint2-azure-login.png" alt="Inicio de sesión de la demo web" width="660" /> |
| Imagen de muestra guardada | <img src="imgs/evidence/sprint2-azure-images.png" alt="Vista previa de una imagen de muestra y confirmación de guardado" width="660" /> |
| Audio de muestra | <img src="imgs/evidence/sprint2-azure-music.png" alt="Reproductor del audio de muestra" width="660" /> |
| Biblioteca web | <img src="imgs/evidence/sprint2-azure-library.png" alt="Biblioteca web con imágenes de muestra guardadas" width="660" /> |

En el navegador se probó también el formulario de registro, la salida del modo infantil con rechazo del PIN incorrecto y el guardado de una página editada desde el editor. En Android, el APK conectó por HTTPS e inició sesión en un Pixel 8 emulado. La biblioteca mostró cuentos de la cuenta de presentación.

| Flujo en la demo pública | Captura |
| :--- | :--- |
| Registro desde la web | <img src="imgs/evidence/sprint2-azure-register.png" alt="Formulario web de registro" width="660" /> |
| Validación del PIN al salir del modo infantil | <img src="imgs/evidence/sprint2-azure-parental.png" alt="Diálogo que solicita el PIN parental" width="660" /> |
| Creación y edición de una página de cuento | <img src="imgs/evidence/sprint2-azure-story.png" alt="Editor de cuentos con el texto editado y confirmaciones de guardado" width="660" /> |
| Biblioteca conectada en Android | <img src="imgs/evidence/sprint2-azure-android.png" alt="Cuentos de la biblioteca conectada en un emulador Pixel 8" width="270" /> |

## 7.2.2.6. Services Documentation Evidence for Sprint Review

Se verificaron la interfaz Swagger, el esquema en `/openapi.json`, el estado en `/health` y las rutas GET públicas tanto en el entorno local como por HTTPS en Azure. El contrato abarca autenticación, PIN parental, edición de cuentos, trabajos de muestra, medios y biblioteca. [Swagger público](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs).

<p align="center"><img src="imgs/evidence/sprint2-azure-swagger.png" alt="Swagger público con rutas de estado, autenticación y PIN parental" width="850" /></p>

[Captura de Swagger local](imgs/evidence/sprint2-local-swagger.png).

Las rutas de la tabla se publican bajo `/api/v1`. Los identificadores de ruta son UUID. A partir del acceso, las operaciones protegidas requieren `Authorization: Bearer <token>`. Los ejemplos usan valores de prueba.

| Verbo y ruta | Entrada | Ejemplo de respuesta | Swagger |
| --- | --- | --- | --- |
| `POST /auth/register` | `email`, `display_name`, `password` y `parental_pin` opcional | `201` con el perfil creado y `access_token`. | [Registro](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/register_api_v1_auth_register_post) |
| `POST /auth/login` | `email` y `password` | `200` con `access_token` y `user`. Una credencial inválida devuelve `401`. | [Inicio de sesión](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/login_api_v1_auth_login_post) |
| `POST /auth/parental-pin/validate` | `pin` como cadena de 4 a 8 dígitos | `200` con `{"valid":true}` si coincide o `{"valid":false}` si el PIN es incorrecto. | [PIN parental](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/validate_parental_pin_api_v1_auth_parental_pin_validate_post) |
| `POST /stories` | Ejemplo de cuerpo `{"title":"Una aventura estelar"}` | `201` con `id`, `title` y datos del cuento creado. | [Crear cuento](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_story_api_v1_stories_post) |
| `POST /stories/{story_id}/pages` | `story_id`, `page_number` y, opcionalmente, `text` | `201` con el `id` de la página, su número y texto. | [Agregar página](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_story_page_api_v1_stories__story_id__pages_post) |
| `PATCH /stories/{story_id}/pages/{page_id}` | `story_id`, `page_id` y campos a editar. Ejemplo `{"text":"Comienza el viaje."}` | `200` con la página actualizada. | [Editar página](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/patch_story_page_api_v1_stories__story_id__pages__page_id__patch) |
| `POST /generations/images` | Instrucciones de imagen, perfil y `seed` opcional | `202` con `id` y `status` inicial `Pending`. | [Solicitar imagen](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Generative%20Media/create_image_generation_api_v1_generations_images_post) |
| `POST /generations/music` | `Duration` de 30 a 210 s, `Bpm` de 30 a 300, `Language` y `Output` | `202` con `id` y `status` inicial `Pending`. | [Solicitar música](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Generative%20Media/create_music_generation_api_v1_generations_music_post) |
| `GET /generations/{job_id}` | Identificador del trabajo | `200` con estado `Pending`, `Processing`, `Succeeded` o `Failed`. Un trabajo completado incluye el recurso en `result`. | [Consultar trabajo](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Generative%20Media/get_generation_api_v1_generations__job_id__get) |
| `GET /media/assets/{asset_id}` | Identificador del archivo | `200` con los bytes de un recurso autorizado, por ejemplo `image/png`. | [Recuperar archivo](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Media/get_media_by_id_api_v1_media_assets__asset_id__get) |
| `POST /library` | `type` (`story`, `image` o `music`) y `resource_id` | `201` con la entrada guardada y su `id`. | [Guardar en Biblioteca](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/create_library_item_api_v1_library_post) |
| `GET /library` | Opciones de filtro descritas en OpenAPI | `200` con la lista de entradas de la cuenta autenticada. | [Consultar Biblioteca](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/list_library_items_api_v1_library_get) |

## 7.2.2.7. Software Deployment Evidence for Sprint Review

El 29 de noviembre de 2026 quedó activa la VM Ubuntu 24.04 ARM64 `Standard_B2pls_v2` de 2 vCPU y 4 GiB en South Central US, con Azure for Students. La VM ejecuta los contenedores de Caddy, FastAPI y worker. El certificado del dominio se validó con un cliente TLS y HTTP redirige a HTTPS. El APK `1.0.4+5` se sirve desde el mismo dominio; se confirmó que el archivo descargado conserva su firma y hash, registrado en el Anexo C. La aplicación web se publica en Vercel y reenvía `/api/v1` a la API pública de Azure.

El proyecto Tale Star Demo en Supabase Free quedó activo en Oregon con PostgreSQL 17.12. API y worker se conectan mediante psycopg por el Session Pooler con TLS `verify-full`. Se verificó `20261129_0004` como migración vigente y RLS en diez tablas; la Data API está deshabilitada. El catálogo de la cuenta de presentación contiene cuatro cuentos de cuatro páginas, 17 imágenes y cuatro canciones. Supabase guarda los registros y Azure entrega los medios autenticados desde el volumen compartido. Tras reiniciar API y worker se recuperaron las cuentas, el PIN, los cuentos y la biblioteca.

## 7.2.2.8. Team Collaboration Insights during Sprint

La integración se puede rastrear mediante los tres commits de 7.2.2.3 y las capturas registradas en este informe. El historial Git registra cambios por autor. La asignación formal de historias, las reuniones y el esfuerzo por integrante quedan pendientes de documentar con registros del equipo.

<a id="75-propuesta-de-automatizacion-con-n8n"></a>
## 7.5. Propuesta de automatización futura con n8n

Con n8n, padres y cuidadores podrían continuar con otras tareas mientras se prepara un recurso y retomarlo cuando lo necesiten con el niño. Los docentes podrían recuperar el material antes de su clase. Cuando el Worker termine y guarde el resultado, Tale Star enviaría al [webhook autenticado de n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/) un evento con el identificador del trabajo y su estado. El flujo descartaría avisos duplicados y consultaría la preferencia del titular mediante una ruta interna. Enviaría un correo solo si el adulto activó las notificaciones. El enlace llevaría al resultado, protegido por el inicio de sesión de Tale Star. Un [flujo de errores](https://docs.n8n.io/build/flow-logic/handle-errors-gracefully.md) registraría fallos de entrega para revisión del equipo. El aviso incluiría únicamente el estado y el enlace. Esta propuesta amplía los recorridos de los dos [Lean UX Problem Statements](README.md#1221-lean-ux-problem-statements).

<p align="center"><img src="imgs/diagrams/taleStarN8nProposal.png" alt="Figura 7.5.1. Propuesta de notificación autenticada al adulto al finalizar un trabajo en Tale Star" title="Figura 7.5.1 — Propuesta futura con n8n" width="100%" /></p>
<p align="center"><em>Figura 7.5.1. Propuesta futura de aviso y recuperación de una creación.</em></p>


<a id="anexo-c-desplegables"></a>
## Anexo C. Desplegables

### Aplicación web

Vercel reenvía `/api/v1` a la API de Azure. Se verificó el inicio de sesión y la carga de las imágenes de la Biblioteca en producción. Supabase conserva los registros y Azure sirve los archivos multimedia. [Abrir Tale Star](https://talestar-demo-web.vercel.app/login) · [Consultar Swagger en Azure](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs).

### Aplicación móvil descargable

El APK conectado de la rama `deploy` tiene versión `1.0.4+5` e identificador `com.startale.startale_mobile.demo`. Requiere Android 7.0 (API 24) o posterior. Se verificaron instalación, acceso y consulta de biblioteca en el emulador Pixel 8. El APK offline `1.0.3` es una compilación anterior con datos incluidos. [Descargar APK conectado](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/downloads/Tale-Star-Demo-1.0.4.apk).

SHA-256 del APK conectado: `b66086d2284fbf470e1868c6f0b51bda2657dc12dbaf49c7cf3de34a3cf7338b`. El APK descargado conserva la firma y el hash confirmados para este artefacto.

### Video de generación local

El caso de prueba y el acceso a la grabación figuran en la [evidencia de inferencia de imágenes del Sprint 2](#sprint2-image-inference-local).

### Demostración de realidad aumentada

La grabación se incluye en la [evidencia de lectura AR del Sprint 2](#sprint2-ar-demo).

[Volver al informe principal](README.md).
