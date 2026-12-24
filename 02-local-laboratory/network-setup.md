# Network Setup - VirtualBox (NAT + Host-Only)

## Objetivo

Implementar y validar la red base del laboratorio on-premise
mediante VirtualBox, manteniendo una separación lógica entre
la conectividad interna y el acceso a Internet.

El diseño permite:

- Acceder a Internet para actualizaciones y descargas.
- Establecer comunicación entre el host y las máquinas virtuales.
- Administrar los servidores mediante la red interna.
- Reducir la exposición directa de servicios a la red física.
- Preparar la infraestructura para futuras integraciones híbridas.

---

## 1. Diseño de red

### 1.1 NAT

Cada máquina virtual dispone de un adaptador configurado
en modo NAT individual.

Características:

- Acceso a Internet.
- Direccionamiento dinámico mediante DHCP de VirtualBox.
- Gateway predeterminado proporcionado por VirtualBox.
- Red NAT independiente para cada máquina virtual.
- Posibilidad de utilizar reenvío de puertos.

No se utiliza el modo NAT Network, que permite compartir
una misma red NAT entre varias máquinas virtuales.

### 1.2 Host-Only

La red Host-Only constituye la LAN interna del laboratorio.

Características:

- Comunicación entre el host y las máquinas virtuales.
- Comunicación entre máquinas virtuales conectadas a la misma red.
- Direccionamiento IPv4 estático.
- Servidor DHCP de VirtualBox deshabilitado.
- Sin gateway predeterminado en las interfaces Host-Only.
- Sin acceso directo a la red física mediante esta interfaz.

---

## 2. Plan de direccionamiento IPv4

### Red interna del laboratorio

| Parámetro | Valor |
|---|---|
| Nombre lógico del segmento | LAB-NET |
| Dirección de red | 192.168.56.0/24 |
| Máscara de subred | 255.255.255.0 |
| Broadcast | 192.168.56.255 |
| DHCP | Deshabilitado |

### Asignación de direcciones

| Equipo | Dirección IP | Estado |
|---|---|---|
| Host Windows 11 | 192.168.56.1/24 | Implementado |
| SRV-AD-01 | 192.168.56.10/24 | Planificado |
| SRV-LNX-01 | 192.168.56.20/24 | Implementado |

La dirección 192.168.56.1 corresponde al adaptador
del host y no actúa como gateway de la red interna.

Antes de implementar el segmento debe comprobarse que
no se superpone con otras redes utilizadas por el host.

---

## 3. Administración de redes mediante VBoxManage

Ejecutar los comandos desde PowerShell en Windows.

Para simplificar las instrucciones, se puede almacenar
la ruta del ejecutable en una variable:

```powershell
$VBoxManage = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
```

### 3.1 Consultar adaptadores Host-Only

```powershell
& $VBoxManage list hostonlyifs
```

Información relevante del adaptador existente:

| Parámetro | Valor observado |
|---|---|
| Name | VirtualBox Host-Only Ethernet Adapter |
| IPAddress | 192.168.56.1 |
| NetworkMask | 255.255.255.0 |
| DHCP | Disabled |
| Status | Up |

El nombre vboxnet0 no debe asumirse en Windows.

Debe utilizarse el nombre real informado por VBoxManage
para identificar y configurar el adaptador.

### 3.2 Crear un adaptador Host-Only

Este procedimiento se utiliza únicamente cuando no existe
un adaptador adecuado para el laboratorio.

```powershell
& $VBoxManage hostonlyif create
```

Consultar nuevamente los adaptadores:

```powershell
& $VBoxManage list hostonlyifs
```

Configurar la dirección IPv4 utilizando el nombre real
del adaptador creado:

```powershell
& $VBoxManage hostonlyif ipconfig "VirtualBox Host-Only Ethernet Adapter" --ip=192.168.56.1 --netmask=255.255.255.0
```

Si el adaptador ya existe y su configuración es correcta,
no debe crearse otro.

### 3.3 Verificar el servidor DHCP

```powershell
& $VBoxManage list dhcpservers
```

Resultado esperado para LAB-NET:

```text
Enabled: No
```

La existencia de una configuración DHCP no significa
necesariamente que el servidor se encuentre habilitado.

Si existe un servidor DHCP activo asociado al adaptador
del laboratorio, puede deshabilitarse utilizando el nombre
de red informado por VBoxManage:

```powershell
& $VBoxManage dhcpserver modify --network="HostInterfaceNetworking-VirtualBox Host-Only Ethernet Adapter" --disable
```

No debe deshabilitarse el DHCP de otras redes.

---

## 4. Validación desde Windows

### 4.1 Identificar adaptadores VirtualBox

```powershell
Get-NetAdapter |
    Where-Object InterfaceDescription -Like "*VirtualBox*" |
    Select-Object Name, InterfaceDescription, Status, LinkSpeed
```

En el host actual, el adaptador operativo utiliza el alias
Ethernet 2.

