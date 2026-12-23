# Troubleshooting - Linux Server Networking

## Objetivo

Documentar los problemas de conectividad
identificados durante la implementación del
servidor Debian, sus procedimientos de
diagnóstico y las lecciones aprendidas.

El documento constituye una referencia
operativa para futuras intervenciones.

---

## 1. Alcance

- Interfaces y direccionamiento IP.
- Configuración persistente de red.
- Enrutamiento.
- Resolución ARP.
- Conectividad ICMP.
- Resolución DNS básica.
- Interacción con el firewall del host Windows.

Los problemas específicos de Active Directory,
hardening y administración SSH se documentan
en sus respectivas secciones.

---

## 2. Contexto actual del laboratorio

| Componente | Configuración |
|---|---|
| Host | Windows 11 Pro |
| Servidor | SRV-LNX-01 |
| Sistema operativo invitado | Debian 13 |
| Gestión de red | ifupdown |
| Red interna | 192.168.56.0/24 |
| Dirección del host | 192.168.56.1 |
| Dirección de Debian | 192.168.56.20 |
| Interfaz Host-Only de Debian | enp0s8 |
| Interfaz Host-Only de Windows | Ethernet 2 |

---

# Parte I - Antecedentes históricos

Los siguientes escenarios corresponden a la
documentación de una implementación anterior.

En aquella etapa se trabajó con systemd-networkd.

No deben interpretarse como incidentes reproducidos
o configuraciones vigentes en la reconstrucción
actual del laboratorio.

La configuración actual utiliza ifupdown.

---

## 3. Escenario histórico 1 - Red no persistente

### Síntomas

- Una dirección IP funciona temporalmente.
- La configuración desaparece después de reiniciar.

### Diagnóstico

```bash
ip -br addr
systemctl is-active systemd-networkd
```

### Causa posible

Configuración aplicada únicamente en tiempo
de ejecución, sin una definición persistente.

### Resolución

Identificar el mecanismo responsable de la red
y declarar la configuración utilizando sus
archivos correspondientes.

### Lección aprendida

Una configuración operativa no garantiza
su persistencia después de reiniciar.

---

## 4. Escenario histórico 2 - Gestor de red desconocido

### Síntomas

- La red funciona parcialmente.
- No se conoce qué componente configura las interfaces.

### Diagnóstico

```bash
systemctl is-active networking dhcpcd NetworkManager systemd-networkd
```

### Consideración

El resultado inactive de NetworkManager
y systemd-networkd no demuestra la ausencia
de un mecanismo de gestión de red.

Se debe comprobar también networking.service
y los archivos de configuración existentes.

### Lección aprendida

Identificar el mecanismo activo antes de
introducir otro gestor de red.

---

## 5. Escenario histórico 3 - Cambios inesperados en DNS

### Síntomas

- Cambios en /etc/resolv.conf.
- Problemas de resolución de nombres.

### Diagnóstico

```bash
ls -l /etc/resolv.conf
cat /etc/resolv.conf
```

Cuando se utiliza systemd-resolved:

```bash
resolvectl status
```

### Causas posibles

- Configuración dinámica mediante DHCP.
- Archivos generados por otros servicios.
- Modificaciones manuales incompatibles con
  el mecanismo de gestión existente.

### Lección aprendida

Identificar el componente responsable de
generar la configuración DNS antes de editarla.

Un cambio dinámico de DNS no implica
necesariamente una falla.

---

## 6. Escenario histórico 4 - Múltiples gateways

### Síntomas posibles

- Selección inesperada de rutas.
- Problemas de conectividad.
- Dificultades para alcanzar servicios.

### Diagnóstico

```bash
ip route
ip route get 8.8.8.8
```

### Consideración

La existencia de múltiples rutas predeterminadas
no constituye necesariamente un error.

Puede responder a diseños de redundancia,
métricas o políticas de enrutamiento.

En el diseño actual de Genesis se utiliza una
única salida IPv4 predeterminada mediante NAT.

La interfaz Host-Only no requiere gateway.

### Lección aprendida

Evaluar las rutas según el diseño esperado.

---

## 7. Escenario histórico 5 - Archivos network ambiguos

### Contexto

Escenario específico de systemd-networkd.

### Diagnóstico

```bash
ls -l /etc/systemd/network/ | cat -A
ls -li /etc/systemd/network/
```

### Causas posibles

- Archivos de configuración superpuestos.
- Nombres con caracteres inesperados.
- Configuraciones heredadas.
- Reglas de selección de interfaces ambiguas.

### Resolución

Revisar los archivos, su precedencia y las
condiciones de coincidencia antes de modificar
o eliminar configuraciones.

### Lección aprendida

Mantener una configuración declarativa,
coherente y fácil de interpretar.

---

# Parte II - Incidentes de la reconstrucción actual

## 8. INC-GEN-002 - Windows Firewall ICMP Connectivity

### 8.1 Identificación

