# Prerequisites - Local Laboratory

## Objetivo
Este documento valida que el host local esté correctamente preparado para ejecutar el laboratorio on-premise basado en VirtualBox.

La verificación de estos prerrequisitos evita conflictos posteriores, especialmente relacionados con virtualización, red y rendimiento.

---

## 1. Requisitos de Hardware

- CPU con soporte de virtualización (Intel VT-x / AMD-V)
- Virtualización habilitada en BIOS/UEFI
- Mínimo recomendado:
    - 4 cores lógicos
    - 16 GB de RAM
    - 80 GB de espacio libre en disco

> Este documento verifica que el host local esté correctamente preparado...

---

## 2. Sistema Operativo Host

- Sistema operativo: **Windows 11 Pro**
- Rol:
    - Host de virtualización
    - Administración del laboratorio
    - Punto de acceso a Internet

---

## 3. Virtualización en Firmware (BIOS/UEFI)

Debe estar habilitado:

- **Intel VT-x** / **AMD-V**
- **Second Level Address Translation (SLAT)**

Verificación en Windows (PowerShell):

```powershell
systeminfo | Select-String "Virtual"
```
VResultado esperado:
- Virtualization Enabled In Firmware: Yes- 

> Si VirtualBox presenta problemas en Windows 11, revisar:
> `03-troubleshooting/conflict-hyperv-virtualbox.md`

---

## Validación final

Antes de continuar con la configuración de red y creación de máquinas virtuales, se debe confirmar que:
- VirtualBox se ejecuta sin errores
- No hay conflictos con Hyper-V u otros hypervisores
- La virtualización está habilitada en firmware
- El host dispone de recursos suficientes 

---

## 4. Hyper-V y características incompatibles

Para evitar conflictos con VirtualBox, las siguientes características deben estar deshabilitadas:
- Hyper-V
- Virtual Machine Platform
- Windows Hypervisor Platform

Verificación:

```powershell
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All