El alias puede variar entre instalaciones y debe verificarse
antes de utilizarlo en otros comandos.

### 4.2 Verificar direccionamiento IPv4

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object IPAddress -Like "192.168.56.*"
```

Resultado esperado:

- IPAddress: 192.168.56.1.
- PrefixLength: 24.
- PrefixOrigin: Manual.
- AddressState: Preferred.

### 4.3 Verificar el perfil de red

```powershell
Get-NetConnectionProfile -InterfaceAlias "Ethernet 2"
```

Durante la implementación, Windows identificó la interfaz
Host-Only como una red no identificada con perfil Public.

El perfil debe considerarse al configurar las reglas
del firewall de Windows.

No es necesario deshabilitar el firewall para permitir
la comunicación dentro del laboratorio.

---

## 5. Configuración de las máquinas virtuales

Cada máquina virtual contará con dos adaptadores.

| Adaptador | Modo | Propósito |
|---|---|---|
| NIC 1 | NAT | Acceso a Internet |
| NIC 2 | Host-Only | Comunicación interna y administración |

### Interfaz NAT

- Dirección IPv4 dinámica mediante DHCP.
- Gateway predeterminado presente.
- Resolución DNS externa según la etapa del laboratorio.

### Interfaz Host-Only

- Dirección IPv4 estática.
- Sin gateway predeterminado.
- Comunicación directa con los equipos de LAB-NET.

La configuración de los adaptadores virtuales se desarrolla
en [VM Provisioning](vm-provisioning.md).

La configuración de las interfaces dentro de Debian se
desarrolla en [Linux Networking](linux-server/networking.md).

---

## 6. Resolución DNS

### Estado actual

SRV-LNX-01 utiliza los servidores DNS proporcionados
mediante la configuración de su interfaz NAT.

Durante las pruebas se utilizó el servidor 192.168.100.1
para resolver nombres externos.

Esta dirección depende de la infraestructura física
del host y puede variar.

### Estado planificado

Una vez implementado Active Directory:

- SRV-AD-01 proporcionará DNS para el dominio.
- Su dirección interna será 192.168.56.10.
- Los miembros del dominio utilizarán el DNS de Active Directory.
- La resolución externa se gestionará mediante el DNS del dominio.

La configuración de DNS y el registro de direcciones del
controlador de dominio deberán considerar su arquitectura
de múltiples interfaces.

---

## 7. Administración remota y seguridad

### Acceso principal a Debian

La administración remota se realiza mediante SSH directamente
sobre la red Host-Only.

```powershell
Test-NetConnection 192.168.56.20 -Port 22
```

```powershell
ssh denis@192.168.56.20
```

### Acceso alternativo

Se conserva temporalmente el reenvío de puertos NAT
como mecanismo de recuperación.

| Parámetro | Valor |
|---|---|
| Protocolo | TCP |
| Dirección del host | 127.0.0.1 |
| Puerto del host | 2222 |
| Dirección del invitado | 10.0.2.15 |
| Puerto del invitado | 22 |

```powershell
ssh -p 2222 denis@127.0.0.1
```

La salida a Internet mediante NAT es independiente del uso
del reenvío de puertos para administración remota.

### Firewall

Se mantiene habilitado el firewall de Windows.

Durante las pruebas se creó una regla específica denominada
Genesis-ICMPv4-EchoRequest-In para permitir solicitudes
ICMP desde Debian hacia el host mediante Host-Only.

Se aplica el principio de mínimo privilegio, evitando
habilitar indiscriminadamente protocolos o servicios.

---

## 8. Validación final

| Comprobación | Estado |
|---|---|
| NET-001 - Adaptador Host-Only | Validado |
| NET-002 - DHCP deshabilitado | Validado |
| NET-003 - Adaptador de Windows | Validado |
| NET-004 - Segunda NIC de Debian | Validado |
| NET-005 - Direccionamiento persistente | Validado |
| NET-006 - Conectividad y firewall | Validado |
| NET-007 - SSH directo | Validado |
| NET-008 - Persistencia después de un apagado | Validado |

Las pruebas realizadas el 21 de diciembre de 2026,
hora local de Argentina, confirmaron:

- Ambas interfaces de Debian operativas.
- Direccionamiento IPv4 correcto.
- Ruta predeterminada mediante NAT.
- Conectividad ICMP entre Windows y Debian.
- Conectividad hacia Internet.
- Resolución de nombres externos.
- Acceso SSH directo.
- Persistencia después de un apagado completo.

La comunicación con SRV-AD-01 queda pendiente hasta
su aprovisionamiento y configuración.

---

## Relación con arquitectura

- [Network Topology](../01-architecture/diagrams/network-topology.md)
- [Virtualization Overview](../01-architecture/diagrams/virtualization-overview.md)

## Referencias

- [Oracle VirtualBox - Virtual Networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- [Oracle VirtualBox - VBoxManage Command Reference](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/vboxmanage.html)
