# Monitoreo de red doméstica

## Implementación de un sistema de monitoreo con Nagios Core y SNMP

**Materia:** Redes de Oficina · TUARI – UNICEN · 2026  
**Autora:** Ana Iñiguez  
**Nota:** proyecto realizado por iniciativa propia sobre una red doméstica real, para profundizar los conceptos de monitoreo vistos en clase (donde se mostró el monitoreo con Grafana del datacenter del campus). Direcciones IP y nombres de dispositivos se encuentran anonimizados.

---

## 1. Introducción y objetivos

El presente trabajo documenta la implementación de un sistema de monitoreo de red doméstica, utilizado como banco de pruebas para aplicar los conceptos de la materia Redes de Oficina. El objetivo general es comprender e implementar en la práctica dos tecnologías centrales del monitoreo de infraestructuras de red: el protocolo **SNMP** (Simple Network Management Protocol) y el sistema de monitoreo **Nagios Core**.

Objetivos específicos:

- Instalar y configurar Nagios Core en un servidor Linux dedicado.
- Instalar y configurar SNMP en distintos tipos de dispositivos de la red (servidor Linux, PC con Windows, impresora de red).
- Integrar los chequeos SNMP dentro de Nagios mediante el plugin `check_snmp`.
- Sumar dispositivos adicionales sin soporte SNMP (router) utilizando chequeos de disponibilidad por ICMP (ping).
- Diagnosticar y resolver los problemas reales que surgieron durante la implementación.

A diferencia de un entorno de laboratorio simulado, el proyecto se desarrolló íntegramente sobre dispositivos reales de una red doméstica, lo que permitió enfrentar problemas genuinos de configuración, conectividad y compatibilidad.

---

## 2. Marco teórico

### 2.1 Monitoreo de red

El monitoreo es la supervisión automatizada y continua de recursos, servicios y condiciones de una red o sistema, con el fin de detectar y anticipar problemas. Sus objetivos principales son detectar fallas o degradaciones antes que los usuarios, anticiparse a incidentes críticos y mantener un registro histórico de la salud de los sistemas.

Existen distintas técnicas de chequeo: consultas activas (el monitor simula ser un cliente para verificar un servicio), chequeos pasivos (el propio servicio informa su estado) y el uso de agentes (software instalado en el host que reporta métricas). El enfoque puede ser proactivo o reactivo. Este proyecto combinó ambos: chequeos activos de disponibilidad (ping) y consultas activas de estado interno mediante agentes SNMP.

### 2.2 Nagios Core

Nagios Core es un sistema de monitoreo de infraestructura de código abierto. Sus objetos monitoreables centrales son:

- **Host:** todo componente conectado a la red mediante IP que se desea monitorear (servidores, switches, routers, PCs, impresoras, etc.).
- **Service:** recurso o servicio ofrecido por un host, con el que está intrínsecamente relacionado.

El demonio de Nagios chequea hosts y servicios a través de plugins, ejecutándolos localmente o consultando recursos remotos. Tres formas principales de chequear un host remoto:

- **SSH:** conexión por cada servicio a chequear; requiere relación de confianza mediante clave pública y puede generar sobrecarga por la apertura repetida de conexiones.
- **check_nrpe:** una única conexión que solicita varios plugins en simultáneo; requiere el demonio NRPE y los plugins instalados en el host remoto (típicamente Linux/Unix).
- **check_nt:** una única conexión orientada a hosts Windows; requiere NSClient++, que expone métricas de CPU, memoria, espacio en disco, procesos y servicios.

Además, Nagios permite monitorear servicios públicos (HTTP, PING) sin modificar el host monitoreado. En este proyecto la consulta SNMP se utilizó de forma equivalente: se consulta al agente SNMP del dispositivo desde el servidor Nagios, sin requerir SSH ni NRPE.

La configuración se organiza en archivos de texto plano: el archivo principal (`nagios.cfg`), los archivos de recursos (macros definidas por el usuario) y los archivos de definición de objetos (hosts, servicios, grupos, contactos y comandos). Los comandos utilizan macros con formato `$NOMBRE$` (por ejemplo `$HOSTADDRESS$`) reemplazadas por Nagios al ejecutar cada chequeo, lo que permite reutilizar un mismo comando en distintos hosts.

### 2.3 SNMP (Simple Network Management Protocol)

