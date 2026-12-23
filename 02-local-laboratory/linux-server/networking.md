# Debian Networking Configuration

## Objetivo

Establecer una configuración de red persistente,
predecible y controlada para SRV-LNX-01.

Esta configuración constituye la base para:

- Administración remota.
- Integración con Active Directory.
- Sincronización de tiempo.
- Hardening.
- Contenedores y automatización.
- Integración híbrida con Azure.

---

## 1. Contexto

SRV-LNX-01 se ejecuta sobre VirtualBox con dos
adaptadores de red que cumplen responsabilidades
diferentes:

- NAT: conectividad hacia Internet.
- Host-Only: comunicación interna del laboratorio.

La configuración sigue el diseño establecido en
[Network setup](../network-setup.md).

---

## 2. Esquema de direccionamiento

| Parámetro | NAT | Host-Only |
|---|---|---|
| Interfaz | enp0s3 | enp0s8 |
| Asignación | DHCP | Estática |
| Dirección IPv4 observada | 10.0.2.15 | 192.168.56.20 |
| Prefijo | /24 | /24 |
| Máscara | 255.255.255.0 | 255.255.255.0 |
| Dirección de red | 10.0.2.0 | 192.168.56.0 |
| Broadcast | 10.0.2.255 | 192.168.56.255 |
| Gateway | 10.0.2.2 | No configurado |
| Propósito | Acceso a Internet | Red interna |

La dirección de enp0s3 corresponde a una concesión
DHCP y podría cambiar.

La dirección de enp0s8 se configura de forma
estática para mantener una identidad de red
predecible dentro del laboratorio.

---

## 3. Auditoría inicial

Antes de modificar la configuración se identificaron
las interfaces, el mecanismo de gestión de red y
las rutas existentes.

### 3.1 Identificación de interfaces

```bash
ip -br link
ip -br addr
```

Permiten consultar:

- Interfaces disponibles.
- Estado administrativo.
- Direcciones MAC.
- Direcciones IPv4 e IPv6.

Las interfaces Ethernet detectadas fueron:

- enp0s3.
- enp0s8.

Ambas corresponden a adaptadores virtuales
presentados al sistema operativo invitado.

### 3.2 Identificación del gestor de red

```bash
systemctl is-active networking dhcpcd NetworkManager systemd-networkd
```

Resultado observado:

| Servicio | Estado |
|---|---|
| networking | active |
| dhcpcd | inactive |
| NetworkManager | inactive |
| systemd-networkd | inactive |

La configuración existente utiliza ifupdown
mediante networking.service.

El estado de dhcpcd como servicio independiente
no descarta su utilización como cliente DHCP
asociado a una interfaz.

### 3.3 Inspección de archivos de configuración

```bash
ls /etc/network

cat /etc/network/interfaces

ls -la /etc/network/interfaces.d/
```

La auditoría permitió comprobar que:

- La interfaz loopback estaba configurada.
- enp0s3 utilizaba DHCP.
- El archivo principal incluía interfaces.d.
- enp0s8 todavía no tenía configuración persistente.

---

## 4. Decisión de diseño

Se mantiene ifupdown como mecanismo de configuración
de red del servidor Debian.

No se considera necesario sustituirlo por
systemd-networkd o NetworkManager mientras
el mecanismo existente satisfaga los requisitos
del laboratorio.

Se prioriza:

- Conservar configuraciones funcionales.
- Evitar modificaciones innecesarias.
- Reducir el impacto de los cambios.
- Mantener una configuración reproducible.
- Separar la configuración de cada interfaz.

---

## 5. Configuración persistente

### 5.1 Archivo principal

Ruta:

`/etc/network/interfaces`

Configuración existente:

```text
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug enp0s3
iface enp0s3 inet dhcp
iface enp0s3 inet6 auto
```

La configuración original de enp0s3 se conserva.

La directiva source permite incorporar archivos
adicionales desde interfaces.d.

### 5.2 Interfaz Host-Only

Se utiliza un archivo independiente:

`/etc/network/interfaces.d/enp0s8`

Para crearlo o editarlo:

```bash
sudo nano /etc/network/interfaces.d/enp0s8
```

Contenido:

```text
# Host-Only interface - Genesis Lab
auto enp0s8
iface enp0s8 inet static
    address 192.168.56.20/24
```

Descripción:

- auto: incluye la interfaz en la activación
  automática durante el arranque.
- iface: declara la configuración de la interfaz.
- inet: identifica la familia IPv4.
- static: establece direccionamiento estático.
- address: define la dirección y el prefijo.

No se configura un gateway en esta interfaz.

### 5.3 Aplicar la configuración

```bash
sudo ifup enp0s8
```

Se activa específicamente la interfaz nueva,
sin reiniciar el servicio de red completo.

Este procedimiento minimiza el riesgo de
interrumpir la sesión SSH establecida mediante NAT.

No es necesario repetirlo si enp0s8 ya se
encuentra configurada y activa.

### 5.4 Validación

```bash
ip -br addr
```

Resultado IPv4 esperado:

```text
enp0s3    UP    10.0.2.15/24
enp0s8    UP    192.168.56.20/24
```

---

## 6. Enrutamiento

### 6.1 Consultar la tabla de rutas

```bash
ip route
```

