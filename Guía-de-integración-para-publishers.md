# Guía de integración para publishers

Recorrido end-to-end para partners e integradores que necesitan operar Adstter desde su propia plataforma: subir artes, crear y administrar anuncios y campañas, publicar en pantallas, extender o acortar calendarios, despublicar, y consumir estadísticas de reproducción.

Esta página asume que ya leíste [Autenticación](./Autenticación) y que tienes un `${TOKEN}` y un `${USER_ID}` funcionando. Cada ejemplo de abajo asume las siguientes variables de ayuda:

```bash
BASE="https://1-dot-front-end-dot-papirodev.appspot.com/_ah/api"
ORIGIN="https://1-dot-front-end-dot-papirodev.appspot.com"
H=(-H 'accept: */*' -H 'content-type: application/json'
   -H "x-origin: ${ORIGIN}" -H "x-referer: ${ORIGIN}/react.jsp"
   -H 'x-requested-with: XMLHttpRequest')
Q="userId=${USER_ID}&access_token=${TOKEN}&alt=json"
```

## 1. Subir un arte (imagen, video o audio)

Dos pasos: pedir un URL de subida al API, luego hacer POST del archivo a ese URL como `multipart/form-data`.

### 1.1 Obtener un URL de subida

```bash
curl -sS -X POST "${BASE}/files/v1/stringresponse?${Q}" "${H[@]}" -d '{}'
```

```json
{ "result": "https://1-dot-front-end-dot-papirodev.appspot.com/_ah/upload/AMmfu6a…", "code": 0 }
```

El URL es válido para **una sola subida**.

### 1.2 Hacer POST del archivo

```bash
curl -sS -X POST "${UPLOAD_URL}" \
  -H "x-origin: ${ORIGIN}" -H "x-referer: ${ORIGIN}/react.jsp" -H 'x-requested-with: XMLHttpRequest' \
  -F "file=@/ruta/al/banner.png;type=image/png"
```

> **Siempre define el MIME type explícitamente.** El backend clasifica los archivos según el content-type:
> - `image/*` → se guarda como `Image`
> - `video/*` → se guarda como `Video`
> - `text/*`, `application/json`, `application/javascript` → `Text`
> - **Cualquier otra cosa → `Audio`** (default silencioso — fácil de equivocarse)
>
> Usa `file --brief --mime-type` para detectar el MIME real al vuelo.

Respuesta:

```json
{
  "dbid":        { "kind": "Image", "appId": "s~papirodev", "id": 5390188891734016 },
  "downloadUrl": "https://www.googleapis.com/download/storage/v1/b/…",
  "format":      "image/png",
  "width":       1920,
  "height":      540
}
```

Guarda el `dbid`. Lo vas a referenciar cuando crees el anuncio.

## 2. Crear un anuncio

```bash
curl -sS -X PUT "${BASE}/publishables/v1/createUpdateAd?${Q}" "${H[@]}" -d '{
  "name":            "Banner Q2",
  "description":     { "value": "Banner promocional Q2" },
  "startCommand":    { "value": "" },
  "completeCommand": { "value": "" },
  "mrlOptions":      { "value": "" },
  "tags":            ["promo", "q2"],
  "adType":          "MEDIA",
  "duration":        10,
  "interactive":     false,
  "presentations":   [],
  "mainImage":       { "kind": "Image", "appId": "s~papirodev", "id": 5390188891734016 }
}'
```

La respuesta incluye el nuevo `dbid` del anuncio.

Valores soportados de `adType`:

| Tipo | Campos de contenido requeridos |
|---|---|
| `MEDIA` | `mainImage` *o* `mainVideo` |
| `WEB` | `webpage` |
| `PROGRAMATIK` | `programatikType`, `apiKey` |
| `TEMPLATE` | `templateInstance` (Key) |
| `EXTERNAL` | `startCommand`, `completeCommand` |

Para un anuncio de video, reemplaza `mainImage` por `mainVideo` (kind `Video`) y deja `duration` por defecto (toma la duración real del video).

Para **actualizar** un anuncio existente, llama el mismo endpoint con el `dbid` existente en el body. Incluye solo los campos que quieras cambiar.

## 3. Crear una campaña y agregarle anuncios

### 3.1 Crear la campaña

```bash
curl -sS -X PUT "${BASE}/publishables/v1/createCampaign?${Q}" "${H[@]}" -d '{
  "name":        "Campaña Primavera 2026",
  "description": { "value": "Dos anuncios, cuatro semanas" },
  "images":      []
}'
```

