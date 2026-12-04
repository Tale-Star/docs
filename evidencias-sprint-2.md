# 7.2.2. Sprint 2

Este corte del Sprint 2 reúne evidencia de desarrollo, pruebas locales y validación de la demo pública en Azure al 29 de noviembre de 2026.

## 7.2.2.1. Sprint Planning 2

Nuestro objetivo fue conectar la web y Android a una demo pública con cuentas, cuentos, PIN parental y Biblioteca persistente, y comprobar el uso de AR en Android.

| Fecha de la evidencia (Lima) | Avance | Registro |
| --- | --- | --- |
| 06/11/2026 | Ricardo Fernando Cardenas Minaya incorpora la base del cliente Android. | [Frontend móvil `608f48d`](https://github.com/Tale-Star/frontend-mobile/commit/608f48d) |
| 14/11/2026 | Mariano Moises Oblitas Davila integra el anclaje en AR de cuentos recuperados del backend. | [Frontend móvil `cf243a0`](https://github.com/Tale-Star/frontend-mobile/commit/cf243a0) |
| 28/11/2026 | Mariano incorpora la creación de medios y cuentos en Android y optimiza el modelo de imagen residente en el entorno local. | [Frontend móvil `badadad`](https://github.com/Tale-Star/frontend-mobile/commit/badadad) · [Backend `59bd8af`](https://github.com/Tale-Star/backend/commit/59bd8af) |
| 29/11/2026 | Mariano integra Supabase, la web en Vercel y el APK conectado. El equipo registra la comprobación del incremento. | [Backend `c92dbe3`](https://github.com/Tale-Star/backend/commit/c92dbe3) · [Web `6efb29f`](https://github.com/Tale-Star/frontend-web/commit/6efb29f) · [APK `07b8322`](https://github.com/Tale-Star/frontend-mobile/commit/07b8322) · [Informe `2f49a21`](https://github.com/Tale-Star/docs/commit/2f49a21) |

Consideramos cumplido el recorrido de entrega cuando el adulto puede entrar, configurar o validar el PIN, guardar y volver a abrir un cuento y recuperar su Biblioteca con el APK conectado. Para comprobar la persistencia reiniciamos la API y el worker y recuperamos los datos y archivos. La lectura AR tiene su propia prueba en un teléfono compatible. La evidencia técnica del incremento abarca del 6 al 29 de noviembre.

## 7.2.2.2. Sprint Backlog 2

La tabla reúne el trabajo que probamos al cerrar el incremento.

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

El 2 de diciembre de 2026 ejecutamos la suite del backend sobre una base SQLite temporal y el catálogo de muestras. Los escenarios de aceptación usan las rutas de FastAPI y el worker del proyecto.

| Nivel | Resultado | Qué verifica |
| --- | --- | --- |
| Unit Tests | 42 aprobadas | Reglas de dominio, políticas de solicitudes, configuraciones y adaptadores aislados. |
| Integration Tests | 56 aprobadas y 3 omitidas | Rutas HTTP, persistencia de trabajos y archivos, y bloqueo compartido. Las tres pruebas omitidas requieren los modelos y servicios locales de generación. |
| Acceptance Tests | 3 aprobadas | PIN parental válido e inválido, y recorrido de solicitud de imagen, guardado como favorita y lectura autorizada en la Biblioteca. |
| **Suite completa** | **101 aprobadas y 3 omitidas** | Ejecución local con modelos reales desactivados. |

| Commit | Evidencia de pruebas |
| --- | --- |
| [158dd7a](https://github.com/Tale-Star/backend/commit/158dd7a84a21db4d8009c307abb923f6bb828a78) | [Escenarios `.feature`](https://github.com/Tale-Star/backend/blob/158dd7a84a21db4d8009c307abb923f6bb828a78/tests/acceptance/parental_library.feature) y [pasos en Python](https://github.com/Tale-Star/backend/blob/158dd7a84a21db4d8009c307abb923f6bb828a78/tests/acceptance/test_parental_library.py), con `pytest-bdd` fijado en las dependencias de desarrollo. |

La rama de evidencia parte de la compilación pública del backend. Para reproducir las pruebas en un entorno de desarrollo con Python 3.12:

```bash
git switch evidence/academic-correction-10
uv sync --locked --extra dev --no-install-project
uv run --no-sync pytest -q
uv run --no-sync pytest --gherkin-terminal-reporter tests/acceptance
```

La comprobación en navegador y dispositivo se describe en la [evidencia de ejecución](README.md#7225-execution-evidence-for-sprint-review).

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
**Caso de prueba: inferencia de imagen en local.** El equipo envía una instrucción desde Tale Star y graba la pantalla mientras se procesa la solicitud. La prueba muestra la actividad de los procesos de generación en el Administrador de tareas y la imagen resultante en la interfaz. El resultado esperado es que el trabajo pase de la solicitud a una imagen visible mientras el procesamiento se ejecuta en el equipo. La grabación reúne ambos momentos de la prueba. [Video de generación local · 1 min 27 s](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202310222_upc_edu_pe/IQCoyJI8h14aT68j_QG2RAaLAVor-LCzurDZ3mClCVnyC7o).

<a id="sprint2-ar-demo"></a>
**Demostración de realidad aumentada.** El equipo grabó el flujo de lectura con AR en un dispositivo Android físico. Esta evidencia complementa la prueba de instalación, inicio de sesión y consulta de Biblioteca con el APK conectado en el emulador. [Video de la demostración móvil · 3 min 7 s](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202310222_upc_edu_pe/IQCWCpj3Wj4yR6JAJG5t0_CHAc9jJgVt6XimupOo7VOlmOE).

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

El contrato de la demo se publica bajo HTTPS. Cada operación incluye el verbo y la ruta, parámetros y cuerpo cuando corresponden, una llamada `curl`, y la descripción del resultado y sus códigos. La referencia abarca las **43 operaciones** del esquema del 2 de diciembre de 2026.

[Swagger público](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs) · [OpenAPI publicado](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/openapi.json) · [Referencia de los 43 endpoints](referencia-api.md).

<p align="center"><img src="imgs/evidence/sprint2-azure-swagger.png" alt="Swagger público de Tale Star en Azure" width="850" /></p>

Las siguientes llamadas ilustran el recorrido principal. Salvo el registro y el acceso, se envía `Authorization: Bearer <token>`. Los `id` de las llamadas se obtienen al crear o recuperar el recurso.

| Verbo y ruta | Ejemplo de entrada | Respuesta |
| --- | --- | --- |
| `POST /api/v1/auth/register` | JSON con `email`, `display_name`, `password` y, opcionalmente, `parental_pin` | `201` con `access_token` y `user`. |
| `POST /api/v1/auth/login` | JSON con `email` y `password` de la cuenta | `200` con token para las rutas protegidas. |
| `POST /api/v1/auth/parental-pin/validate` | Cuerpo `{"pin":"4321"}` | `200` con `valid` en `true` o `false`. |
| `POST /api/v1/stories` | Cuerpo `{"title":"Un día para compartir"}` | `201` con el identificador y los campos del cuento. |
| `PATCH /api/v1/stories/{story_id}/pages/{page_id}` | IDs en la ruta y cuerpo `{"text":"Luna compartió sus colores."}` | `200` con la página actualizada. |
| `POST /api/v1/generations/images` | Cuerpo `{"FreePrompt":"Una niña comparte sus colores","Seed":42}` | `202` con `id` de trabajo y estado `Pending`. |
| `POST /api/v1/generations/music` | Cuerpo `{"Duration":30,"Bpm":90,"Language":"Español","Output":"song"}` | `202` con `id` de trabajo y estado `Pending`. |
| `GET /api/v1/generations/{job_id}` | El `job_id` en la ruta | `200` con el estado y el resultado cuando finaliza. |
| `GET /api/v1/library?type=story` | Filtro opcional `type=story` en la consulta | `200` con las entradas de la cuenta. |

| Commit | Evidencia |
| --- | --- |
| [d4056f3](https://github.com/Tale-Star/backend/commit/d4056f3) | Publicación inicial de la documentación API. |
| [c92dbe3](https://github.com/Tale-Star/backend/commit/c92dbe3) | Configuración del backend y del gateway HTTPS de la demo. |
| [2f49a21](https://github.com/Tale-Star/docs/commit/2f49a21) | Capturas y documentación del despliegue y de los servicios del Sprint 2. |
| [42b3d4a](https://github.com/Tale-Star/docs/commit/42b3d4a8fb557d0f5a996e233437f6e35b325d9e) | Referencia de rutas con ejemplos de llamada y descripción de respuestas para la entrega final. |

## 7.2.2.7. Software Deployment Evidence for Sprint Review

El 29 de noviembre de 2026 quedó activa la VM Ubuntu 24.04 ARM64 `Standard_B2pls_v2` de 2 vCPU y 4 GiB en South Central US, con Azure for Students. La VM ejecuta los contenedores de Caddy, FastAPI y worker. El certificado del dominio se validó con un cliente TLS y HTTP redirige a HTTPS. El APK `1.0.4+5` se sirve desde el mismo dominio; se confirmó que el archivo descargado conserva su firma y hash, registrado en el Anexo C. La aplicación web se publica en Vercel y reenvía `/api/v1` a la API pública de Azure.

El proyecto Tale Star Demo en Supabase Free quedó activo en Oregon con PostgreSQL 17.12. API y worker se conectan mediante psycopg por el Session Pooler con TLS `verify-full`. Se verificó `20261129_0004` como migración vigente y RLS en diez tablas; la Data API está deshabilitada. El catálogo de la cuenta de presentación contiene cuatro cuentos de cuatro páginas, 17 imágenes y cuatro canciones. Supabase guarda los registros y Azure entrega los medios autenticados desde el volumen compartido. Tras reiniciar API y worker se recuperaron las cuentas, el PIN, los cuentos y la biblioteca.

## 7.2.2.8. Team Collaboration Insights during Sprint

Ricardo aportó la base de Android y el recorrido de AR. Mariano integró la web, el servidor y el APK conectado a la demo. Los [aportes por integrante](README.md#7218-team-collaboration-insights-during-sprint) están en el informe.

La propuesta de tecnologías emergentes y el uso hipotético de n8n se documentan ahora en [4.1.1. Design Purpose del informe principal](README.md#411-design-purpose).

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
