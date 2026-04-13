# Windows Network Configuration — SRV-AD-01

## Interfaces:
- **Ethernet** 
    - Tipo: NAT
    - Asignación: DHCP
    - Propósito: salida a Internet (updates, descargas)

- **Ethernet 2**
    - Tipo: Host-Only
    - Asignación: IP fija
    - Propósito: red interna del laboratorio

---


## IPs configuradas

### Ethernet (NAT)
- IP: asignada dinámicamente (DHCP)
- Gateway: presente
- DNS: provisto por NAT de VirtualBox

### Ethernet 2 (Host-Only)
- IP: `192.168.56.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: **no configurado**
- DNS: **no configurado** (será definido tras la instalación de Active Directory)

---

## Justificación
- Uso de **doble NIC** para separar tráfico:
    - NAT para conectividad externa
    - Host-Only para comunicación interna
- El **gateway se configura únicamente en la interfaz NAT** para evitar rutas ambiguas.
- La interfaz Host-Only permanece aislada y será utilizada por Active Directory y servicios internos.

---

## Validación 

Desde PowerShell:

```powershell
ipconfig /all
```
### Se verifica que:
- La interfaz NAT posee gateway y conectividad externa
- La interfaz Host-Only tiene IP estática (192.168.56.10)
- No existe gateway en la interfaz interna

### Resultado esperado:
- Respuesta exitosa (conectividad a Internet vía NAT)

---

## Estado de la configuración

La máquina SRV-AD-01 cuenta con:

- Conectividad a Internet mediante NAT
- Red interna configurada mediante Host-Only
- Dirección IP estática definida para servicios de infraestructura

> Quedando preparada para la instalación de Active Directory.