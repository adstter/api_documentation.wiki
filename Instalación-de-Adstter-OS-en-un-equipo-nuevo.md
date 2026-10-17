# Instalación de Adstter OS en un equipo nuevo

Guía paso a paso para dejar un equipo de pantalla (Adstter Box Pro u otra mini PC x86) con **Adstter OS**, el sistema de Adstter que arranca directo al player, sin Windows ni escritorio.

> **Estado:** Adstter OS está en **piloto**. Se probó en máquinas virtuales; las pruebas en una Box Pro real están en curso. Para pantallas de clientes en producción, confirma con el equipo de Adstter antes de instalarlo.

## Resumen

```mermaid
flowchart LR
  A[1. Descargar la imagen] --> B[2. Escribirla en el disco del equipo]
  B --> C[3. Ajustar la BIOS]
  C --> D[4. Primer arranque]
  D --> E[5. Poner el código del dispositivo]
  E --> F[La pantalla reproduce]
```

**No hay que instalar nada más.** La imagen ya trae el player de Adstter, Java, los controladores de video y el agente de soporte. Lo único que se configura en el equipo es su **código de dispositivo**.

## Lo que necesitas

| | |
|---|---|
| Equipo | Mini PC x86 de 64 bits con **UEFI** (Adstter Box Pro 2023 o similar), disco interno de **32 GB o más** |
| Red | **Cable de red** con internet (DHCP). La configuración de Wi-Fi desde la pantalla todavía no está disponible |
| Pantalla y teclado | Monitor o TV por HDMI. Un teclado USB solo si vas a escribir el código en el equipo (opción A del paso 5) |
| Otra computadora | Windows, macOS o Linux, para descargar la imagen y escribirla |
| Memoria USB | De 8 GB o más (solo para las opciones 2 y 3 del paso 2) |
| Código del dispositivo | El de la pantalla en el panel de Adstter (**Dispositivos**), por ejemplo `6391779411755008` |

## Paso 1. Descargar la imagen

### ¿Qué versión instalar? Piloto o live

Adstter publica cada versión de Adstter OS en el **Adstter Marketplace** y la promueve por dos canales:

| Canal | Para qué | Dónde ver cuál es |
|---|---|---|
| **Live** | Pantallas de clientes. Es la versión estable | [Marketplace → adstter-os](https://marketplace-8xt74nz1.uc.gateway.dev/ui/apps/adstter-os), fila **Live** |
| **Piloto** | Equipos de prueba, antes de pasarla a live | [Marketplace → adstter-os](https://marketplace-8xt74nz1.uc.gateway.dev/ui/apps/adstter-os), fila **Piloto** |

Entra con tu cuenta de administrador de Adstter y anota el **número de versión** del canal que vas a instalar (por ejemplo `2026101706`). Si no tienes acceso al Marketplace, pídele el número al equipo de Adstter.

> El botón **Descargar** del Marketplace baja el **paquete de actualización** (`.tar.zst`), que el agente usa para actualizar equipos que ya tienen Adstter OS. **No sirve para instalar un equipo nuevo.** El disco completo para instalar se baja de GitHub, como se explica abajo.

### Descargar el disco completo de esa versión

1. Abre la versión en GitHub (necesitas acceso a la organización `adstter`), cambiando `<versión>` por la que anotaste:
   - `https://github.com/adstter/adstter-os/releases/tag/v<versión>`, por ejemplo [v2026101706](https://github.com/adstter/adstter-os/releases/tag/v2026101706).
   - Para pruebas internas también puedes usar la última versión construida: [Releases → Latest](https://github.com/adstter/adstter-os/releases/latest). Puede ser más nueva que piloto y live; no la uses en pantallas de clientes.
2. En **Assets**, descarga **`adstter-os_<versión>.raw.zst`** (unos 900 MB). Es el disco completo.
   - No uses `adstter-os_<versión>.tar.zst`: es el mismo paquete de actualización del Marketplace.
3. Descomprímelo para obtener `adstter-os_<versión>.raw` (unos 5 GB):
   - **Windows:** con [7-Zip](https://www.7-zip.org/) 24 o más reciente, clic derecho → *7-Zip → Extraer aquí*.
   - **macOS / Linux:** `zstd -d adstter-os_<versión>.raw.zst` (en macOS: `brew install zstd`).

> Usa la versión **2026101706 o más reciente**: desde esa versión el equipo aparece solo en el Marketplace para asignarle el código (opción B del paso 5).

## Paso 2. Escribir la imagen en el disco del equipo

Elige **una** de estas opciones. Todas borran por completo el disco donde se escribe.

### Opción 1 (recomendada para varios equipos): sacar el disco y escribirlo en otra computadora

1. Apaga el equipo, desconéctalo y saca el disco interno (SSD M.2 o SATA).
2. Conéctalo a tu computadora con un **adaptador USB** para ese tipo de disco.
3. Abre [balenaEtcher](https://etcher.balena.io/) (o [Rufus](https://rufus.ie/) en Windows):
   1. **Flash from file** → elige `adstter-os_<versión>.raw`. Si no aparece, cambia la extensión a `.img`.
   2. **Select target** → elige el disco del adaptador. **Revisa el tamaño y el nombre: si eliges el disco equivocado, lo borras.**
   3. **Flash!** y espera a que termine y verifique (unos 5–10 minutos).
4. Vuelve a poner el disco en el equipo.

### Opción 2: sin abrir el equipo, con una memoria USB de Linux

Sirve cuando no puedes sacar el disco.

1. En otra computadora, crea una memoria USB de **Ubuntu** (Ubuntu Desktop, *Try Ubuntu*) con balenaEtcher o Rufus.
2. Copia `adstter-os_<versión>.raw.zst` en una **segunda** memoria USB (o descárgalo después desde el navegador de Ubuntu).
3. Arranca el equipo desde la memoria de Ubuntu (menú de arranque, ver el paso 3) y elige **Try Ubuntu**.
4. Abre una **Terminal** y mira los discos:
   ```bash
   lsblk -d -o NAME,SIZE,MODEL,TRAN
   ```
   El disco interno es el que **no** dice `usb`: normalmente `nvme0n1`, `sda` o `mmcblk0`.
5. Escribe la imagen (cambia `<versión>`, la ruta y `nvme0n1` por los tuyos):
   ```bash
   zstd -dc /media/ubuntu/<memoria>/adstter-os_<versión>.raw.zst | sudo dd of=/dev/nvme0n1 bs=4M conv=fsync status=progress
   ```
6. Cuando termine, escribe `sudo poweroff`, **quita las dos memorias** y sigue con el paso 3.

### Opción 3 (solo para probar): arrancar Adstter OS desde una memoria USB

1. Escribe `adstter-os_<versión>.raw` en una memoria USB de 16 GB o más con balenaEtcher (como en la opción 1, pero eligiendo la memoria).
2. Conéctala al equipo y arranca desde ella.

El sistema corre desde la memoria y **no toca el disco interno**. Sirve para ver si el equipo es compatible (video, sonido, red) antes de instalar. No la dejes así en una pantalla: las memorias USB se desgastan y fallan con el uso continuo.

> **Próximamente:** un instalador USB de Adstter que copia el sistema al disco interno sin pasos manuales.

## Paso 3. Ajustar la BIOS (una sola vez por equipo)

Entra a la BIOS al encender, normalmente con **Supr (Del)** o **F2**. El menú de arranque de una sola vez suele ser **F7, F11 o F12**, según la placa.

| Opción | Valor | Por qué |
|---|---|---|
| Modo de arranque (*Boot mode*, *CSM*) | **UEFI** (CSM desactivado) | Adstter OS solo arranca en UEFI |
| *Secure Boot* | **Desactivado** | La imagen todavía no está firmada para Secure Boot |
| Orden de arranque | **El disco interno primero** | Para que arranque solo después de un corte |
| Al volver la energía (*Restore on AC power loss*, *Power on after power failure*) | **Power On** / encendido | La pantalla se enciende sola después de un apagón |
| *Watchdog* (si la BIOS lo tiene) | **Activado** | Adstter OS lo usa para reiniciar el equipo si se congela |

Guarda los cambios (normalmente **F10**) y reinicia.

## Paso 4. Primer arranque

1. Conecta el **cable de red** y la pantalla, y enciende el equipo.
2. Aparece el logo de Adstter mientras arranca:

   ![Logo de Adstter en el arranque](images/adstter-os/01-logo-arranque.png)

3. La primera vez el sistema prepara el resto del disco para los anuncios (puede tardar un par de minutos; la pantalla puede quedar negra unos segundos). **No lo apagues.**
4. Se abre el player en la pantalla de configuración, con el estado **Sin configurar**:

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

## Problemas comunes

| Qué pasa | Qué hacer |
|---|---|
| Arranca Windows u otro sistema | El disco interno no quedó primero en el orden de arranque, o se escribió la imagen en otro disco. Revisa el paso 3 y el disco elegido en el paso 2 |
| Mensaje de *Secure Boot* o *Security violation* | Desactiva Secure Boot en la BIOS (paso 3) |
| «No bootable device» | La BIOS está en modo *Legacy/CSM*: cámbiala a **UEFI** |
| Pantalla negra por más de 5 minutos | Prueba otro cable o puerto HDMI y reinicia. Si sigue igual, prueba la opción 3 del paso 2 y avisa a soporte |
| El equipo no aparece en **Sin código** | Revisa el cable de red y que la red tenga internet. Espera 3 minutos. Confirma que la versión instalada sea 2026101706 o más reciente |
| Aparece **Desconectado** en el Marketplace | El equipo no se ha anunciado en los últimos 10 minutos: está apagado o sin internet |
| Asignaste el código pero la pantalla no reproduce | Revisa en el panel de Adstter que el código sea el correcto y que la pantalla tenga contenido publicado |
