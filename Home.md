# Documentación del API de Adstter

Bienvenido a la wiki de documentación del API de Adstter Digital Signage. Esta wiki está dirigida a **integradores externos y partners** que necesitan operar Adstter desde sus propias plataformas — publicar campañas, administrar contenido, consumir estadísticas de reproducción.

## Para empezar (lee en este orden)

1. **[Autenticación](./Autenticación)** — credenciales de cuenta de servicio, intercambio de refresh token por `id_token`, anatomía de cada llamada.
2. **[Guía de integración para publishers](./Guía-de-integración-para-publishers)** — recorrido end-to-end: subir artes, crear y administrar anuncios/campañas, publicar en pantallas, extender o acortar calendarios, despublicar, eliminar.
3. **[Reportes de desempeño de campañas](./Reportes-de-desempeño-de-campañas)** — endpoints de stats y recetas para reportes por pantalla, por anuncio y por campaña.

## Referencia por tema

### Player y reproducción

- [Loop and Campaign Reproduction Logic](./Loop-and-Campaign-Reproduction-Logic) — cómo decide el player qué muestra a continuación
- [Downloading device content](./Downloading-device-content) — qué descarga el player desde el servidor
- [Update player version](./Update-player-version) — actualización del binario del player
- [Android best practices](./Android-best-practices) — recomendaciones para el player Android

### Telemetría y reportes

- [Report Hourly Statistics](./Report-Hourly-Statistics) — formato exacto con que el player reporta stats al servidor
- [Retrieving stats from Adstter](./Retrieving-stats-from-Adstter) — endpoint v3 alternativo para consultar stats de una campaña

### Publicación y calendarios

- [PublicationInfo: defaults, herencia y override por anuncio](./PublicationInfo-y-override-por-anuncio) — cómo funciona el calendario de una publicación, y cómo darle a un anuncio su propio horario dentro de una campaña (`publishablegroupitem`)

### Integración

- [Notification Webhook Configuration](./Notification-Webhook-Configuration) — recibir notificaciones cuando una pantalla requiere sincronización

### Instalación de equipos

- [Instalación de Adstter OS en un equipo nuevo](./Instalación-de-Adstter-OS-en-un-equipo-nuevo) — grabar la memoria del instalador USB, ajustar la BIOS, instalar sin abrir el equipo, primer arranque y asignar el código del dispositivo

### Operaciones

- [Documentación del Sistema de Screenshots](./Documentación-del-Sistema-de-Screenshots) — captura y almacenamiento de screenshots de pantallas

## Especificación completa (canónica)

La referencia completa y exhaustiva del API — cada endpoint, cada parámetro, cada gotcha — vive en el archivo **`adstter.md`** dentro del repo del proyecto. Esta wiki cubre las rutas principales para integradores externos; cuando necesites un endpoint que no está aquí o un parámetro avanzado, esa es la fuente de verdad.

Adicionalmente:

- **Swagger UI**: `https://front-end-dot-papirodev.appspot.com/swagger-ui/`
- **OpenAPI JSON**: `trunk/webapp/openapi.json` en el repo

## Contacto

Para emisión de credenciales de cuenta de servicio, dudas de integración o reportes de incidentes, abre un ticket con el equipo de Adstter.