| Parámetro | Valor |
|---|---|
| Identificador | INC-GEN-002 |
| Categoría | Networking / Security |
| Componente | Red Host-Only |
| Servicio relacionado | Windows Defender Firewall |
| Protocolo | ICMPv4 |
| Estado | Resuelto |

### 8.2 Descripción del problema

Durante la validación de la red Host-Only
se identificó una diferencia de comportamiento
según el origen de la prueba ICMP.

Desde Windows era posible alcanzar Debian.

Desde Debian no se obtenían respuestas
al ejecutar ping hacia Windows.

### 8.3 Síntomas iniciales

| Origen | Destino | Resultado |
|---|---|---|
| Windows | Debian | Exitoso |
| Debian | Windows | Fallido |
| Debian | Internet | Exitoso |
| Debian | DNS externo | Operativo |

Los resultados indicaban que el problema
no afectaba a toda la conectividad del servidor.

---

## 9. Diagnóstico

### 9.1 Estado de interfaces

Desde Debian:

```bash
ip -br link
ip -br addr
```

Resultado observado:

- enp0s3 operativa.
- enp0s8 operativa.
- Dirección Host-Only: 192.168.56.20/24.

### 9.2 Validación del enrutamiento

```bash
ip route

ip route get 192.168.56.1
```

Resultado relevante:

```text
192.168.56.0/24 dev enp0s8 proto kernel scope link src 192.168.56.20
```

Windows pertenecía a una red directamente
conectada.

No era necesario utilizar un gateway
para alcanzar el destino.

### 9.3 Validación de capa 2

```bash
ip neigh
```

Resultado observado:

```text
192.168.56.1 dev enp0s8 lladdr 0a:00:27:00:00:0a STALE
```

La dirección MAC coincidía con la del
adaptador Host-Only de Windows.

El estado STALE indicaba una entrada conocida
que no había sido confirmada recientemente.

La asociación ARP proporcionaba evidencia
de comunicación previa de capa 2.

### 9.4 Pruebas ICMP

Desde Debian:

```bash
ping -c 4 192.168.56.1
```

Resultado inicial:

- 4 paquetes enviados.
- 0 paquetes recibidos.
- 100% de pérdida.

Desde Windows:

```powershell
ping 192.168.56.20
```

Resultado inicial:

- 4 paquetes enviados.
- 4 paquetes recibidos.
- 0% de pérdida.

Esta diferencia fortaleció la hipótesis
de filtrado direccional de tráfico.

### 9.5 Identificación del perfil de red

Desde PowerShell:

```powershell
Get-NetConnectionProfile -InterfaceAlias "Ethernet 2"
```

Resultado relevante:

```text
NetworkCategory : Public
```

### 9.6 Consultar políticas del firewall

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled,
        DefaultInboundAction,
        DefaultOutboundAction
```

Resultado observado:

| Perfil | Enabled | Inbound | Outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

La política predeterminada bloqueaba
tráfico entrante no autorizado.

### 9.7 Identificar reglas ICMPv4

```powershell
Get-NetFirewallPortFilter `
    -PolicyStore ActiveStore `
    -Protocol ICMPv4 |
    Get-NetFirewallRule |
    Where-Object { $_.Direction -eq "Inbound" } |
    Select-Object Name, DisplayName,
        Enabled, Profile, Action |
    Format-List
```

Se comprobó que las reglas estándar de
entrada ICMP Echo Request estaban
deshabilitadas.

Otras reglas ICMP permanecían habilitadas
para diferentes propósitos.

---

## 10. Causa del incidente

La evidencia era consistente con el bloqueo
de solicitudes ICMP Echo Request entrantes
por las políticas del firewall de Windows.

Tipos de mensajes involucrados:

| Mensaje | Tipo ICMPv4 |
|---|---|
| Echo Request | 8 |
| Echo Reply | 0 |

Windows podía iniciar solicitudes ICMP
hacia Debian y recibir las respuestas
asociadas al tráfico permitido.

Las solicitudes iniciadas desde Debian
requerían una autorización de entrada
en el firewall de Windows.

---

## 11. Resolución aplicada

Se creó una regla específica para permitir
solicitudes ICMP desde Debian hacia el host.

Se mantuvo el firewall habilitado y el
perfil Public de la interfaz Host-Only.

### 11.1 Alcance previsto de la regla

| Parámetro | Valor |
|---|---|
| Name | Genesis-ICMPv4-EchoRequest-In |
| DisplayName | Genesis - Permitir ping desde Debian |
| Direction | Inbound |
| Action | Allow |
| Profile | Public |
| Protocol | ICMPv4 |
| ICMP Type | 8 |
| InterfaceAlias | Ethernet 2 |
| LocalAddress | 192.168.56.1 |
| RemoteAddress | 192.168.56.20 |

### 11.2 Procedimiento reproducible

Ejemplo de creación de la regla con su
nombre definitivo, desde PowerShell
como administrador:

```powershell
New-NetFirewallRule `
    -Name "Genesis-ICMPv4-EchoRequest-In" `
    -DisplayName "Genesis - Permitir ping desde Debian" `
    -Direction Inbound `
    -Action Allow `
    -Protocol ICMPv4 `
    -IcmpType 8 `
    -Profile Public `
    -InterfaceAlias "Ethernet 2" `
    -LocalAddress 192.168.56.1 `
    -RemoteAddress 192.168.56.20 `
    -Enabled True
```

