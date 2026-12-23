# Proyecto Genesis — Hybrid DevOps Laboratory

## De infraestructura On-Premise a Azure Cloud

![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Hybrid-blue)
![Approach](https://img.shields.io/badge/Approach-Hands--on%20Engineering-green)

## 1. Visión del proyecto

Genesis es un laboratorio de infraestructura,
administración de sistemas y DevOps orientado
al diseño e implementación progresiva de una
plataforma híbrida con Microsoft Azure.

El proyecto reproduce escenarios empresariales
en un entorno controlado de aprendizaje,
integrando infraestructura tradicional on-premise
con prácticas modernas de ingeniería.

Se busca comprender cómo evolucionar sistemas
existentes sin comprometer la continuidad
operativa, incorporando seguridad, automatización,
observabilidad y servicios cloud.

Consultar:

- [Lab Vision](00-introduction/lab-vision.md)
- [Architecture](01-architecture/README.md)

---

## 2. Objetivos

- Diseñar e implementar infraestructura on-premise.
- Administrar servidores Linux y Windows.
- Implementar servicios de red e identidad.
- Aplicar principios de seguridad y hardening.
- Desarrollar capacidades de troubleshooting.
- Implementar monitoreo y observabilidad.
- Automatizar configuraciones y despliegues.
- Incorporar Infrastructure as Code (IaC).
- Implementar prácticas CI/CD.
- Evolucionar hacia una infraestructura híbrida
  con Microsoft Azure.
- Explorar la modernización de sistemas legados.

---

## 3. Arquitectura del laboratorio

La infraestructura inicial se construye sobre
un host Windows 11 Pro utilizando Oracle VirtualBox.

El diseño contempla dos servidores con
responsabilidades diferenciadas.

| Componente | Tecnología / Rol | Estado |
|---|---|---|
| Host físico | Windows 11 Pro | Operativo |
| Hypervisor | Oracle VirtualBox | Operativo |
| Red externa | NAT individual | Validada en Debian |
| Red interna | Host-Only | Operativa |
| SRV-LNX-01 | Debian 13 Trixie | Operativo |
| SRV-AD-01 | Windows Server 2022 — AD DS y DNS | Planificado |
| Infraestructura cloud | Microsoft Azure | Planificada |

### Direccionamiento interno

| Componente | Dirección IPv4 |
|---|---|
| Red Host-Only | 192.168.56.0/24 |
| Host Windows | 192.168.56.1 |
| SRV-AD-01 | 192.168.56.10 (planificada) |
| SRV-LNX-01 | 192.168.56.20 |

### Diagramas de arquitectura

- [Network Topology](01-architecture/diagrams/network-topology.md)
- [Virtualization Overview](01-architecture/diagrams/virtualization-overview.md)

---

## 4. Estructura del repositorio

El repositorio está organizado en etapas
incrementales de implementación.

| Sección | Propósito |
|---|---|
| [00 — Introduction](00-introduction/lab-vision.md) | Visión y alcance del proyecto |
| [01 — Architecture](01-architecture/README.md) | Diseño, topología y decisiones técnicas |
| [02 — Local Laboratory](02-local-laboratory/README.md) | Infraestructura on-premise y servicios base |
| [03 — Troubleshooting and Operations](03-troubleshooting-and-operations/) | Diagnóstico, incidentes y procedimientos operativos |
| [04 — DevOps Practices](04-devops-practices/) | Automatización, contenedores, IaC y CI/CD |
| [05 — Azure Hybrid](05-azure-hybrid/README.md) | Integración híbrida y servicios cloud |
| [Infrastructure](infra/) | Configuraciones y recursos de infraestructura |
| [Pipelines](pipelines/) | Definiciones de pipelines |

Los documentos evolucionan junto con
la infraestructura.

La existencia de un documento o archivo
de configuración no implica que el servicio
correspondiente esté implementado.

---

## 5. Áreas de especialización

### 5.1 Systems Administration

- Administración de servidores Linux y Windows.
- Gestión de usuarios, permisos y servicios.
- Administración remota.
- Gestión de paquetes y actualizaciones.
- Active Directory y DNS.
- Sincronización horaria.

### 5.2 Networking

- Direccionamiento IPv4 y subnetting.
- Enrutamiento.
- NAT y port forwarding.
- Resolución DNS y DHCP.
- Redes virtuales.
- Segmentación de red.
- Conectividad híbrida.

### 5.3 Security

- Principio de mínimo privilegio.
- Hardening de servidores.
- Firewall y control de accesos.
- Autenticación segura.
- Gestión de identidades.
- Reducción de superficie de exposición.

La seguridad se considera un componente
transversal de la arquitectura y no
una actividad exclusivamente posterior.

### 5.4 Monitoring and Observability

- Monitoreo de infraestructura.
- Disponibilidad de servicios.
- Métricas de CPU, memoria, disco y red.
- Centralización y análisis de logs.
- Alertas.
- Diagnóstico y gestión de incidentes.

### 5.5 DevOps and Automation

- Git y GitHub.
- PowerShell y Bash.
- Docker y contenedores.
- Infrastructure as Code.
- Terraform y Bicep.
- Pipelines CI/CD.
- Automatización de tareas operativas.

### 5.6 Cloud and Hybrid Infrastructure

- Microsoft Azure.
- Redes virtuales y conectividad híbrida.
- Gestión de recursos cloud.
- Identidad híbrida.
- Microsoft Entra ID.
- Seguridad y monitoreo cloud.
- Control de costos.

### 5.7 Legacy Systems Modernization

Como línea de evolución del proyecto,
se contempla explorar la integración
de sistemas tradicionales, incluyendo
tecnologías COBOL y Mainframe,
con arquitecturas modernas mediante:

- APIs.
- Contenedores.
- Automatización.
- Integración continua.
- Entrega continua.

Esta línea constituye un objetivo futuro
y no una implementación disponible actualmente.

---

## 6. Herramientas de administración

El laboratorio prioriza la administración
mediante línea de comandos para comprender
los mecanismos internos de configuración,
diagnóstico y automatización.

| Herramienta | Aplicación actual |
|---|---|
| PowerShell | Administración y diagnóstico del host Windows |
| VBoxManage | Administración de máquinas virtuales |
| Bash | Administración del servidor Debian |
| OpenSSH | Acceso remoto a Linux |
| Git | Control de versiones |
| GitHub | Repositorio y colaboración |
| Markdown | Documentación técnica |
| Mermaid | Diagramas de arquitectura |

La incorporación de nuevas herramientas
se realizará según las necesidades de
cada etapa del proyecto.

---

## 7. Estado actual del proyecto

**Estado general: En desarrollo activo.**

### Infraestructura base

- [x] Validación de recursos físicos.
- [x] Validación de capacidades de virtualización.
- [x] Verificación de compatibilidad con VirtualBox.
- [x] Administración mediante VBoxManage.
- [x] Configuración de red NAT.
- [x] Configuración de red Host-Only.

### Linux Server — SRV-LNX-01

- [x] Instalación de Debian.
- [x] Configuración de interfaces de red.
- [x] Direccionamiento IPv4 persistente.
- [x] Validación de tabla de enrutamiento.
- [x] Conectividad interna y externa.
- [x] Resolución DNS externa.
- [x] Administración remota mediante SSH.
- [x] Validación de persistencia tras reinicio.
- [ ] Hardening completo.
- [ ] Integración con Active Directory.

### Windows Server — SRV-AD-01

- [ ] Aprovisionamiento de máquina virtual.
- [ ] Instalación de Windows Server 2022.
- [ ] Configuración de red.
- [ ] Administración remota.
- [ ] Implementación de Active Directory.
- [ ] Configuración de DNS interno.
- [ ] Validación de servicios de identidad.

### Etapas posteriores

- [ ] Monitoreo y observabilidad.
- [ ] Automatización de infraestructura.
- [ ] Contenedores.
- [ ] Infrastructure as Code.
- [ ] Pipelines CI/CD.
- [ ] Integración híbrida con Azure.
- [ ] Modernización de sistemas legados.

---

## 8. Troubleshooting and Operations

El proyecto documenta incidentes reales
encontrados durante la implementación.

Cada incidente busca identificar síntomas,
recolectar evidencias, formular hipótesis,
determinar causas y validar soluciones.

| Incidente | Descripción |
|---|---|
| INC-GEN-001 | [Compatibilidad entre Hyper-V y VirtualBox](03-troubleshooting-and-operations/conflict-hyperv-virtualbox.md) |
| INC-GEN-002 | [Conectividad ICMP y Windows Firewall](03-troubleshooting-and-operations/linux-server-networking.md) |
| INC-GEN-003 | [Verificación de identidad del servidor SSH](03-troubleshooting-and-operations/ssh-linux-server.md) |
| INC-GEN-004 | [Timeout previo a la autenticación SSH](03-troubleshooting-and-operations/ssh-linux-server.md) |

El objetivo no es únicamente resolver errores,
sino desarrollar una metodología de diagnóstico
reproducible y basada en evidencias.

---

## 9. Hoja de ruta

| Etapa | Estado |
|---|---|
| Arquitectura base | Definida |
| Infraestructura de virtualización | Validada |
| Networking on-premise | Validado en SRV-LNX-01 |
| Administración Linux | En desarrollo |
| Administración Windows Server | Próximo objetivo |
| Identidad y DNS interno | Pendiente |
| Seguridad y hardening | Pendiente de ampliación |
| Monitoreo y observabilidad | Planificado |
| Automatización y contenedores | Planificado |
| Infrastructure as Code y CI/CD | Planificado |
| Integración híbrida con Azure | Planificada |
| Modernización de sistemas legados | Evolución futura |

La implementación será incremental,
considerando las dependencias técnicas
y los recursos disponibles.

---

## 10. Principios de ingeniería

El desarrollo del laboratorio se fundamenta en:

- Diseñar antes de implementar.
- Comprender antes de automatizar.
- Validar antes de avanzar.
- Aplicar seguridad desde el diseño.
- Realizar cambios controlados.
- Documentar decisiones y evidencias.
- Mantener trazabilidad mediante Git.
- Construir configuraciones reproducibles.
- Aprender mediante escenarios reales.
- Priorizar soluciones simples y mantenibles.

Genesis no pretende reproducir completamente
una infraestructura empresarial productiva,
sino proporcionar un entorno de experimentación
controlado y orientado al desarrollo de
competencias profesionales.

---

## 11. Próximo objetivo

Completar la infraestructura on-premise
mediante el aprovisionamiento de SRV-AD-01,
la instalación de Windows Server 2022
y la implementación progresiva de
los servicios de identidad y DNS.

Posteriormente se incorporarán nuevas
capacidades de seguridad, monitoreo
y automatización.

---

## Autor

**Denis Fernández**

Licenciado en Sistemas de Información.

Áreas de desarrollo profesional:

- Systems Administration
- Infrastructure Engineering
- Networking and Security
- DevOps
- Platform Engineering
- Cloud Computing
- Legacy Systems Modernization

Proyecto de aprendizaje práctico y
especialización profesional continua.
