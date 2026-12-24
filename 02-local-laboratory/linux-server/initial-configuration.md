# Initial Configuration - SRV-LNX-01

## Objetivo

Documentar la configuración inicial del servidor Debian
posterior a su instalación, estableciendo una base
funcional para su administración, mantenimiento e
integración con el laboratorio.

---

## 1. Alcance

Esta etapa comprende:

- Identificación del sistema operativo.
- Configuración de la identidad del servidor.
- Administración de usuarios locales.
- Gestión de privilegios administrativos.
- Gestión de paquetes.
- Herramientas básicas de diagnóstico.
- Administración de servicios.
- Acceso remoto mediante SSH.
- Validación inicial del sistema.

No comprende:

- Configuración avanzada de red.
- Integración con Active Directory.
- Hardening avanzado.
- Instalación de Docker.
- Implementación de servicios de aplicaciones.
- Integración con Azure.

---

## 2. Identificación del servidor

| Parámetro | Configuración |
|---|---|
| Máquina virtual | SRV-LNX-01 |
| Hostname | srv-lnx-01 |
| Sistema operativo | Debian 13 Trixie |
| Arquitectura | x86_64 |
| Usuario administrativo | denis |
| Sistema de inicio | systemd |
| Administración remota | OpenSSH |

### 2.1 Consultar el sistema operativo

```bash
cat /etc/os-release
```

Permite identificar la distribución y su versión.

### 2.2 Consultar el kernel

```bash
uname -r
```

Permite identificar la versión del kernel
en ejecución.

### 2.3 Consultar la información general del servidor

```bash
hostnamectl
```

Permite consultar información relacionada con:

- Hostname.
- Sistema operativo.
- Kernel.
- Arquitectura.
- Entorno de virtualización.

---

## 3. Identidad del servidor

El hostname definido para Debian es:

`srv-lnx-01`

Para consultar el nombre actual:

```bash
hostname
```

Si fuera necesario corregirlo:

```bash
sudo hostnamectl set-hostname srv-lnx-01
```

Después de modificar el hostname, se debe
comprobar la coherencia de los archivos:

```bash
cat /etc/hostname
cat /etc/hosts
```

La modificación no es necesaria cuando
el hostname existente es correcto.

---

## 4. Usuarios y privilegios administrativos

### 4.1 Usuario local

La administración habitual del servidor
se realiza mediante el usuario local denis.

Para consultar la identidad de la sesión:

```bash
whoami
```

Para consultar el identificador del usuario
y los grupos a los que pertenece:

```bash
id
```

### 4.2 Privilegios administrativos

Se utiliza sudo para ejecutar operaciones
que requieren privilegios elevados.

Consultar los permisos disponibles:

```bash
sudo -l
```

El uso de sudo permite realizar tareas
administrativas sin mantener permanentemente
una sesión como root.

Durante las prácticas se comprobó que el
usuario denis puede ejecutar operaciones
administrativas mediante sudo.

La administración centralizada de usuarios
mediante Active Directory permanece pendiente.

---

## 5. Gestión de paquetes

Debian utiliza APT como herramienta de
administración de paquetes.

### 5.1 Actualizar los índices de paquetes

```bash
sudo apt update
```

Actualiza la información de los paquetes
disponibles en los repositorios configurados.

No actualiza por sí mismo los paquetes
instalados.

### 5.2 Consultar actualizaciones disponibles

```bash
apt list --upgradable
```

Permite identificar los paquetes que
disponen de una actualización.

### 5.3 Actualizar los paquetes instalados

```bash
sudo apt upgrade
```

Antes de confirmar la operación se deben
revisar los cambios propuestos.

Se evita utilizar automáticamente la
opción -y durante las intervenciones
manuales del laboratorio.

La ejecución de una actualización completa
del sistema deberá registrarse una vez
realizada y validada.

### 5.4 Consultar paquetes instalados

```bash
dpkg -l
```

Para consultar un paquete específico:

```bash
dpkg -l openssh-server
```

### 5.5 Instalar un paquete

Sintaxis general:

```bash
sudo apt install nombre-del-paquete
```

El nombre debe sustituirse por el paquete
que se desea instalar.

---

## 6. Herramientas básicas de administración

Las herramientas se incorporan según las
necesidades operativas del laboratorio.

| Paquete | Herramienta | Propósito |
|---|---|---|
| sudo | sudo | Privilegios administrativos |
| openssh-server | sshd | Administración remota |
| iproute2 | ip, ss | Diagnóstico de red |
| iputils-ping | ping | Pruebas ICMP |
| bind9-dnsutils | dig, nslookup | Diagnóstico DNS |
| nano | nano | Edición de archivos |
| curl | curl | Consultas HTTP y HTTPS |
| wget | wget | Descarga de recursos |
| procps | ps, free, top | Diagnóstico del sistema |

La tabla constituye una referencia de
herramientas base.

No implica que todos los paquetes indicados
hayan sido instalados o verificados.

