# Active Directory Setup – Local Laboratory

## Objetivo
Documentar la configuración base de Active Directory Domain Services implementada en el laboratorio on-premise, estableciendo la referencia central de identidad para las siguientes fases (Linux, DevOps e integración híbrida).

---

## Dominio
- Nombre del dominio:`corp.local`
- NetBIOS: CORP
- Tipo: Nuevo forest

---

## Controlador de Dominio
- Hostname: SRV-AD-01
- Sistema Operativo: Windows Server 2022
- Roles:
  - Active Directory Domain Services
  - DNS Server
- Global Catalog: habilitado
- RODC: no

---

## DNS
- DNS integrado con Active Directory
- Interfaces:
  - Host-Only: 192.168.56.10 (resolución interna)
  - NAT: conectividad externa
- Forwarders 
  - Configurados para resolución externa

---

## Alcance

**Incluye:**
- Creación del dominio
- Configuración del Domain Controller
- DNS integrado
- Configuración de red base

**No incluye:**
- Estructura de OU
- Usuarios y grupos
- Políticas de seguridad (GPO)

---

## Red
- NAT:
  - DHCP
  - Gateway habilitado
- Host-Only:
  - IP fija: 192.168.56.10
  - Sin gateway
- Justificación: evitar rutas ambiguas y aislar tráfico interno

---

## Validaciones

### Active Directory
```powershell
dcdiag
```
Resultado esperado:
- Sin errores críticos

### DNS
```powershell
nslookup corp.local
```
Resultado esperado:
- Resolución contra 192.168.56.10

---

## Impacto en el laboratorio

A partir de esta configuración:
- Active Directory actúa como fuente central de identidad
- DNS es gestionado por el Domain Controller
- Las futuras máquinas utilizarán este servidor para resolución de nombres
- Se establece la base para automatización y gestión centralizada
