## Descripción General

El sistema de screenshots captura automáticamente capturas de pantalla periódicas de la visualización actual del reproductor y las sube al backend para propósitos de monitoreo. Esto permite a los administradores verificar que el contenido se está mostrando correctamente en dispositivos remotos.

---

## Arquitectura

### Componentes

1. **Programador de Screenshots** - Gestiona el tiempo y los intervalos
2. **Captura de Screenshot** - Implementación específica de la plataforma para captura de pantalla
3. **Cargador de Screenshots** - Maneja la subida de archivos al almacenamiento en la nube
4. **API del Backend** - Recibe y almacena los metadatos de screenshots

### Diagrama de Flujo

```
┌─────────────────────────────────────────────────────────────┐
│                  Configuración del Player                    │
│              (screenshotIntervalDuration: 300)              │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │ Programador Screenshot │
              │ (ejecuta en intervalos)│
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │  Capturar Screenshot   │
              │ (específico plataforma)│
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │   Leer Datos Imagen    │
              │  (convertir a blob)    │
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │ Solicitar URL de Subida│
              │ GET /files/create-url  │
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │   Subir Blob Imagen    │
              │  POST {upload-url}     │
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │ Registrar Screenshot   │
              │  PUT /screenshots      │
              └────────────────────────┘
```

---

## Configuración

### Configuración del Player

Los screenshots se configuran por reproductor usando el campo `screenshotIntervalDuration`:

```json
{
  "code": "4681794543812608",
  "screenshotIntervalDuration": 300
}
```

| Campo | Tipo | Unidad | Descripción |
|-------|------|--------|-------------|
| `screenshotIntervalDuration` | `integer` | segundos | Intervalo entre screenshots (ej: 300 = 5 minutos) |

**Valor por Defecto:** 5 minutos (300 segundos)

### Inicialización

El servicio de screenshots se inicializa cuando se carga la configuración del player:

1. Parsear `screenshotIntervalDuration` de la configuración del player
2. Convertir a milisegundos: `intervalMs = duration * 1000`
3. Tomar el primer screenshot inmediatamente
4. Configurar el temporizador de intervalo recurrente

---

## Proceso de Captura de Screenshot

### 1. Fase de Captura

**Implementación Específica de la Plataforma Requerida:**

Cada plataforma debe implementar un mecanismo de captura de pantalla. La función de captura debe:

- Tomar un screenshot de la visualización actual
- Guardar en almacenamiento temporal
- Devolver la ruta del archivo o URI

**Interfaz de Ejemplo:**
```javascript
async function captureScreen() {
  // Implementación específica de la plataforma
  // Retorna: ruta de archivo o string URI
}
```

### 2. Fase de Carga

Después de la captura, el archivo de screenshot debe cargarse en memoria como datos binarios:

```javascript
async function loadScreenshot(uri) {
  // 1. Resolver ruta del archivo
  // 2. Abrir archivo para lectura
  // 3. Leer datos binarios
  // 4. Retornar como arreglo de bytes
}
```

### 3. Creación de Blob

Convertir datos binarios crudos a un blob JPEG:

```javascript
const uint8Array = new Uint8Array(rawData);
const blob = new Blob([uint8Array], { type: "image/jpeg" });
```

---

## Proceso de Subida

### Paso 1: Solicitar URL de Subida

Antes de subir el screenshot, solicitar una URL de subida firmada desde el backend:

**Request:**
```http
GET /api/v2/files/create-url
```

**Response:**
```json
{
  "result": "https://upload-url.example.com/..."
}
```

Esta URL es típicamente una URL firmada para almacenamiento en la nube (ej: Google Cloud Storage, AWS S3).

### Paso 2: Subir Blob de Imagen

Subir el blob del screenshot a la URL firmada:

**Request:**
```http
POST {upload-url}
Content-Type: multipart/form-data

file: [datos binarios del blob]
```

**Response:**
```json
{
  "blobInfo": {
    "gsObjectName": "/gs/garfenter-user-papiro/screenshots/abc123.jpg"
  },
  "location": "https://storage.googleapis.com/..."
}
```