SNMP es un protocolo para el intercambio de información entre dispositivos de red, utilizado para supervisar, operar y diagnosticar una red o sistema. Transporta sus mensajes sobre **UDP, puerto 161**, y define tres componentes:

- **Dispositivo administrado:** hardware o software con agente SNMP (router, switch, servidor, estación de trabajo, impresora).
- **Agente:** software que traduce la información del dispositivo a un formato compatible y mantiene su estado y estadísticas locales.
- **NMS (Network Management Station):** recibe y procesa la información de los agentes. En este proyecto, el servidor Nagios mediante el plugin `check_snmp`.

El funcionamiento sigue un modelo requerimiento-respuesta. Cada característica específica de un dispositivo (por ejemplo, uso de CPU o tiempo de actividad) se denomina **objeto administrado** y se identifica mediante un **OID** (Object Identifier), un identificador numérico jerárquico. El conjunto de objetos se organiza en la **MIB** (Management Information Base), una estructura jerárquica en forma de árbol.

![Estructura jerárquica de la MIB](capturas/mib-arbol.png)

El acceso a los datos se controla mediante comunidades: `public` otorga acceso de solo lectura y `private` lectura/escritura. Es recomendable cambiar estos valores por defecto en entornos de producción. SNMPv1 y SNMPv2c no cifran los datos y su autenticación se limita a la comunidad, por lo que resultan adecuados solo para redes controladas como este banco de pruebas. **SNMPv3** incorpora autenticación (MD5, SHA) y cifrado, y es la opción recomendada en producción.

---

## 3. Diseño de la red de laboratorio

El laboratorio se armó sobre una red doméstica real con cinco dispositivos:

| Dispositivo (anonimizado) | IP | Rol | Método de monitoreo |
| --- | --- | --- | --- |
| Servidor Nagios (VM Ubuntu Server) | `192.168.1.X1` | Servidor de monitoreo (manager) | SNMP + PING (self-monitoring) |
| PC con Windows 11 | `192.168.1.X2` | Host monitoreado | SNMP + PING |
| Impresora de red | `192.168.1.X3` | Host monitoreado | SNMP + PING |
| Router / ONT del ISP | `192.168.1.1` | Infraestructura de red | PING únicamente |
| Netbook con Debian | `192.168.1.X4` | Host monitoreado | SNMP + PING |

El servidor Nagios se instaló sobre una máquina virtual con **Ubuntu Server** utilizando VirtualBox con adaptador de red en modo **Puente (Bridged)**, de forma que obtuviera una IP propia dentro de la red local y fuera alcanzable por el resto de los dispositivos, como si fuera un equipo físico más.

Nagios Core se instaló **compilado desde el código fuente (versión 4.5.14)** en `/usr/local/nagios/`, siguiendo la guía oficial del proyecto.

---

## 4. Implementación paso a paso

### 4.1 Instalación y configuración de SNMP en el servidor Ubuntu

Se instaló el agente `snmpd` y las herramientas cliente `snmp` en la VM del servidor Nagios, para validar el protocolo antes de extenderlo a otros dispositivos:

```bash
sudo apt update
sudo apt install snmpd snmp -y
```

Se editó `/etc/snmp/snmpd.conf` para que escuchara en todas las interfaces de red (no solo localhost) y se verificó la comunidad de solo lectura `public`. Tras reiniciar el servicio se validó con:

```bash
snmpwalk -v2c -c public localhost
```

La salida devolvió múltiples líneas de información del sistema, confirmando el funcionamiento del agente.

### 4.2 Integración de SNMP en Nagios

Se agregó un servicio en `localhost.cfg` para consultar el tiempo de actividad (`uptime`) vía SNMP con el plugin `check_snmp`:

```cfg
define service {
    use                     local-service
    host_name               localhost
    service_description     SNMP Uptime
    check_command           check_snmp!-o 1.3.6.1.2.1.1.3.0 -C public
}
```

Este patrón (definición de host + servicio con `check_snmp`) se replicó luego para cada dispositivo nuevo de la red.

### 4.3 Incorporación de la PC con Windows 11

Se instaló SNMP como característica del sistema operativo mediante PowerShell (como administrador), ya que en esta versión de Windows la opción gráfica tradicional no está disponible:

```powershell
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "SNMP.WMIProvider~~~~0.0.1.0"
```