La respuesta trae el nuevo `dbid` de la campaña.

### 3.2 Agregar un anuncio a la campaña

```bash
curl -sS -X PUT "${BASE}/publishables/v1/addItemToPublishableGroup?${Q}" "${H[@]}" -d '{
  "publishableGroup": { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" },
  "item":             { "kind": "Ad",       "appId": "s~papirodev", "id": "<adId>" }
}'
```

Para **quitar un anuncio** después (sin eliminar ninguno), usa `PUT /publishables/v1/itemfrompublishablegroup` con la misma forma del body.

> **Calendario propio por anuncio:** por defecto todos los anuncios de la campaña comparten el calendario de la publicación de la campaña (§5). Si necesitas que *un* anuncio corra con su propio horario/fechas dentro de la campaña, se le ata un `PublicationInfo` a su `PublishableGroupItem` vía `PUT publishables/v1/publishablegroupitem`. Ver [PublicationInfo: defaults, herencia y override por anuncio](./PublicationInfo-y-override-por-anuncio).

### 3.3 Actualizar una campaña

Mismo endpoint que la creación — incluye el `dbid` existente y solo los campos que quieres cambiar.

```bash
curl -sS -X PUT "${BASE}/publishables/v1/createCampaign?${Q}" "${H[@]}" -d '{
  "dbid":        { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" },
  "name":        "Primavera 2026 — extendida hasta junio",
  "description": { "value": "Descripción actualizada" }
}'
```

> **Atención:** la entidad Campaign tiene campos `startDate` / `endDate`, pero **son informativos solamente**. Las fechas que realmente controlan el calendario viven en `PublicationInfo` — ver §5.

## 4. Listar pantallas y grupos de pantallas

El publisher (la pantalla) es la segunda mitad de cada publicación. Encuentra las que tienes acceso:

### 4.1 Listar pantallas

```bash
curl -sS "${BASE}/publishers/v1/findDevicesByQuery?${Q}&query=" "${H[@]}"
```

```json
{
  "objects": [
    { "dbid": { "kind": "Device", "appId": "s~papirodev", "id": "5707799909236736" },
      "name": "CV SN LUCAS MULTICENTRO", "platform": "ANDROID",
      "bestWidth": 1920, "bestHeight": 1080 }
  ],
  "cursorWebSafeString": "Eg9SZWZyZW…"
}
```

Paginado por cursor, 20 por página. Pasa `&cursor=…` para la siguiente. `&query=foo` filtra por nombre. Para extraer todas las pantallas, pagina hasta que `cursorWebSafeString` deje de cambiar.

### 4.2 Listar grupos de pantallas

```bash
curl -sS "${BASE}/publishers/v1/findGroupsByQuery?${Q}&query=" "${H[@]}"
```

El `dbid.kind` de cada grupo es **`DeviceGroup`** (no `Group` — error común al publicar).

### 4.3 Pantallas dentro de un grupo

```bash
curl -sS -X PUT "${BASE}/publishers/v1/findObjectsByPublisherGroup?${Q}" "${H[@]}" -d '{
  "kind": "DeviceGroup", "appId": "s~papirodev", "id": "<groupId>"
}'
```

> El cuerpo es el `dbid` del `DeviceGroup`. El método es **`PUT publishers/v1/findObjectsByPublisherGroup`** (no `POST groups.findObjectItems`, que no existe en el API desplegado).

## 5. Publicar en una pantalla (o grupo) con un calendario

Publicar es **siempre un flujo de dos pasos**. La forma inline en una sola llamada falla silenciosamente (devuelve `code:0` pero no persiste nada) — el flujo de abajo es el único verificado contra producción.

