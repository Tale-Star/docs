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
| Clientes web y Android | Web validada en navegador. APK publicado y probado contra la API pública en un Pixel 8 emulado. |
| Publicación | VM en Azure for Students, dominio HTTPS y Supabase Free migrado. |

## 7.2.2.3. Development Evidence for Sprint Review

Los cambios están publicados en GitHub en la rama `deploy` de cada repositorio.

| Repositorio | Commit | Cambio |
| :--- | :--- | :--- |
| Backend | [879847f](https://github.com/Tale-Star/backend/commit/879847f3804cac6fc3d6c39c32e739c223f00958) | Conexión PostgreSQL, migración Alembic, worker de muestras y configuración Caddy. |
| Web | [ea49f7c](https://github.com/Tale-Star/frontend-web/commit/ea49f7c54734f3a3b740fe6229396dd16d4a2a0a) | Conexión de mismo origen, acceso autenticado a medios y avisos de muestra. |
| Móvil | [07b8322](https://github.com/Tale-Star/frontend-mobile/commit/07b83225b31eab80771cfa4706b4ada2108b191f) | Origen de API configurable e identificador propio para el APK conectado. |

## 7.2.2.4. Testing Suite Evidence for Sprint Review

La suite local del backend aprobó 98 pruebas y omitió tres pruebas opcionales de modelos reales. Una ejecución adicional aprobó 42 pruebas contra PostgreSQL 17 desechable. Ruff y Mypy pasaron. El frontend web compiló y pasó ESLint. Flutter aprobó el análisis y 372 pruebas. En Azure se comprobó el registro, acceso, PIN válido e inválido, creación de cuentos, edición de páginas, trabajos de muestra, descarga autenticada y guardado en biblioteca.

## 7.2.2.5. Execution Evidence for Sprint Review

La navegación local con Caddy permitió iniciar sesión, guardar una imagen de muestra, reproducir audio y consultar la biblioteca. La comprobación por HTTP incluyó registro, PIN correcto e incorrecto y la edición de una página. Tras reiniciar API y worker, se recuperaron el cuento editado y el contenido de la biblioteca. Los medios conservaron sus hashes SHA-256.

| Flujo | Captura de la prueba local |
| :--- | :--- |
| Inicio de sesión web | <img src="imgs/evidence/sprint2-local-login.png" alt="Inicio de sesión de Tale Star en navegador" width="660" /> |
| Imagen de muestra guardada | <img src="imgs/evidence/sprint2-local-images.png" alt="Resultado de imagen de muestra en la demo web" width="660" /> |
| Reproductor de audio de muestra | <img src="imgs/evidence/sprint2-local-music.png" alt="Reproductor de Tale Star con audio de muestra" width="660" /> |
| Biblioteca con contenido persistido | <img src="imgs/evidence/sprint2-local-library.png" alt="Biblioteca de la cuenta de prueba con imágenes y cuentos" width="660" /> |
| Inicio del APK en emulador | <img src="imgs/evidence/sprint2-local-android.png" alt="Pantalla de inicio de sesión en emulador Android Pixel 8" width="270" /> |

En el entorno público se completaron trabajos de imagen y música con el catálogo de muestras. Después de reiniciar API y worker, se inició sesión con la misma cuenta y se recuperaron el texto editado, las tres clases de recursos guardados y archivos PNG y FLAC con los mismos hashes SHA-256. En la web se comprobó la reproducción del audio y la carga de las vistas de biblioteca. El seguimiento AR en un equipo físico sigue pendiente. El archivo del video de generación local está pendiente de incorporación en el [Anexo C](#anexo-c-desplegables).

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

Se verificaron la interfaz Swagger, el esquema en `/openapi.json` y el estado en `/health` tanto en el entorno local como por HTTPS en Azure. El contrato abarca autenticación, PIN parental, edición de cuentos, trabajos de muestra, medios y biblioteca. [Swagger público](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs).

<p align="center"><img src="imgs/evidence/sprint2-azure-swagger.png" alt="Swagger público con rutas de estado, autenticación y PIN parental" width="850" /></p>

[Captura de Swagger local](imgs/evidence/sprint2-local-swagger.png).

## 7.2.2.7. Software Deployment Evidence for Sprint Review

El 29 de noviembre de 2026 quedó activa la VM Ubuntu 24.04 ARM64 `Standard_B2pls_v2` de 2 vCPU y 4 GB en South Central US, con Azure for Students. La VM ejecuta los contenedores de Caddy, FastAPI y worker. El certificado del dominio se validó con un cliente TLS y HTTP redirige a HTTPS. El APK `1.0.4+5` se sirve desde el mismo dominio y su descarga se cotejó por SHA-256 con la compilación local.

El proyecto Tale Star Demo en Supabase Free (Nano) quedó activo en Oregon. Se verificó `20261129_0004` como migración vigente y RLS en diez tablas. La Data API quedó deshabilitada. El catálogo de la cuenta de presentación contiene cuatro cuentos de cuatro páginas, 17 imágenes y cuatro canciones. Supabase guarda los registros y Azure entrega los medios autenticados desde el volumen compartido.

## 7.2.2.8. Team Collaboration Insights during Sprint

La integración se puede rastrear mediante los tres commits de 7.2.2.3 y las capturas registradas en este informe. El historial Git registra cambios por autor. La asignación formal de historias, las reuniones y el esfuerzo por integrante quedan pendientes de documentar con registros del equipo.

<a id="anexo-c-desplegables"></a>
## Anexo C. Desplegables

### Aplicación web

Vercel publica la web a partir de la rama `deploy` y reenvía `/api/v1` a la API de Azure. Se verificaron el inicio de sesión y la carga de la biblioteca con imágenes en la URL de producción. Supabase conserva los registros y el worker de Azure sirve las muestras. [Abrir la demo web en Vercel](https://talestar-demo-web.vercel.app/login) · [Consultar Swagger en Azure](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs).

### Aplicación móvil descargable

El APK conectado de la rama `deploy` tiene versión `1.0.4+5` e identificador `com.startale.startale_mobile.demo`. Se verificaron instalación, acceso y consulta de biblioteca en el emulador Pixel 8. El APK offline `1.0.3` es una compilación anterior con datos incluidos. [Descargar APK conectado](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/downloads/Tale-Star-Demo-1.0.4.apk).

SHA-256 del APK conectado: `b66086d2284fbf470e1868c6f0b51bda2657dc12dbaf49c7cf3de34a3cf7338b`.

### Video de generación local

El equipo conserva un video de la ejecución de `main` con generación real de imágenes y música. Su archivo o enlace está pendiente de incorporarse. La evidencia de esta ejecución corresponde al backend local y se registra por separado del video de exposición.

[Volver al informe principal](README.md).
