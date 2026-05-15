# Autenticación

Los integradores externos (plataformas de publishers de terceros, herramientas internas fuera del dashboard de Adstter, scripts de automatización, etc.) se autentican contra el API de Adstter con un **`id_token` de Auth0** que el integrador obtiene intercambiando un refresh token de larga duración.

Existe también una vía paralela con encabezado `x-api-key` para un subconjunto pequeño de endpoints v3. Para integraciones nuevas recomendamos el flujo de Auth0 que se describe abajo — funciona contra todos los endpoints de la plataforma.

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

Los tres encabezados `x-` son requeridos por Google Cloud Endpoints. Envía los valores literales arriba a menos que te indiquemos lo contrario.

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
| `401 Unauthorized` | Token expirado, ausente, o enviaste el `access_token` en lugar del `id_token` | Vuelve a intercambiar el refresh token; usa el campo `id_token` |
| `403 Forbidden` | El token es válido pero la cuenta de servicio no tiene visibilidad sobre el recurso | Verifica que el `userId` corresponde a la cuenta dueña del recurso. Las cuentas de servicio solo ven sus propios recursos a menos que se les comparta explícitamente. |
| Error de CORS / `Origin not allowed` | Falta uno de los tres encabezados `x-` | Envíalos todos; el endpoint de subida de archivos los necesita también en el POST `multipart/form-data` |
| `NullPointerException` en el body | Un campo del cuerpo viene como `null` explícito | Elimina el campo en lugar de enviarlo como `null` |

## Próximos pasos

- [Guía de integración para publishers](./Guía-de-integración-para-publishers) — flujo end-to-end para publicar campañas y consumir reportes
- [Reportes de desempeño de campañas](./Reportes-de-desempeño-de-campañas) — endpoints de stats y recetas de agregación
- La especificación completa y canónica del API está en el repo del proyecto en `adstter.md` (cada endpoint, cada parámetro, cada gotcha)
