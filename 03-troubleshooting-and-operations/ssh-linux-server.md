# Troubleshooting - Linux Server SSH

## Objetivo

Documentar los incidentes relacionados con
la administración remota de SRV-LNX-01
mediante OpenSSH.

Se prioriza el diagnóstico basado en evidencias,
la verificación de identidad del servidor y
la aplicación de cambios mínimos.

---

## 1. Contexto del laboratorio

| Componente | Configuración |
|---|---|
| Cliente | Windows 11 Pro |
| Servidor | SRV-LNX-01 |
| Sistema operativo | Debian 13 |
| Servicio | OpenSSH Server |
| Puerto SSH | TCP 22 |
| Usuario local | denis |
| Acceso principal | Host-Only |
| Acceso alternativo | NAT Port Forwarding |

### Acceso mediante NAT

```powershell
ssh -p 2222 denis@127.0.0.1
```

Reenvío configurado:

```text
127.0.0.1:2222 -> 10.0.2.15:22
```

### Acceso mediante Host-Only

```powershell
ssh denis@192.168.56.20
```

---

## 2. Etapas de una conexión SSH

De manera simplificada, una conexión SSH
comprende las siguientes etapas:

1. Establecimiento de la conexión TCP.
2. Negociación del protocolo e intercambio de claves.
3. Verificación de identidad del servidor.
4. Autenticación del usuario.
5. Establecimiento de la sesión.

Un fallo en cualquiera de estas etapas
puede impedir el acceso remoto.

La identificación de la etapa afectada
permite delimitar el diagnóstico.

---

# INC-GEN-003 - SSH Host Identification Changed

## 3. Identificación del incidente

| Parámetro | Valor |
|---|---|
| Identificador | INC-GEN-003 |
| Categoría | Security / Identity |
| Componente | OpenSSH Client |
| Conexión afectada | NAT Port Forwarding |
| Estado | Resuelto |

---

## 4. Descripción del problema

Después de reinstalar Debian, el cliente SSH
de Windows detectó una diferencia entre la
clave de host presentada por el servidor
y la almacenada anteriormente.

### Síntoma observado

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!

Host key verification failed.
```

El cliente rechazó la conexión como
medida de protección.

---

## 5. Diagnóstico

### 5.1 Identificar el extremo de conexión

La conexión utilizaba:

```text
[127.0.0.1]:2222
```

Aunque el servidor virtual había sido reinstalado,
el extremo utilizado por el cliente SSH
continuaba siendo el mismo.

### 5.2 Consultar claves de host conocidas

Desde PowerShell:

```powershell
Get-ChildItem -Force "$env:USERPROFILE\.ssh"
```

Consultar el archivo:

```powershell
Get-Content "$env:USERPROFILE\.ssh\known_hosts"
```

Buscar una entrada específica:

```powershell
ssh-keygen -F "[127.0.0.1]:2222"
```

La búsqueda permite localizar una entrada
sin eliminar las correspondientes a otros
servidores conocidos.

### 5.3 Verificar la identidad del servidor

Desde la consola confiable de Debian:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub
```

Se debe utilizar el archivo público
correspondiente al algoritmo presentado
por el cliente SSH.

Comparar la huella obtenida con la
advertencia presentada durante la conexión.

La coincidencia permite verificar que la
clave presentada corresponde al servidor
que estamos administrando.

---

## 6. Causa del incidente

La reinstalación de Debian produjo un cambio
en las claves de identidad del servidor SSH.

El cliente conservaba una referencia
anterior en known_hosts.

La discrepancia provocó el rechazo
de la conexión.

Un cambio de clave también podría indicar
la sustitución de un servidor o un ataque
de intermediario.

Por ello, no debe aceptarse automáticamente
una nueva identidad.

---

## 7. Resolución

Una vez verificada la nueva huella mediante
un canal confiable, se puede actualizar
la referencia del servidor conocido.

### Procedimiento de referencia

Desde PowerShell:

```powershell
ssh-keygen -R "[127.0.0.1]:2222"
```

Este comando elimina las claves asociadas
al extremo especificado.

No es necesario eliminar todo el archivo
known_hosts.

Posteriormente:

```powershell
ssh -p 2222 denis@127.0.0.1
```

Verificar nuevamente la nueva huella antes
de confirmar la identidad del servidor.

No deshabilitar la comprobación de claves
de host como solución al incidente.

---

## 8. Validación

Se recuperó el acceso SSH mediante NAT.

La conexión permitió:

- Autenticar al usuario local.
- Acceder al sistema Debian.
- Ejecutar tareas administrativas.

No fue necesario modificar la configuración
del servicio SSH.

**Estado: Resuelto.**

---

# INC-GEN-004 - SSH Authentication Timeout

## 9. Identificación del incidente

| Parámetro | Valor |
|---|---|
| Identificador | INC-GEN-004 |
| Categoría | Remote Administration |
| Componente | OpenSSH Server |
| Conexión afectada | Host-Only |
| Estado | Resuelto |

---

## 10. Descripción del problema

Durante la primera conexión SSH directa
mediante Host-Only, el cliente solicitó
confirmar la identidad del servidor.

```text
The authenticity of host '192.168.56.20'
can't be established.
```

La huella fue verificada mediante una
sesión previamente confiable a través
del reenvío NAT.

Después de aceptar la identidad,
la conexión se cerró:

```text
Connection closed by 192.168.56.20 port 22
```

