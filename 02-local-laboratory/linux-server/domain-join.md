# Domain Join — SRV-LNX-01

## Objetivo
Integrar el servidor Debian al dominio Active Directory (corp.local).

## Componentes
- Kerberos
- LDAP
- SSSD
- PAM / NSS

## Proceso
- Configuración de DNS apuntando al DC
- Instalación de paquetes:
  - realmd
  - sssd
  - krb5-user
- Join al dominio

## Validaciones
- id usuario@corp.local
- getent passwd