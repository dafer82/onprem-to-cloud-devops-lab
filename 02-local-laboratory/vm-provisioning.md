# VM Provisioning - Local Laboratory

## Objetivo

Documentar el aprovisionamiento, dimensionamiento y
administración de las máquinas virtuales del laboratorio
local mediante VirtualBox, PowerShell y VBoxManage.

Esta etapa establece la infraestructura virtual necesaria
para la posterior instalación y configuración de los
sistemas operativos y sus servicios.

---

## 1. Alcance

Esta etapa comprende:

- Definición de roles.
- Convención de nombres.
- Dimensionamiento de recursos.
- Aprovisionamiento de máquinas virtuales.
- Configuración del almacenamiento virtual.
- Asignación de adaptadores de red.
- Administración del ciclo de vida de las VMs.
- Validación de la infraestructura virtual.

La configuración interna de los sistemas operativos
se documenta en sus respectivas secciones.

---

## 2. Plataforma de virtualización

| Componente | Configuración |
|---|---|
| Host OS | Windows 11 Pro |
| Hypervisor | Oracle VirtualBox |
| Tipo | Type 2 Hypervisor |
| Administración | PowerShell y VBoxManage |
| Almacenamiento de VMs | D:\LABS\VMS |

Se prioriza la administración mediante línea de comandos
para facilitar la automatización, reproducibilidad y
comprensión de las operaciones de infraestructura.

La interfaz gráfica permanece disponible cuando resulta
necesaria, especialmente durante la instalación inicial
de los sistemas operativos.

---

## 3. Convención de nombres

Se utiliza la siguiente estructura:

SRV-ROL-NN

Donde:

- SRV: identifica un servidor.
- ROL: identifica su función principal.
- NN: identifica la instancia mediante un número correlativo.

| Nombre | Significado |
|---|---|
| SRV-AD-01 | Servidor de Active Directory |
| SRV-LNX-01 | Servidor Linux |

Una nomenclatura consistente facilita:

- Identificación de recursos.
- Inventario de infraestructura.
- Administración remota.
- Monitoreo.
- Automatización.

---

## 4. Inventario de máquinas virtuales

| Característica | SRV-AD-01 | SRV-LNX-01 |
|---|---|---|
| Sistema operativo | Windows Server 2022 | Debian 13 Trixie |
| Rol | Identidad y DNS | Contenedores y automatización |
| CPU | 2 vCPU | 2 vCPU |
| RAM | 4 GiB | 2 GiB |
| Capacidad del disco | 80 GiB | 20 GiB |
| Formato de disco | VDI | VDI |
| Asignación de disco | Dinámica | Dinámica |
| Adaptador 1 | NAT | NAT |
| Adaptador 2 | Host-Only | Host-Only |
| IP interna | 192.168.56.10/24 | 192.168.56.20/24 |
| Estado | Planificado | Operativo |

Los recursos de SRV-AD-01 corresponden al
dimensionamiento previsto.

Los recursos de SRV-LNX-01 corresponden a la
configuración comprobada durante la reconstrucción
del laboratorio.

---

## 5. Dimensionamiento de recursos

### 5.1 Procesamiento

El host dispone de:

- Intel Core i3-1115G4.
- 2 núcleos físicos.
- 4 procesadores lógicos.

Cada servidor virtual dispone o dispondrá de 2 vCPU.

La asignación de vCPU no implica necesariamente la
reserva exclusiva de núcleos físicos del host.

Será necesario observar el consumo de CPU cuando
ambos servidores se ejecuten simultáneamente.

### 5.2 Memoria RAM

| Recurso | Memoria |
|---|---:|
| RAM instalada en el host | 20 GiB |
| SRV-AD-01 | 4 GiB |
| SRV-LNX-01 | 2 GiB |
| Total asignado a ambas VMs | 6 GiB |

La asignación deberá revisarse antes de incorporar
servicios adicionales, contenedores o plataformas
de monitoreo.

### 5.3 Almacenamiento

