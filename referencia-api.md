# Referencia de la API de Tale Star

Las operaciones corresponden al contrato de la demo pública, consultado el 2 de diciembre de 2026. Los ejemplos usan una cuenta ficticia y valores de referencia. Para probar rutas protegidas, usa un token emitido para una cuenta de prueba y sustituye los identificadores por recursos de esa cuenta.

[Swagger público](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs) · [Contrato OpenAPI](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/openapi.json) · [Informe de Tale Star](README.md#7226-services-documentation-evidence-for-sprint-review).

```bash
API='https://talestar-demo-2026.southcentralus.cloudapp.azure.com'
TOKEN='<token de una cuenta de prueba>'
```

Los parámetros de ruta `story_id`, `page_id`, `item_id`, `job_id` y `asset_id` son UUID. Algunas operaciones permiten un filtro `q` o filtros de tipo y favorito. El estado `202` indica que la solicitud quedó en cola y debe consultarse por su ID.

## Estado del servicio

### `GET /health`

No recibe parámetros ni cuerpo.

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/health"
```

**Respuesta `200`**. `{"status":"ok"}` indica que la API atiende solicitudes.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Health/health_health_get).

### `GET /api/v1/health`

No recibe parámetros ni cuerpo.

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/health"
```

**Respuesta `200`**. `{"status":"ok"}` indica que la API atiende solicitudes.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Health/versioned_health_api_v1_health_get).

## Información legal

### `GET /api/v1/legal/terms`

No recibe parámetros ni cuerpo.

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/legal/terms"
```

**Respuesta `200`**. Versión, fecha de vigencia, idioma y secciones de los términos.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Legal/get_terms_api_v1_legal_terms_get).

## Cuenta y PIN parental

### `POST /api/v1/auth/register`

**Cuerpo JSON**. `email` (email, obligatorio), `display_name` (string, obligatorio), `password` (string, obligatorio), `parental_pin` (cadena de 4 a 8 dígitos / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/auth/register" \
  -H 'Content-Type: application/json' \
  --data '{"email":"docente@example.com","display_name":"Docente de prueba","password":"ClaveEjemplo2026!","parental_pin":"4321"}'
```

**Respuesta `201`**. Token de acceso `access_token`, tipo de token y perfil `user`.

**Otros estados**. `422` entrada inválida, `409` conflicto con un registro existente, `429` límite de solicitudes alcanzado.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/register_api_v1_auth_register_post).

### `POST /api/v1/auth/login`

**Cuerpo JSON**. `email` (email, obligatorio), `password` (string, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/auth/login" \
  -H 'Content-Type: application/json' \
  --data '{"email":"docente@example.com","password":"ClaveEjemplo2026!"}'
```

**Respuesta `200`**. Token de acceso `access_token`, tipo de token y perfil `user`.

**Otros estados**. `422` entrada inválida, `401` credenciales inválidas o sesión requerida, `429` límite de solicitudes alcanzado.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/login_api_v1_auth_login_post).

### `GET /api/v1/auth/me`

No recibe parámetros ni cuerpo.

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/auth/me" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificador, correo, nombre visible y estado de configuración del PIN.

**Otros estados**. `422` entrada inválida, `401` credenciales inválidas o sesión requerida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/profile_api_v1_auth_me_get).

### `PUT /api/v1/auth/parental-pin`

**Cuerpo JSON**. `current_password` (string, obligatorio), `pin` (cadena de 4 a 8 dígitos, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X PUT "$API/api/v1/auth/parental-pin" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"current_password":"ClaveEjemplo2026!","pin":"4321"}'
```

**Respuesta `200`**. Perfil actualizado con el indicador `pin_configured`.

**Otros estados**. `422` entrada inválida, `401` credenciales inválidas o sesión requerida, `429` límite de solicitudes alcanzado.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/set_parental_pin_api_v1_auth_parental_pin_put).

### `POST /api/v1/auth/parental-pin/validate`

**Cuerpo JSON**. `pin` (cadena de 4 a 8 dígitos, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/auth/parental-pin/validate" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"pin":"4321"}'
```

**Respuesta `200`**. `{"valid":true}` si el PIN coincide. Para un PIN incorrecto responde `{"valid":false}`.

**Otros estados**. `422` entrada inválida, `401` credenciales inválidas o sesión requerida, `429` límite de solicitudes alcanzado.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Authentication/validate_parental_pin_api_v1_auth_parental_pin_validate_post).

## Autoría de cuentos

### `POST /api/v1/characters`

**Cuerpo JSON**. `name` (string, obligatorio), `description` (string, opcional), `visual_description` (string, opcional), `attributes` (object, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/characters" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"name":"Luna"}'
```

**Respuesta `201`**. Identificador, nombre, descripción, rasgos y fechas del personaje.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_character_api_v1_characters_post).

