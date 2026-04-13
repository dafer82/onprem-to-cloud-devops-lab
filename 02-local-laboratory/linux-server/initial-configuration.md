# Initial Configuration — SRV-LNX-01

## Objetivo
Realizar la configuración inicial del sistema Debian posterior a su instalación,
dejando el servidor preparado para administración, actualización e integración futura
con el entorno del laboratorio.

---

## Alcance

**Incluye:**
- Actualización del sistema
- Configuración de usuario administrativo
- Instalación de paquetes base
- Validaciones iniciales

**No incluye:**
- Configuración de red persistente
- Integración con Active Directory
- Hardening avanzado
- Configuración de servicios

---

## Actualización del sistema

Se actualiza la lista de paquetes y el sistema:

```bash
sudo apt update && sudo apt upgrade -y
```
