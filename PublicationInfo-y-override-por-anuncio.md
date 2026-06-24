# PublicationInfo: defaults, herencia y override por anuncio

`PublicationInfo` es la entidad que guarda **el calendario y las reglas de reproducción** de algo que se publica: cuándo empieza, cuándo termina, en qué horas/días aparece, cuántas veces por período, presupuesto, tipo de publicación. No es el contenido (eso es el `Ad`/`Campaign`) ni la pantalla (eso es el `Device`/`DeviceGroup`) — es **la lógica de tiempo que une a los dos**.

Esta página explica los tres lugares donde vive un `PublicationInfo`, cómo el servidor decide cuál aplicar en el momento de reproducir, y cómo darle a **un anuncio dentro de una campaña su propio calendario** sin afectar al resto — vía el endpoint `PUT publishables/v1/publishablegroupitem`.

> Para el flujo básico de publicar (crear el `PublicationInfo` de una publicación y atarlo a una pantalla) ver [Guía de integración para publishers §5](./Guía-de-integración-para-publishers#5-publicar-en-una-pantalla-o-grupo-con-un-calendario). Esta página es la referencia conceptual y cubre el caso avanzado de override por item.

---

## 1. Los tres lugares donde vive un `PublicationInfo`

Un mismo anuncio puede tener calendario en **tres niveles distintos**. Entender cuál gana es la clave de todo:

| Nivel | Dónde se guarda | Qué controla | Cómo se setea |
|-------|-----------------|--------------|---------------|
| **1. Default del publicable** | `Ad.defaultPublication` / `Campaign.defaultPublication` (un Key → `PublicationInfo`) | El calendario "de fábrica" del anuncio o campaña. Es la plantilla que se reusa cuando no se especifica otra cosa. | Se actualiza automáticamente al guardar un `PublicationInfo` con `overrideAdPublicationInfo=true` (ver §6). |
| **2. Publicación (publishable ↔ publisher)** | El campo `info` de la `Publication` que liga un publicable con una pantalla/grupo | El calendario con el que ESE anuncio/campaña corre en ESA pantalla. Es lo que normalmente editas para extender/acortar. | `PUT publish/v1/createUpdatePublicationInfo` + `PUT publish/v1/createUpdatePublication` (Guía publishers §5). |
| **3. Item de campaña (override por anuncio)** | `PublishableGroupItem.publicationInfo` (un Key → `PublicationInfo`) | El calendario propio de **un solo anuncio dentro de una campaña**, distinto al del resto de anuncios de la misma campaña. | `PUT publishables/v1/publishablegroupitem` — **es el tema central de esta página** (§4 y §5). |

La relación entre entidades:

```
Campaign ──(PublishableGroupItem)──► Ad          el "item" puede tener su propio publicationInfo  (nivel 3)
   │                                   │
   │ defaultPublication                │ defaultPublication                                       (nivel 1)
   ▼                                   ▼
PublicationInfo                    PublicationInfo

Campaign ──(Publication.info)──► Device/DeviceGroup   el calendario de la campaña en esa pantalla (nivel 2)
                                        │
                                        ▼
                                   PublicationInfo
```

---

## 2. Cómo el servidor resuelve cuál calendario gana

Cuando una pantalla sincroniza y le toca una **campaña publicada**, el servidor arma la lista de anuncios así (lógica real en `DeviceInfoUtil`):

1. Toma el `PublicationInfo` **de la publicación de la campaña** (nivel 2). Llamémoslo `infoCampaña`.
2. Recorre cada anuncio de la campaña (cada `PublishableGroupItem`).
3. Para cada anuncio:
   - **Por defecto usa `infoCampaña`** — todos los anuncios comparten el calendario de la campaña.
   - **Si ese `PublishableGroupItem` tiene su propio `publicationInfo` (nivel 3), usa ese en su lugar.** Ese anuncio corre con su propia lógica.
   - **Herencia parcial de fechas:** si el `publicationInfo` propio del item tiene `startDate` o `endDate` en `null`, esos campos **se heredan de `infoCampaña`**. Es decir, puedes overridear solo el horario/frecuencia y dejar que el rango de fechas lo siga mandando la campaña — o overridear todo.

En pseudocódigo:

```
infoCampaña = publicationInfo de la Publication (nivel 2)
para cada item (anuncio) en la campaña:
    info = infoCampaña                                  # default
    si item.publicationInfo != null:                   # override por anuncio (nivel 3)
        info = item.publicationInfo
        si info.startDate == null: info.startDate = infoCampaña.startDate
        si info.endDate   == null: info.endDate   = infoCampaña.endDate
    reproducir el anuncio con `info`
```

> **Resumen de precedencia:** override por item (nivel 3) **gana sobre** el calendario de la publicación de la campaña (nivel 2), con fallback de fechas. El default del publicable (nivel 1) es la plantilla desde la que normalmente se *crea* un `PublicationInfo`, no algo que el player evalúe en este loop.

---

## 3. El endpoint `PUT publishables/v1/publishablegroupitem`

Actualiza un `PublishableGroupItem` — el registro que liga **una campaña con uno de sus anuncios** — incluyendo su `publicationInfo`, su `position` (orden dentro de la campaña) y su `inclusionDate`.

```
PUT /_ah/api/publishables/v1/publishablegroupitem?userId=<userId>&access_token=<token>&alt=json
Content-Type: application/json
```

**Body** — un `PublishableGroupItem` completo:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `key` | String | **Identidad del item.** Formato fijo `{GroupKind}_{groupId}_{ItemKind}_{itemId}`, p.ej. `Campaign_4921334031843328_Ad_5044057269731328`. Debe coincidir exactamente con el item existente (ver §4.1 para obtenerlo). |
| `publishableGroup` | Key | La campaña: `{ "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>" }`. |
| `item` | Key | El anuncio: `{ "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" }`. |
| `inclusionDate` | Date (ISO) | Fecha en que el anuncio entró a la campaña. Se usa para ordenar la secuencia de reproducción (ascendente). Preserva el valor existente. |
| `position` | Integer | Orden del anuncio dentro de la campaña (0-based). |
| `publicationInfo` | Key | **El override.** Apunta al `PublicationInfo` que le da a este anuncio su propio calendario: `{ "kind": "PublicationInfo", "appId": "s~papirodev", "id": "<publicationInfoId>" }`. Déjalo fuera (o `null`) para que el anuncio herede el calendario de la campaña. |

**Importante:** el endpoint **guarda el item tal cual lo mandas** (no hace merge con el existente). Mándalo completo, conservando `key`, `inclusionDate` y `position` del item actual; cambia solo `publicationInfo`. Tampoco valida que el `PublicationInfo` exista — créalo primero (§5, paso 2).

---

## 4. Cómo darle a un anuncio su propio calendario dentro de una campaña

Flujo de **tres pasos**. Ejemplo: la campaña corre todo abril, pero quieres que *un* anuncio solo aparezca de 8am a 12pm y termine antes.

### 4.1 Paso 1 — Leer el item actual de la campaña

Necesitas el `key`, `inclusionDate` y `position` exactos del item para no perderlos. Lista los items de la campaña:

```bash
curl -sS -X PUT "${BASE}/publishables/v1/findPublishableGroupItems?${Q}" "${H[@]}" -d '{
  "kind": "Campaign", "appId": "s~papirodev", "id": "<campaignId>"
}'
```

La respuesta trae cada `PublishableGroupItem` con su `key`, `item`, `publishableGroup`, `inclusionDate`, `position` y (si ya tiene) `publicationInfo`. Localiza el item cuyo `item.id` es tu anuncio.

> Variante: `PUT publishables/v1/findObjectsByPublishableGroup` devuelve los anuncios ya resueltos (envueltos con su item), útil si necesitas también los datos del `Ad`.

### 4.2 Paso 2 — Crear el `PublicationInfo` propio del anuncio

Mismo endpoint que un calendario normal (Guía publishers §5.1). Guarda el `id` que devuelve.

```bash
curl -sS -X PUT "${BASE}/publish/v1/createUpdatePublicationInfo?${Q}&overrideAdPublicationInfo=false" "${H[@]}" -d '{
  "publishable": { "kind": "Ad", "appId": "s~papirodev", "id": "<adId>" },
  "publication": {
    "startDate":              null,
    "endDate":                "2026-04-20T23:59:59",
    "reproductionsPerPeriod": 1,
    "periodicity":            "HOURLY",
    "budget":                 0,
    "editorial":              ""
  },
  "calendars": [
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [true,true,true,true,true,true,true],         [true,true,true,true,true,true,true],
    [true,true,true,true,true,true,true],         [true,true,true,true,true,true,true],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false],
    [false,false,false,false,false,false,false], [false,false,false,false,false,false,false]
  ],
  "events": []
}'
```

Notas de este ejemplo:
- `startDate: null` → este anuncio **hereda la fecha de inicio de la campaña** (herencia parcial, §2). `endDate` sí lo overrideamos.
- `calendars` es `Boolean[24][7]`: índice externo = hora local 0–23, interno = día `0=Domingo … 6=Sábado`. Aquí solo las filas 8–11 (8am–11am, todos los días) están en `true`.
- **`overrideAdPublicationInfo=false`**: NO toques el `defaultPublication` del anuncio. Este `PublicationInfo` es exclusivo para este item de esta campaña; no quieres reescribir el default global del `Ad` (que afectaría otras campañas). Ver §6.
- Formato de fechas y horas: **hora local de la pantalla**, el sufijo `Z` se ignora (igual que en Guía publishers §5.1).

La respuesta trae el nuevo `PublicationInfo.dbid` → usa su `id` como `<publicationInfoId>` abajo.

### 4.3 Paso 3 — Atar ese `PublicationInfo` al item de la campaña

Reenvía el item **completo** (los valores de `key`/`inclusionDate`/`position` que leíste en el paso 1), agregándole el `publicationInfo`:

```bash
curl -sS -X PUT "${BASE}/publishables/v1/publishablegroupitem?${Q}" "${H[@]}" -d '{
  "key":              "Campaign_<campaignId>_Ad_<adId>",
  "publishableGroup": { "kind": "Campaign",        "appId": "s~papirodev", "id": "<campaignId>" },
  "item":             { "kind": "Ad",              "appId": "s~papirodev", "id": "<adId>" },
  "inclusionDate":    "2026-01-30T23:15:42.278Z",
  "position":         0,
  "publicationInfo":  { "kind": "PublicationInfo", "appId": "s~papirodev", "id": "<publicationInfoId>" }
}'
```

Listo. En la próxima sincronización de las pantallas, ese anuncio correrá con su calendario propio (8–11am, hasta el 20 de abril, fecha de inicio heredada de la campaña) mientras el resto de la campaña sigue con el calendario común.

### 4.4 Quitar el override

Para devolver el anuncio al calendario de la campaña, reenvía el mismo item con `publicationInfo` en `null` (o sin el campo). El anuncio vuelve a heredar `infoCampaña`.

---

## 5. Campos de `PublicationInfo` relevantes para publishers

| Campo | Tipo | Para qué |
|-------|------|----------|
| `dbid` | Key | Identidad. Presente al **actualizar** (omitir al crear → el servidor asigna uno). |
| `startDate` | Date | Inicio del calendario. `null` en un override por item → hereda de la campaña. |
| `endDate` | Date | Fin del calendario. `null` en un override por item → hereda de la campaña. Controla también la limpieza automática (`unpublicationDate`). |
| `reproductionsPerPeriod` | Integer | Cuántas veces aparece por período. `0` = sin tope. |
| `periodicity` | String | El período de `reproductionsPerPeriod`: `EVERY_MINUTE`, `FIVE_MINUTES`, `TEN_MINUTES`, `FIFTEEN_MINUTES`, `HALF_HOUR`, `HOURLY` (default), `DAILY`, `WEEKLY`, `MONTHLY`. |
| `budget` | Número | Tope de gasto. `0` = sin tope. |
| `publicationType` | String | `ADVERTISING` (slot pagado) o `EDITORIAL` (contenido propio / sin pago). |
| `calendars` *(param)* | Boolean[24][7] | El grid horario. Va como parámetro hermano de `publication` en `createUpdatePublicationInfo`, no dentro del objeto. |
| `events` *(param)* | Lista | Eventos de calendario personalizados (modo avanzado). Vacío `[]` para horario semanal simple. |

> Campos internos/avanzados que el sistema gestiona solo (`mode`, `tab`, `pricingStrategy`, `price`, `deviceBudget`, `parentPublication`, `weekCalendar`, `crons`, `advanced`, `publishableVersion`, `aproxReproductions`, `changeDate`, `unpublicationDate`): normalmente **no los mandas a mano**. `weekCalendar` y `crons` se derivan del parámetro `calendars`/`events`; `unpublicationDate` se deriva de `endDate`.

---

## 6. El flag `overrideAdPublicationInfo` (no confundir con el override por item)

`createUpdatePublicationInfo` acepta el query param `overrideAdPublicationInfo` (default `true` en el servidor). Controla **el nivel 1**, no el nivel 3:

- **`true`** → al guardar, el servidor también escribe ese `PublicationInfo` como el `defaultPublication` del publicable (`Ad`/`Campaign`). Cambia la plantilla "de fábrica" del anuncio.
- **`false`** → guarda el `PublicationInfo` sin tocar el default del publicable.

Reglas prácticas:
- **Override por anuncio dentro de una campaña (esta página):** usa **`false`** en el paso 2. El calendario es exclusivo de ese item; no quieres reescribir el default global del `Ad`.
- **Extender/acortar la publicación de una campaña entera (Guía publishers §6):** usa **`true`** actualizando el `PublicationInfo` existente por su `dbid`.

> No confundas los dos "override": `overrideAdPublicationInfo` afecta el **default del publicable (nivel 1)**; el override del que trata esta página es atar un `PublicationInfo` al **`PublishableGroupItem` (nivel 3)** vía `publishablegroupitem`. Son independientes.

---

## 7. Gotchas

- **Manda el item completo.** `publishablegroupitem` reemplaza el `PublishableGroupItem`; si omites `inclusionDate` o `position` los pierdes y se altera el orden de reproducción. Lee el item actual primero (§4.1).
- **El `key` debe calzar.** Formato `Campaign_<id>_Ad_<id>`. Un `key` que no corresponde a un item existente crea uno huérfano en lugar de actualizar.
- **Crea el `PublicationInfo` antes de atarlo.** El endpoint no lo valida; un `publicationInfo` que apunta a un id inexistente deja el anuncio sin calendario válido.
- **Herencia parcial solo de fechas.** Únicamente `startDate`/`endDate` se heredan de la campaña cuando están en `null`. El horario (`calendars`), `reproductionsPerPeriod`, `budget`, etc. **no** se heredan: si los dejas vacíos en el override, ese anuncio corre con esos campos vacíos, no con los de la campaña.
- **La caché de la pantalla.** Como cualquier cambio de publicación, el efecto se ve en la próxima sincronización; para aplicarlo de inmediato fuerza un sync (`POST /publishers/v1/publisher` con el `dbid` de la pantalla).
- **Override por item solo aplica a campañas.** El loop que evalúa `PublishableGroupItem.publicationInfo` corre cuando el publicable publicado es una `Campaign`. Para un `Ad` publicado directo a una pantalla, su calendario es el de su propia `Publication` (nivel 2).