### `GET /api/v1/characters`

**Parámetros**. `q` (consulta, string / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/characters?q=jard%C3%ADn" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Lista de registros. Identificador, nombre, descripción, rasgos y fechas del personaje.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/list_characters_api_v1_characters_get).

### `GET /api/v1/characters/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/characters/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificador, nombre, descripción, rasgos y fechas del personaje.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/get_character_api_v1_characters__item_id__get).

### `PATCH /api/v1/characters/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `name` (string / null, opcional), `description` (string / null, opcional), `visual_description` (string / null, opcional), `attributes` (object / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X PATCH "$API/api/v1/characters/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"description":"Una niña curiosa"}'
```

**Respuesta `200`**. Identificador, nombre, descripción, rasgos y fechas del personaje.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/patch_character_api_v1_characters__item_id__patch).

### `DELETE /api/v1/characters/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X DELETE "$API/api/v1/characters/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `204`**. El recurso se eliminó. La respuesta no lleva cuerpo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/delete_character_api_v1_characters__item_id__delete).

### `POST /api/v1/scenarios`

**Cuerpo JSON**. `name` (string, obligatorio), `description` (string, opcional), `visual_description` (string, opcional), `seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/scenarios" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"name":"El jardín"}'
```

**Respuesta `201`**. Identificador, nombre, descripción visual, semilla y fechas del escenario.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_scenario_api_v1_scenarios_post).

### `GET /api/v1/scenarios`

**Parámetros**. `q` (consulta, string / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/scenarios?q=jard%C3%ADn" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Lista de registros. Identificador, nombre, descripción visual, semilla y fechas del escenario.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/list_scenarios_api_v1_scenarios_get).

### `GET /api/v1/scenarios/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/scenarios/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificador, nombre, descripción visual, semilla y fechas del escenario.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/get_scenario_api_v1_scenarios__item_id__get).

### `PATCH /api/v1/scenarios/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `name` (string / null, opcional), `description` (string / null, opcional), `visual_description` (string / null, opcional), `seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X PATCH "$API/api/v1/scenarios/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"description":"Jardín de la escuela"}'
```

**Respuesta `200`**. Identificador, nombre, descripción visual, semilla y fechas del escenario.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/patch_scenario_api_v1_scenarios__item_id__patch).

### `DELETE /api/v1/scenarios/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X DELETE "$API/api/v1/scenarios/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `204`**. El recurso se eliminó. La respuesta no lleva cuerpo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/delete_scenario_api_v1_scenarios__item_id__delete).

### `POST /api/v1/style-profiles`

**Cuerpo JSON**. `name` (string, obligatorio), `description` (string, opcional), `prompt_modifier` (string, opcional), `visual_settings` (object, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/style-profiles" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"name":"Acuarela"}'
```

**Respuesta `201`**. Identificador, nombre, modificador del prompt, configuración visual y fechas del estilo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_style_profile_api_v1_style_profiles_post).

### `GET /api/v1/style-profiles`

**Parámetros**. `q` (consulta, string / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/style-profiles?q=jard%C3%ADn" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Lista de registros. Identificador, nombre, modificador del prompt, configuración visual y fechas del estilo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/list_style_profiles_api_v1_style_profiles_get).

### `GET /api/v1/style-profiles/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/style-profiles/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificador, nombre, modificador del prompt, configuración visual y fechas del estilo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/get_style_profile_api_v1_style_profiles__item_id__get).

### `PATCH /api/v1/style-profiles/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `name` (string / null, opcional), `description` (string / null, opcional), `prompt_modifier` (string / null, opcional), `visual_settings` (object / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X PATCH "$API/api/v1/style-profiles/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"prompt_modifier":"Colores suaves"}'
```

**Respuesta `200`**. Identificador, nombre, modificador del prompt, configuración visual y fechas del estilo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/patch_style_profile_api_v1_style_profiles__item_id__patch).

### `DELETE /api/v1/style-profiles/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X DELETE "$API/api/v1/style-profiles/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `204`**. El recurso se eliminó. La respuesta no lleva cuerpo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/delete_style_profile_api_v1_style_profiles__item_id__delete).

### `POST /api/v1/stories`

**Cuerpo JSON**. `title` (string, obligatorio), `description` (string, opcional), `scenario_id` (uuid / null, opcional), `style_profile_id` (uuid / null, opcional), `seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/stories" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"title":"Un día para compartir"}'
```

**Respuesta `201`**. Identificador, título, descripción, referencias de escenario y estilo, semilla y fechas del cuento.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_story_api_v1_stories_post).

