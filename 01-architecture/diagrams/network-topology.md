# Network Topology - NAT + Host-Only

## Objetivo

Representar la arquitectura de red del
laboratorio Genesis, diferenciando
la infraestructura implementada de
la planificada.

---

## 1. Topología de red

```mermaid
flowchart TB
    Internet((Internet))
    Router["Router fisico<br/>192.168.100.1"]
    Uplink["Interfaz fisica del host"]

    Internet --- Router
    Router --- Uplink

    subgraph VB["VirtualBox - Windows 11 Pro"]
        NATL["NAT individual<br/>Gateway 10.0.2.2"]
        NATA["NAT individual<br/>Planificado"]

        LNX["SRV-LNX-01<br/>Debian 13"]
        AD["SRV-AD-01<br/>Windows Server 2022<br/>Planificado"]

        HO["LAB-NET - Host-Only<br/>192.168.56.0/24<br/>DHCP deshabilitado"]
        Host["Ethernet 2<br/>192.168.56.1/24"]

        NATL ---|"enp0s3 - DHCP"| LNX
        NATA -.- AD

        LNX ---|"enp0s8 - 192.168.56.20/24"| HO
        AD -.-|"192.168.56.10/24"| HO
        Host --- HO
    end

    Uplink --- NATL
    Uplink -.- NATA

    classDef planned fill:#fef3c7,stroke:#d97706,stroke-dasharray:5 5,color:#78350f
    class AD,NATA planned
```

### Convenciones

- Líneas continuas: conexiones implementadas.
- Líneas discontinuas: conexiones planificadas.

---

## 2. Red interna - Host-Only

| Parámetro | Valor |
|---|---|
| Nombre lógico | LAB-NET |
| Adaptador | VirtualBox Host-Only Ethernet Adapter |
| Alias en Windows | Ethernet 2 |
| Dirección de red | 192.168.56.0/24 |
| Máscara | 255.255.255.0 |
| Broadcast | 192.168.56.255 |
| DHCP | Deshabilitado |
| Gateway | No configurado |

### Direccionamiento

| Dispositivo | Dirección IPv4 | Estado |
|---|---|---|
| Host Windows | 192.168.56.1/24 | Implementado |
| SRV-AD-01 | 192.168.56.10/24 | Planificado |
| SRV-LNX-01 | 192.168.56.20/24 | Implementado |

La dirección 192.168.56.1 corresponde
al adaptador Host-Only del host.

No constituye el gateway predeterminado
de las máquinas virtuales.

---

## 3. Adaptadores de red

### SRV-LNX-01

| Adaptador | Interfaz | Modo | Dirección |
|---|---|---|---|
| NIC 1 | enp0s3 | NAT | 10.0.2.15/24 - DHCP |
| NIC 2 | enp0s8 | Host-Only | 192.168.56.20/24 |

Gateway predeterminado:

`10.0.2.2`

La dirección de la interfaz NAT corresponde
a la concesión DHCP observada durante
la validación.

### SRV-AD-01

Configuración planificada:

- NIC 1: NAT individual.
- NIC 2: Host-Only.
- Dirección interna: 192.168.56.10/24.
- Rol: Active Directory Domain Services y DNS.

---

## 4. Flujos de comunicación

| Origen | Destino | Medio | Estado |
|---|---|---|---|
| Host Windows | Debian | Host-Only | Validado |
| Debian | Host Windows | Host-Only | Validado |
| Debian | Internet | NAT | Validado |
| Windows Server | Debian | Host-Only | Planificado |
| Windows Server | Internet | NAT | Planificado |

La comunicación entre máquinas virtuales
se realizará mediante Host-Only.

Cada máquina virtual utilizará su propio
adaptador NAT para acceder a Internet.

---

## 5. Administración remota

### Acceso principal

```powershell
ssh denis@192.168.56.20
```

La conexión utiliza directamente
la red Host-Only.

### Acceso alternativo

```powershell
ssh -p 2222 denis@127.0.0.1
```

Reenvío de puertos:

```text
127.0.0.1:2222 -> 10.0.2.15:22
```

El acceso NAT alternativo permanece
limitado a localhost.

---

## 6. Resolución DNS

### Configuración actual

Debian utiliza servidores DNS recibidos
mediante su configuración dinámica.

Durante las pruebas se observaron:

- DNS IPv4: 192.168.100.1.
- DNS IPv6: fd17:625c:f037:2::3.

La resolución externa fue validada.

### Configuración futura

SRV-AD-01 proporcionará la resolución
DNS interna del dominio.

Dirección prevista:

`192.168.56.10`

Los equipos integrados al dominio
utilizarán el DNS de Active Directory
según el diseño de identidad.

Esta configuración permanece pendiente.

---

## 7. Seguridad y aislamiento

- Se utilizan adaptadores NAT y Host-Only.
- No se utiliza Bridged Adapter.
- El firewall del host permanece habilitado.
- Las reglas de acceso se limitan al
  tráfico requerido.
- La administración SSH directa fue validada.

La red Host-Only proporciona separación
respecto de la red física, pero no
sustituye los mecanismos de firewall
ni los controles de acceso.

---

## 8. Evolución futura

La topología podrá ampliarse para incorporar:

- Nuevas máquinas virtuales.
- Servicios internos.
- Plataformas de monitoreo.
- Segmentación adicional.
- Conectividad híbrida con Azure.

La integración mediante VPN y el
direccionamiento cloud deberán definirse
durante el diseño de la etapa híbrida.

---

## Documentación relacionada

- [Architecture Overview](../README.md)
- [Virtualization Overview](virtualization-overview.md)
- [Network Setup](../../02-local-laboratory/network-setup.md)
- [Linux Networking](../../02-local-laboratory/linux-server/networking.md)
- [Networking Troubleshooting](../../03-troubleshooting-and-operations/linux-server-networking.md)