Se utilizan discos virtuales VDI de asignación dinámica.

La capacidad virtual representa el espacio máximo
presentado al sistema operativo invitado.

El tamaño físico representa el espacio ocupado
por el archivo del disco virtual en el host.

Un disco dinámico crece a medida que se almacenan
datos, hasta alcanzar su capacidad configurada.

Por lo tanto, asignación dinámica no significa
capacidad ilimitada.

---

## 6. SRV-AD-01 - Windows Server

### Rol previsto

- Active Directory Domain Services.
- DNS interno del laboratorio.
- Administración centralizada de identidades.
- Gestión de usuarios y grupos.
- Base para futuras prácticas de identidad híbrida.

### Configuración planificada

- Nombre: SRV-AD-01.
- Sistema operativo: Windows Server 2022.
- CPU: 2 vCPU.
- RAM: 4096 MiB.
- Disco: VDI dinámico de 80 GiB.
- NIC 1: NAT.
- NIC 2: Host-Only.
- Dirección interna: 192.168.56.10/24.

### Estado actual

Pendiente de aprovisionamiento e instalación.

La secuencia definitiva de creación mediante
VBoxManage se incorporará después de ejecutar
y validar el procedimiento.

La instalación de Active Directory y DNS pertenece
a una etapa posterior.

---

## 7. SRV-LNX-01 - Debian Linux

### Rol

Servidor Linux destinado a:

- Administración y automatización.
- Ejecución futura de contenedores.
- Despliegue de servicios.
- Prácticas de Infrastructure as Code.
- Integración futura con Active Directory.
- Prácticas de monitoreo y observabilidad.

### Configuración implementada

- Nombre: SRV-LNX-01.
- Hostname: srv-lnx-01.
- Sistema operativo: Debian 13 Trixie.
- CPU: 2 vCPU.
- RAM: 2048 MiB.
- Disco: VDI dinámico de 20 GiB.
- Firmware: BIOS.
- NIC 1: NAT.
- NIC 2: Host-Only.

Archivo de configuración:

D:\LABS\VMS\SRV-LNX-01\SRV-LNX-01.vbox

### Estado actual

Máquina virtual operativa.

Se verificó:

- Arranque correcto.
- Conectividad mediante NAT.
- Conectividad mediante Host-Only.
- Administración remota mediante SSH.
- Persistencia de la configuración de red.

La integración con Active Directory y la instalación
de Docker permanecen pendientes.

---

## 8. Administración mediante VBoxManage

### 8.1 Definir la herramienta de administración

Desde PowerShell:

```powershell
$VBoxManage = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
```

Verificar la versión instalada:

```powershell
& $VBoxManage --version
```

La variable permanece disponible durante la sesión
actual de PowerShell.

### 8.2 Consultar máquinas virtuales registradas

```powershell
& $VBoxManage list vms
```

Permite identificar el nombre y UUID de las máquinas
virtuales registradas en VirtualBox.

### 8.3 Consultar configuración de una VM

```powershell
& $VBoxManage showvminfo "SRV-LNX-01"
```

Permite consultar:

- Nombre y UUID.
- Sistema operativo configurado.
- Recursos asignados.
- Firmware.
- Estado de ejecución.
- Controladores de almacenamiento.
- Adaptadores de red.
- Reglas de reenvío de puertos.

### 8.4 Consultar discos virtuales

```powershell
& $VBoxManage list hdds
```

Permite identificar los discos virtuales registrados.

Para consultar un disco específico, utilizar su UUID
o la ruta completa obtenida del inventario.

```powershell
& $VBoxManage showmediuminfo disk "<UUID-del-disco>"
```

Sustituir el marcador por el UUID real del disco.

Los campos Capacity y Size on disk permiten
diferenciar la capacidad virtual del espacio físico
ocupado en el host.

---

## 9. Configuración de adaptadores de red

### Adaptador 1 - NAT

Responsabilidades:

- Acceso a Internet.
- Descarga de paquetes.
- Actualizaciones del sistema operativo.

