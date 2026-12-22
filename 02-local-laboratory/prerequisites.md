# Prerequisites - Local Laboratory

## Objetivo

Validar que el host local dispone de los recursos físicos,
las capacidades de virtualización y la configuración necesaria
para ejecutar el laboratorio on-premise basado en VirtualBox.

Esta etapa busca prevenir problemas de compatibilidad,
rendimiento y disponibilidad antes de aprovisionar las
máquinas virtuales.

---

## 1. Requisitos de hardware

### Recursos recomendados para el laboratorio

- CPU con soporte Intel VT-x o AMD-V.
- Soporte de Second Level Address Translation (SLAT).
- Virtualización habilitada en BIOS/UEFI.
- 4 procesadores lógicos.
- 16 GiB de memoria RAM.
- 80 GiB de espacio libre en disco.

Estos valores corresponden al dimensionamiento inicial
del laboratorio y no a los requisitos mínimos oficiales
de VirtualBox.

### Recursos del host actual

| Componente | Configuración |
|---|---|
| Equipo | ASUS X515EA |
| Procesador | Intel Core i3-1115G4 |
| Núcleos físicos | 2 |
| Procesadores lógicos | 4 |
| Memoria RAM instalada | 20 GiB |
| Almacenamiento | SSD NVMe de 1 TB |
| Sistema operativo | Windows 11 Pro |

El procesador constituye la principal limitación potencial
para ejecutar múltiples máquinas virtuales simultáneamente.

Será necesario controlar el consumo de recursos a medida
que el laboratorio evolucione.

---

## 2. Sistema operativo host

- Sistema operativo: Windows 11 Pro.
- Hypervisor: Oracle VirtualBox (Type 2).

Responsabilidades del host:

- Ejecutar las máquinas virtuales.
- Administrar la infraestructura del laboratorio.
- Proporcionar conectividad hacia Internet.
- Ejecutar herramientas de administración y automatización.

---

## 3. Validación de recursos físicos

### 3.1 Procesador

```powershell
Get-CimInstance -ClassName Win32_Processor |
    Select-Object Name,
        NumberOfCores,
        NumberOfLogicalProcessors,
        VirtualizationFirmwareEnabled,
        VMMonitorModeExtensions,
        SecondLevelAddressTranslationExtensions
```

Permite identificar:

- Modelo del procesador.
- Cantidad de núcleos físicos.
- Cantidad de procesadores lógicos.
- Capacidades de virtualización.

Los indicadores de virtualización deben interpretarse
considerando si existe un hipervisor activo.

### 3.2 Memoria RAM instalada

```powershell
Get-CimInstance -ClassName Win32_PhysicalMemory |
    Select-Object DeviceLocator,
        @{Name='CapacityGiB'; Expression={$_.Capacity / 1GB}}
```

Permite identificar los dispositivos de memoria física
y su capacidad instalada.

### 3.3 Memoria visible y disponible

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem |
    Select-Object `
        @{Name='TotalVisibleMemoryGiB'; Expression={
            [math]::Round($_.TotalVisibleMemorySize / 1MB, 2)
        }},
        @{Name='FreePhysicalMemoryGiB'; Expression={
            [math]::Round($_.FreePhysicalMemory / 1MB, 2)
        }}
```

Las propiedades TotalVisibleMemorySize y FreePhysicalMemory
se expresan originalmente en KiB.

Su división por 1MB en PowerShell permite obtener
el valor equivalente en GiB.

La memoria disponible debe comprobarse antes de iniciar
nuevas máquinas virtuales.

### 3.4 Almacenamiento

```powershell
Get-Volume |
    Select-Object DriveLetter,
        FileSystem,
        HealthStatus,
        @{Name='SizeGiB'; Expression={
            [math]::Round($_.Size / 1GB, 2)
        }},
        @{Name='SizeRemainingGiB'; Expression={
            [math]::Round($_.SizeRemaining / 1GB, 2)
        }}
```

Permite comprobar:

- Capacidad de los volúmenes.
- Espacio disponible.
- Sistema de archivos.
- Estado de salud del volumen.

Las máquinas virtuales del laboratorio se almacenan
en la unidad D:.

---

## 4. Virtualización en firmware (BIOS/UEFI)

El procesador debe soportar:

- Intel VT-x o AMD-V.
- Second Level Address Translation (SLAT).

La virtualización debe estar habilitada en el firmware.

### Verificación desde PowerShell

```powershell
systeminfo |
    Select-String "Hyper-V|Virtual|Hipervisor|Hypervisor|SLAT|Traducci" -Context 0,4
```

Resultado esperado para el diseño actual:

- Extensiones de modo de monitor de VM: Sí.
- Virtualización habilitada en firmware: Sí.
- Traducción de direcciones de segundo nivel: Sí.
- Prevención de ejecución de datos disponible: Sí.

### Consideración importante

Si Windows informa que se detectó un hipervisor,
puede omitir los indicadores individuales de virtualización.

Esto no significa necesariamente que las extensiones
de virtualización estén deshabilitadas o que el procesador
no las soporte.

---

## 5. Compatibilidad con Hyper-V

Para este laboratorio se seleccionó VirtualBox como
única plataforma de virtualización.

Con el objetivo de evitar los conflictos experimentados
anteriormente, se mantiene la siguiente configuración:

| Característica de Windows | Estado esperado |
|---|---|
| Microsoft-Hyper-V-All | Disabled |
| VirtualMachinePlatform | Disabled |
| HypervisorPlatform | Disabled |

### Verificación

Ejecutar PowerShell como administrador:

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

El estado de estas características debe complementarse
con la verificación mediante systeminfo.

Una característica deshabilitada no garantiza por sí sola
que no exista un hipervisor activo.

### Consideraciones de seguridad

Algunas funciones de seguridad de Windows utilizan
tecnologías de virtualización.

No deben deshabilitarse indiscriminadamente.

Cualquier modificación debe considerar:

- Impacto sobre la seguridad del host.
- Dependencias con WSL2 u otras plataformas.
- Necesidad de reiniciar el sistema.
- Posibilidad de revertir los cambios.

Para el análisis de incompatibilidades consultar:

[Conflictos entre Hyper-V y VirtualBox](../03-troubleshooting-and-operations/conflict-hyperv-virtualbox.md)

---

## 6. Validación de VirtualBox

### 6.1 Verificar instalación y versión

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

### 6.2 Consultar máquinas virtuales registradas

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list vms
```

### 6.3 Consultar máquinas virtuales en ejecución

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list runningvms
```

VBoxManage será la herramienta principal para administrar
la infraestructura virtual desde PowerShell.

---

## 7. Validación final

Antes de continuar con el aprovisionamiento:

- [ ] Recursos físicos suficientes.
- [ ] Virtualización habilitada en firmware.
- [ ] Soporte de SLAT disponible.
- [ ] Compatibilidad del hypervisor verificada.
- [ ] Espacio de almacenamiento suficiente.
- [ ] VirtualBox instalado y operativo.
- [ ] VBoxManage disponible.

La validación definitiva del hypervisor se completa
mediante el arranque exitoso de una máquina virtual.

---

## Referencias

- [Documentación de Oracle VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/)
- [Microsoft Learn - Win32_OperatingSystem](https://learn.microsoft.com/es-es/windows/win32/cimwin32prov/win32-operatingsystem)
- [Microsoft Learn - Virtualización y compatibilidad con Hyper-V](https://learn.microsoft.com/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v)
