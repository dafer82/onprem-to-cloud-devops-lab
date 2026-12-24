# Virtualization Overview

## Objetivo

Representar las capas de virtualización,
los recursos físicos y virtuales y la
distribución de responsabilidades
del laboratorio Genesis.

---

## 1. Arquitectura de virtualización

```mermaid
flowchart TB
    HW["Hardware fisico<br/>Intel Core i3-1115G4<br/>2 cores / 4 threads<br/>20 GiB RAM<br/>SSD NVMe 1 TB"]

    OS["Windows 11 Pro<br/>Host Operating System"]

    VB["Oracle VirtualBox<br/>Type 2 Hypervisor"]

    AD["SRV-AD-01<br/>Windows Server 2022<br/>2 vCPU - 4 GiB RAM<br/>80 GiB VDI<br/>Planificado"]

    LNX["SRV-LNX-01<br/>Debian 13 Trixie<br/>2 vCPU - 2 GiB RAM<br/>20 GiB VDI<br/>Operativo"]

    HW --> OS
    OS --> VB
    VB --> LNX
    VB -.- AD

    classDef planned fill:#fef3c7,stroke:#d97706,stroke-dasharray:5 5,color:#78350f
    class AD planned
```

### Convenciones

- Líneas continuas: infraestructura implementada.
- Líneas discontinuas: infraestructura planificada.

---

## 2. Host físico

| Componente | Configuración |
|---|---|
| Equipo | ASUS X515EA |
| Procesador | Intel Core i3-1115G4 |
| Núcleos físicos | 2 |
| Procesadores lógicos | 4 |
| RAM instalada | 20 GiB |
| Almacenamiento | SSD NVMe de 1 TB |
| Sistema operativo | Windows 11 Pro |

### Responsabilidades

- Ejecutar el hypervisor.
- Proporcionar recursos físicos.
- Administrar las máquinas virtuales.
- Proporcionar conectividad hacia Internet.

---

## 3. Hypervisor

| Parámetro | Configuración |
|---|---|
| Plataforma | Oracle VirtualBox |
| Tipo | Type 2 |
| Administración | PowerShell y VBoxManage |
| Ubicación de VMs | D:\LABS\VMS |

VirtualBox permite ejecutar sistemas operativos
invitados sobre el sistema operativo host.

Se utilizan dos modalidades de red:

- NAT individual para acceso externo.
- Host-Only para comunicación interna.

Consultar:

[Network Topology](network-topology.md)

---

## 4. Máquinas virtuales

| Característica | SRV-AD-01 | SRV-LNX-01 |
|---|---|---|
| Sistema operativo | Windows Server 2022 | Debian 13 Trixie |
| Rol | Identidad y DNS | Servicios y automatización |
| CPU | 2 vCPU | 2 vCPU |
| RAM | 4 GiB | 2 GiB |
| Disco virtual | 80 GiB | 20 GiB |
| Formato | VDI | VDI |
| Asignación | Dinámica | Dinámica |
| NIC 1 | NAT | NAT |
| NIC 2 | Host-Only | Host-Only |
| Estado | Planificado | Operativo |

Los recursos de Windows Server corresponden
al dimensionamiento previsto.

Los recursos de Debian corresponden
a la configuración implementada y validada.

---

## 5. Distribución de recursos

### 5.1 Procesamiento

| Recurso | Cantidad |
|---|---|
| Núcleos físicos del host | 2 |
| Procesadores lógicos del host | 4 |
| vCPU de Debian | 2 |
| vCPU de Windows Server | 2 |
| Total previsto de vCPU | 4 |

La asignación de vCPU no implica
la reserva exclusiva de procesadores
físicos o lógicos.

El hypervisor y el sistema operativo
host comparten los recursos disponibles.

### 5.2 Memoria RAM

| Recurso | Capacidad |
|---|---|
| RAM instalada | 20 GiB |
| RAM asignada a Debian | 2 GiB |
| RAM planificada para Windows Server | 4 GiB |
| Total previsto para VMs | 6 GiB |
| RAM restante teórica | 14 GiB |

La memoria restante teórica no
representa memoria libre real.

Deben considerarse los recursos
consumidos por Windows, VirtualBox,
el hardware y las aplicaciones
del host.

### 5.3 Almacenamiento

| Máquina virtual | Capacidad virtual |
|---|---|
| SRV-LNX-01 | 20 GiB |
| SRV-AD-01 | 80 GiB |
| Total previsto | 100 GiB |

Los discos VDI utilizan asignación
dinámica.

La capacidad virtual configurada
no equivale necesariamente al espacio
ocupado físicamente en el host.

El crecimiento de estos archivos,
las imágenes ISO y los snapshots
debe considerarse al evaluar
el almacenamiento disponible.

---

## 6. Administración

Se prioriza el uso de PowerShell
y VBoxManage para:

- Consultar el inventario.
- Inspeccionar configuraciones.
- Administrar recursos virtuales.
- Iniciar máquinas virtuales.
- Verificar estados operativos.

La administración interna de cada
servidor se realiza mediante sus
herramientas correspondientes.

Consultar:

[VM Provisioning](../../02-local-laboratory/vm-provisioning.md)

---

## 7. Limitaciones y escalabilidad

El laboratorio utiliza un único
equipo físico.

Por lo tanto:

- Los recursos son compartidos.
- No existe alta disponibilidad física.
- El host constituye un punto único de fallo.
- La cantidad de VMs simultáneas es limitada.
- La CPU constituye una posible restricción
  de rendimiento.

La incorporación de nuevos servicios
debe realizarse progresivamente.

Antes de ampliar el entorno se deberá
evaluar:

- Utilización de CPU.
- Memoria disponible.
- Consumo de almacenamiento.
- Rendimiento de las máquinas virtuales.
- Necesidades operativas.

La capacidad de crecimiento se validará
mediante monitoreo y observación del
comportamiento real de la infraestructura.

---

## 8. Evolución futura

Esta arquitectura permitirá incorporar,
según los recursos disponibles:

- Nuevas máquinas virtuales.
- Servicios de identidad.
- Aplicaciones y contenedores.
- Monitoreo y observabilidad.
- Automatización.
- Integración con servicios de Azure.

La arquitectura evolucionará sin
perder simplicidad operativa ni
capacidad de reproducción.

---

## Documentación relacionada

- [Architecture Overview](../README.md)
- [Network Topology](network-topology.md)
- [Prerequisites](../../02-local-laboratory/prerequisites.md)
- [VM Provisioning](../../02-local-laboratory/vm-provisioning.md)
