# Virtualization overview

```mermaid
flowchart TB
    Host[Windows 11 Pro\nHost OS]

    VB[VirtualBox\nType 2 Hypervisor]

    AD[SRV-AD-01\nWindows Server 2022]
    LNX[SRV-LNX-01\nDebian Linux]

    Host --> VB
    VB --> AD
    VB --> LNX

```
---

🖥️ Host
- Sistema operativo: Windows 11 Pro
- Rol: host de virtualización
- Recursos físicos:
    - CPU: (definir según tu equipo)
    - RAM: (ej: 16GB recomendado)

---

🧱 Hypervisor
- Tipo: Type 2 (VirtualBox)
- Función: ejecución de máquinas virtuales
- Redes configuradas:
    - NAT (salida a internet)
    - Host-Only (`vboxnet0`)

---

🖥️ Máquinas virtuales

**SRV-AD-01 (Domain Controller)**
- OS: Windows Server 2022
- CPU: 2 vCPU
- RAM: 4 GB (mínimo recomendado)
- Disco: 40+ GB
- NICs:
    - NAT
    - Host-Only

**SRV-LNX-01 (Linux Server)**
- OS: Debian
- CPU: 2 vCPU
- RAM: 2 GB (mínimo recomendado)
- Disco: 20+ GB
- NICs:
    - NAT
    - Host-Only
    
🚀 Escalabilidad

Este entorno permite: agregar nuevas VMs fácilmente simular entornos multi-tier integrar redes híbridas con Azure

---

🔐 Consideraciones
- El host actúa como punto de administración
- VirtualBox permite aislamiento y control del entorno
- La configuración de doble NIC permite separar tráfico interno y externo

---

🚀 Escalabilidad

Este entorno permite:
- agregar nuevas VMs fácilmente
- simular entornos multi-tier
- integrar redes híbridas con Azure