### `GET /api/v1/stories`

**Parámetros**. `q` (consulta, string / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/stories?q=jard%C3%ADn" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Lista de registros. Identificador, título, descripción, referencias de escenario y estilo, semilla y fechas del cuento.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/list_stories_api_v1_stories_get).

### `GET /api/v1/stories/{story_id}`

**Parámetros**. `story_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/stories/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificador, título, descripción, referencias de escenario y estilo, semilla y fechas del cuento.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/get_story_api_v1_stories__story_id__get).

### `PATCH /api/v1/stories/{story_id}`

**Parámetros**. `story_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `title` (string / null, opcional), `description` (string / null, opcional), `scenario_id` (uuid / null, opcional), `style_profile_id` (uuid / null, opcional), `seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X PATCH "$API/api/v1/stories/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"title":"Compartimos en el jardín"}'
```

**Respuesta `200`**. Identificador, título, descripción, referencias de escenario y estilo, semilla y fechas del cuento.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/patch_story_api_v1_stories__story_id__patch).

### `DELETE /api/v1/stories/{story_id}`

**Parámetros**. `story_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X DELETE "$API/api/v1/stories/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `204`**. El recurso se eliminó. La respuesta no lleva cuerpo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/delete_story_api_v1_stories__story_id__delete).

### `POST /api/v1/stories/{story_id}/pages`

**Parámetros**. `story_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `page_number` (integer de 1 a 1000, obligatorio), `action` (string, opcional), `text` (string, opcional), `visual_config` (object, opcional), `character_ids` (lista de uuid, opcional), `seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/stories/11111111-2222-4333-8444-555555555555/pages" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"page_number":1,"text":"Luna llegó al jardín."}'
```

**Respuesta `201`**. Identificadores de página y cuento, número de página, texto, acción y configuración visual.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta, `409` conflicto con un registro existente.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/create_story_page_api_v1_stories__story_id__pages_post).

### `GET /api/v1/stories/{story_id}/pages`

**Parámetros**. `story_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/stories/11111111-2222-4333-8444-555555555555/pages" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Lista de registros. Identificadores de página y cuento, número de página, texto, acción y configuración visual.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/list_story_pages_api_v1_stories__story_id__pages_get).

### `GET /api/v1/stories/{story_id}/pages/{page_id}`

**Parámetros**. `story_id` (ruta, uuid, obligatorio), `page_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/stories/11111111-2222-4333-8444-555555555555/pages/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificadores de página y cuento, número de página, texto, acción y configuración visual.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/get_story_page_api_v1_stories__story_id__pages__page_id__get).

### `PATCH /api/v1/stories/{story_id}/pages/{page_id}`

**Parámetros**. `story_id` (ruta, uuid, obligatorio), `page_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `page_number` (integer de 1 a 1000 / null, opcional), `action` (string / null, opcional), `text` (string / null, opcional), `visual_config` (object / null, opcional), `character_ids` (lista de uuid / null, opcional), `seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X PATCH "$API/api/v1/stories/11111111-2222-4333-8444-555555555555/pages/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"text":"Luna compartió sus colores."}'
```

**Respuesta `200`**. Identificadores de página y cuento, número de página, texto, acción y configuración visual.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta, `409` conflicto con un registro existente.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/patch_story_page_api_v1_stories__story_id__pages__page_id__patch).

### `DELETE /api/v1/stories/{story_id}/pages/{page_id}`

**Parámetros**. `story_id` (ruta, uuid, obligatorio), `page_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X DELETE "$API/api/v1/stories/11111111-2222-4333-8444-555555555555/pages/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `204`**. El recurso se eliminó. La respuesta no lleva cuerpo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Creative%20Authoring/delete_story_page_api_v1_stories__story_id__pages__page_id__delete).

## Trabajos de imagen y música

### `POST /api/v1/generations/images`

**Cuerpo JSON**. `Action` (string, opcional), `Emotion` (string, opcional), `Scene` (string, opcional), `Moment` (string, opcional), `Extra` (string, opcional), `FreePrompt` (string, opcional), `Style` (string, opcional), `Characters` (lista de string, opcional), `Objects` (lista de string, opcional), `Seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/generations/images" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"FreePrompt":"Una niña comparte sus colores en un jardín de cuento","Seed":42}'
```