En SRV-LNX-01 corresponde a la interfaz enp0s3.

### Adaptador 2 - Host-Only

Responsabilidades:

- Comunicación interna.
- Administración desde el host.
- Acceso futuro a servicios de Active Directory.
- Comunicación entre servidores del laboratorio.

En SRV-LNX-01 corresponde a la interfaz enp0s8.

### Configuración mediante VBoxManage

Consultar los adaptadores Host-Only disponibles:

```powershell
& $VBoxManage list hostonlyifs
```

Con la máquina virtual apagada, se puede asignar
el segundo adaptador:

```powershell
& $VBoxManage modifyvm "SRV-LNX-01" `
    --nic2=hostonly `
    --host-only-adapter2="VirtualBox Host-Only Ethernet Adapter" `
    --cable-connected2=on
```

Este procedimiento ya fue realizado en SRV-LNX-01.

No es necesario repetirlo mientras la configuración
existente sea correcta.

La asignación del adaptador virtual no configura
automáticamente la dirección IP estática dentro
del sistema operativo invitado.

Consultar:

- [Network setup](network-setup.md)
- [Linux networking](linux-server/networking.md)

---

## 10. Ciclo de vida de las máquinas virtuales

### 10.1 Arranque en modo headless

```powershell
& $VBoxManage startvm "SRV-LNX-01" --type headless
```

Permite iniciar la máquina virtual sin abrir
una ventana gráfica de VirtualBox.

El hipervisor continúa ejecutándose en el host.

### 10.2 Verificar máquinas virtuales en ejecución

```powershell
& $VBoxManage list runningvms
```

### 10.3 Consultar el estado de una VM

```powershell
& $VBoxManage showvminfo "SRV-LNX-01" |
    Select-String "^State:"
```

### 10.4 Apagado controlado

Desde una sesión de administración del servidor Debian:

```bash
sudo shutdown -h now
```

El apagado debe efectuarse de forma ordenada para
permitir que el sistema operativo cierre sus servicios
y operaciones pendientes.

Posteriormente, verificar desde el host:

```powershell
& $VBoxManage list runningvms

& $VBoxManage showvminfo "SRV-LNX-01" |
    Select-String "^State:"
```

Resultado esperado:

State: powered off

No utilizar el apagado forzado como procedimiento
habitual de administración.

### 10.5 Cierre de una sesión SSH

```bash
exit
```

Cerrar una sesión SSH no implica apagar
la máquina virtual.

---

## 11. Validación del aprovisionamiento

### SRV-LNX-01

- [x] Máquina virtual registrada.
- [x] Nombre normalizado.
- [x] Recursos de CPU y RAM comprobados.
- [x] Capacidad y asignación del disco comprobadas.
- [x] Adaptador NAT configurado.
- [x] Adaptador Host-Only configurado.
- [x] Arranque headless validado.
- [x] Apagado controlado validado.
- [x] Administración remota mediante SSH validada.

### SRV-AD-01

- [x] Rol definido.
- [x] Nombre definido.
- [x] Dimensionamiento inicial definido.
- [ ] Máquina virtual creada.
- [ ] Disco virtual creado.
- [ ] Adaptadores configurados.
- [ ] Sistema operativo instalado.
- [ ] Arranque validado.
- [ ] Administración remota validada.

---

## 12. Estado de la etapa

El servidor Debian constituye el primer nodo operativo
del laboratorio reconstruido.

El aprovisionamiento de Windows Server permanece pendiente.

La etapa se completará cuando ambos servidores estén
operativos y sus recursos, adaptadores de red y mecanismos
de administración hayan sido validados.

---

## Documentación relacionada

- [Prerrequisitos](prerequisites.md)
- [Configuración de red](network-setup.md)
- [Arquitectura de virtualización](../01-architecture/diagrams/virtualization-overview.md)
- [Topología de red](../01-architecture/diagrams/network-topology.md)

## Referencias

- [Oracle VirtualBox - Documentation](https://docs.oracle.com/en/virtualization/virtualbox/)