---

## 11. Diagnóstico

### 11.1 Verificar conectividad TCP

Desde PowerShell:

```powershell
Test-NetConnection 192.168.56.20 -Port 22
```

Resultado observado:

```text
RemotePort       : 22
InterfaceAlias   : Ethernet 2
SourceAddress    : 192.168.56.1
TcpTestSucceeded : True
```

Se comprobó que el puerto TCP 22
era alcanzable.

### 11.2 Verificar la identidad del servidor

Desde Debian:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub
```

La huella coincidió con la presentada
por el cliente SSH de Windows.

La identidad fue aceptada y almacenada
en known_hosts.

### 11.3 Consultar registros del servicio

Desde Debian, utilizando el acceso alternativo:

```bash
sudo journalctl -u ssh -n 30 --no-pager
```

Registro relevante:

```text
Timeout before authentication for connection
from 192.168.56.1 to 192.168.56.20
```

El registro permitió identificar que
la conexión había sido cerrada antes
de completar la autenticación.

---

## 12. Causa confirmada e hipótesis

### Causa confirmada

Se excedió el tiempo permitido para
completar la autenticación SSH.

### Causa probable

El tiempo empleado en verificar y aceptar
la huella del servidor pudo haber provocado
el vencimiento del tiempo de autenticación.

No se midió la duración exacta del intento.

Tampoco se consultó en esa intervención
el valor efectivo de LoginGraceTime.

Por lo tanto, no se establece un tiempo
específico como duración confirmada.

---

## 13. Resolución

Se realizó un nuevo intento de conexión:

```powershell
ssh denis@192.168.56.20
```

Como la identidad del servidor ya había
sido verificada y registrada, el cliente
continuó con la autenticación del usuario.

El acceso fue exitoso.

No fue necesario:

- Reiniciar el servicio SSH.
- Modificar sshd_config.
- Ampliar el tiempo de autenticación.
- Deshabilitar controles de seguridad.
- Modificar reglas de firewall.

---

## 14. Validación posterior

Desde la sesión SSH establecida:

```bash
echo "$SSH_CONNECTION"
```

Resultado observado:

```text
192.168.56.1 60804 192.168.56.20 22
```

Interpretación:

| Campo | Valor |
|---|---|
| IP del cliente | 192.168.56.1 |
| Puerto del cliente | 60804 |
| IP del servidor | 192.168.56.20 |
| Puerto del servidor | 22 |

La salida confirmó que la sesión
utilizaba directamente la red Host-Only.

El acceso permaneció operativo después
de un ciclo completo de apagado y arranque
de SRV-LNX-01.

**Estado: Resuelto.**

---

## 15. Guía de diagnóstico para futuros incidentes

| Mensaje o síntoma | Primera comprobación |
|---|---|
| Connection refused | Estado del servicio y sockets en escucha |
| Connection timed out | Conectividad, rutas y firewall |
| Host identification has changed | Identidad y claves del servidor |
| Permission denied | Credenciales y métodos de autenticación |
| Timeout before authentication | Registros y tiempo de autenticación |
| Connection closed | Registros del cliente y servidor |

Estas comprobaciones representan
puntos de partida, no diagnósticos
definitivos.

### Herramientas complementarias

Desde Windows:

```powershell
Test-NetConnection 192.168.56.20 -Port 22

ssh -v denis@192.168.56.20
```

Desde Debian:

```bash
systemctl status ssh

sudo ss -lntp

sudo journalctl -u ssh -n 30 --no-pager

sudo sshd -T | grep '^logingracetime '
```

El último comando permite consultar el
valor general efectivo de LoginGraceTime.

Cuando existen reglas condicionales Match,
puede requerirse una evaluación específica
del contexto de la conexión.

---

## 16. Lecciones aprendidas

- La conectividad TCP no garantiza
  una autenticación SSH exitosa.
- La clave de host identifica al servidor.
- La autenticación identifica al usuario.
- Una advertencia de cambio de identidad
  no debe ignorarse.
- Los registros permiten distinguir problemas
  de autenticación y conectividad.
- Un timeout no requiere necesariamente
  modificar la configuración del servicio.
- Se debe priorizar la intervención mínima.
- Un canal alternativo puede facilitar
  el diagnóstico remoto.

---

## 17. Estado final

- [x] Identidad del servidor verificada.
- [x] Acceso mediante NAT recuperado.
- [x] Puerto TCP 22 validado.
- [x] Acceso directo mediante Host-Only validado.
- [x] Timeout identificado mediante registros.
- [x] Persistencia del acceso remoto comprobada.
- [ ] Autenticación mediante claves de usuario.
- [ ] Hardening del servicio SSH.

Las actividades pendientes pertenecen
a etapas posteriores del laboratorio
y no impiden el cierre de los incidentes.

---

## Documentación relacionada

- [Linux Server Networking](linux-server-networking.md)
- [Initial Configuration](../02-local-laboratory/linux-server/initial-configuration.md)
- [Debian Networking](../02-local-laboratory/linux-server/networking.md)
- [Linux Hardening](../02-local-laboratory/linux-server/hardening.md)
- [Windows Server SSH Troubleshooting](ssh-windows-server.md)

## Referencias

- [OpenSSH Client - Debian Manpages](https://manpages.debian.org/trixie/openssh-client/ssh.1.en.html)
- [OpenSSH Server - Debian Manpages](https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html)
