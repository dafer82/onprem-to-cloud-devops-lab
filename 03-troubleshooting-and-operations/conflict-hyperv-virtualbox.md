# Conflicto Hyper-V / VBS vs VirtualBox (Windows 11)

## Síntomas típicos
- Error al iniciar VM (ej. 0x8007007E)
- Rendimiento muy lento en VirtualBox
- VMs que no arrancan o quedan colgadas

## Causa raíz (resumen)
Windows puede estar usando virtualización para:
- Hyper-V
- VBS / Core Isolation (Memory Integrity)
- Windows Hypervisor Platform (WHP)
Esto puede impedir que VirtualBox use VT-x/AMD-V de forma nativa.

## Diagnóstico rápido
### 1) Estado del hypervisor (BCDEdit)
```powershell
bcdedit /enum | Select-String -Pattern "hypervisorlaunchtype"
```
Resultado esperado:
- hypervisorlaunchtype    Off

Si el valor es `Auto`, el hypervisor de Windows está activo y puede interferir con VirtualBox.

> Nota:
> Estas tecnologías utilizan el hypervisor de Windows, incluso si Hyper-V no está explícitamente habilitado.

---

## Resolución

Para evitar conflictos con VirtualBox, se recomienda:

### 1. Deshabilitar Hyper-V

```powershell
bcdedit /set hypervisorlaunchtype off
```
> reiniciar sistema

### 2. Deshabilitar características de Windows

Desde "Turn Windows features on or off", desactivar:
- Hyper-V
- Virtual Machine Platform
- Windows Hypervisor Platform

### 3. Deshabilitar VBS / Memory Integrity
- Ir a:
     - Windows Security → Device Security → Core Isolation
- Desactivar:
     - Memory Integrity


### 4. Reiniciar el sistema

---

## Validación
```powershell
systeminfo | Select-String "Hyper-V"
```

Resultado esperado:
- No hypervisor detected

---

## Impacto en el laboratorio

Este conflicto puede impedir:
- La creación y ejecución de máquinas virtuales
- El correcto funcionamiento de la red Host-Only
- El rendimiento adecuado del entorno

Por lo tanto, resolver este problema es un prerrequisito crítico para la ejecución del laboratorio.