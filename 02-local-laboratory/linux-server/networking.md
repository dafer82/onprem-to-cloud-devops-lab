# Debian Networking Configuration

## Objetivo
Establecer una configuración de red persistente, predecible y controlada para el servidor Debian del laboratorio on-premise, sirviendo como base para:
- Integración con Active Directory
- Sincronización de tiempo
- Hardening posterior
- Escenarios híbridos (on-prem / cloud)

## Contexto
El servidor Debian se ejecuta como máquina virtual con dos interfaces de red:
- NAT → salida a Internet (DHCP)
- Host-Only → red interna del laboratorio (IP fija)

Durante la instalación base no se definió una red persistente, por lo cual fue necesario identificar y declarar explícitamente el gestor de red.

## Auditoría inicial

Previo a la configuración de red, se realizará una auditoría del sistema para:
- Identificar interfaces de red disponibles
- Determinar el gestor de red activo (systemd-networkd / NetworkManager)
- Validar configuración actual (DHCP / rutas / DNS)

Esta etapa permitirá definir una configuración persistente y coherente con el entorno del laboratorio.

---

## Configuración esperada

### Interfaz NAT
- Asignación: DHCP
- Gateway: presente
- DNS: externo (durante esta etapa)

### Interfaz Host-Only
- IP: 192.168.56.20
- Subnet: 255.255.255.0
- Gateway: no configurado
- DNS: 192.168.56.10 (Domain Controller)

---

## Consideraciones
- Se evita configurar múltiples gateways
- La resolución DNS interna será gestionada por Active Directory
- Esta configuración permite separar tráfico interno y externo

































































```bash
ip -br link
ip -br addr
systemctl is-active NetworkManager
systemctl is-active systemd-networkd
```

Resultado observado:

- Interfaces físicas detectadas (`enp0s3`, `enp0s8`)
- NetworkManager inactivo
- systemd-networkd inicialmente inactivo
- Configuración de red no persistente

La auditoría inicial confirmó que el sistema contaba con conectividad básica, pero sin un gestor de red activo ni configuración declarativa, lo que implicaba un estado no persistente.

## Decisión de diseño

Se selecciona systemd-networkd como único gestor de red porque:
- Es declarativo y reproducible
- Adecuado para servidores
- Permite control explícito de IP, rutas y DNS
- Evita comportamientos implícitos de NetworkManager

## Estado final

- Gestor de red: systemd-networkd
- Red declarativa y persistente
- DNS controlado
- Entorno listo para los siguientes pasos del laboratorio