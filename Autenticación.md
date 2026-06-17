# Autenticación

Los integradores externos (plataformas de publishers de terceros, herramientas internas fuera del dashboard de Adstter, scripts de automatización, etc.) se autentican contra el API de Adstter con un **`id_token` de Auth0** que el integrador obtiene intercambiando un refresh token de larga duración.

Existe también una vía paralela con encabezado `x-api-key` para un subconjunto pequeño de endpoints v3. Para integraciones nuevas recomendamos el flujo de Auth0 que se describe abajo — funciona contra todos los endpoints de la plataforma.

Hay **dos variantes** del flujo de Auth0, según quién está detrás de la integración:

- **Refresh token (`grant_type: refresh_token`)** — para integraciones ligadas a una cuenta de usuario. Devuelve un `id_token`. **No** lleva parámetro `audience`. (Sección de abajo.)
- **Machine-to-Machine (`grant_type: client_credentials`)** — para integraciones servidor-a-servidor sin usuario humano. **Requiere el parámetro `audience`** y usa el `access_token` resultante. (Ver [Autenticación Machine-to-Machine](#autenticación-machine-to-machine-client_credentials).)

## Lo que Adstter te entrega

Abre un ticket con nosotros y te emitimos un paquete de cuenta de servicio:

| Campo | Ejemplo | Descripción |
|---|---|---|
| `AUTH0_DOMAIN` | `adstter.auth0.com` | Tenant de Auth0 — el mismo para todas las cuentas |
| `CLIENT_ID` | `JrcImTK35IUDsimjndk2tKHiTXNEiXmi` | Client ID de tu aplicación Auth0 |
| `CLIENT_SECRET` | `…` | Client secret de tu aplicación Auth0 |
| `REFRESH_TOKEN` | `…` | Refresh token de larga duración asociado a tu cuenta de servicio |
| `USER_ID` | `4726046939152384` | Tu id de cuenta Adstter — se envía como query param `userId` en cada llamada |

Trata el client secret y el refresh token como si fueran contraseñas. Guárdalos en tu gestor de secretos, rótalos cuando alguien deje el equipo, y nunca los subas a git.

La URL base del API es:

```
https://1-dot-front-end-dot-papirodev.appspot.com/_ah/api
```

(Las cuentas de producción usan el mismo path en el tenant productivo. El prefijo `1-dot-` selecciona el módulo `develop-front-end` de App Engine, que es el que atiende tráfico de partners.)

> ⚠️ **Importante para integraciones M2M:** el prefijo `1-dot-` fija una versión específica que corre el código anterior (Java 8) y **no** resuelve tokens Machine-to-Machine (responde `500 / NullPointerException`). Para el flujo `client_credentials` usa la versión vigente del módulo, sin fijar `1-dot-`:
> ```
> https://front-end-dot-papirodev.appspot.com/_ah/api
> ```

## Intercambiar el refresh token por un access token

Adstter valida cada request con un **ID token de Auth0**. Lo obtienes con un grant OAuth de refresh-token estándar:

```bash
curl -sS -X POST "https://adstter.auth0.com/oauth/token" \
  -H 'content-type: application/json' \
  -d '{
    "grant_type":    "refresh_token",
    "client_id":     "TU_CLIENT_ID",
    "client_secret": "TU_CLIENT_SECRET",
    "refresh_token": "TU_REFRESH_TOKEN"
  }'
```

Respuesta:

```json
{
  "access_token": "eyJhbGciOiJkaXIi…",
  "id_token":     "eyJhbGciOiJSUzI1NiI…",
  "scope":        "openid profile email offline_access",
  "expires_in":   86400,
  "token_type":   "Bearer"
}
```

**Usa `id_token`, no `access_token`.** El backend de Adstter fue construido alrededor de ID tokens de Auth0 — el campo `access_token` del OAuth es opaco para nuestros validadores y se rechaza. (Confuso pero estable.) En esta documentación nos referimos a este valor como `${TOKEN}`.

El ID token vive **24 horas** (`expires_in: 86400`). Cachéalo durante ese periodo; refresca antes de que expire. Los refresh tokens en sí no expiran — Adstter solo los rota cuando se solicita explícitamente.

## Autenticación Machine-to-Machine (client_credentials)

Para integraciones **servidor-a-servidor** sin un usuario humano detrás (un sistema que consulta tus datos en segundo plano, un cron de sincronización, etc.), Adstter soporta el grant **`client_credentials`** de Auth0. En lugar de un refresh token usas un par `client_id` / `client_secret` de una aplicación **Machine to Machine** que Adstter te aprovisiona y asocia a tu cuenta.

A diferencia del flujo de refresh token, este grant **requiere el parámetro `audience`**. Sin él Auth0 rechaza la petición (`access_denied` / `Service not enabled within domain`) o emite un token que el backend no acepta. Adstter te entrega el valor exacto de `audience`:

| Campo | Ejemplo | Descripción |
|---|---|---|
| `CLIENT_ID` | `Fzw…` | Client ID de tu app **Machine to Machine** (distinto del client_id del flujo SPA) |
| `CLIENT_SECRET` | `…` | Client secret de la app M2M |
| `AUDIENCE` | `JrcImTK35IUDsimjndk2tKHiTXNEiXmi` | Identificador del API que Adstter autoriza para tu app M2M |

```bash
curl -sS -X POST "https://adstter.auth0.com/oauth/token" \
  -H 'content-type: application/json' \
  -d '{
    "grant_type":    "client_credentials",
    "client_id":     "TU_CLIENT_ID",
    "client_secret": "TU_CLIENT_SECRET",
    "audience":      "JrcImTK35IUDsimjndk2tKHiTXNEiXmi"
  }'
```

Respuesta:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiI…",
  "token_type":   "Bearer",
  "expires_in":   86400
}
```

**Diferencias clave frente al flujo de refresh token:**

- El grant `client_credentials` **no devuelve `id_token`**. Aquí **sí** usas el `access_token` (es un JWT firmado, no opaco) como `${TOKEN}`.
- El token **no lleva email**: representa a una aplicación, no a una persona. Su `sub` es `{client_id}@clients`. Adstter mapea tu `client_id` a tu cuenta de usuario internamente; ese mapeo lo aprovisiona Adstter (abre un ticket). Hasta que el mapeo exista, las llamadas devuelven `Cliente M2M no asociado a ningún usuario`.
- **`audience` es obligatorio** en cada intercambio de token. El flujo de refresh token de arriba **no** lo usa.
- Usa la URL base **sin** el prefijo `1-dot-` (ver la nota en la sección de URL base).

A partir de aquí, las llamadas tienen exactamente la misma forma que el flujo estándar: el `access_token` va en el query string junto con `userId` y `alt=json` (ver abajo).

## Anatomía de cada llamada autenticada

Todas las llamadas comparten la misma forma:

```
{METHOD}  {BASE}/{path}
          ?userId={USER_ID}
          &access_token={TOKEN}
          &alt=json
```

con estos encabezados:

```
accept: */*
content-type: application/json
x-origin:         https://1-dot-front-end-dot-papirodev.appspot.com
x-referer:        https://1-dot-front-end-dot-papirodev.appspot.com/react.jsp
x-requested-with: XMLHttpRequest
```

Los tres encabezados `x-` son parte del contrato CORS que usa el dashboard web desde el navegador. Para llamadas **servidor-a-servidor** (curl, Postman, un backend) son **opcionales** — el token en el query string es suficiente. Inclúyelos si replicas el comportamiento del navegador o si te lo indicamos para un endpoint específico (p. ej. la subida de archivos `multipart/form-data`).

Sí, el access token va en el **query string**, no en un encabezado `Authorization`. Es una convención de Google Cloud Endpoints del diseño original de la plataforma — la mantenemos por compatibilidad.

### Smoke test

Una prueba de 5 segundos que verifica tu token y headers:

```bash
curl -sS -X POST "${BASE}/user/v1/findClientInfo\
?userId=${USER_ID}&access_token=${TOKEN}&alt=json" \
  -H 'accept: */*' -H 'content-type: application/json' \
  -H 'x-origin:         https://1-dot-front-end-dot-papirodev.appspot.com' \
  -H 'x-referer:        https://1-dot-front-end-dot-papirodev.appspot.com/react.jsp' \
  -H 'x-requested-with: XMLHttpRequest' \
  -d '{}'
```

Una respuesta sana devuelve `dbid`, `email` y los campos básicos del perfil. Si recibes `401` o `error.code: 401`, el token está mal — vuelve a hacer el intercambio del refresh token.

## Errores conocidos

| Síntoma | Causa | Solución |
|---|---|---|
| `401 Unauthorized` | Token expirado, ausente, o (flujo refresh token) enviaste el `access_token` en lugar del `id_token` | Vuelve a intercambiar el token; en el flujo refresh token usa `id_token`, en el flujo M2M usa `access_token` |
| `Cliente M2M no asociado a ningún usuario` (503) | Token M2M válido pero su `client_id` aún no está mapeado a una cuenta Adstter | Abre un ticket para que Adstter asocie tu `client_id` a tu cuenta |
| `500 / NullPointerException` (flujo M2M) | Llamaste a la versión fijada `1-dot-front-end…`, que corre código antiguo sin soporte M2M | Usa la URL base sin el prefijo `1-dot-` |
| `403 Forbidden` | El token es válido pero la cuenta de servicio no tiene visibilidad sobre el recurso | Verifica que el `userId` corresponde a la cuenta dueña del recurso. Las cuentas de servicio solo ven sus propios recursos a menos que se les comparta explícitamente. |
| Error de CORS / `Origin not allowed` | Falta uno de los tres encabezados `x-` | Envíalos todos; el endpoint de subida de archivos los necesita también en el POST `multipart/form-data` |
| `NullPointerException` en el body | Un campo del cuerpo viene como `null` explícito | Elimina el campo en lugar de enviarlo como `null` |

## Próximos pasos

- [Guía de integración para publishers](./Guía-de-integración-para-publishers) — flujo end-to-end para publicar campañas y consumir reportes
- [Reportes de desempeño de campañas](./Reportes-de-desempeño-de-campañas) — endpoints de stats y recetas de agregación
- La especificación completa y canónica del API está en el repo del proyecto en `adstter.md` (cada endpoint, cada parámetro, cada gotcha)
