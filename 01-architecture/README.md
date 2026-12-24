# Arquitectura del Laboratorio DevOps Híbrido

## 1. Visión general

Proyecto Genesis simula una infraestructura
corporativa on-premise de pequeña escala,
diseñada con proyección hacia un entorno
híbrido con Microsoft Azure.

La arquitectura prioriza:

- Separación de responsabilidades.
- Simplicidad operativa.
- Reproducibilidad.
- Seguridad.
- Automatización.
- Evolución incremental.

El laboratorio constituye un entorno de
aprendizaje controlado y no una
infraestructura destinada a producción.

---

## 2. Objetivos arquitectónicos

- Separar responsabilidades entre servicios.
- Construir una infraestructura reproducible.
- Aplicar prácticas de administración de sistemas.
- Comprender el funcionamiento de las redes.
- Implementar controles de seguridad.
- Incorporar automatización e Infrastructure as Code.
- Desarrollar capacidades de monitoreo y observabilidad.
- Preparar la integración con Microsoft Azure.
- Documentar decisiones, incidentes y soluciones.

---

## 3. Componentes de infraestructura

### 3.1 Host físico

| Componente | Configuración |
|---|---|
| Equipo | ASUS X515EA |
| Procesador | Intel Core i3-1115G4 |
| Núcleos físicos | 2 |
| Procesadores lógicos | 4 |
| RAM | 20 GiB |
| Almacenamiento | SSD NVMe de 1 TB |
| Sistema operativo | Windows 11 Pro |
| Hypervisor | Oracle VirtualBox |
| Administración | PowerShell y VBoxManage |

El host cumple las siguientes responsabilidades:

- Ejecución de máquinas virtuales.
- Administración de infraestructura.
- Conectividad hacia Internet.
- Control de versiones y documentación.
- Ejecución de herramientas de automatización.

El dimensionamiento deberá revisarse conforme
aumenten los servicios del laboratorio.

### 3.2 Máquinas virtuales

| Característica | SRV-AD-01 | SRV-LNX-01 |
|---|---|---|
| Sistema operativo | Windows Server 2022 | Debian 13 Trixie |
| Rol principal | Identidad y DNS | Servicios y automatización |
| CPU | 2 vCPU | 2 vCPU |
| RAM | 4 GiB | 2 GiB |
| Disco virtual | 80 GiB | 20 GiB |
| Estado | Planificado | Operativo |

Los recursos de SRV-AD-01 corresponden
al dimensionamiento previsto.

Los recursos de SRV-LNX-01 corresponden
a la configuración implementada.

Consultar:

[VM Provisioning](../02-local-laboratory/vm-provisioning.md)

---

## 4. Arquitectura de red

### 4.1 Red NAT

Cada máquina virtual dispone o dispondrá
de un adaptador NAT individual.

Responsabilidades:

- Acceso a Internet.
- Descarga de paquetes.
- Actualizaciones del sistema operativo.

Este diseño utiliza NAT individual y
no el modo NAT Network de VirtualBox.

### 4.2 Red Host-Only

La red Host-Only constituye el segmento
interno del laboratorio.

| Parámetro | Valor |
|---|---|
| Segmento | 192.168.56.0/24 |
| Máscara | 255.255.255.0 |
| Broadcast | 192.168.56.255 |
| DHCP | Deshabilitado |
| Adaptador del host | VirtualBox Host-Only Ethernet Adapter |
| Alias en Windows | Ethernet 2 |

### 4.3 Direccionamiento interno

| Dispositivo | Dirección IPv4 | Estado |
|---|---|---|
| Host Windows | 192.168.56.1/24 | Implementado |
| SRV-AD-01 | 192.168.56.10/24 | Planificado |
| SRV-LNX-01 | 192.168.56.20/24 | Implementado |

La interfaz Host-Only no requiere un
gateway predeterminado.

El acceso externo se realiza mediante
el adaptador NAT.

La dirección 192.168.56.1 identifica
al host dentro de la red interna y
no constituye un gateway del laboratorio.

### 4.4 Justificación del diseño

La separación de adaptadores permite:

- Mantener una red de administración interna.
- Reducir la exposición directa de servicios
  hacia la red física.
- Conservar acceso a Internet.
- Utilizar direccionamiento predecible.
- Facilitar el diagnóstico de conectividad.

Se evita el modo Bridged Adapter en
el diseño actual.

Host-Only no sustituye las políticas
de firewall ni otros controles de seguridad.

Consultar:

- [Network Topology](diagrams/network-topology.md)
- [Network Setup](../02-local-laboratory/network-setup.md)

---

## 5. Separación de responsabilidades

### 5.1 SRV-AD-01

Servicios previstos:

- Active Directory Domain Services.
- DNS interno.
- Administración centralizada de identidades.
- Gestión de usuarios y grupos.
- Políticas de dominio.

Constituirá la base de identidad
del entorno on-premise.

### 5.2 SRV-LNX-01

Responsabilidades actuales:

- Administración remota mediante SSH.
- Base operativa Linux.
- Diagnóstico y prácticas de networking.

Responsabilidades futuras:

- Contenedores.
- Automatización.
- Infrastructure as Code.
- Despliegue de aplicaciones.
- Monitoreo y observabilidad.
- Integración con Active Directory.

Esta separación facilita el mantenimiento,
la identificación de responsabilidades
y el troubleshooting.

---

## 6. Arquitectura de administración

### 6.1 Administración del hypervisor

Se utiliza PowerShell con VBoxManage para:

