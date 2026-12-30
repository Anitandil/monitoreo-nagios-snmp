# Monitoreo de red con Nagios Core y SNMP

Implementación práctica de un sistema de monitoreo sobre una red doméstica real, desarrollada por iniciativa propia en el marco de la materia **Redes de Oficina (TUARI – UNICEN, 2026)** para profundizar los conceptos vistos en clase, donde se mostró el monitoreo con Grafana utilizado en el datacenter del campus.

**Autora:** Ana Iñiguez

## Qué hace

- Servidor de monitoreo **Nagios Core 4.5.14** compilado desde el código fuente sobre una máquina virtual **Ubuntu Server** (VirtualBox, adaptador en modo puente).
- Agentes **SNMP** (`snmpd`) y consultas con `check_snmp` / `snmpwalk` sobre equipos Linux, Windows y una impresora de red.
- Chequeos de disponibilidad por **ICMP** (`check_ping`) para dispositivos sin soporte SNMP.
- Validación de configuración con `nagios -v` antes de cada reinicio y resolución documentada de incidencias reales de red, permisos y compatibilidad de plugins.

## Stack

Nagios Core · SNMP (v2c, con nota de migración a v3) · Net-SNMP · Ubuntu Server · VirtualBox · Bash · ICMP

## Contenido del repositorio

- `informe.md` — informe técnico completo: marco teórico, diseño, implementación paso a paso, problemas encontrados, resultados y mejoras.
- `capturas/mib-arbol.png` — esquema de la estructura jerárquica de la MIB.

> **Nota sobre privacidad:** las direcciones IP y los nombres de los dispositivos fueron anonimizados en el informe. No se incluyen capturas del panel ni fotos del hardware de la red doméstica, por contener IPs privadas e identificadores de equipos.

## Resultados

Sistema funcionando con **5 hosts activos**: el servidor de monitoreo (self-monitoring), una PC Windows, un equipo Debian, una impresora de red y el router/ONT del proveedor (solo ICMP). Los chequeos de disponibilidad y SNMP quedaron operativos; las limitaciones de cada equipo (por ejemplo, falta de NSClient++ en Windows o ausencia de SNMP en el router del ISP) fueron diagnosticadas y documentadas.

## Próximas mejoras documentadas

- Instalar **NSClient++** en el equipo Windows para habilitar chequeos de CPU, memoria y disco.
- Incorporar gráficos históricos con **Grafana** (o PNP4Nagios) sobre los datos recolectados.
- Migrar la autenticación de **SNMPv2c a SNMPv3**.
- Configurar notificaciones por correo ante caídas de servicios.

## Proyectos relacionados

- [plantas](https://github.com/Anitandil/plantas) — API REST con NestJS, PostgreSQL y Docker.
- [Plantas_Frontend](https://github.com/Anitandil/Plantas_Frontend) — frontend en Angular.
