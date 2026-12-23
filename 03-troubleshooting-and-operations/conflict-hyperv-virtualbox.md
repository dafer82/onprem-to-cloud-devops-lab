# Hyper-V / VBS and VirtualBox Compatibility

## Objetivo

Documentar el diagnóstico y la resolución de
problemas de compatibilidad entre las tecnologías
de virtualización de Windows 11 y Oracle VirtualBox.

---

## 1. Identificación del incidente

| Parámetro | Valor |
|---|---|
| Identificador | INC-GEN-001 |
| Categoría | Virtualización |
| Componente afectado | Host Windows 11 Pro |
| Plataforma | Oracle VirtualBox |
| Estado | Resuelto |

---

## 2. Antecedentes históricos

Durante una implementación anterior del laboratorio
se experimentaron dificultades relacionadas con
la ejecución de máquinas virtuales.

Entre los síntomas registrados se encontraba
el código de error 0x8007007E.

Se investigaron posibles incompatibilidades
relacionadas con:

- Hyper-V.
- Virtual Machine Platform.
- Windows Hypervisor Platform.
- Virtualization-Based Security (VBS).
- Memory Integrity.

El código de error por sí solo no permite confirmar
que Hyper-V haya sido la causa raíz.

---

## 3. Contexto técnico

Las extensiones Intel VT-x y AMD-V permiten
la virtualización asistida por hardware.

Windows puede utilizar su propio hipervisor
para proporcionar servicios de virtualización
y determinadas funciones de seguridad.

Entre estas tecnologías se encuentran:

| Tecnología | Propósito |
|---|---|
| Hyper-V | Virtualización de máquinas |
| Virtual Machine Platform | Infraestructura de virtualización utilizada por WSL2 y otros componentes |
| Windows Hypervisor Platform | Acceso al hipervisor mediante interfaces para aplicaciones de virtualización |
| VBS | Seguridad basada en virtualización |
| Memory Integrity | Protección de la integridad del código del kernel |

VirtualBox puede utilizar el hipervisor de Windows
como motor de virtualización en configuraciones
compatibles.

Sin embargo, esta modalidad puede presentar
limitaciones de rendimiento.

La coexistencia depende de las versiones,
configuraciones y características habilitadas.

---

## 4. Síntomas posibles

Los problemas de compatibilidad pueden manifestarse
mediante:

- Fallos al iniciar máquinas virtuales.
- Rendimiento inferior al esperado.
- Dificultades para utilizar determinadas
  capacidades de virtualización.

Estos síntomas no constituyen por sí solos
evidencia suficiente para identificar la causa.

---

## 5. Diagnóstico durante la reconstrucción de Genesis

### 5.1 Identificar el estado del hipervisor

Desde PowerShell:

```powershell
systeminfo |
    Select-String "Hyper-V|Virtual|Hipervisor|Hypervisor|SLAT|Traducci" -Context 0,4
```

Resultado observado inicialmente:

```text
Se detectó un hipervisor.
No se mostrarán las características necesarias para Hyper-V.
```

Esta salida indicaba la presencia de un hipervisor
activo.

No significaba que el procesador careciera de
extensiones de virtualización.

### 5.2 Consultar características de Windows

Desde PowerShell como administrador:

```powershell
Get-WindowsOptionalFeature -Online |
    Where-Object {
        $_.FeatureName -in @(
            'Microsoft-Hyper-V-All',
            'VirtualMachinePlatform',
            'HypervisorPlatform'
        )
    } |
    Select-Object FeatureName, State
```

Estado inicial identificado:

| Característica | Estado |
|---|---|
| Microsoft-Hyper-V-All | Disabled |
| VirtualMachinePlatform | Enabled |
| HypervisorPlatform | Disabled |

La deshabilitación de Microsoft-Hyper-V-All
no garantizaba por sí sola la ausencia
del hipervisor de Windows.

### 5.3 Verificar dependencias con WSL

```powershell
wsl -l -v
```

Resultado observado:

No existían distribuciones WSL instaladas.

Esta comprobación permitió evaluar el impacto
sobre el entorno de trabajo antes de modificar
Virtual Machine Platform.

La ausencia de distribuciones WSL no descarta
otras posibles dependencias de esta característica.

### 5.4 Consultar la configuración de arranque

Como herramienta complementaria de diagnóstico:

```powershell
bcdedit /enum |
    Select-String -Pattern "hypervisorlaunchtype"
```

Interpretación:

- Auto: permite iniciar el hipervisor durante
  el arranque cuando corresponde.
- Off: impide su inicio mediante esa configuración
  de arranque.

Este parámetro no constituye una comprobación
directa del estado actual del hipervisor.

---

## 6. Hipótesis de diagnóstico

La presencia de Virtual Machine Platform
habilitada podía explicar la ejecución del
hipervisor de Windows.

Se decidió intervenir únicamente sobre esta
característica, considerando el uso actual
del host y las necesidades del laboratorio.

No se consideró necesario modificar
simultáneamente todas las tecnologías
relacionadas con virtualización.