- Consultar máquinas virtuales.
- Inspeccionar recursos.
- Configurar adaptadores.
- Administrar el almacenamiento virtual.
- Iniciar máquinas virtuales en modo headless.
- Verificar su estado operativo.

### 6.2 Administración de Debian

El acceso principal se realiza mediante:

```powershell
ssh denis@192.168.56.20
```

La administración utiliza directamente
la red Host-Only.

Se conserva temporalmente el reenvío NAT:

```text
127.0.0.1:2222 -> 10.0.2.15:22
```

Este acceso constituye una alternativa
para tareas de diagnóstico y recuperación.

### 6.3 Administración de Windows Server

Se prevé utilizar:

- PowerShell.
- PowerShell Remoting.
- RSAT.
- Herramientas nativas de administración.

Como decisión de diseño del laboratorio,
no se habilitará OpenSSH en el controlador
de dominio durante esta etapa.

Los mecanismos definitivos de administración
se validarán después de instalar Windows Server.

---

## 7. Plataforma de virtualización

Se utiliza Oracle VirtualBox como plataforma
de virtualización del laboratorio.

### Justificación

- Compatibilidad con el entorno disponible.
- Facilidad de aprovisionamiento.
- Administración mediante línea de comandos.
- Posibilidad de reproducir escenarios
  con recursos limitados.

### Limitaciones

- Dependencia del sistema operativo host.
- Recursos físicos compartidos.
- Capacidad limitada para ejecutar
  múltiples servicios simultáneamente.
- Ausencia de alta disponibilidad
  de infraestructura física.

No se pretende reproducir todas las
capacidades de una plataforma empresarial.

Consultar:

- [Virtualization Overview](diagrams/virtualization-overview.md)
- [Prerequisites](../02-local-laboratory/prerequisites.md)

---

## 8. Seguridad

La seguridad se incorpora progresivamente
como requisito transversal.

### Principios

- Mínimo privilegio.
- Cambios controlados.
- Separación de responsabilidades.
- Restricción de accesos.
- Verificación de identidad.
- Validación posterior a cada intervención.

### Controles implementados

- Separación de interfaces NAT y Host-Only.
- Firewall del host habilitado.
- Regla ICMP específica para el laboratorio.
- Verificación de las claves de host SSH.
- Reenvío SSH NAT limitado a localhost.

### Controles futuros

- Autenticación SSH mediante claves.
- Hardening de Linux y Windows Server.
- Administración centralizada de identidades.
- Auditoría de eventos.
- Evaluación de reglas de firewall.
- Gestión segura de credenciales.

---

## 9. Monitoreo y observabilidad

La arquitectura evolucionará hacia una
administración basada en evidencias.

Se prevé incorporar:

- Monitoreo de disponibilidad.
- Métricas de CPU, memoria y almacenamiento.
- Estado de servicios.
- Métricas de red.
- Centralización de registros.
- Visualización mediante dashboards.
- Alertas operativas.

La selección de herramientas se realizará
considerando los recursos disponibles
y las necesidades del laboratorio.

---

## 10. Preparación para Azure

La arquitectura está diseñada para evolucionar
progresivamente hacia un entorno híbrido.

Se prevé trabajar con:

- Identidad híbrida.
- Microsoft Entra ID.
- Redes virtuales de Azure.
- Conectividad entre entornos.
- Infraestructura como Código.
- Automatización de despliegues.
- Seguridad y monitoreo cloud.

La red Host-Only permite practicar conceptos
de direccionamiento y separación de redes.

No constituye un equivalente técnico
directo de Azure Virtual Network.

La integración híbrida todavía no
se encuentra implementada.

---

## 11. Estado de implementación

| Componente | Estado |
|---|---|
| Host de virtualización | Operativo |
| VirtualBox y VBoxManage | Validados |
| Red Host-Only | Operativa |
| SRV-LNX-01 | Operativo |
| Networking de Debian | Validado |
| SSH directo | Validado |
| SRV-AD-01 | Pendiente |
| Active Directory y DNS interno | Pendiente |
| Integración de Debian con AD | Pendiente |
| Hardening | Pendiente |
| Contenedores | Pendiente |
| Monitoreo centralizado | Pendiente |
| Automatización de infraestructura | Pendiente |
| Integración con Azure | Pendiente |

---

## 12. Evolución arquitectónica

La infraestructura evolucionará
de manera incremental:

1. Consolidación del entorno on-premise.
2. Servicios de identidad y DNS.
3. Seguridad y hardening.
4. Administración y automatización.
5. Contenedores y despliegue de servicios.
6. Monitoreo y observabilidad.
7. Infrastructure as Code y CI/CD.
8. Integración híbrida con Azure.

Cada etapa deberá ser implementada,
validada y documentada antes de
considerarse completada.

---

## 13. Documentación relacionada

- [Visión del laboratorio](../00-introduction/lab-vision.md)
- [Network Topology](diagrams/network-topology.md)
- [Virtualization Overview](diagrams/virtualization-overview.md)
- [Mermaid Known Issues](diagrams/mermaid-known-issues.md)
- [Local Laboratory](../02-local-laboratory/README.md)
- [Linux Networking](../02-local-laboratory/linux-server/networking.md)
- [Troubleshooting de red](../03-troubleshooting-and-operations/linux-server-networking.md)
- [Troubleshooting SSH](../03-troubleshooting-and-operations/ssh-linux-server.md)
- [Azure Hybrid](../05-azure-hybrid/README.md)
