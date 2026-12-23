# Local Laboratory Setup (On-Premise)

## Objetivo

Construir una infraestructura on-premise
funcional, reproducible y controlada,
siguiendo el diseño definido en
[Architecture](../01-architecture/README.md).

Esta infraestructura constituye la base
para la administración de sistemas,
automatización, seguridad, prácticas
DevOps e integración híbrida con Azure.

---

## 1. Alcance

Esta sección comprende:

- Validación del host de virtualización.
- Aprovisionamiento de máquinas virtuales.
- Configuración de redes.
- Instalación de sistemas operativos.
- Administración remota.
- Servicios de identidad y DNS.
- Sincronización horaria.
- Hardening de servidores.

La implementación de contenedores,
pipelines, Infrastructure as Code e
integración cloud se desarrolla en
las etapas posteriores del proyecto.

---

## 2. Componentes del laboratorio

| Componente | Configuración | Estado |
|---|---|---|
| Host | Windows 11 Pro | Operativo |
| Hypervisor | Oracle VirtualBox | Operativo |
| Red externa | NAT individual | Validada en Debian |
| Red interna | Host-Only 192.168.56.0/24 | Operativa |
| SRV-LNX-01 | Debian 13 Trixie | Operativo |
| SRV-AD-01 | Windows Server 2022 | Planificado |

Consultar:

- [Network Topology](../01-architecture/diagrams/network-topology.md)
- [Virtualization Overview](../01-architecture/diagrams/virtualization-overview.md)

---

## 3. Estructura de la documentación

### 3.1 Infraestructura base

| Documento | Propósito | Estado |
|---|---|---|
| [Prerequisites](prerequisites.md) | Validación del host | Actualizado |
| [Network Setup](network-setup.md) | Configuración de redes virtuales | Actualizado |
| [VM Provisioning](vm-provisioning.md) | Aprovisionamiento y administración de VMs | Actualizado |

### 3.2 Linux Server

| Documento | Propósito | Estado |
|---|---|---|
| [Install Debian](linux-server/install-debian.md) | Instalación del sistema operativo | Histórico |
| [Initial Configuration](linux-server/initial-configuration.md) | Configuración inicial y administración | Actualizado |
| [Networking](linux-server/networking.md) | Direccionamiento, rutas y conectividad | Actualizado |
| [Time and DNS](linux-server/time-dns.md) | Sincronización horaria y DNS | Pendiente de revisión |
| [Hardening](linux-server/hardening.md) | Seguridad del servidor | Pendiente de revisión |
| [Domain Join](linux-server/domain-join.md) | Integración con Active Directory | Pendiente de revisión |

### 3.3 Windows Server

| Documento | Propósito | Estado |
|---|---|---|
| [Install Windows Server](windows-server/install-windows-server.md) | Instalación del sistema operativo | Pendiente de revisión |
| [Network Configuration](windows-server/network-configuration.md) | Configuración de red | Pendiente de revisión |
| [Active Directory](windows-server/active-directory.md) | Servicios de identidad | Pendiente de revisión |
| [Domain Controller](windows-server/domain-controller.md) | Implementación del controlador de dominio | Pendiente de revisión |

Los documentos históricos y pendientes
de revisión se conservan como referencia.

Su contenido deberá contrastarse con
la infraestructura actual durante
la implementación correspondiente.

---

## 4. Flujo de implementación

### Infraestructura base

- [x] Validar prerrequisitos del host.
- [x] Validar VirtualBox y VBoxManage.
- [x] Configurar red Host-Only.
- [x] Comprobar conectividad NAT.

### SRV-LNX-01

- [x] Disponer de una VM operativa.
- [x] Validar configuración inicial.
- [x] Configurar direccionamiento persistente.
- [x] Validar conectividad interna y externa.
- [x] Validar resolución DNS externa.
- [x] Validar administración mediante SSH.
- [ ] Completar configuración de seguridad.
- [ ] Integrar con Active Directory.

### SRV-AD-01

- [ ] Aprovisionar máquina virtual.
- [ ] Instalar Windows Server.
- [ ] Configurar interfaces de red.
- [ ] Validar administración remota.
- [ ] Implementar Active Directory Domain Services.
- [ ] Configurar DNS interno.
- [ ] Validar servicios de identidad.

---

## 5. Troubleshooting and Operations

Los incidentes y sus soluciones se
documentan de forma independiente
en la sección de operaciones.

| Incidente | Documento |
|---|---|
| INC-GEN-001 | [Hyper-V y VirtualBox](../03-troubleshooting-and-operations/conflict-hyperv-virtualbox.md) |
| INC-GEN-002 | [Conectividad ICMP](../03-troubleshooting-and-operations/linux-server-networking.md) |
| INC-GEN-003 | [Identidad del servidor SSH](../03-troubleshooting-and-operations/ssh-linux-server.md) |
| INC-GEN-004 | [Timeout de autenticación SSH](../03-troubleshooting-and-operations/ssh-linux-server.md) |

---

## 6. Resultado esperado

Al completar esta etapa, el laboratorio
dispondrá de:

- Dos máquinas virtuales operativas.
- Red interna persistente.
- Conectividad externa mediante NAT.
- Administración remota validada.
- Servicios de identidad y DNS funcionales.
- Configuración inicial de seguridad.
- Documentación reproducible.

Esta infraestructura servirá como
base para las siguientes etapas:

- [DevOps Practices](../04-devops-practices/)
- [Azure Hybrid](../05-azure-hybrid/README.md)

---

## 7. Estado actual

La infraestructura de virtualización,
la red interna y el servidor Debian
se encuentran operativos.

El próximo objetivo es aprovisionar
SRV-AD-01 e implementar progresivamente
los servicios de identidad y DNS.

Cada servicio se implementará,
validará y documentará conforme
avance el laboratorio.