Luego se configuró la comunidad `public` con acceso de solo lectura desde `services.msc`, autorizando paquetes únicamente desde la IP del servidor Nagios. Finalmente se completó la definición del host en `windows.cfg` y se activó ese archivo en la configuración principal, donde se encontraba comentado.

### 4.4 Incorporación de la impresora de red y el router

La impresora se incorporó editando la plantilla `printer.cfg` y validando la configuración. Se confirmó con `snmpwalk` que exponía información por SNMP; el plugin específico para impresoras HP (`check_hpjd`) no resultó compatible, por lo que se reemplazó por una consulta SNMP genérica de uptime, igual a la de los demás dispositivos.

El router/ONT del proveedor de Internet no expone SNMP ni permite configuración avanzada, por lo que se monitoreó únicamente mediante `check_ping`, obteniendo disponibilidad y latencia.

### 4.5 Problemas encontrados durante la implementación

Al tratarse de una red doméstica real surgieron varios inconvenientes:

| Problema | Causa | Solución |
| --- | --- | --- |
| Conectividad intermitente (ping y SNMP colgados) | Suspensión de pantalla de la notebook y fluctuaciones normales del Wi-Fi doméstico | Se identificó como comportamiento esperado del dispositivo; no requirió cambios en Nagios |
| `check_snmp` fallaba con *"Plugin timed out"* usando `sysUpTime.0` | Faltaban las bases MIB en el sistema para traducir nombres simbólicos a OID | Se utilizó el OID numérico directo (`1.3.6.1.2.1.1.3.0`) en lugar del nombre |
| Servicios de CPU, memoria y disco en Windows en `CRITICAL` | Requieren el agente NSClient++, no instalado en este proyecto | Se documentó como mejora pendiente |

La resolución se apoyó en un enfoque metódico: aislar variables probando cada componente por separado (red, autenticación SNMP, sintaxis de configuración) antes de asumir una causa, y validar siempre la configuración con `nagios -v` antes de reiniciar el servicio.

---

## 5. Resultados

Al finalizar, el sistema cuenta con **cinco hosts activos**:

| Host | PING | SNMP | Observaciones |
| --- | --- | --- | --- |
| localhost (servidor) | OK | OK | Swap Usage en CRITICAL (VM sin swap habilitado) |
| PC Windows | OK | OK | Servicios NSClient++ en CRITICAL (agente no instalado, documentado) |
| Impresora de red | OK | OK | `check_hpjd` reemplazado por consulta SNMP genérica |
| Router / ONT del ISP | OK | N/A | Sin soporte SNMP (equipo administrado por el ISP) |
| Netbook Debian | OK | OK | Sin observaciones adicionales |

---

## 6. Conclusiones

El proyecto permitió aplicar de forma integral los conceptos teóricos de monitoreo de redes, enfrentando problemas reales sobre una infraestructura doméstica y heterogénea (un servidor Linux, una PC Windows, una impresora de red y un router de un proveedor de Internet).

Principales aprendizajes:

- Arquitectura agente-manager de SNMP y su integración práctica con Nagios mediante `check_snmp`.
- Importancia de la validación incremental de la configuración (`nagios -v`) antes de cada reinicio.
- Enfoque de diagnóstico metódico: aislar variables (red, autenticación, sintaxis) para identificar la causa raíz en lugar de asumir la primera hipótesis.
- Limitaciones reales de SNMP en entornos domésticos: no todos los dispositivos lo soportan y algunos requieren agentes adicionales para métricas detalladas.

### Mejoras futuras

- Instalar **NSClient++** en la PC Windows para habilitar chequeos avanzados (CPU, memoria, disco).
- Incorporar gráficos históricos de los datos SNMP mediante **PNP4Nagios o Grafana**.
- Migrar la autenticación de **SNMPv2c a SNMPv3**.
- Sumar equipos adicionales de la red para ampliar la cobertura.
- Configurar notificaciones por correo electrónico ante caídas de servicios.

---

## 7. Referencias

- Nagios Enterprises, LLC. (2026). *Nagios Core Documentation*. https://www.nagios.org
- Net-SNMP Project. (2026). *Net-SNMP Documentation*. http://www.net-snmp.org
- IETF. *RFC 1157 — A Simple Network Management Protocol (SNMP)*.
