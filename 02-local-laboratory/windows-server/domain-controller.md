# Promote to Domain Controller – SRV-AD-01

## Objetivo
Promover el servidor Windows Server 2022 a Domain Controller principal del laboratorio, creando un nuevo forest con DNS integrado.

---

## Configuración aplicada
- Dominio: `corp.local`
- NetBIOS: `CORP`
- Forest/Domain Functional Level: Windows Server 2016
- Roles:
  - Active Directory Domain Services
  - DNS Server
- Global Catalog: habilitado
- RODC: no

---

## Proceso
La promoción se realizó mediante **Server Manager**, utilizando el asistente de Active Directory Domain Services.

El sistema realizó la instalación de componentes, configuró DNS integrado y ejecutó un reinicio automático.

---

## Validaciones

### Active Directory
```powershell
dcdiag
```
Resultado esperado:
- No errores críticos en los tests
- Servicios de AD y DNS funcionando correctamente

### DNS
```powershell
nslookup corp.local
```
Resultado esperado:
- Resolución correcta contra el servidor local (192.168.56.10)

### Dominio
```powershell
whoami
```
Resultado esperado:
- CORP\Administrator

---

## Tipo de implementación

Se creó un nuevo forest desde cero, estableciendo este servidor como:
- Primer Domain Controller
- Servidor DNS autoritativo
- Punto central de identidad del laboratorio

---

## Impacto en el laboratorio

A partir de este punto:
- Active Directory pasa a ser la fuente de identidad central
- DNS es gestionado por el Domain Controller
- Las futuras máquinas utilizarán este servidor para resolución de nombres
- Se habilita la base para automatización y gestión centralizada

---

## Estado actual

El servidor SRV-AD-01 se encuentra:
- Promovido a Domain Controller
- Ejecutando servicios de AD DS y DNS
- Integrado como root del dominio `corp.local`

> Listo para integrar otros sistemas al dominio.