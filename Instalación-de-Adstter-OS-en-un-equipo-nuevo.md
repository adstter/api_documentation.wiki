# Instalación de Adstter OS en un equipo nuevo

Guía paso a paso para dejar un equipo de pantalla (Adstter Box Pro u otra mini PC x86) con **Adstter OS**, el sistema de Adstter que arranca directo al player, sin Windows ni escritorio.

> **Estado:** Adstter OS está en **piloto**. Arranca y reproduce en una Box Pro real; el instalador USB se probó en máquinas virtuales y su prueba en la Box Pro está en curso. Para pantallas de clientes en producción, confirma con el equipo de Adstter antes de instalarlo.

> **¿Vas a probar la versión 2026102900 en un equipo de prueba?** (por ejemplo, una Box Pro que ya corrió Adstter OS desde una memoria)
> 1. Descarga [`adstter-os-installer_2026102900.img`](https://github.com/adstter/adstter-os/releases/tag/v2026102900) y grábalo en una memoria con balenaEtcher (paso 1). Puede ser la misma memoria de la prueba anterior: se borra al grabarla.
> 2. BIOS en UEFI, video UEFI y Secure Boot apagado, como ya la tenías (paso 2).
> 3. Arranca desde la memoria, elige el SSD, escribe **BORRAR** y, al terminar, **retira la memoria** (paso 3).
> 4. Vuelve a poner el **código del dispositivo** (paso 5): instalar borra todo el disco, también el código.
> 5. Revisa lo que trae esta versión y qué reportar en [Pantalla, video y audio](#pantalla-video-y-audio).

## Resumen

```mermaid
flowchart LR
  A[1. Grabar la memoria del instalador] --> B[2. Ajustar la BIOS]
  B --> C[3. Instalar desde la memoria]
  C --> D[4. Primer arranque]
  D --> E[5. Poner el código del dispositivo]
  E --> F[La pantalla reproduce]
```

**No hay que abrir el equipo ni escribir comandos.** Una memoria USB con el **instalador de Adstter OS** graba el sistema en el disco interno, como el instalador de Windows. La imagen ya trae el player de Adstter, Java, los controladores de video y el agente de soporte. Lo único que se configura en el equipo es su **código de dispositivo**.

## Lo que necesitas

| | |
|---|---|
| Equipo | Mini PC x86 de 64 bits con **UEFI** (Adstter Box Pro 2023 o similar), disco interno de **32 GB o más** |
| Memoria USB | De **2 GB o más**, para el instalador. Se borra al grabarla |
| Teclado USB | Para el instalador (y para escribir el código en el equipo, opción A del paso 5) |
| Red | **Cable de red** con internet (DHCP). La configuración de Wi-Fi desde la pantalla todavía no está disponible |
| Pantalla | Monitor o TV por HDMI |
| Otra computadora | Windows, macOS o Linux, para descargar el instalador y grabar la memoria |
| Código del dispositivo | El de la pantalla en el panel de Adstter (**Dispositivos**), por ejemplo `6391779411755008` |

## Paso 1. Grabar la memoria del instalador

### ¿Qué versión instalar? Piloto o live

Adstter publica cada versión de Adstter OS en el **Adstter Marketplace** y la promueve por dos canales:

| Canal | Para qué | Dónde ver cuál es |
|---|---|---|
| **Live** | Pantallas de clientes. Es la versión estable | [Marketplace → adstter-os](https://marketplace-8xt74nz1.uc.gateway.dev/ui/apps/adstter-os), fila **Live** |
| **Piloto** | Equipos de prueba, antes de pasarla a live | [Marketplace → adstter-os](https://marketplace-8xt74nz1.uc.gateway.dev/ui/apps/adstter-os), fila **Piloto** |

Entra con tu cuenta de administrador de Adstter y anota el **número de versión** del canal que vas a instalar (por ejemplo `2026102900`). Si no tienes acceso al Marketplace, pídele el número al equipo de Adstter.

> El botón **Descargar** del Marketplace baja el **paquete de actualización** (`.tar.zst`), que el agente usa para actualizar equipos que ya tienen Adstter OS. **No sirve para instalar un equipo nuevo.** El instalador se baja de GitHub, como se explica abajo.

### Descargar el instalador

1. Abre la versión en GitHub (necesitas acceso a la organización `adstter`), cambiando `<versión>` por la que anotaste:
   - `https://github.com/adstter/adstter-os/releases/tag/v<versión>`, por ejemplo [v2026102900](https://github.com/adstter/adstter-os/releases/tag/v2026102900).
   - Para pruebas internas también puedes usar la última versión construida: [Releases → Latest](https://github.com/adstter/adstter-os/releases/latest). Puede ser más nueva que piloto y live; no la uses en pantallas de clientes.
2. En **Assets**, descarga **`adstter-os-installer_<versión>.img`** (unos 1,1 GB). **No hay que descomprimirlo.**
   - No uses `adstter-os_<versión>.tar.zst`: es el paquete de actualización del Marketplace.
   - `adstter-os_<versión>.raw.zst` es el disco completo sin instalador; solo hace falta para los métodos manuales (al final de esta página).

> El instalador existe desde la versión **2026102800**. Con una versión anterior, usa los métodos manuales.

### Grabar la memoria

Con [balenaEtcher](https://etcher.balena.io/) (Windows, macOS o Linux):

1. **Flash from file** → elige `adstter-os-installer_<versión>.img`.
2. **Select target** → elige la memoria USB. **Revisa el tamaño y el nombre: si eliges otro disco, lo borras.**
3. **Flash!** y espera a que termine y verifique (unos 2–5 minutos).

Con [Rufus](https://rufus.ie/) (Windows): **Dispositivo** → la memoria; **Elección de arranque** → *Disco o imagen ISO* → **SELECCIONAR** el `.img` → **EMPEZAR**. Si pregunta por el modo, elige **DD**.

La memoria queda con el nombre **ADSTTER-OS** y se puede abrir desde Windows: trae un `LEEME.txt` y la carpeta `logs/`, donde el instalador deja un registro de cada equipo que instala. **Una misma memoria sirve para instalar muchos equipos.**

## Paso 2. Ajustar la BIOS (una sola vez por equipo)

Entra a la BIOS al encender, normalmente con **Supr (Del)** o **F2**. El menú de arranque de una sola vez suele ser **F7, F11 o F12**, según la placa.

| Opción | Valor | Por qué |
|---|---|---|
| Modo de arranque (*Boot mode*, *CSM*) | **UEFI** (CSM desactivado) | Adstter OS y su instalador solo arrancan en UEFI |
| Video (*Video OpROM*, si existe) | **UEFI** | Sin esto la pantalla puede quedar negra en UEFI |
| *Secure Boot* | **Desactivado** | Adstter OS todavía no está firmado para Secure Boot |
| Al volver la energía (*Restore on AC power loss*, *Power on after power failure*) | **Power On** / encendido | La pantalla se enciende sola después de un apagón |
| *Watchdog* (si la BIOS lo tiene) | **Activado** | Adstter OS lo usa para reiniciar el equipo si se congela |

El orden de arranque no hace falta cambiarlo: el instalador deja **Adstter OS** primero. Guarda los cambios (normalmente **F10**) y apaga el equipo.

## Paso 3. Instalar desde la memoria

> **Se borra todo el disco interno** (Windows incluido) del equipo donde instales.

1. Conecta la **memoria**, el **teclado** y la pantalla, y enciende el equipo con la tecla del **menú de arranque** (F7, F11 o F12). Elige la opción **UEFI: <nombre de la memoria>**.
2. El instalador revisa que la imagen esté completa y sea de Adstter (todavía no toca ningún disco):

   ![El instalador verifica la imagen](images/adstter-os/instalador-01-verificando.png)

3. Elige **Instalar Adstter OS** y presiona **Enter**:

   ![Menú del instalador](images/adstter-os/instalador-02-menu.png)

4. El instalador muestra el **disco interno** del equipo, con su tamaño y lo que tiene (por ejemplo *tiene Windows*). La memoria USB nunca aparece. Revisa que sea el disco correcto y elige **Continuar**:

   ![Disco donde se instalará](images/adstter-os/instalador-03-disco.png)

   Si el equipo tiene más de un disco interno, aparece una lista: marca el disco con la **barra espaciadora** y presiona **Enter**.

5. Escribe **BORRAR** y presiona **Enter**. Si escribes otra cosa o eliges *Cancelar*, no se toca ningún disco:

   ![Confirmar con BORRAR](images/adstter-os/instalador-04-confirmar.png)

6. El instalador graba el sistema, verifica lo que grabó y prepara el arranque (unos **3–5 minutos**). **No apagues el equipo ni retires la memoria:**

   ![Grabando Adstter OS](images/adstter-os/instalador-05-grabando.png)

7. Cuando dice **quedó instalado**, **retira la memoria**: el equipo se reinicia solo desde el disco interno.

   ![Instalación terminada](images/adstter-os/instalador-06-terminado.png)

Si algo falla, el instalador muestra el motivo y ofrece **volver a empezar**, apagar o reiniciar. Guarda el registro en la carpeta `logs/` de la memoria (archivo `adstter-os-instalacion_<número de serie>_<fecha>.log`): envíalo a soporte.

## Paso 4. Primer arranque

1. Conecta el **cable de red**. Al retirar la memoria, el equipo arranca Adstter OS desde el disco interno.
2. Aparece el logo de Adstter mientras arranca:

   ![Logo de Adstter en el arranque](images/adstter-os/01-logo-arranque.png)

3. Se abre el player en la pantalla de configuración, con el estado **Sin configurar**:

   ![Player sin configurar](images/adstter-os/02-player-sin-configurar.png)

Si llegaste aquí, la instalación terminó. Falta decirle al equipo qué pantalla es.

## Paso 5. Poner el código del dispositivo

Elige **una** opción.

### Opción A: con teclado, en el equipo

1. Conecta un teclado USB.
2. Escribe el **Código del dispositivo** (el de la pantalla en el panel de Adstter). Si te dieron una **Llave del servicio**, escríbela también. No cambies el puerto.

   ![Código escrito con el teclado](images/adstter-os/03-codigo-con-teclado.png)

3. Presiona **Guardar**. El player se reinicia, sincroniza y empieza a reproducir.

### Opción B: sin teclado, desde el Adstter Marketplace

El equipo se anuncia solo en el Marketplace en cuanto tiene internet, aunque nadie le haya escrito un código. Lo asignas a distancia.

1. Anota los **últimos dígitos de la IP** o la hora en que encendiste el equipo, para reconocerlo.
2. Entra al **Adstter Marketplace** (solo administradores de Adstter) → **Equipos** → sección **Sin código**. Tu equipo aparece **En línea**, con su IP local y sus versiones:

   ![Equipos sin código en el Marketplace](images/adstter-os/04-marketplace-sin-codigo.png)

3. En su fila, presiona **Asignar código**, escribe el **Código del dispositivo (Papiro)** y, si la tienes, la **Llave del servicio**. Presiona **Asignar**:

   ![Asignar código](images/adstter-os/05-marketplace-asignar-codigo.png)

4. El código queda **pendiente** hasta que el equipo lo toma, en **3 minutos o menos**:

   ![Código pendiente](images/adstter-os/06-marketplace-codigo-pendiente.png)

5. El agente escribe el código en el player y lo reinicia. El equipo sale de la lista **Sin código** y la pantalla empieza a sincronizar.

### Listo

En unos minutos (depende de cuántos anuncios tenga que descargar) la pantalla reproduce su contenido:

![Pantalla reproduciendo anuncios](images/adstter-os/07-reproduciendo.png)

## Después de instalar

- **Actualizaciones:** el player se actualiza solo desde el Marketplace. El sistema operativo **no** se actualiza solo; solo cambia cuando Adstter lo decide para ese equipo.
- **Cortes de luz y fallas:** el equipo vuelve a arrancar solo (si ajustaste la BIOS), el player se reinicia solo si se cierra o se congela, y si una actualización del sistema falla, vuelve sola a la versión anterior.
- **Reinicio diario:** está apagado por defecto; Adstter puede activarlo por equipo.
- **Seguridad:** el equipo no tiene escritorio, ni usuario para entrar, ni acceso remoto abierto. Todo se administra desde Adstter.

## Pantalla, video y audio

Desde la versión **2026102900**, Adstter OS hace solo esto (no hay que configurar nada):

| Qué | Cómo queda |
|---|---|
| **Video** | Se presenta sincronizado con la pantalla (sin cortes ni parpadeos al moverse la imagen o al cambiar de anuncio) |
| **Resolución** | La de la pantalla, pero en una **TV 4K** el equipo trabaja en **1920x1080 a 60 Hz** (el contenido de Adstter es 1080p y así ocupa toda la pantalla) |
| **Audio** | Sale por donde lo elige el sistema (normalmente el jack de 3,5 mm o el HDMI de la pantalla conectada) |
| **Volumen** | El **Volumen del sistema** de la pantalla en el panel de Adstter se aplica al equipo |
| **Reiniciar dispositivo** | El botón del panel de Adstter reinicia el equipo (antes quedaba un error `[REBOOT]` en la bitácora) |

**Todavía no se puede desde el equipo** (llega con una actualización del player): elegir la **salida de audio** (HDMI o jack de 3,5 mm), la **resolución** o la **rotación** (pantallas verticales). Mientras tanto:

- Si el contenido se ve en una **esquina** o más pequeño que la pantalla, activa **Ajustar resolución a pantalla** en la configuración de la pantalla en el panel de Adstter.
- Si el audio no sale por donde se necesita, o la pantalla es vertical, anótalo en el reporte de la prueba con el código de la pantalla: es lo siguiente que se agrega (al player y a las órdenes de soporte).

### Qué reportar al probar

- **Video:** si algún video todavía parpadea, un **video corto con el celular** de la pantalla (mejor que una foto), el nombre del anuncio y la resolución de la TV.
- **Reinicio:** presiona **Reiniciar dispositivo** en el panel: el equipo debe reiniciarse en menos de un minuto y volver solo a reproducir. Revisa la bitácora.
- **Volumen y audio:** si cambiar el volumen en el panel se nota en el equipo, y por dónde sale el audio (HDMI o jack).
- **Contenido en la esquina:** si con una TV 4K el contenido ahora ocupa toda la pantalla.

## Métodos manuales (sin el instalador)

Solo si no puedes usar el instalador (por ejemplo, con una versión anterior a 2026102800). Necesitas `adstter-os_<versión>.raw.zst` de la misma página de GitHub, descomprimido a `adstter-os_<versión>.raw` (unos 5 GB) con [7-Zip](https://www.7-zip.org/) 24 o más reciente en Windows, o `zstd -d` en macOS/Linux. Después de cualquiera de estos métodos, ajusta la BIOS (paso 2) y pon el disco interno **primero** en el orden de arranque.

- **Sacar el disco y escribirlo en otra computadora:** saca el SSD, conéctalo con un adaptador USB y escribe la `.raw` con balenaEtcher o Rufus (si no aparece, cambia la extensión a `.img`). Revisa bien el disco de destino.
- **Con una memoria de Ubuntu:** arranca *Try Ubuntu* desde una memoria, copia el `.raw.zst` en una segunda memoria, abre una Terminal, identifica el disco interno con `lsblk -d -o NAME,SIZE,MODEL,TRAN` (el que **no** dice `usb`) y escribe `zstd -dc /media/ubuntu/<memoria>/adstter-os_<versión>.raw.zst | sudo dd of=/dev/<disco> bs=4M conv=fsync status=progress`. Luego `sudo poweroff` y quita las memorias.
- **Solo para probar, sin instalar:** escribir la `.raw` directamente en una memoria de 16 GB o más hace que el sistema corra **desde la memoria**, sin tocar el disco interno; al retirarla, el equipo vuelve a la BIOS. Sirve para ver si un equipo es compatible. No dejes una pantalla así, no conectes esa memoria a un equipo que ya tiene Adstter OS instalado y no la uses en otro equipo sin volver a grabarla.

## Problemas comunes

| Qué pasa | Qué hacer |
|---|---|
| El equipo no arranca desde la memoria o no aparece en el menú de arranque | La BIOS está en *Legacy/CSM* o tiene Secure Boot activado (paso 2). Vuelve a grabar la memoria con balenaEtcher; con Rufus, en modo **DD** |
| El instalador dice que la imagen está dañada o que la firma no es válida | La memoria se grabó mal o se dañó: vuelve a grabarla con el `.img` descargado de GitHub |
| «No se encontró un disco interno» | Revisa en la BIOS que el SSD aparezca. El instalador no instala en discos USB ni de menos de 16 GB |
| Después de instalar vuelve a aparecer el instalador | No retiraste la memoria, o la BIOS pone las memorias USB primero: retírala y reinicia |
| Arranca Windows u otro sistema | La instalación no terminó o se eligió otro disco: vuelve a instalar (paso 3) y revisa el registro en `logs/` de la memoria |
| Mensaje de *Secure Boot* o *Security violation* | Desactiva Secure Boot en la BIOS (paso 3) |
| «No bootable device» | La BIOS está en modo *Legacy/CSM*: cámbiala a **UEFI** |
| Pantalla negra por más de 5 minutos | Prueba otro cable o puerto HDMI y reinicia. Si sigue igual, revisa la opción de video UEFI de la BIOS (paso 2) y avisa a soporte |
| El equipo no aparece en **Sin código** | Revisa el cable de red y que la red tenga internet. Espera 3 minutos. Confirma que la versión instalada sea 2026101706 o más reciente |
| Aparece **Desconectado** en el Marketplace | El equipo no se ha anunciado en los últimos 10 minutos: está apagado o sin internet |
| Asignaste el código pero la pantalla no reproduce | Revisa en el panel de Adstter que el código sea el correcto y que la pantalla tenga contenido publicado |
