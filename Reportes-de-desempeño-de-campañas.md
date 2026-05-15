# Reportes de desempeño de campañas

Endpoints para consumir estadísticas de reproducción y recetas para armar reportes de performance por pantalla, por anuncio y por campaña.

Esta página asume que ya leíste [Autenticación](./Autenticación) y tienes un `${TOKEN}` y un `${USER_ID}` funcionando.

## Modelo de datos

Cada fila `Stat` representa **una hora de reproducciones de un anuncio en una pantalla**. Los campos clave:

| Campo | Tipo | Descripción |
|---|---|---|
| `date` | timestamp UTC | Hora calendario truncada (ej: `2026-05-01T15:00:00.000Z`) |
| `count` | int | Cantidad de reproducciones del anuncio en esa hora |
| `totalDuration` | long | Tiempo total de exposición en milisegundos |
| `publishable` | Key | El **anuncio** que se reprodujo (siempre kind `Ad`) |
| `publisher` | Key | La **pantalla** que lo reprodujo (kind `Device` o `DeviceGroup`) |
| `publicationPublishable` | Key | El **contenedor que entregó el anuncio** — `Campaign` cuando viene de una campaña, igual al `publishable` cuando es directo |
| `publicationPublisher` | Key | El publisher del que vino la reproducción (normalmente igual al `publisher`) |
| `publishableName` | string | Nombre del anuncio |
| `publisherName` | string | Nombre de la pantalla |
| `publicationPublishableName` | string | Nombre de la campaña (o del anuncio, si fue directo) |
| `publicationPublisherName` | string | Nombre del publisher origen |
| `uuid` | string | Identificador único de la fila |

> **Importante**: `publishable` es siempre el **anuncio que se mostró**. Cuando publicas una **campaña**, las stats que se generan tienen `publishable = Ad/...` y `publicationPublishable = Campaign/...`. Por eso el endpoint para "stats de una campaña" no es `findStatsByPublishable` (matchea `publishable`) — es `findStatsByPublicationPublishable` (matchea el contenedor).

## Endpoints

Tres endpoints, todos devuelven el mismo shape de fila. Todos son POST, el body es un `Key`, las fechas van en el path. Elige el endpoint según la pregunta que quieres responder.

### 1. Stats por pantalla — "¿qué reprodujo esta pantalla?"

```
POST /stats/v1/findStatsByPublisherAndRangeDate/{startDate}/{endDate}/{startIndex}/{endIndex}
Body: { "kind": "Device" | "DeviceGroup", "appId": "s~papirodev", "id": "<id>" }
```

Ejemplo:

```bash
curl -sS -X POST "${BASE}/stats/v1/findStatsByPublisherAndRangeDate\
/2026-05-01T00:00:00.000Z/2026-05-14T23:59:59.000Z/0/500?${Q}" \
  "${H[@]}" \
  -d '{ "kind": "Device", "appId": "s~papirodev", "id": "6054474902142976" }'
```

Hasta 500 filas por llamada. Pagina con `startIndex` / `endIndex` en pasos de 500.

Útil para: **"todo lo que pasó en una pantalla durante el mes"**, dashboards por sucursal, auditorías.

### 2. Stats por anuncio — "¿dónde se mostró este anuncio?"

```
POST /stats/v1/findStatsByPublishableAndRangeDate/{startDate}/{endDate}/{startIndex}/{endIndex}
Body: { "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" }
```

Ejemplo:

```bash
curl -sS -X POST "${BASE}/stats/v1/findStatsByPublishableAndRangeDate\
/2026-05-01T00:00:00.000Z/2026-05-14T23:59:59.000Z/0/500?${Q}" \
  "${H[@]}" \
  -d '{ "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" }'
```

Útil para: **"performance de este anuncio específico"**, comparar pantallas para un mismo anuncio.

Agrupando client-side por `publisher.id` obtienes un breakdown por pantalla del desempeño de ese anuncio.

### 3. Stats por campaña — "¿cómo va la campaña completa?" ⭐

```
POST /stats/v1/findStatsByPublicationPublishableAndRangeDate/{startDate}/{endDate}/{startIndex}/{endIndex}
Body: { "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" }
```

Ejemplo:

```bash
curl -sS -X POST "${BASE}/stats/v1/findStatsByPublicationPublishableAndRangeDate\
/2026-05-01T00:00:00.000Z/2026-05-14T23:59:59.000Z/0/500?${Q}" \
  "${H[@]}" \
  -d '{ "kind": "Campaign", "appId": "s~papirodev", "id": "4568179272187904" }'
```

Devuelve una fila por cada combinación (anuncio, pantalla, hora) de los anuncios que tocaron esa campaña en ese rango.

**Este es el endpoint correcto para "reporte de desempeño de campaña por pantalla"**.

- Agrupa por `publisher.id` → totales por pantalla
- Agrupa por `publishable.id` → totales por anuncio dentro de la campaña
- Agrupa por `date[0:10]` → totales diarios

Una respuesta típica:

```json
{
  "items": [
    {
      "id":                          "6054474902142976_89b02e97-…",
      "date":                        "2026-05-01T00:00:00.000Z",
      "count":                       44,
      "totalDuration":               441045,
      "publishable":                 { "kind": "Ad",       "id": "5931758827208704" },
      "publisher":                   { "kind": "Device",   "id": "6054474902142976" },
      "publicationPublishable":      { "kind": "Campaign", "id": "4568179272187904" },
      "publicationPublisher":        { "kind": "Device",   "id": "6054474902142976" },
      "publishableName":             "Cenefa-Combo-Ensalada-de-Pollo-1920x540px.jpg",
      "publisherName":               "GTRL000015A PUNTA DE GONDOLA",
      "publicationPublishableName":  "HEADER GEMINIS 300126",
      "publicationPublisherName":    "GTRL000015A PUNTA DE GONDOLA",
      "uuid":                        "89b02e97-80c9-42c8-8f1e-f921c3b0f280"
    }
  ]
}
```

### 4. Alternativa REST v3 — más simple para reportes

```
GET /api/v3/campaigns/{campaignId}/stats?startDate=YYYY-MM-DD&endDate=YYYY-MM-DD
```

Una variante REST que acepta fechas calendario (`YYYY-MM-DD`) en lugar de ISO datetime, devuelve las mismas filas `Stat`. Documentada en [Retrieving stats from Adstter](./Retrieving-stats-from-Adstter).

Usa autenticación por encabezado `x-api-key` en lugar de `access_token` — pide a Adstter que te emita un API key si prefieres este camino.

## Recetas de agregación

Las stats vienen como filas horarias crudas — la agregación va del lado del integrador. Algunas formas comunes:

### Reporte por pantalla, por día

Para cada pantalla, total de reproducciones y exposición por día:

```bash
jq '[.items[]
     | { day: .date[0:10],
         deviceId: .publisher.id, deviceName: .publisherName,
         adName: .publishableName,
         campaignName: .publicationPublishableName,
         count: .count,
         durationSec: ((.totalDuration|tonumber)/1000|floor) }]
   | group_by(.day + "|" + .deviceId)
   | map({ day:           .[0].day,
           device:        .[0].deviceName,
           totalReps:     (map(.count) | add),
           totalSeconds:  (map(.durationSec) | add),
           adsBreakdown:  (group_by(.adName)
                          | map({ ad: .[0].adName, reps: (map(.count)|add) })) })'
```

### Total de una campaña en un rango

```bash
jq '{
  totalReps:      ([.items[].count] | add),
  totalDurationS: ([.items[].totalDuration | tonumber] | add | (./1000|floor)),
  filas:          (.items | length)
}'
```

### Performance por pantalla y por anuncio (matriz)

```bash
jq '[.items[] | { device: .publisherName, ad: .publishableName, count: .count }]
   | group_by(.device + "|" + .ad)
   | map({ device: .[0].device, ad: .[0].ad, totalReps: (map(.count)|add) })
   | sort_by(-.totalReps)'
```

### Cumplimiento vs. planeado

Para comparar contra reproducciones planeadas (basadas en `reproductionsPerPeriod` × cantidad de períodos), trae primero el `PublicationInfo` para conocer la `periodicity` y los rangos de fechas, luego compara contra las stats agregadas.

## Buenas prácticas para integradores

1. **Cachea por hora, no por minuto.** El backend genera una fila `Stat` por (anuncio × pantalla × hora). No tiene granularidad mayor.
2. **Pagina con `startIndex` / `endIndex` de 500 en 500.** Para rangos mensuales largos, espera 2–5 páginas.
3. **Las fechas en el path son UTC ISO 8601 con milisegundos** — por ejemplo `2026-05-01T00:00:00.000Z`. (Contraste con las fechas de scheduling en §5 de la [Guía de integración](./Guía-de-integración-para-publishers), que son hora local sin `Z`.)
4. **Guarda las fechas de la última extracción** y consulta solo el rango incremental — los datos históricos no cambian retroactivamente.
5. **Los reportes recientes pueden no reflejar la última hora completa.** El device sube las stats periódicamente con un poco de delay (típicamente < 1 hora). Si necesitas el último periodo cerrado, espera al menos 1 hora después del cierre del periodo antes de consultar.

## Errores comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Resultado vacío al consultar stats de una campaña | Se usó `findStatsByPublishable` con un id de Campaign | Usa `findStatsByPublicationPublishable` (§3) |
| Faltan filas para horas que sabes que tuvieron reproducción | La pantalla aún no había subido las stats al momento de la consulta | Espera 30–60 min y vuelve a consultar |
| `null` en `publishable` para algunas filas | Las stats antiguas pueden tener referencias a anuncios eliminados | Filtra client-side por `publishable != null` y/o usa los nombres pre-cacheados (`publishableName`) |
| Stats truncadas en 500 filas | `endIndex` por defecto es 500 | Pagina con `startIndex` y `endIndex` sucesivos |

## Webhook para Stats en tiempo real

Si necesitas stats con menos latencia que el polling, ver:

- [Report Hourly Statistics](./Report-Hourly-Statistics) — formato exacto que el player reporta al servidor por hora
- [Notification Webhook Configuration](./Notification-Webhook-Configuration) — webhook outbound cuando una pantalla requiere sincronización

## Próximos pasos

- [Autenticación](./Autenticación)
- [Guía de integración para publishers](./Guía-de-integración-para-publishers)
- La especificación completa del API está en `adstter.md` en el repo del proyecto