### 5.1 Crear el calendario (`PublicationInfo`)

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublicationInfo?${Q}&overrideAdPublicationInfo=false" "${H[@]}" -d '{
  "publishable": { "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" },
  "publication": {
    "startDate":              "2026-05-14T00:00:00",
    "endDate":                "2026-05-21T23:59:59",
    "reproductionsPerPeriod": 1,
    "periodicity":            "HOURLY",
    "budget":                 0,
    "editorial":              ""
  },
  "calendars": [
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true], [true,true,true,true,true,true,true]
  ],
  "events": []
}'
```

> **Formato de fechas**: envía `YYYY-MM-DDTHH:mm:ss` en **hora local de la pantalla**. El sufijo `Z` se ignora silenciosamente — el backend lee los caracteres literales y los aplica a la zona horaria del workday del device. Si el operador dice "8 a.m.", envía `08:00:00`, **no** el equivalente UTC.
>
> **Forma del calendario**: `Boolean[24][7]` — índice externo = hora 0–23 local, índice interno = día donde `0=Domingo`, `1=Lunes`, … `6=Sábado`. El ejemplo de arriba es "todas las horas, todos los días". La fila 8 = 8 a.m. local en cada pantalla.
>
> **Valores válidos de `periodicity`**: `EVERY_MINUTE`, `FIVE_MINUTES`, `TEN_MINUTES`, `FIFTEEN_MINUTES`, `HALF_HOUR`, `HOURLY`, `DAILY`, `WEEKLY`, `MONTHLY`.

La respuesta trae el nuevo `PublicationInfo.dbid` — guárdalo para §5.2.

### 5.2 Crear la publicación

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublication?${Q}" "${H[@]}" -d '{
  "publishable":     { "kind": "Ad",             "appId": "s~papirodev", "id": "<adId>" },
  "publisher":       { "kind": "Device",         "appId": "s~papirodev", "id": "<deviceId>" },
  "publicationType": "ADVERTISING",
  "publicationInfo": { "kind": "PublicationInfo","appId": "s~papirodev", "id": "<publicationInfoId>" }
}'
```

`publicationType`: `ADVERTISING` (slot pagado, lo más común) o `EDITORIAL` (contenido propio / sin pago).

Para un **grupo**, usa `publisher.kind = "DeviceGroup"`. Para una **campaña**, usa `publishable.kind = "Campaign"` y el sistema reparte una publicación por cada anuncio dentro de la campaña. Todos esos anuncios comparten este `PublicationInfo` salvo que alguno tenga override propio — ver [PublicationInfo: defaults, herencia y override por anuncio](./PublicationInfo-y-override-por-anuncio).

### 5.3 Verificar

```bash
curl -sS -X POST "${BASE}/publish/v1/findPublicationsByPublishable?${Q}" "${H[@]}" -d '{
  "kind": "Ad", "appId": "s~papirodev", "id": "<adId>"
}'
```

`publicationDownloadedState` transiciona `NOT_DOWNLOADED → PENDING → DOWNLOADING → READY` conforme el player descarga el contenido.

## 6. Extender o acortar una publicación

Es el cambio recurrente más común. **Actualiza el `PublicationInfo` existente — nunca crees uno nuevo.** Crear un nuevo info para el mismo par anuncio/pantalla deja el viejo atado al player; el cambio "no se aplica" hasta que la pantalla haga un refresh duro de su caché.

### 6.1 Encontrar el PublicationInfo existente

```bash
curl -sS -X POST "${BASE}/publish/v1/findPublicationByParams?${Q}" "${H[@]}" -d '{
  "publisher":   { "kind": "Device",   "appId": "s~papirodev", "id": "<deviceId>" },
  "publishable": { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" }
}'
```

La respuesta trae `info.id` — ese es el `PublicationInfo.dbid.id` que necesitas.

### 6.2 Actualizarlo