### Paso 3: Registrar Metadatos del Screenshot

Registrar el screenshot subido con el backend:

**Request:**
```http
PUT /api/v2/screenshots
Content-Type: application/json

{
  "deviceId": "4681794543812608",
  "downloadImageUrl": "https://www.googleapis.com/download/storage/v1/b/garfenter-user-papiro/o/screenshots%2Fabc123.jpg?alt=media"
}
```

**Construcción de URL:**
```javascript
const bucket = "garfenter-user-papiro";
const node = gsObjectName.replace("/gs/garfenter-user-papiro/", "");
const downloadUrl = `https://www.googleapis.com/download/storage/v1/b/${bucket}/o/${node}?alt=media`;
```

**Response:**
```json
{
  "success": true
}
```

---

## Ejemplo de Implementación Completa

### Interfaz del Servicio de Alto Nivel

```javascript
class ScreenshotService {
  constructor(serviceController) {
    this.serviceController = serviceController;
  }

  /**
   * Capturar, subir y registrar un screenshot
   * @param {string} playerId - Identificador del dispositivo/player
   */
  async sendScreenshot(playerId) {
    // 1. Capturar screenshot (específico de la plataforma)
    const filePath = await this.captureScreen();

    // 2. Cargar datos del screenshot
    const rawData = await this.loadScreenshot(filePath);

    // 3. Crear blob JPEG
    const uint8Array = new Uint8Array(rawData);
    const blob = new Blob([uint8Array], { type: "image/jpeg" });

    // 4. Subir blob al almacenamiento en la nube
    const uploadResult = await this.serviceController.uploadBlob(blob);

    // 5. Extraer información de almacenamiento
    const bucket = "garfenter-user-papiro";
    const node = uploadResult.blobInfo.gsObjectName
      .replace("/gs/garfenter-user-papiro/", "");
    const downloadUrl =
      `https://www.googleapis.com/download/storage/v1/b/${bucket}/o/${node}?alt=media`;

    // 6. Registrar screenshot con el backend
    await this.serviceController.postScreenshot({
      deviceId: playerId,
      downloadImageUrl: downloadUrl
    });
  }

  // Métodos específicos de la plataforma a implementar:
  async captureScreen() { /* ... */ }
  async loadScreenshot(uri) { /* ... */ }
}
```

### Métodos del Service Controller

```javascript
class ServiceController {
  /**
   * Solicitar una URL de subida firmada
   */
  async createUploadUrl() {
    const response = await fetch(`${API_URL}/files/create-url`);
    const result = await response.json();
    return result.result;
  }

  /**
   * Subir un blob al almacenamiento en la nube
   */
  async uploadBlob(blob) {
    const uploadUrl = await this.createUploadUrl();
    const formData = new FormData();
    formData.append('file', blob);

    const response = await fetch(uploadUrl, {
      method: 'POST',
      body: formData
    });

    return await response.json();
  }

