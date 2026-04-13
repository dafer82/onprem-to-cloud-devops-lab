# Local Laboratory Setup (On-Premise)

## Objetivo
Esta sección documenta la construcción del laboratorio on-premise local, siguiendo la arquitectura definida en `01-architecture`.

El propósito es disponer de un entorno funcional, reproducible y controlado que sirva como base para la posterior incorporación de prácticas DevOps, automatización e integración con cloud.

---

## Alcance 
**En esta etapa se cubre:**
- Validación del host de virtualización
- Configuración de redes del laboratorio
- Creación de máquinas virtuales
- Instalación inicial de sistemas operativos

**No se incluyen aún:**
- Automatización
- Contenedores
- Integración con Azure

---

## Componentes del laboratorio
- Host OS: Windows 11 Pro
- Hypervisor: VirtualBox (Type 2)
- Red: 
    - NAT (acceso a Internet)
    - Host-Only (red interna del laboratorio)
- Máquinas virtuales:
    - **SRV-AD-01** (Windows Server 2022)
    - **SRV-LNX-01** (Debian Linux)

---

## Flujo de trabajo
1. Validar prerrequisitos del host
2. Configurar red interna del laboratorio
3. Crear máquinas virtuales
4. Instalar sistemas operativos
5. Validar conectividad básica
6. Documentar el estado del entorno

---

## Resultado esperado
Al finalizar esta sección, se dispone de:

- Dos máquinas virtuales operativas
- Conectividad a Internet vía NAT
- Red interna Host-Only funcional
- Base estable y reproducible para:
  - Active Directory
  - Automatización
  - Prácticas DevOps
  - Integración híbrida con Azure


Cada paso se documenta en archivos individuales dentro de esta sección, siguiendo un enfoque modular y reproducible.

---

## Estructura de la sección

- `prerequisites.md` → Validación del entorno host
- `network-setup.md` → Configuración de red en VirtualBox
- `vm-creation.md` → Creación y configuración inicial de VMs
- `windows-server-installation.md` → Instalación de Windows Server
- `linux-installation.md` → Instalación de Debian

