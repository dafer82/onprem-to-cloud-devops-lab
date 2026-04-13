# Network setup – VirtualBox (NAT + Host-Only)

## Objetivo
Configurar la red base del laboratorio en VirtualBox para:

- Mantener conectividad a Internet desde las VMs (actualizaciones/descargas) mediante **NAT**
- Crear una red interna controlada entre VMs y host mediante **Host-Only**

Este esquema evita exponer servicios críticos (ej. Active Directory) a la red física.

---

## 1. Diseño de red del laboratorio

### Redes utilizadas
- **NAT**
  - Propósito: salida a Internet desde las VMs
  - Observación: VirtualBox provee conectividad NAT automáticamente a cada VM configurada con este tipo de adaptador

- **Host-Only (vboxnet0)**
  - Propósito: red interna del laboratorio (LAN simulada)
  - Segmento: `192.168.56.0/24`
  - IP del host (adaptador host-only): `192.168.56.1`
  - DHCP: **OFF** (se usarán IPs estáticas)

---

## 2. Crear la red Host-Only (vboxnet0)

### 2.1 Crear adaptador Host-Only
En VirtualBox:

1. `File` → `Tools` → `Host Network Manager`
2. Crear una red Host-Only:
   - Nombre: `vboxnet0`
   - IPv4 Address (host): `192.168.56.1`
   - IPv4 Network Mask: `255.255.255.0`
   - DHCP Server: **Disabled**

> Nota: si ya existe `vboxnet0`, no crear una nueva. Ajustar la existente.

---

## 3. Validaciones en el host (Windows 11)

### 3.1 Verificar adaptador creado
En PowerShell:

```powershell
Get-NetAdapter | Where-Object Name -Like "*VirtualBox*" | Select-Object Name, Status, LinkSpeed
```

### 3.2 Verificar IP del adaptador Host-Only

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object IPAddress -Like "192.168.56.*"
 ```

---

## 4. Consideraciones por interfaz de red

Cada máquina virtual contará con dos interfaces de red:

- **Interfaz NAT**
  - Propósito: salida a Internet
  - Dirección IP: asignada por VirtualBox (DHCP)
  - Gateway: presente
  - DNS: no utilizado para resolución interna del laboratorio

- **Interfaz Host-Only**
  - Propósito: red interna del laboratorio
  - Dirección IP: estática
  - Gateway: **no configurado**
  - DNS: controlado por Active Directory (en fases posteriores)

Esta separación evita:
- Problemas de resolución DNS
- Registro incorrecto de IPs en Active Directory
- Rutas ambiguas en entornos híbridos

---

## 5. Resultado esperado

Al finalizar esta configuración:

- Existe un adaptador Host-Only funcional (`192.168.56.1/24`)
- DHCP se encuentra deshabilitado en la red interna
- Las VMs podrán:
  - Acceder a Internet mediante NAT
  - Comunicarse entre sí mediante Host-Only
- La arquitectura de red es consistente con lo definido en `01-architecture`

---

## Relación con arquitectura

Esta configuración implementa el modelo de red definido en:
`01-architecture/diagrams/network-topology.md`

Manteniendo separación entre:
- red interna (Host-Only)
- acceso externo (NAT)