Rutas principales observadas:

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 1002
10.0.2.0/24 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 1002
192.168.56.0/24 dev enp0s8 proto kernel scope link src 192.168.56.20
```

| Destino | Tipo de ruta | Interfaz |
|---|---|---|
| 0.0.0.0/0 | Predeterminada | enp0s3 |
| 10.0.2.0/24 | Directamente conectada | enp0s3 |
| 192.168.56.0/24 | Directamente conectada | enp0s8 |

La red Host-Only no requiere un gateway para
comunicarse con dispositivos de su propia subred.

La salida hacia redes que no coincidan con rutas
más específicas utiliza la ruta predeterminada.

### 6.2 Verificar la selección de rutas

```bash
ip route get 192.168.56.1
```

Resultado:

```text
192.168.56.1 dev enp0s8 src 192.168.56.20
```

Consultar un destino externo:

```bash
ip route get 8.8.8.8
```

Resultado:

```text
8.8.8.8 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

Estos resultados corresponden a la selección
de rutas realizada por el sistema operativo.

Por sí solos no demuestran que el destino
sea alcanzable.

---

## 7. Resolución DNS

### 7.1 Configuración actual

```bash
cat /etc/resolv.conf
```

Durante la validación se observaron los
siguientes servidores DNS:

```text
nameserver 192.168.100.1
nameserver fd17:625c:f037:2::3
```

Esta configuración se genera dinámicamente
a partir de la información de red recibida.

El servidor IPv4 192.168.100.1 corresponde
al router de la red física del host.

### 7.2 Validación de resolución

```bash
dig www.google.com
```

Resultado observado:

- Status: NOERROR.
- Registros A recibidos.
- Servidor consultado: 192.168.100.1.

### 7.3 Configuración futura

Cuando SRV-AD-01 se encuentre operativo,
se modificará la estrategia de resolución DNS.

El servidor Debian utilizará el DNS del dominio:

`192.168.56.10`

Active Directory proporcionará resolución de
nombres internos y deberá permitir la resolución
externa mediante su configuración DNS.

Esta modificación permanece pendiente.

Consultar:

[Time and DNS](time-dns.md)

---

## 8. Validaciones de conectividad

### 8.1 Comunicación hacia el host

Desde Debian:

```bash
ping -c 4 192.168.56.1
```

### 8.2 Comunicación hacia Debian

Desde PowerShell:

```powershell
ping 192.168.56.20
```

### 8.3 Conectividad externa

Desde Debian:

```bash
ping -c 4 8.8.8.8
```

### 8.4 Tabla de vecinos

```bash
ip neigh
```

Permite consultar las asociaciones entre las
direcciones de red de los vecinos y sus
direcciones de capa de enlace.

Se comprobó la asociación entre
192.168.56.1 y la dirección MAC del
adaptador Host-Only de Windows.

### 8.5 Consideraciones sobre el firewall

Durante las pruebas iniciales, Windows podía
alcanzar Debian mediante ICMP, pero Debian
no obtenía respuesta ICMP desde Windows.

El inconveniente se resolvió mediante una
regla de firewall específica para el laboratorio.

No fue necesario deshabilitar el firewall
de Windows ni modificar la tabla de rutas.

El diagnóstico se documenta en:

[Linux server networking troubleshooting](../../03-troubleshooting-and-operations/linux-server-networking.md)

---

## 9. Administración remota mediante SSH

Desde Windows:

```powershell
Test-NetConnection 192.168.56.20 -Port 22
```

Resultado observado:

```text
TcpTestSucceeded : True
```

Establecer una sesión SSH directa:

```powershell
ssh denis@192.168.56.20
```

Antes de aceptar una nueva clave de host,
verificar su huella digital mediante un
canal previamente confiable.

Desde Debian:

```bash
echo "$SSH_CONNECTION"
```

Esta variable permite identificar las direcciones
y los puertos de ambos extremos de la sesión.

Se comprobó que la conexión utiliza:

- Origen: 192.168.56.1.
- Destino: 192.168.56.20.
- Puerto de destino: TCP 22.

La administración habitual puede realizarse
mediante Host-Only, sin depender del reenvío
de puertos NAT.

El acceso NAT existente se conserva
temporalmente como alternativa.

---

## 10. Validación de persistencia

Se realizó un apagado controlado y un nuevo
arranque de SRV-LNX-01.

Después del arranque se verificó nuevamente:

```bash
ip -br addr
ip route
ping -c 4 192.168.56.1
ping -c 4 8.8.8.8
dig www.google.com
```

Resultados obtenidos:

| Verificación | Resultado |
|---|---|
| Interfaz NAT | Operativa |
| Interfaz Host-Only | Operativa |
| IP estática | Persistente |
| Ruta predeterminada | Correcta |
| ICMP hacia el host | 0% de pérdida |
| ICMP hacia Internet | 0% de pérdida |
| Resolución DNS | NOERROR |
| SSH directo | Operativo |

La configuración persistió después de un
ciclo completo de apagado y arranque.

---

## 11. Estado final

- [x] Interfaces de red identificadas.
- [x] Mecanismo de gestión de red identificado.
- [x] Configuración NAT conservada.
- [x] Interfaz Host-Only configurada.
- [x] Direccionamiento estático persistente.
- [x] Tabla de rutas validada.
- [x] Conectividad interna validada.
- [x] Conectividad externa validada.
- [x] Resolución DNS externa validada.
- [x] Administración mediante SSH directo.
- [x] Persistencia después del arranque validada.
- [ ] Integración con DNS de Active Directory.

SRV-LNX-01 dispone de una configuración de red
funcional y persistente que servirá como base
para las siguientes etapas del laboratorio.

---

## Documentación relacionada

- [Network setup](../network-setup.md)
- [VM provisioning](../vm-provisioning.md)
- [Time and DNS](time-dns.md)
- [Hardening](hardening.md)
- [Network topology](../../01-architecture/diagrams/network-topology.md)
