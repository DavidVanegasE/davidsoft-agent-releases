# davidsoft-agent-releases
Version checker for DavidSoft

# DavidSoft Health Agent — Releases

Repositorio oficial de distribución de instaladores compilados y actualizaciones de **DavidSoft Health Agent** para Windows.

> **Aviso:** Este repositorio **no aloja el código fuente** propietario de DavidSoft Health Agent; únicamente publica los binarios instaladores oficiales (`DavidSoftAgent_Setup_X.Y.Z.exe`).

## Requisitos

- Windows 10 o Windows 11 (64 bits).
- Permisos de administrador para instalar o aplicar actualizaciones.
- Conexión a internet para el envío de reportes y la comprobación de nuevas versiones.

## Descarga e instalación

1. Abre la pestaña **Releases** de este repositorio y selecciona la versión más reciente.
2. Descarga el archivo `DavidSoftAgent_Setup_X.Y.Z.exe` desde **Assets**.
3. Ejecútalo aceptando el aviso de permisos de administrador (UAC) y sigue los pasos del instalador.

Al finalizar, el agente queda instalado en `C:\Program Files\DavidSoft`, inicia minimizado en la bandeja del sistema (ícono circular **D**) y configura la tarea programada de reporte cada 5 días.

## Verificación de integridad (SHA-256)

Cada release incluye el hash SHA-256 del instalador. Antes de ejecutarlo manualmente, puedes validarlo desde PowerShell:

```powershell
Get-FileHash .\DavidSoftAgent_Setup_X.Y.Z.exe -Algorithm SHA256
```

## Actualizaciones remotas

- Al abrir la ventana desde la bandeja del sistema (o usando **Buscar actualizaciones** en **Acerca de / Licencias**), el agente comprueba en segundo plano si existe una nueva versión disponible.
- Las descargas se realizan exclusivamente por `https://` y se verifican mediante **SHA-256** antes de ejecutarse.
- Al confirmar **Actualizar ahora**, el instalador se ejecuta en modo silencioso (solicitando UAC) y el archivo temporal descargado se elimina automáticamente si la instalación finaliza correctamente.

## Componentes de terceros y licencias

### smartctl.exe (smartmontools)

El instalador incluye una copia **sin modificar** de `smartctl.exe` (parte de **smartmontools**), invocada externamente por línea de comandos para obtener lecturas SMART y de desgaste de discos.

- **Licencia:** GNU General Public License v2 o posterior (GPLv2+).
- **Autores:** Bruce Allen, Christian Franke y colaboradores de smartmontools.
- **Documentación incluida en la instalación:** `THIRD_PARTY_NOTICES.txt`, `licenses\smartmontools\COPYING` y `licenses\smartmontools\AUTHORS`.
- **Versión exacta:** indicada en `THIRD_PARTY_NOTICES.txt` de cada compilación (y verificable con `smartctl.exe --version`).
- **Oferta escrita de código fuente (GPLv2, Sección 3b):** válida por al menos tres (3) años a partir de diciembre de 2026 (hasta diciembre de 2029 o tres años desde la última distribución). Cualquier tercero que haya recibido este ejecutable puede solicitar el código fuente exacto correspondiente de smartmontools escribiendo a **davidvanegase@gmail.com** (sin costo por medio digital, o únicamente el costo razonable de distribución física si aplica).

### Otras dependencias

El agente emplea librerías de Python bajo licencias permisivas (`psutil`, `pystray`, `Pillow`, `requests`, `WMI`) y el bootloader de `PyInstaller`.

## Autoría y contacto

- **Autor:** Juan David Vanegas
- **Correo:** davidvanegase@gmail.com
- **Copyright:** © 2026 Juan David Vanegas. Todos los derechos reservados sobre el código propio de DavidSoft.