**Respuesta `202`**. Trabajo aceptado con `id` y estado inicial `Pending`. La generación se consulta por ese identificador.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Generative%20Media/create_image_generation_api_v1_generations_images_post).

### `POST /api/v1/generations/music`

**Cuerpo JSON**. `Caption` (string, opcional), `Duration` (integer de 30 a 210, obligatorio), `Bpm` (integer de 30 a 300, obligatorio), `Voice` (string, opcional), `Language` (Español / English, obligatorio), `Output` (song / instrumental, obligatorio), `Genre` (lista de string, opcional), `Mood` (lista de string, opcional), `Instruments` (lista de string, opcional), `Production` (lista de string, opcional), `Sections` (lista de object, opcional), `Seed` (integer de 0 a 4.29497e+09 / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/generations/music" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"Caption":"Canción para compartir","Duration":30,"Bpm":90,"Language":"Español","Output":"song"}'
```

**Respuesta `202`**. Trabajo aceptado con `id` y estado inicial `Pending`. La generación se consulta por ese identificador.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Generative%20Media/create_music_generation_api_v1_generations_music_post).

### `GET /api/v1/generations/{job_id}`

**Parámetros**. `job_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/generations/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Trabajo con estado `Pending`, `Processing`, `Succeeded` o `Failed`. `result` identifica los medios al completarse y `error_message` describe un fallo si existe.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Generative%20Media/get_generation_api_v1_generations__job_id__get).

## Archivos multimedia

### `GET /api/v1/media/assets/{asset_id}`

**Parámetros**. `asset_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/media/assets/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Bytes del archivo autorizado con su tipo de contenido, por ejemplo `image/png` o `audio/flac`.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `404` recurso no disponible para la cuenta, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Media/get_media_by_id_api_v1_media_assets__asset_id__get).

### `GET /api/v1/media/{asset_key}`

**Parámetros**. `asset_key` (ruta, string, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/media/portada.png" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Bytes del archivo autorizado con su tipo de contenido, por ejemplo `image/png` o `audio/flac`.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `404` recurso no disponible para la cuenta, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Media/get_media_api_v1_media__asset_key__get).

## Biblioteca

### `POST /api/v1/library`

**Cuerpo JSON**. `type` (image / story / music, obligatorio), `resource_id` (uuid, obligatorio), `name` (string / null, opcional), `description` (string, opcional).

**Ejemplo de llamada**

```bash
curl -i -X POST "$API/api/v1/library" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"type":"story","resource_id":"11111111-2222-4333-8444-555555555555"}'
```

**Respuesta `201`**. Identificador de la entrada, tipo, recurso, nombre, favorito y metadatos de acceso cuando corresponden.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta, `409` conflicto con un registro existente.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/create_library_item_api_v1_library_post).

### `GET /api/v1/library`

**Parámetros**. `type` (consulta, image / story / music / null, opcional), `q` (consulta, string / null, opcional), `favorite` (consulta, boolean / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/library?type=story&q=jard%C3%ADn&favorite=true" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Lista de registros. Identificador de la entrada, tipo, recurso, nombre, favorito y metadatos de acceso cuando corresponden.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/list_library_items_api_v1_library_get).

### `GET /api/v1/library/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X GET "$API/api/v1/library/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `200`**. Identificador de la entrada, tipo, recurso, nombre, favorito y metadatos de acceso cuando corresponden.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/get_library_item_api_v1_library__item_id__get).

### `PATCH /api/v1/library/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Cuerpo JSON**. `name` (string / null, opcional), `description` (string / null, opcional), `favorite` (boolean / null, opcional).

**Ejemplo de llamada**

```bash
curl -i -X PATCH "$API/api/v1/library/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"favorite":true}'
```

**Respuesta `200`**. Identificador de la entrada, tipo, recurso, nombre, favorito y metadatos de acceso cuando corresponden.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/patch_library_item_api_v1_library__item_id__patch).

### `DELETE /api/v1/library/{item_id}`

**Parámetros**. `item_id` (ruta, uuid, obligatorio).

**Ejemplo de llamada**

```bash
curl -i -X DELETE "$API/api/v1/library/11111111-2222-4333-8444-555555555555" \
  -H "Authorization: Bearer $TOKEN"
```

**Respuesta `204`**. El recurso se eliminó. La respuesta no lleva cuerpo.

**Otros estados**. `401` credenciales inválidas o sesión requerida, `422` entrada inválida, `404` recurso no disponible para la cuenta.

[Abrir operación en Swagger](https://talestar-demo-2026.southcentralus.cloudapp.azure.com/docs#/Content%20Library/delete_library_item_api_v1_library__item_id__delete).
