# Tale Star · Evaluación heurística y videos

[Informe del trabajo final](README.md) · [Evidencias del Sprint 2](evidencias-sprint-2.md)

<a id="733-evaluaciones-segun-heuristicas"></a>
## 7.3.3. Evaluaciones según heurísticas

**Ficha de evaluación**

| Campo | Detalle |
|---|---|
| Producto | Tale Star |
| Carrera | Ingeniería de Software — Universidad Peruana de Ciencias Aplicadas (UPC) |
| Curso / NRC | Arquitecturas de Software Emergentes — 16365 |
| Docente | Enrique Alejandro Valdivia Verde |
| Auditor | Revisión interna de Tale Star |
| Fecha de inspección | 29/11/2026 |
| Versión evaluada y alcance | Interfaces disponibles al 29/11/2026 (sin número de versión declarado): landing, aplicación web y aplicación Android distribuida como APK. Inspección heurística con cuenta de prueba. Se revisaron el acceso desde la landing, el inicio y recuperación de sesión, la vista Música, la ayuda de generación de imágenes en web móvil y la búsqueda de la Biblioteca. La interfaz de Tale Star está dirigida a padres y cuidadores, y a docentes. |

Los hallazgos se obtuvieron mediante inspección de las interfaces con una cuenta de prueba. Las entrevistas de validación se registran en la sección 7.3.2.

Se revisaron el acceso desde la landing, el inicio y la recuperación de sesión en la web y Android, la interpretación de las etiquetas de Música, la lectura de la ayuda de Imágenes en una pantalla de 390 × 844 px y la búsqueda en la Biblioteca.

La prueba de realidad aumentada en un dispositivo físico se documenta en el Sprint 2. Esta inspección se limitó a Chrome y al APK 1.0.4+5 en un Pixel 8 emulado, con foco en los recorridos descritos.

### Escala de severidad

Se aplicó la escala de cuatro niveles del formato de evaluación heurística del curso.

| Nivel | Criterio |
|---:|---|
| **1** | Problema superficial, fácil de superar o infrecuente; se corrige si hay tiempo disponible. |
| **2** | Problema menor, algo más frecuente o difícil de superar; prioridad baja para la siguiente versión. |
| **3** | Problema mayor, frecuente o que el usuario no logra resolver; requiere prioridad alta. |
| **4** | Problema muy grave que impide continuar usando la herramienta; debe corregirse antes del lanzamiento. |

### Tabla resumen

La revisión identificó dos problemas mayores, dos menores y uno superficial. Los de severidad 3 interrumpen el acceso desde la landing o la recuperación de la cuenta.

