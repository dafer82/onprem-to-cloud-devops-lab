# Network topology (NAT + Host-Only)

```mermaid
flowchart LR
  Host[Windows 11 Pro] --> VB[VirtualBox]

  VB --> AD[SRV-AD-01\n192.168.56.10]
  VB --> LNX[SRV-LNX-01\n192.168.56.20]

  AD --> NAT[NAT Network] --> Internet((Internet))
  LNX --> NAT

  Host --- HO[vboxnet0\n192.168.56.0/24]

  AD --- HO
  LNX --- HO
```
---

🧩 Descripción de la red

- Red interna (Host-Only)
- Nombre: LAB-NET
- Interfaz: vboxnet0
- Rango: 192.168.56.0/24
- Gateway (host): 192.168.56.1
- DHCP: deshabilitado

---

🖥️ Máquinas virtuales

**SRV-AD-01**
- IP: 192.168.56.10
- Rol: Active Directory + DNS
- NICs:
    - Host-Only (red interna)
    - NAT (salida a internet)

**SRV-LNX-01**
- IP: 192.168.56.20
- Rol: Debian + Docker
- NICs:
    - Host-Only (red interna)
    - NAT (salida a internet)   

---

🌐 Resolución de nombres

- Servidor DNS: 192.168.56.10 (`SRV-AD-01`)
- Clientes: apuntan al DNS del dominio

---

🔐 Consideraciones
- El tráfico interno se mantiene aislado en LAB-NET
- El acceso a internet se realiza mediante NAT
- La arquitectura permite extenderse a un entorno híbrido (`Azure`)

---

🚀 Escalabilidad futura

Este diseño permite:
- Agregar nuevas VMs en la red interna
- Integrar una VPN hacia Azure
- Extender el esquema de direccionamiento a `cloud`