Durante las prácticas se comprobó la
disponibilidad de sudo, SSH, ip, ss,
ping, dig y nslookup.

---

## 7. Administración de servicios

El servidor utiliza systemd para administrar
los servicios del sistema.

### 7.1 Consultar el estado de un servicio

```bash
systemctl status ssh
```

Permite consultar el estado operativo
y los mensajes recientes del servicio.

### 7.2 Comprobar si un servicio está activo

```bash
systemctl is-active ssh
```

### 7.3 Comprobar su habilitación durante el arranque

```bash
systemctl is-enabled ssh
```

El estado activo y la habilitación durante
el arranque representan conceptos diferentes:

- Active: estado actual de ejecución.
- Enabled: configuración de activación automática.

### 7.4 Consultar registros

```bash
sudo journalctl -u ssh -n 30 --no-pager
```

Permite consultar los últimos registros
asociados al servicio SSH.

Esta herramienta fue utilizada durante
el diagnóstico de la administración remota.

---

## 8. Administración remota

### 8.1 Servicio OpenSSH

SRV-LNX-01 dispone de un servicio OpenSSH
operativo.

Para verificar su estado:

```bash
systemctl status ssh
```

Para identificar los sockets TCP en escucha:

```bash
sudo ss -lntp
```

Durante la validación se comprobó que
el servidor SSH escuchaba en el puerto
TCP 22.

### 8.2 Acceso mediante Host-Only

Desde PowerShell:

```powershell
ssh denis@192.168.56.20
```

Este constituye el mecanismo habitual
de administración remota del servidor.

### 8.3 Acceso alternativo mediante NAT

```powershell
ssh -p 2222 denis@127.0.0.1
```

Se conserva temporalmente como mecanismo
alternativo mediante reenvío de puertos.

### 8.4 Verificación de identidad SSH

Antes de aceptar una nueva clave de host,
se debe comprobar su huella digital
mediante un canal previamente confiable.

Para consultar la huella ECDSA desde Debian:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub
```

La huella debe corresponder al tipo de
clave presentado por el cliente SSH.

Este procedimiento fue realizado durante
la primera conexión directa mediante
Host-Only.

### 8.5 Cierre de sesión

```bash
exit
```

Finaliza la sesión remota sin apagar
el servidor.

### 8.6 Seguridad futura

Durante esta etapa se utiliza
autenticación mediante contraseña.

La configuración de autenticación mediante
claves, las restricciones de acceso y el
endurecimiento del servicio se documentarán
en la etapa de hardening.

Consultar:

[Linux Hardening](hardening.md)

---

## 9. Comandos de diagnóstico inicial

| Comando | Propósito |
|---|---|
| hostnamectl | Identificar el servidor |
| uname -r | Consultar el kernel |
| uptime | Consultar tiempo de actividad y carga |
| free -h | Consultar utilización de memoria |
| df -h | Consultar espacio de sistemas de archivos |
| lsblk | Identificar dispositivos de almacenamiento |
| top | Observar procesos y recursos |
| systemctl --failed | Identificar unidades con fallos |
| ip -br addr | Consultar interfaces y direcciones |
| ip route | Consultar la tabla de rutas |
| ss -lntp | Consultar sockets TCP en escucha |

Estos comandos constituyen una referencia
para futuras auditorías del servidor.

No representan una auditoría completa
realizada durante esta etapa.

---

## 10. Validación inicial

### Configuración comprobada

- [x] Debian instalado y operativo.
- [x] Hostname identificado.
- [x] Usuario administrativo local operativo.
- [x] Privilegios mediante sudo disponibles.
- [x] Herramientas de diagnóstico de red disponibles.
- [x] Servicio SSH operativo.
- [x] Identidad del servidor SSH verificada.
- [x] Administración remota mediante Host-Only.
- [x] Conectividad hacia Internet.
- [x] Resolución DNS externa.
- [x] Arranque y apagado controlado.

### Actividades pendientes

- [ ] Auditar actualizaciones disponibles.
- [ ] Validar el inventario de paquetes base.
- [ ] Configurar autenticación SSH mediante claves.
- [ ] Validar sincronización horaria.
- [ ] Aplicar hardening.
- [ ] Integrar Debian con Active Directory.
- [ ] Instalar la plataforma de contenedores.
- [ ] Incorporar herramientas de monitoreo.

---

## 11. Estado actual

SRV-LNX-01 dispone de una base funcional
para su administración local y remota.

La preparación del servidor continuará
de forma incremental, conforme se
implementen los servicios y requisitos
de las siguientes etapas del laboratorio.

---

## Documentación relacionada

- [Instalación de Debian](install-debian.md)
- [Configuración de red](networking.md)
- [Sincronización horaria y DNS](time-dns.md)
- [Hardening](hardening.md)
- [Integración con Active Directory](domain-join.md)
- [Aprovisionamiento de máquinas virtuales](../vm-provisioning.md)