---

## 7. Resolución aplicada

### 7.1 Deshabilitar Virtual Machine Platform

Desde PowerShell como administrador:

```powershell
Disable-WindowsOptionalFeature `
    -Online `
    -FeatureName VirtualMachinePlatform `
    -NoRestart
```

Resultado observado:

```text
Online        : True
RestartNeeded : True
```

La modificación requería reiniciar
el sistema operativo.

### 7.2 Reiniciar Windows

Se realizó un reinicio controlado del host
para completar la modificación.

### 7.3 Consideraciones de seguridad

No se realizaron cambios adicionales
sobre Memory Integrity, Credential Guard
ni la configuración de arranque mediante BCDEdit
durante esta intervención.

La desactivación de funciones de seguridad
no debe considerarse un procedimiento rutinario
para instalar VirtualBox.

Cualquier intervención adicional requiere:

- Justificación técnica.
- Evaluación de dependencias.
- Análisis del impacto sobre la seguridad.
- Registro de la configuración original.
- Plan de reversión.

---

## 8. Validación posterior

### 8.1 Verificar Virtual Machine Platform

```powershell
Get-WindowsOptionalFeature `
    -Online `
    -FeatureName VirtualMachinePlatform
```

Resultado observado:

```text
State : Disabled
```

### 8.2 Verificar capacidades de virtualización

```powershell
systeminfo |
    Select-String "Hyper-V|Virtual|Hipervisor|Hypervisor|SLAT|Traducci" -Context 0,4
```

Resultado observado:

```text
Extensiones de modo de monitor de VM: Sí
Se habilitó la virtualización en el firmware: Sí
Traducción de direcciones de segundo nivel: Sí
La prevención de ejecución de datos está disponible: Sí
```

La salida dejó de informar la presencia
del hipervisor activo.

Se comprobó la disponibilidad de las
capacidades de virtualización del host.

### 8.3 Validación operativa de VirtualBox

```powershell
$VBoxManage = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"

& $VBoxManage startvm "SRV-LNX-01" --type headless

& $VBoxManage list runningvms
```

Resultado:

- Máquina virtual iniciada correctamente.
- Debian operativo.
- Administración mediante SSH disponible.

Las pruebas posteriores también confirmaron
el funcionamiento de los adaptadores NAT
y Host-Only.

---

## 9. Resultado del diagnóstico

La deshabilitación de Virtual Machine Platform,
seguida del reinicio de Windows, permitió
obtener el estado de virtualización esperado
para el laboratorio.

El resultado es consistente con la hipótesis
de diagnóstico.

No se realizaron pruebas adicionales para
aislar experimentalmente el comportamiento
de cada tecnología de virtualización.

Tampoco se realizaron mediciones comparativas
de rendimiento antes y después de la intervención.

---

## 10. Prevención y reversión

Antes de realizar nuevas modificaciones
en el host se recomienda:

- Consultar el estado de las características
  de virtualización.
- Identificar dependencias con WSL2, Docker Desktop
  y otras plataformas.
- Registrar la configuración original.
- Aplicar únicamente los cambios necesarios.
- Validar el resultado después del reinicio.

En caso de necesitar nuevamente Virtual Machine
Platform, existe la posibilidad de habilitar
la característica:

```powershell
Enable-WindowsOptionalFeature `
    -Online `
    -FeatureName VirtualMachinePlatform `
    -NoRestart
```

Después se deberá reiniciar y comprobar
nuevamente la compatibilidad de las plataformas.

Este procedimiento de reversión se documenta
como referencia y no fue ejecutado.

---

## 11. Lecciones aprendidas

- Una característica deshabilitada no garantiza
  que el hipervisor esté inactivo.
- La configuración de arranque y el estado
  de ejecución son conceptos diferentes.
- La ausencia de indicadores de virtualización
  no implica necesariamente falta de soporte
  por parte del hardware.
- Los síntomas deben contrastarse con evidencias.
- Se debe priorizar el cambio mínimo necesario.
- La validación operativa es fundamental.
- No deben deshabilitarse controles de seguridad
  indiscriminadamente.

---

## 12. Criterios de cierre

- [x] Características de virtualización identificadas.
- [x] Dependencia con WSL revisada.
- [x] Intervención aplicada.
- [x] Reinicio del host realizado.
- [x] Virtual Machine Platform deshabilitada.
- [x] Virtualización en firmware comprobada.
- [x] Disponibilidad de SLAT comprobada.
- [x] Arranque de Debian validado.
- [x] Administración remota validada.

**Estado del incidente: Resuelto.**

---

## Documentación relacionada

- [Prerequisites](../02-local-laboratory/prerequisites.md)
- [VM Provisioning](../02-local-laboratory/vm-provisioning.md)
- [Virtualization Overview](../01-architecture/diagrams/virtualization-overview.md)

## Referencias

- [Microsoft Learn - Virtualization applications and Hyper-V compatibility](https://learn.microsoft.com/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v)
- [Oracle VirtualBox - Using Hyper-V with VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/AdvancedTopics.html)