Este ejemplo representa el alcance previsto.

No debe ejecutarse nuevamente cuando
la regla ya existe y es correcta.

### 11.3 Normalización del nombre

La regla se creó inicialmente con el nombre:

Genesis-ICMP4-EchoRequest-In

Posteriormente se normalizó mediante:

```powershell
Rename-NetFirewallRule `
    -Name "Genesis-ICMP4-EchoRequest-In" `
    -NewName "Genesis-ICMPv4-EchoRequest-In"
```

No fue necesario eliminar y recrear la regla.

---

## 12. Validación de la solución

### 12.1 Consultar la regla

```powershell
Get-NetFirewallRule `
    -Name "Genesis-ICMPv4-EchoRequest-In" |
    Select-Object Name, DisplayName,
        Enabled, Profile, Direction, Action |
    Format-List
```

Resultado observado:

```text
Name        : Genesis-ICMPv4-EchoRequest-In
DisplayName : Genesis - Permitir ping desde Debian
Enabled     : True
Profile     : Public
Direction   : Inbound
Action      : Allow
```

### 12.2 Auditoría complementaria de filtros

Para comprobar todos los parámetros
de la regla se pueden consultar:

```powershell
$rule = Get-NetFirewallRule `
    -PolicyStore ActiveStore `
    -Name "Genesis-ICMPv4-EchoRequest-In"

$rule | Get-NetFirewallAddressFilter
$rule | Get-NetFirewallInterfaceFilter
$rule | Get-NetFirewallPortFilter
```

La validación inicial confirmó las propiedades
generales de la regla y su efectividad.

La inspección individual de todos sus filtros
queda documentada como verificación complementaria.

### 12.3 Repetir la prueba original

Desde Debian:

```bash
ping -c 4 192.168.56.1
```

Resultado posterior:

- 4 paquetes enviados.
- 4 paquetes recibidos.
- 0% de pérdida.

La comunicación ICMP bidireccional quedó
operativa.

No fue necesario modificar las interfaces,
el direccionamiento ni las rutas.

El resultado fortalece la identificación
del firewall como causa del incidente.

---

## 13. Prevención y reversión

Las reglas del firewall deben limitarse
al alcance requerido por cada servicio.

No se recomienda deshabilitar completamente
el firewall para resolver problemas ICMP.

Si fuera necesario revertir temporalmente
la intervención:

```powershell
Disable-NetFirewallRule `
    -Name "Genesis-ICMPv4-EchoRequest-In"
```

Para habilitar nuevamente la regla:

```powershell
Enable-NetFirewallRule `
    -Name "Genesis-ICMPv4-EchoRequest-In"
```

Estos procedimientos de reversión se documentan
como referencia y no fueron ejecutados.

---

## 14. Lecciones aprendidas

- Una interfaz UP no garantiza conectividad
  hacia todos los destinos.
- La resolución ARP no demuestra que una
  aplicación o protocolo esté permitido.
- Una prueba ICMP debe interpretarse según
  su origen, destino y dirección.
- La ausencia de respuesta ICMP no demuestra
  necesariamente una falla de red.
- El firewall puede permitir tráfico iniciado
  localmente y bloquear solicitudes entrantes.
- Las reglas deben limitarse a los protocolos
  y dispositivos necesarios.
- El cambio mínimo reduce el impacto operativo.
- La validación posterior debe reproducir
  la prueba que originó el incidente.

---

## 15. Criterios de cierre

- [x] Interfaces verificadas.
- [x] Direccionamiento validado.
- [x] Selección de rutas comprobada.
- [x] Resolución ARP verificada.
- [x] Perfil de firewall identificado.
- [x] Políticas de entrada verificadas.
- [x] Reglas ICMP analizadas.
- [x] Regla específica creada.
- [x] Conectividad bidireccional validada.
- [x] Firewall mantenido operativo.

**Estado del incidente: Resuelto.**

---

## Documentación relacionada

- [Network Setup](../02-local-laboratory/network-setup.md)
- [Debian Networking](../02-local-laboratory/linux-server/networking.md)
- [Initial Configuration](../02-local-laboratory/linux-server/initial-configuration.md)
- [Network Topology](../01-architecture/diagrams/network-topology.md)

## Referencias

- [Microsoft Learn - New-NetFirewallRule](https://learn.microsoft.com/powershell/module/netsecurity/new-netfirewallrule)
- [Microsoft Learn - Get-NetFirewallAddressFilter](https://learn.microsoft.com/powershell/module/netsecurity/get-netfirewalladdressfilter)
- [Microsoft Learn - Get-NetFirewallPortFilter](https://learn.microsoft.com/powershell/module/netsecurity/get-netfirewallportfilter)