  /**
   * Registrar metadatos del screenshot con el backend
   */
  async postScreenshot(screenshot) {
    const response = await fetch(`${API_URL}/screenshots`, {
      method: 'PUT',
      headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(screenshot)
    });

    return await response.json();
  }
}
```

---

## Requisitos de Implementación por Plataforma

### Capacidades Requeridas

Cada plataforma debe proporcionar:

1. **API de Captura de Pantalla**
   - Capacidad de capturar la visualización actual
   - Guardar en ubicación de almacenamiento accesible
   - Devolver ruta/URI del archivo

2. **Acceso al Sistema de Archivos**
   - Leer datos de archivo binario
   - Acceso a almacenamiento temporal

3. **Acceso a Red**
   - Peticiones HTTP/HTTPS
   - Soporte de FormData para subida de archivos

### Ejemplos Específicos por Plataforma

#### Web/HTML5
```javascript
async captureScreen() {
  // Usar html2canvas o librería similar
  const canvas = await html2canvas(document.body);
  const blob = await new Promise(resolve =>
    canvas.toBlob(resolve, 'image/jpeg')
  );
  return blob;
}
```

#### Android
```java
public String captureScreen() {
    // Usar API MediaProjection
    // Guardar en directorio de caché de la app
    // Retornar URI del archivo
}
```

#### iOS
```swift
func captureScreen() -> URL {
    // Usar UIGraphicsImageRenderer
    // Guardar en directorio temporal
    // Retornar URL del archivo
}
```

---

## Manejo de Errores

### Errores de Captura

```javascript
try {
  await screenshotService.sendScreenshot(playerId);
} catch (error) {
  if (error.message.includes("API not available")) {
    // La plataforma no soporta captura de pantalla
    // Deshabilitar característica de screenshot
  } else if (error.message.includes("permission")) {
    // Faltan permisos requeridos
    // Solicitar permisos o notificar al usuario
  } else {
    // Otros errores - reintentar en el siguiente intervalo
    console.error("Screenshot falló:", error);
  }
}
```

### Errores de Subida

```javascript
try {
  await serviceController.uploadBlob(blob);
} catch (error) {
  // Error de red o servicio de almacenamiento no disponible
  // La lógica de reintento debe implementarse en el programador
  console.error("Subida falló:", error);
}
```

### Estrategia de Reintento

- Continuar en caso de error (no crashear el player)
- Esperar al siguiente intervalo programado
- Registrar errores para depuración
- No se necesita backoff exponencial (basado en intervalos)

---

## Implementación del Programador

### Programador Basado en Intervalos

```javascript
class ScreenshotScheduler {
  constructor(screenshotService, playerId, intervalMs) {
    this.screenshotService = screenshotService;
    this.playerId = playerId;
    this.intervalMs = intervalMs;
    this.intervalId = null;
  }

  start() {
    // Tomar primer screenshot inmediatamente
    this.takeScreenshot();

    // Programar screenshots recurrentes
    this.intervalId = setInterval(() => {
      this.takeScreenshot();
    }, this.intervalMs);
  }

