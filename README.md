# FactuTPV Agent — Windows, macOS, Linux y Android

Agente de impresión para el [TPV FactuTPV](https://factutpv.es), disponible
para Windows, macOS y Linux, y como app Android que convierte un teléfono,
tableta o terminal compatible en host del agente. Este repositorio contiene
**solo los artefactos de distribución**: binarios, instaladores y scripts. El
código fuente vive en un repositorio privado separado.

## Android: descarga directa del APK

<a href="https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest/download/factutpv-agent-android.apk"><strong>Descargar FactuTPV Agent para Android (APK)</strong></a>

Requiere Android 8 (API 26) a Android 17 (API 37).

1. Descarga el APK en el dispositivo, ábrelo y autoriza la instalación desde
   el navegador o la app desde la que descargaste el APK si Android lo pide.
2. Abre FactuTPV Agent y concede los permisos que necesite el transporte elegido.
3. Inicia sesión en la app con la cuenta de FactuTPV.
   La vinculación del agente se completa automáticamente.

La app funciona como servicio en primer plano y puede reiniciarse con el
dispositivo; **Forzar detención**, Doze y restricciones del fabricante pueden
impedir que arranque o siga activo. Los permisos y límites dependen de la
versión de Android y del transporte. Más abajo están los pasos ampliados y la
verificación del APK.

---

## Instalación en un comando

### 🍎 macOS

Abre **Terminal** (⌘-Space → "Terminal") y pega:

```bash
curl -sSL https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.sh | bash
```

El script detectará si tu Mac es Apple Silicon (arm64) o Intel (amd64),
descargará el `.pkg` adecuado, lo instalará y abrirá el panel de
administración autenticado en el navegador. **Pedirá tu contraseña una vez**
(para instalar el servicio del sistema).

Antes de pedir la contraseña, compara automáticamente el SHA-256 del
paquete con el `SHA256SUMS` de la release y aborta ante cualquier
diferencia. Esta comprobación detecta corrupción o una mezcla accidental
de releases; no autentica por sí sola al publicador.

El instalador elimina el atributo de cuarentena del `.pkg` antes de
instalarlo. Los paquetes no están firmados ni notarizados por Apple. Si
macOS muestra un aviso inesperado, comprueba que descargaste el paquete de
la release oficial y verifica su SHA-256; no desactives Gatekeeper.

### 🪟 Windows 10 / 11 (x64)

Abre **PowerShell como administrador** (click derecho → "Ejecutar como
administrador") y pega:

```powershell
iwr -useb https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.ps1 | iex
```

El UAC pedirá permiso una vez. El servicio `FactuTPVAgent` arrancará
al instante y después en cada arranque del ordenador.

El MSI se verifica contra `SHA256SUMS` antes de ejecutar `msiexec`. Es una
comprobación de integridad y coherencia de release, no una firma de código.

El MSI todavía no está firmado con certificado de código. Si Windows
muestra una advertencia de SmartScreen, comprueba que el MSI procede de la
[release oficial](https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest)
y verifica su SHA-256 antes de continuar. No desactives SmartScreen.

### 🐧 Linux x64 (Debian/Ubuntu/Fedora/openSUSE)

```bash
curl -sSL https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.sh | bash
```

El instalador descarga el paquete x64 adecuado y registra
`factutpv-agent.service` en systemd. Si descargas el paquete manualmente,
usa `.deb` con `apt` en Debian, Ubuntu o Mint; usa `.rpm` con `dnf` en
Fedora/RHEL o con `zypper` en openSUSE.

### 🤖 Android

La app Android también puede alojar el agente en un teléfono, tableta o
terminal. Descarga el
[APK de la última release estable](https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest/download/factutpv-agent-android.apk)
y sigue el recorrido corto de arriba; los pasos ampliados están en
[Instalación manual → Android](#android).

---

## 🧪 Instalación **STAGING** (solo para testers)

Si estás probando cambios nuevos antes de que salgan a producción, usa
una **prerelease** pinchada a un tag concreto. Las prereleases apuntan a
`api-stg.factutpv.es` por defecto, se emparejan con el stg del backend,
y **no** interfieren con los clientes de producción (los one-liners de
arriba siempre sirven el último release estable gracias a que GitHub
omite las prereleases en la redirección `/releases/latest/`).

En la [página de releases](https://github.com/ulisesbaena/factutpv-agent-releases/releases),
localiza la prerelease de escritorio que te haya indicado el equipo de
pruebas. Debe incluir `SHA256SUMS` y el instalador para tu sistema. Si
los tags históricos carecen de ese fichero, pide una prerelease compatible.
Sustituye `TAG_STG` por el tag de esa prerelease:

**macOS / Linux** (Terminal):

```bash
curl -sSL https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.sh |
  FACTUTPV_INSTALL_BASE="https://github.com/ulisesbaena/factutpv-agent-releases/releases/download/TAG_STG" bash
```

**Windows** (PowerShell como administrador):

```powershell
$env:FACTUTPV_INSTALL_BASE="https://github.com/ulisesbaena/factutpv-agent-releases/releases/download/TAG_STG"
iwr -useb https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.ps1 | iex
```

Tras instalar, el instalador pide al agente una URL bootstrap autenticada y
intenta abrir el panel en el navegador de ese equipo. Vincula el agente
en [stg.factutpv.es](https://stg.factutpv.es) siguiendo los pasos de
[escritorio](#primeros-pasos-tras-instalar).

> ⚠️ No mezcles builds stg con clientes de producción. El agente stg
> se comunica solo con `api-stg.factutpv.es`; intentar emparejarlo
> contra `factutpv.es` no funcionará.

Para volver a la release estable desde una instalación de STG:

```bash
# macOS / Linux
unset FACTUTPV_INSTALL_BASE
curl -sSL https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.sh | bash -s -- uninstall
curl -sSL https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.sh | bash
```

```powershell
# Windows
$u = "https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.ps1"
$s = Join-Path $env:TEMP "factutpv-installer.ps1"
Invoke-WebRequest -Uri $u -OutFile $s -UseBasicParsing
& $s -Action uninstall
Remove-Item Env:FACTUTPV_INSTALL_BASE -ErrorAction SilentlyContinue
iwr -useb https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.ps1 | iex
```

---

## Instalación manual (sin one-liner)

Si prefieres descargar el instalador tú mismo, ve a la página de
[releases](https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest)
y elige el fichero para tu plataforma:

| Plataforma | Archivo | Instalación |
| --- | --- | --- |
| macOS Apple Silicon (arm64) | `factutpv-agent-darwin-arm64.pkg` | Doble clic → Continuar → Instalar |
| macOS Intel | `factutpv-agent-darwin-amd64.pkg` | Doble clic → Continuar → Instalar |
| Windows 10/11 (x64) | `factutpv-agent-windows-amd64.msi` | Doble clic → Siguiente → Instalar |
| Debian / Ubuntu / Mint (x64) | `factutpv-agent-linux-amd64.deb` | `sudo apt install ./archivo.deb` |
| Fedora / RHEL (x64) | `factutpv-agent-linux-amd64.rpm` | `sudo dnf install ./archivo.rpm` |
| openSUSE (x64) | `factutpv-agent-linux-amd64.rpm` | `sudo zypper install ./archivo.rpm` |
| Android 8 (API 26) a Android 17 (API 37) | [`factutpv-agent-android.apk`](https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest/download/factutpv-agent-android.apk) | Descarga directa; [pasos de instalación](#android) |

Los binarios "raw" (`factutpv-agent-<os>-<arch>`) también se publican
para quien prefiera empaquetar manualmente. Su SHA-256 está en
`releases.json`.

### Android

La app requiere **Android 8.0 (API 26) o posterior** y es compatible hasta
**Android 17 (API 37)**. Descarga el APK de la [última release estable](https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest/download/factutpv-agent-android.apk):

1. Abre el enlace desde el teléfono y descarga `factutpv-agent-android.apk`.
2. Si Android lo solicita, permite al navegador o a la app desde la que
   descargaste el APK instalar aplicaciones desconocidas. En algunos dispositivos el
   ajuste aparece en **Ajustes → Aplicaciones → Acceso especial → Instalar
   aplicaciones desconocidas**; el nombre puede variar por fabricante.
3. Abre el APK descargado y confirma **Instalar** en el diálogo del sistema.
   Si Android muestra un flujo avanzado para instalar apps de un desarrollador
   no verificado, sigue las indicaciones del sistema. La distribución directa
   desde GitHub continúa disponible mediante sideloading; la verificación del
   desarrollador y los pasos de Android se despliegan por fases y pueden variar
   según región y dispositivo. Consulta la
   [información oficial sobre verificación de desarrolladores de Android](https://developer.android.com/developer-verification).
4. Abre FactuTPV Agent. Acepta las notificaciones y el acceso a la red local,
   USB o Bluetooth cuando Android los solicite y los necesites para el uso
   previsto. USB y Bluetooth dependen del periférico y de los permisos que
   ofrezca el dispositivo.
5. Inicia sesión en la app con la misma cuenta de FactuTPV. El agente se
   vincula automáticamente; no hace falta introducir un código desde la web.

Tras reiniciar el teléfono, la app vuelve a iniciar el agente como un
**servicio en primer plano**; Android muestra una notificación mientras está
activo. Si Android o el fabricante retrasa o limita el arranque, abre la app.
Si usas **Forzar detención** desde los ajustes del sistema, Android mantiene la
app detenida hasta que vuelvas a abrirla.

Para actualizar, usa la opción de actualización dentro de la app. La descarga
se valida con la firma de la app y Android muestra su confirmación de
instalación; acepta ese diálogo para completar la actualización.

La release incluye `SHA256SUMS` con el SHA-256 del APK. Para comprobarlo desde
un ordenador, descarga `SHA256SUMS` y el APK de la misma release y ejecuta
`grep ' factutpv-agent-android.apk$' SHA256SUMS | sha256sum -c -` en la carpeta
que contiene ambos ficheros. En macOS sustituye `sha256sum` por `shasum -a 256`.
En Windows PowerShell, compara la salida de
`Get-FileHash .\factutpv-agent-android.apk -Algorithm SHA256` con la entrada
correspondiente de `SHA256SUMS`.

---

## ¿Qué hace el agente?

El agente corre en un host dentro de tu red local —un ordenador con Windows,
macOS o Linux, o un dispositivo Android— y conecta FactuTPV con impresoras
térmicas ESC/POS mediante los protocolos y transportes implementados para cada
plataforma. No sirve para cualquier impresora instalada ni para protocolos
propietarios de etiquetas.

- **Red LAN / WiFi**: TCP:9100, Epson ePOS WebSocket y Star WebPRNT.
- **CUPS en macOS y Linux**: cola de impresión local disponible como
  transporte en la release v1.3.3.
- **Android**: USB RAW/CDC, Bluetooth Classic SPP y BLE; discovery LAN/NSD.
  Android solicita permisos según el transporte y la versión del sistema; la
  combinación concreta de terminal, impresora y firmware requiere validación.
- **USB en Windows**: el agente puede reutilizar dispositivos ya asociados a
  WinUSB/libusbK con Zadig mediante `USB_RAW`; no hace falta desinstalar el
  driver. Si se usó Zadig, no selecciones la cola residual `WIN_SPOOLER`.
- **Bluetooth en Linux** y **spooler de Windows**: `WIN_SPOOLER` requiere que
  la impresora conserve un driver de impresión de Windows operativo.
- **Descubrimiento**: muestra dispositivos detectables por los transportes
  implementados; no encuentra necesariamente todas las impresoras de la red.

La app Android necesita estar activa para alojar el servicio. En escritorio,
el agente puede recibir comandas por WebSocket aunque la pestaña del TPV esté
cerrada.

---

## Primeros pasos tras instalar

1. En escritorio, el instalador intenta abrir el panel local autenticado
   en el navegador del ordenador. Si no se abre o necesitas volver a
   entrar, sigue las indicaciones de acceso del manual enlazado abajo.
   La dirección local sin una sesión válida devuelve `401`.
2. En el panel local, copia el código de seis dígitos. En FactuTPV, entra en
   **Ajustes → Impresoras → Ver agentes** y pulsa **Vincular equipo de escritorio**.
   Escribe el código y un nombre para el ordenador, pulsa **Emparejar** y
   comprueba que el agente figura como **Conectado**.
3. Vuelve a **Ajustes → Impresoras** y pulsa **Añadir impresora**. Ponle un
   nombre, selecciona **Agente** en **Método de conexión**, elige el ordenador
   que acabas de vincular y pulsa **Descubrir impresoras**.
4. Selecciona la impresora detectada (por ejemplo, `POS-80`) y pulsa
   **Usar**. Se rellenarán la referencia y el transporte detectados.
5. Comprueba el ancho de papel y configura el corte, el cajón y si debe ser
   la impresora predeterminada. Pulsa **Crear impresora** y luego **Probar**;
   verifica que sale papel correctamente.

Consulta también el [manual oficial de FactuTPV: agente de escritorio](https://factutpv.es/manual#agente-escritorio).

---

## Troubleshooting

### macOS: aviso de seguridad del instalador

Los paquetes no están firmados ni notarizados por Apple. El instalador de
un comando elimina el atributo de cuarentena antes de ejecutar el `.pkg`.
Si el sistema muestra un aviso inesperado, verifica el origen oficial y el
SHA-256 del archivo; no desactives Gatekeeper. Contacta con soporte si no
puedes confirmar el paquete.

### Windows: aviso de SmartScreen

El MSI todavía no tiene firma de código. Comprueba que lo has descargado
de la [release oficial](https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest)
y verifica el SHA-256 publicado antes de continuar. No desactives
SmartScreen; si no puedes verificar el archivo, detén la instalación y
contacta con soporte.

### Linux: `systemctl status factutpv-agent` muestra "failed"

Los errores más comunes:

```bash
# Ver el log detallado:
sudo journalctl -u factutpv-agent -n 50 --no-pager

# Editar la config (falta secret, IP de printer errónea, etc.):
sudo -g factutpv nano /etc/factutpv-agent/config.json

# Reiniciar tras editar:
sudo systemctl restart factutpv-agent
```

Si sigue sin funcionar, adjunta el output de `journalctl` al enviar
soporte a soporte@factutpv.es.

---

## Para desinstalar

### macOS / Linux

```bash
curl -sSL https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.sh | bash -s -- uninstall
```

### Windows (PowerShell admin)

```powershell
$u = "https://cdn.jsdelivr.net/gh/ulisesbaena/factutpv-agent-releases@main/install.ps1"
$s = Join-Path $env:TEMP "factutpv-installer.ps1"
Invoke-WebRequest -Uri $u -OutFile $s -UseBasicParsing
& $s -Action uninstall
```

O manualmente desde "Agregar o quitar programas".

---

## Verificar checksums

Cada release incluye:

- `SHA256SUMS`, consumido automáticamente por los instaladores de un comando
  para detectar corrupción y desincronización.
- `releases.json`, cuyo manifiesto Ed25519 firmado cubre tanto binarios raw
  como instaladores y es verificado por el auto-updater del agente.

Para verificar manualmente:

```bash
# Descarga el manifest
curl -L -o /tmp/releases.json https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest/download/releases.json

# Descarga el binario
curl -L -o /tmp/bin https://github.com/ulisesbaena/factutpv-agent-releases/releases/latest/download/factutpv-agent-darwin-arm64

# Compara:
shasum -a 256 /tmp/bin
# y busca el mismo hash dentro de /tmp/releases.json o SHA256SUMS
```

Los one-liners fallan cerrado si falta `SHA256SUMS`, la entrada del
instalador está duplicada o el hash descargado no coincide.

`SHA256SUMS` y el instalador se alojan en la misma release, por lo que esta
comparación no autentica al publicador ante un compromiso del canal. Los
one-liners todavía no verifican la firma Ed25519 de `releases.json`, y la
firma nativa/notarización de los paquetes sigue pendiente.

### Orden de despliegue de este contrato

El instalador estricto requiere que la release estable más reciente ya
publique `SHA256SUMS`. Por eso el orden seguro es: fusionar primero el
pipeline privado del agente, publicar y comprobar una release estable, y
solo entonces fusionar los cambios de `install.sh` / `install.ps1` de este
repositorio. Invertir ese orden bloquearía temporalmente instalaciones
nuevas, de forma deliberada y segura.

---

## Soporte

- Portal: https://factutpv.es
- Email: soporte@factutpv.es
- Bug reports del agente: envía el contenido de `journalctl -u
  factutpv-agent -n 200` (Linux) o `/var/log/factutpv-agent/stdout.log`
  (macOS) junto con tu descripción del problema.
