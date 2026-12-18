# RealDrive Map Generator

Convierte carreteras reales en tramos y circuitos para Assetto Corsa (y niveles para BeamNG.drive) con datos abiertos. Gratis para Windows 10/11 de 64 bits.

- **Descargar:** última versión en [Releases](../../releases/latest) (`RealDrive-Setup-<versión>.exe`).
- **¿Algo falla o tienes una duda?** Abre una [incidencia](../../issues/new/choose). Adjunta el informe de error (botón «Copiar informe») o el ZIP de Ayuda → «Exportar diagnóstico…». Las incidencias son públicas: no pongas datos personales.
- **Apoyar el proyecto:** [Ko-fi](https://ko-fi.com/abyssnx) (voluntario, no desbloquea nada).

## Avisos de Windows al instalar

El instalador todavía **no lleva firma digital de código**, así que Windows, el navegador y algunos antivirus no reconocen al editor y pueden avisar. No es que hayan encontrado nada: avisan porque el programa es nuevo y no está firmado.

| Aviso | Qué hacer |
|---|---|
| El navegador dice que el archivo «no se descarga habitualmente» o que es sospechoso | Edge: en las descargas, «…» → «Conservar» → «Mostrar más» → «Conservar de todos modos». Chrome: en las descargas, elige conservar el archivo. Los botones cambian algo según la versión. |
| «Windows protegió su PC» · Editor: Editor desconocido (SmartScreen) | «Más información» → «Ejecutar de todas formas». Sale con el instalador de cada versión nueva; el programa ya instalado se abre sin el aviso. |
| Windows 11 lo bloquea sin opción de ejecutarlo (**Control inteligente de aplicaciones**) | Ese modo no admite excepciones para programas sin firma. Solo se instala desactivándolo en Seguridad de Windows → Control de aplicaciones y navegador. Las versiones recientes de Windows permiten reactivarlo después; las antiguas, no sin reinstalar Windows. |
| Aviso de permisos con «Editor: Desconocido» | Solo sale si instalas para todos los usuarios. Para tu usuario (opción por defecto) no pide administrador. |
| El antivirus lo bloquea o lo pone en cuarentena, o RealDrive no abre tras instalarlo | Suele ser un falso positivo con programas nuevos sin firma. Restaura el archivo, añade una exclusión para la carpeta de instalación y reinstala. Abre una incidencia con el nombre exacto de la detección. |
| No puede guardar en Documentos | «Acceso controlado a carpetas» está activo: permite `RealDrive.exe` en Seguridad de Windows → Protección contra ransomware → Permitir una aplicación. |
| Equipo de empresa o de centro educativo | Sus políticas pueden impedir programas sin firma; solo su administrador puede permitirlo. |

**Comprueba que el archivo es el original.** Cada release publica un `.sha256` junto al instalador. En PowerShell:

```powershell
Get-FileHash .\RealDrive-Setup-<versión>.exe
```

El valor debe coincidir con el del `.sha256` (sin distinguir mayúsculas).

Este repositorio solo aloja las descargas y las incidencias; el código del programa no es público. © 2026 Abyss. Datos: © colaboradores de OpenStreetMap (ODbL) y demás fuentes citadas en cada mapa.