  stop() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
      this.intervalId = null;
    }
  }

  async takeScreenshot() {
    try {
      await this.screenshotService.sendScreenshot(this.playerId);
      console.log("[Screenshot] Screenshot enviado exitosamente");
    } catch (error) {
      console.error("[Screenshot] Error:", error);
      // Continuar - reintentará en el siguiente intervalo
    }
  }

  updateInterval(newIntervalMs) {
    this.stop();
    this.intervalMs = newIntervalMs;
    this.start();
  }
}
```

### Actualizaciones de Configuración

Cuando la configuración del player cambia:

```javascript
function onConfigUpdate(newPlayerConfig) {
  const newInterval = parseInt(newPlayerConfig.screenshotIntervalDuration) * 1000;

  if (newInterval !== currentInterval) {
    screenshotScheduler.updateInterval(newInterval);
  }
}
```

---

## Consideraciones de Seguridad

### Permisos

La funcionalidad de screenshots puede requerir permisos especiales:

- **Tizen**: Requiere certificado de nivel Partner con privilegio `systemcontrol`
- **Android**: Requiere permiso `MEDIA_PROJECTION`
- **iOS**: Requiere entitlements específicos
- **Web**: No hay API nativa de screenshot (usar librerías DOM-to-canvas)

### Privacidad

- Los screenshots pueden contener información sensible del usuario
- Asegurar cumplimiento con regulaciones de privacidad
- Considerar implementar mecanismos de opt-out
- Transmisión segura (solo HTTPS)
- Almacenamiento seguro con controles de acceso

### Limpieza de Almacenamiento

Implementar políticas de limpieza en el backend:

- Período de retención (ej: 30 días)
- Eliminación automática de screenshots antiguos
- Cuotas de almacenamiento por dispositivo

---

## Monitoreo y Depuración

### Logs de Consola

La implementación incluye logging detallado:

```
[Screenshot] Checking webapis availability...
[Screenshot] Starting screenshot service with interval: 300000ms (5 minutes)
[Screenshot] Taking screenshot...
[Screenshot] Screenshot captured at: /tmp/screenshot.jpg
[Screenshot] Screenshot loaded, creating blob...
[Screenshot] Uploading JPEG blob...
[Screenshot] Screenshot uploaded successfully
[Screenshot] Screenshot sent successfully
```

### Problemas Comunes

| Problema | Causa | Solución |
|----------|-------|----------|
| No se reciben screenshots | API no disponible | Verificar capacidades de la plataforma y permisos |
| La subida falla | Problemas de red | Verificar conectividad y endpoint de API |
| Intervalo incorrecto | Error de parseo de config | Validar que `screenshotIntervalDuration` sea un número |
| Alto uso de almacenamiento | Sin política de limpieza | Implementar políticas de retención en backend |

---

## Referencia de API del Backend

### GET /api/v2/files/create-url

Solicitar una URL de subida firmada para almacenamiento en la nube.

**Response:**
```json
{
  "result": "https://signed-upload-url..."
}
```

### POST {signed-upload-url}

Subir blob de archivo al almacenamiento en la nube.

**Request:**
```
Content-Type: multipart/form-data
Body: file=[blob]
```

**Response:**
```json
{
  "blobInfo": {
    "gsObjectName": "/gs/bucket-name/path/to/file.jpg"
  },
  "location": "https://storage.googleapis.com/..."
}
```

### PUT /api/v2/screenshots

Registrar metadatos del screenshot.

**Request:**
```json
{
  "deviceId": "4681794543812608",
  "downloadImageUrl": "https://www.googleapis.com/download/storage/v1/b/bucket/o/file.jpg?alt=media"
}
```

**Response:**
```json
{
  "success": true
}
```

---

## Pruebas

### Pruebas Unitarias

```javascript
describe('ScreenshotService', () => {
  it('debería capturar y subir screenshot', async () => {
    const service = new ScreenshotService(mockServiceController);
    await service.sendScreenshot('test-device-id');

    expect(mockServiceController.uploadBlob).toHaveBeenCalled();
    expect(mockServiceController.postScreenshot).toHaveBeenCalledWith({
      deviceId: 'test-device-id',
      downloadImageUrl: expect.stringContaining('https://')
    });
  });
});
```

### Pruebas de Integración

1. Configurar player con intervalo de 1 minuto
2. Esperar la subida del screenshot
3. Verificar que el screenshot aparezca en el backend
4. Verificar que la URL de descarga funcione
5. Actualizar intervalo a 2 minutos
6. Verificar que el nuevo intervalo se aplique

---

## Consideraciones de Rendimiento

### Tamaño de Imagen

- Calidad JPEG recomendada: 80-90%
- Tamaño típico de screenshot: 50-200 KB
- Considerar resolución del dispositivo y compresión

### Uso de Red

Para un screenshot de 100 KB:
- Intervalo de 5 minutos: ~1.2 MB/hora
- Intervalo de 10 minutos: ~600 KB/hora
- Intervalo de 30 minutos: ~200 KB/hora

### Uso de CPU

- Captura de screenshot: Bajo-medio (depende de la resolución)
- Codificación de imagen: Bajo (compresión JPEG)
- Subida: Bajo (operación de red en segundo plano)

**Recomendación:** Usar intervalos ≥ 5 minutos para balancear necesidades de monitoreo con uso de recursos.
---

## Resumen

El sistema de screenshots proporciona monitoreo visual automatizado de players remotos a través de:

1. ✅ Captura basada en intervalos configurables
2. ✅ Arquitectura agnóstica de plataforma
3. ✅ Integración segura con almacenamiento en la nube
4. ✅ Reintento automático en errores
5. ✅ Uso mínimo de recursos
6. ✅ Integración simple con backend

**Conclusión Clave:** Implementa el mecanismo de captura específico de la plataforma, y el resto del sistema maneja automáticamente la programación, subida y registro.