| ID | Problema | Severidad | Heurística o principio |
|---|---|---:|---|
| [EH01](#eh01) | Los botones de acceso a la aplicación web y móvil de la landing están deshabilitados. | **3** | Arquitectura de información: localización de destinos |
| [EH02](#eh02) | La web no ofrece recuperación de acceso; Android muestra una confirmación de envío aunque el correo se simula en el cliente. | **3** | Usabilidad: recuperación de errores y acceso ([Jakob Nielsen / NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/)) |
| [EH03](#eh03) | La vista Música presenta etiquetas técnicas que no explican su contenido al usuario adulto. | **2** | Usabilidad: correspondencia con el lenguaje real ([Jakob Nielsen / NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/)) |
| [EH04](#eh04) | El texto de ayuda para generar imágenes es pequeño y no alcanza el contraste mínimo de texto normal. | **2** | Diseño inclusivo: proporcionar experiencias comparables; WCAG 2.2, criterio 1.4.3 ([W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)) |
| [EH05](#eh05) | El estado sin resultados no ofrece una acción única que restablezca la consulta y todos los filtros. | **1** | Arquitectura de información: usabilidad de búsqueda |

### Descripción de los problemas

<a id="eh01"></a>

#### EH01 — Acceso a las aplicaciones desde la landing

**Severidad** 3 — Problema mayor

**Heurística o principio** Arquitectura de información — localización de destinos.

**Problema.** En la [landing de Tale Star](https://tale-star.github.io/landing-page/), los botones «App web» y «App móvil» aparecen deshabilitados con el aviso «Próximamente». El [inicio de sesión de la aplicación web](https://talestar-demo-web.vercel.app/login) ya está disponible y también existe un APK distribuido mediante Azure. Desde la landing no se puede completar el recorrido para acceder a esos productos.

**Impacto.** Quien intenta entrar desde el punto de presentación del producto queda bloqueado en ese recorrido y no recibe un acceso funcional a las aplicaciones.

![Landing con los accesos a la aplicación web y móvil deshabilitados](imgs/heuristics/eh01-acceso-landing.png)

**Recomendación.** Habilitar los botones y dirigir «App web» al inicio de sesión disponible y «App móvil» a una página de descarga o instrucciones del APK. Si algún destino aún no está habilitado para usuarios, mostrarlo como no disponible sin presentarlo como un acceso accionable.

<a id="eh02"></a>

#### EH02 — Recuperación de acceso incoherente entre web y Android

**Severidad** 3 — Problema mayor

**Heurística** Usabilidad — ayudar a reconocer, diagnosticar y recuperarse de errores; la evaluación sigue los [principios de usabilidad de Jakob Nielsen publicados por NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/).

**Problema.** El formulario de inicio de sesión web solo ofrece entrar o crear una cuenta; no presenta una opción para restablecer el acceso. En Android sí aparece un enlace de recuperación, pero después de usarlo se muestra «Solicitud Enviada». El mismo aviso indica que el correo se simula en el cliente. La solicitud no permite restablecer la contraseña.

**Impacto.** En web, quien no recuerda su contraseña carece de una vía de recuperación desde el formulario. En Android, la confirmación puede hacerle creer que recibirá un correo y que podrá recuperar la cuenta, aunque el flujo no lo envía.

![Formulario web de inicio de sesión sin opción para recuperar el acceso](imgs/heuristics/eh02-recuperacion-acceso.png)

<img src="imgs/heuristics/eh02-recuperacion-android.png" alt="Aviso de recuperación en Android" width="320" />

**Recomendación.** Implementar un flujo real de recuperación y ofrecerlo en ambos clientes con pasos y mensajes coherentes. Mostrar una confirmación de envío solo cuando la solicitud se haya procesado; en caso contrario, indicar con claridad que la recuperación todavía no está disponible.

<a id="eh03"></a>

#### EH03 — Etiquetas técnicas en la vista Música

**Severidad** 2 — Problema menor

**Heurística** Usabilidad — correspondencia entre el sistema y el mundo real: emplear palabras y conceptos familiares para las personas usuarias ([Jakob Nielsen / NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/)).

**Problema.** En la vista Música se muestran los textos «Caption construido» y «Orden exacto utilizado por el adaptador del backend». Son etiquetas de implementación que no explican con claridad el contenido a un padre, cuidador o docente.

**Impacto.** La persona debe interpretar términos técnicos para entender qué representa la información y cómo se relaciona con la música mostrada.

![Etiquetas técnicas visibles en la vista Música](imgs/heuristics/eh03-lenguaje-musica.png)

**Recomendación.** Cambiar «Caption construido» por «Descripción de la música» y reemplazar la referencia al adaptador del backend por una explicación breve, en lenguaje cotidiano, que indique qué información se presenta y para qué puede servir.

<a id="eh04"></a>

#### EH04 — Contraste y tamaño del texto de ayuda

**Severidad** 2 — Problema menor

**Principio** Diseño inclusivo — proporcionar experiencias comparables. El criterio 1.4.3 de [WCAG 2.2 del W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) exige una relación de contraste mínima de 4.5:1 para texto normal.

**Problema.** En la ayuda de generación de imágenes de la web móvil, inspeccionada en un viewport de 390 × 844 px, el texto usa el color `#8d909b` y un tamaño de 10 px. Su contraste calculado contra blanco es 3.18:1, inferior al mínimo de 4.5:1 para texto normal; además, el tamaño reduce su legibilidad.

**Impacto.** La instrucción puede resultar difícil de leer, especialmente para personas con baja visión o sensibilidad reducida al contraste.

![Texto de ayuda de generación de imágenes en la vista móvil](imgs/heuristics/eh04-contraste-ayuda.png)

**Recomendación.** Medir el contraste con el fondo real que aparece detrás del texto y ajustar el color para alcanzar al menos 4.5:1. Aumentar el tamaño tipográfico a uno legible en móvil y comprobar la instrucción en el contexto de uso.

<a id="eh05"></a>

#### EH05 — Salida del estado sin resultados en la Biblioteca

**Severidad** 1 — Problema superficial

**Principio** Arquitectura de información — usabilidad de búsqueda.

**Problema.** Cuando una búsqueda no devuelve coincidencias, la Biblioteca presenta una instrucción. El estado vacío carece de una acción única que restablezca la consulta y todos los filtros. El control de borrado del campo elimina el texto y conserva los filtros aplicados.

**Impacto.** Para volver al listado completo, la persona debe borrar la consulta y revisar o quitar los filtros por separado.

![Estado sin resultados de la búsqueda en la Biblioteca](imgs/heuristics/eh05-busqueda-biblioteca.png)

**Recomendación.** Añadir una acción «Ver todas las creaciones» que limpie la consulta y todos los filtros y devuelva directamente el listado completo.

<a id="74-video-about-the-product"></a>
## 7.4. Video About-the-Product

La grabación muestra el recorrido de una persona adulta desde el inicio de sesión hasta la revisión de un recurso educativo. Presenta la creación de imágenes, la escritura del cuento por páginas y la configuración de la música. Luego muestra cómo recuperar las creaciones en la Biblioteca, controlar la salida del modo infantil con el PIN y colocar un cuento sobre una superficie en Android. La duración que indica el reproductor es **12 min 4 s**.

[![Vista previa oficial del video About-the-Product](https://i.ytimg.com/vi/5qs1HM4F4bk/hqdefault.jpg)](https://youtu.be/5qs1HM4F4bk)

[Ver About-the-Product en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202310222_upc_edu_pe/IQC0UiRcIET9T491EZsvH-dwAdMh1heJC5ePOp70dfhJp14).

| Inicio | Recorrido |
|---|---|
| 00:00 | Inicio de sesión y registro. |
| 00:31 | Navegación y perfil. |
| 04:58 | Editor de cuentos y gestión de páginas. |
| 06:21 | Parámetros de la creación musical. |
| 09:20 | Consulta y filtros de Biblioteca. |
| 09:48 | Demostración del modo infantil. |
| 11:01 | Lectura y colocación del cuento en realidad aumentada. |

<a id="video-about-the-team"></a>
## Video About-the-Team

La grabación presenta la necesidad educativa, el trabajo de investigación con ambos segmentos y las decisiones que llevaron de Lean UX al diseño y la implementación. El equipo explica cómo delimitó la autoría, la generación multimedia, la identidad y la Biblioteca. Los seis integrantes describen sus aportes y los aprendizajes del proyecto. La duración que indica el reproductor es **10 min 43 s**.

[![Vista previa oficial del video About-the-Team](https://i.ytimg.com/vi/uPa1ZUtRjZY/hqdefault.jpg)](https://youtu.be/uPa1ZUtRjZY)

[Ver About-the-Team en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202310222_upc_edu_pe/IQBave9dWLDDR5i-5MTcGXHpAcujZkvmZzub4jSzLutDOjo).

| Inicio | Secuencia |
|---|---|
| 00:00 | Presentación de Tale Star, segmentos y organización del equipo. |
| 00:52 | Investigación, entrevistas y artefactos de experiencia de usuario. |
| 01:51 | Event Storming, contextos y arquitectura C4. |
| 03:16 | Aprendizajes durante el desarrollo y la revisión de avances. |
| 04:21 | Testimonio de Diego Antonio Seijas Vasquez. |
| 05:46 | Testimonio de Jorge Luis Diaz Fiestas. |
| 06:44 | Testimonio de Ricardo Fernando Cardenas Minaya. |
| 07:44 | Testimonio de Mariano Moises Oblitas Davila. |
| 08:41 | Testimonio de Ariana Huapaya Buitron. |
| 09:40 | Testimonio de Fabiola Dayane Becerra Llempen. |