Mismo endpoint que §5.1 pero con `publication.dbid` definido y `overrideAdPublicationInfo=true`:

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublicationInfo?${Q}&overrideAdPublicationInfo=true" "${H[@]}" -d '{
  "publishable": { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" },
  "publication": {
    "dbid":                   { "kind": "PublicationInfo", "appId": "s~papirodev", "id": "<publicationInfoId>" },
    "startDate":              "2026-05-14T00:00:00",
    "endDate":                "2026-06-20T23:59:59",
    "reproductionsPerPeriod": 2,
    "periodicity":            "HOURLY",
    "budget":                 0,
    "editorial":              ""
  },
  "calendars": [/* 24×7 — ver §5.1 */],
  "events": []
}'
```

- **Extender**: empuja `endDate` más adelante
- **Acortar**: trae `endDate` para atrás
- **Pausar sin despublicar**: pon `endDate` en una fecha pasada

## 7. Despublicar y eliminar — ciclo destructivo

Cuatro niveles, de menor a mayor impacto. Cada uno solo es reversible recreando la entidad — confirma con el operador antes de ejecutar.

### 7.1 Quitar un anuncio de una campaña

```bash
curl -sS -X PUT "${BASE}/publishables/v1/itemfrompublishablegroup?${Q}" "${H[@]}" -d '{
  "publishableGroup": { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" },
  "item":             { "kind": "Ad",       "appId": "s~papirodev", "id": "<adId>" }
}'
```

Ambas entidades sobreviven. **Importante**: la caché local de la pantalla puede seguir reproduciendo el anuncio quitado durante horas hasta su próxima re-sincronización completa. Si el operador necesita que pare *ya*, haz un force-sync (`POST /publishers/v1/publisher` con el `dbid` de la pantalla) o pide que reinicien el player.

### 7.2 Despublicar — eliminar una Publication

```bash
curl -sS -X POST "${BASE}/publish/v1/publication?${Q}" "${H[@]}" -d '{
  "publishable": { "kind": "Ad",             "appId": "s~papirodev", "id": "<adId>" },
  "publisher":   { "kind": "Device",         "appId": "s~papirodev", "id": "<deviceId>" },
  "info":        { "kind": "PublicationInfo","appId": "s~papirodev", "id": "<publicationInfoId>" }
}'
```

Respuesta: `{"code":0,"message":""}` en caso de éxito. Se elimina la fila `Publication`; el anuncio y la pantalla en sí no se tocan.

### 7.3 Eliminar una campaña

```bash
curl -sS -X POST "${BASE}/publishables/v1/campaign?${Q}" "${H[@]}" -d '{
  "dbid": { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" }
}'
```

La campaña y todos sus links `PublishableGroupItem` desaparecen. Los anuncios dentro sobreviven. Las publicaciones existentes de la campaña en pantallas **no** se limpian automáticamente — llama §7.2 para cada pantalla primero.

### 7.4 Eliminar un anuncio

```bash
curl -sS -X POST "${BASE}/publishables/v1/ad?${Q}" "${H[@]}" -d '{
  "dbid": { "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" }
}'
```

Precondiciones: quitar el anuncio de cada campaña que lo contiene (§7.1) y despublicarlo de cada pantalla (§7.2). Saltarse esto puede dejar al anuncio reproduciéndose desde caché local hasta la próxima sincronización.

## 8. Reportes de desempeño

Ver la página dedicada [Reportes de desempeño de campañas](./Reportes-de-desempeño-de-campañas).

Atajo: para un reporte de desempeño por pantalla, llama:

```
POST /stats/v1/findStatsByPublicationPublishableAndRangeDate/{startDate}/{endDate}/{startIndex}/{endIndex}
Body: { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" }
```

Obtienes una fila `Stat` por cada combinación (anuncio, pantalla, hora) con `count` (reproducciones) y `totalDuration` (ms). Agregas del lado del cliente.

## 9. Errores comunes

| Síntoma | Causa raíz | Solución correcta |
|---|---|---|
| "Quité el anuncio pero sigue saliendo en la pantalla" | El player mantiene un playlist en caché local | Force-sync (`POST /publishers/v1/publisher` con el `dbid` de la pantalla) o reinicio del player por el operador |
| "Cambié las fechas pero no se aplicaron" | Se creó un segundo `PublicationInfo` en lugar de actualizar el existente | Siempre actualiza el info existente vía `publication.dbid` (§6) |
| `503 NullPointerException` | Un campo con valor `null` explícito en el body, o se usó `code` en lugar de `dbid.id` | Quita los nulls; envía el `dbid` con sus 4 campos completos |
| Horario desfasado 6 horas | El sufijo `Z` de las fechas se ignora — se envió UTC, se leyó como local | Envía hora local sin `Z` |
| Las stats de una campaña vienen vacías | Se usó `findStatsByPublishable` con un id de Campaign (matchea el publishable *a nivel anuncio*, nunca la campaña) | Usar `findStatsByPublicationPublishable` en su lugar |

## Script de referencia

Un script shell funcional que corre todo este flujo (auth → upload → ad → campaign → publish → verify) vive en el repo del proyecto en `/create-ad.sh` y en `adstter-web-page/docs/api-access.md` §13.

## Próximos pasos

- [Reportes de desempeño de campañas](./Reportes-de-desempeño-de-campañas) — referencia completa de stats
- [Loop and Campaign Reproduction Logic](./Loop-and-Campaign-Reproduction-Logic) — cómo el player decide qué muestra a continuación
- [Notification Webhook Configuration](./Notification-Webhook-Configuration) — recibir notificación cuando una pantalla sincroniza
- [Downloading device content](./Downloading-device-content) — qué descarga el player mismo
