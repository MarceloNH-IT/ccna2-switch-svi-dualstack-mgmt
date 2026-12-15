# Cisco IOS Switch: Hardening Inicial, SVI Dual-Stack (VLAN 99) y SSHv2

![Platform](https://img.shields.io/badge/Platform-Cisco%20IOS%2016.3.2%20(Catalyst%203650)-1BA0D7?style=flat-square&logo=cisco)
![Domain](https://img.shields.io/badge/Networking-Switching%20%26%20VLAN%20Security-2EA44F?style=flat-square)
![Stack](https://img.shields.io/badge/Protocol-Dual--Stack%20IPv4%20%2F%20IPv6-00BCEB?style=flat-square)
![Security](https://img.shields.io/badge/Remote%20Access-SSHv2%20Hardened-0A66C2?style=flat-square)

Guía técnica y scripts modulares de configuración para el aprovisionamiento inicial, aseguramiento (*hardening*) y administración remota cifrada de un conmutador Cisco IOS.

El proyecto cubre:

- Auditoría del estado base del equipo.
- Migración de la interfaz administrativa desde la `VLAN 1` nativa hacia una **SVI dedicada (`VLAN 99`)** con direccionamiento **Dual-Stack (IPv4 e IPv6)**.
- Pruebas de conectividad extremo a extremo.
- Reemplazo definitivo de Telnet por **SSHv2**.

---

## Índice

1. [Tabla de direccionamiento](#tabla-de-direccionamiento)
2. [Fase 1: Hardening y SVI Dual-Stack (Lab 1.1.7)](#fase-1--hardening-y-svi-dual-stack-lab-117)
3. [Arquitectura de seguridad y operación](#arquitectura-de-seguridad-y-operación)
4. [Topología física y prerrequisitos](#topología-física-y-prerrequisitos)
5. [Verificación de conectividad Dual-Stack](#verificación-de-conectividad-dual-stack)
6. [Auditoría de configuración (27/27)](#auditoría-de-configuración-2727)
7. [Fase 2: Acceso remoto seguro con SSHv2 (Lab 1.3.6)](#fase-2--acceso-remoto-seguro-con-sshv2-lab-136)
8. [Auditoría de hardware y sistema](#auditoría-de-hardware-y-sistema)
9. [Puntos clave y reflexión técnica](#puntos-clave-y-reflexión-técnica)

---

## Tabla de direccionamiento

| Dispositivo | Interfaz | IPv4 / Máscara | IPv6 Unicast Global | IPv6 Link-Local | Gateway predeterminado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S1** | `VLAN 99` (SVI) | `192.168.1.2 /24` | `2001:db8:acad:1::2 /64` | `fe80::2` | `192.168.1.1` |
| **PC-A** | `FastEthernet0` | `192.168.1.10 /24` | `2001:db8:acad:1::10 /64` | Automática | `192.168.1.1` / `fe80::1` |

---

## Fase 1: Hardening y SVI Dual-Stack (Lab 1.1.7)

La configuración base está dividida en tres archivos independientes dentro de la carpeta [`Configs/`](Configs/) para facilitar su aplicación progresiva y su validación en cada etapa.

| Etapa | Archivo | Función técnica |
| :--- | :--- | :--- |
| **Tanda 1** | [`01-lab1.1.7-svi-vlan1-audit.cfg`](Configs/01-lab1.1.7-svi-vlan1-audit.cfg) | Inspección de `running-config`, NVRAM, estado de puertos en `VLAN 1` y prueba de activación de la SVI predeterminada. |
| **Tanda 2** | [`02-lab1.1.7-hardening-vlan99-dualstack.cfg`](Configs/02-lab1.1.7-hardening-vlan99-dualstack.cfg) | Hardening local (`enable secret`, `service password-encryption`, `banner motd`), creación de `VLAN 99` Dual-Stack, asignación de puertos `Gig1/0/1-24`, `ip default-gateway` y control de acceso en `console 0` y `vty 0 15`. |
| **Tanda 3** | [`03-lab1.1.7-verification-and-save.cfg`](Configs/03-lab1.1.7-verification-and-save.cfg) | Diagnóstico de interfaces IPv4/IPv6, auditoría de la tabla MAC y guardado persistente en NVRAM (`copy running-config startup-config`). |

---

## Arquitectura de seguridad y operación

1. **Aislamiento de administración (`VLAN 99`):** en estado de fábrica, todos los puertos físicos de un switch Cisco pertenecen a la `VLAN 1`. Migrar la SVI de gestión a una VLAN dedicada evita que un equipo conectado a un puerto sin configurar alcance directamente la interfaz de administración.
2. **Activación lógica de la SVI:** una interfaz virtual (`interface vlan 99`) permanece en estado `down` aunque se ejecute `no shutdown`, hasta que al menos un puerto físico activo sea asignado a esa VLAN (`switchport access vlan 99`).
3. **Coexistencia Dual-Stack (IPv4 / IPv6):** configuración simultánea de una dirección IPv4 privada (RFC 1918), una dirección IPv6 Unicast Global de documentación (RFC 3849) y una dirección Link-Local estática (`fe80::2`) para gestión en el enlace local.
4. **Enrutamiento de gestión (`ip default-gateway`):** puerta de enlace predeterminada para que el switch responda tráfico administrativo proveniente de subredes remotas detrás de un router.
5. **Cifrado de administración remota (SSHv2):** Telnet se emplea únicamente en la Fase 1 para validar la conectividad inicial y se reemplaza en la Fase 2 por **SSHv2** (`transport input ssh`) con claves RSA de 1024 bits.

---

## Topología física y prerrequisitos

Implementación del switch `S1` en rack, cableado hacia `PC-A` y asignación de direccionamiento Dual-Stack en la interfaz de red del equipo:

![Topología física y configuración IP de PC-A](01-physical-rack-topology.jpeg)

Antes de ejecutar cualquiera de los scripts de [`Configs/`](Configs/), realizar las conexiones físicas entre el host de administración (`PC-A`) y el conmutador (`S1`):

1. **Conexión de administración inicial (consola):** cable de consola desde el puerto **RS-232** de `PC-A` hacia el puerto **Console** de `S1`. Este enlace da acceso fuera de banda mientras el switch aún no tiene dirección IP ni servicios remotos activos.
2. **Conexión de red (Ethernet):** cable directo de cobre (*Copper Straight-Through*) desde **FastEthernet0** de `PC-A` hacia **GigabitEthernet1/0/6** de `S1`, para habilitar el tráfico de datos y la gestión remota contra la SVI (`VLAN 99`).

Con el enlace físico verificado y la sesión de **Terminal** abierta en `PC-A` (9600 bps), se aplican las configuraciones por etapas:

![Ejecución de configuración y verificación CLI en Terminal](Config-terminal-scrip.jpeg)

---

## Verificación de conectividad Dual-Stack

Pruebas ICMPv4 (`ping 192.168.1.2`) e ICMPv6 (`ping 2001:db8:acad:1::2`) desde `PC-A` hacia la SVI `VLAN 99` de `S1`, con **0 % de pérdida de paquetes**:

![Verificación de conectividad Dual-Stack IPv4 e IPv6](02-dualstack-ping-verification.jpeg)

---

## Auditoría de configuración (27/27)

Comprobación integral de parámetros de Capa 1, Capa 2, Capa 3 (IPv4/IPv6), enrutamiento de gestión y control de acceso en consola y líneas VTY (**27/27 ítems validados**):

![Auditoría y validación de parámetros del switch](03-assessment-verification.jpg)

---

## Fase 2: Acceso remoto seguro con SSHv2 (Lab 1.3.6)

Complementando el aprovisionamiento base (Lab 1.1.7), esta fase reemplaza el acceso administrativo de prueba por Telnet mediante **SSH versión 2**, garantizando el cifrado de credenciales y comandos en tránsito.

> **Nota:** el Lab 1.3.6 utiliza una topología propia (`PC1` y la red `10.10.10.0/24`), distinta del direccionamiento de la Fase 1.

### Scripts modulares

| Etapa | Archivo | Función técnica |
| :--- | :--- | :--- |
| **Tanda 4** | [`04-lab1.3.6-ssh-crypto-setup.cfg`](Configs/04-lab1.3.6-ssh-crypto-setup.cfg) | Bloqueo de búsquedas DNS (`no ip domain-lookup`), cifrado de claves locales (`service password-encryption`), dominio `netacad.pka` y generación de par **RSA de 1024 bits**. |
| **Tanda 5** | [`05-lab1.3.6-sshv2-vty-hardening.cfg`](Configs/05-lab1.3.6-sshv2-vty-hardening.cfg) | Habilitación exclusiva de **SSHv2** (`ip ssh version 2`), credencial local (`username administrator secret cisco`) y bloqueo de Telnet (`transport input ssh` en `line vty 0 15`). |
| **Tanda 6** | [`06-lab1.3.6-ssh-audit-save.cfg`](Configs/06-lab1.3.6-ssh-audit-save.cfg) | Auditoría de servidor y sesiones cifradas (`show ip ssh`, `show ssh`) y respaldo persistente en NVRAM (`copy running-config startup-config`). |

### Validación de cifrado y bloqueo de Telnet

1. **Rechazo de conexiones en texto plano:** al intentar `telnet 10.10.10.2` desde `PC1`, el switch deniega el acceso porque `telnet` fue eliminado de las líneas virtuales.
2. **Sesión administrativa cifrada:** ingreso remoto exitoso con `ssh -l administrator 10.10.10.2` sobre **SSHv2**, auditoría del túnel activo y validación **100 %** completada.

![Configuración y validación de acceso remoto seguro SSHv2 - Lab 1.3.6](04-lab1.3.6-sshv2-verification.jpg)

---

## Auditoría de hardware y sistema

Resultados de la inspección inicial y final del conmutador **Cisco Catalyst 3650** mediante consola CLI:

| Comando | Parámetro auditado | Resultado verificado |
| :--- | :--- | :--- |
| `show version` | Versión de IOS, imagen y MAC base | IOS `16.3.2` · Imagen `CAT3K_CAA-UNIVERSALK9` · MAC `00:60:2F:DE:17:2D` |
| `dir flash:` | Binario en memoria Flash | `cat3k_caa-universalk9.16.03.02.SPA.bin` |
| `show running-config` | Puertos físicos y líneas virtuales | **28 interfaces GigabitEthernet** (`Gig1/0/1-24`, `Gig1/1/1-4`) · Líneas VTY `0 4` (hasta `0 15`) |
| `show startup-config` | Configuración persistente en NVRAM | `startup-config is not present` (equipo limpio de fábrica) |
| `show interface gig1/0/6` | Estado físico, velocidad y dúplex | `up / up (connected)` · `Full-duplex, 100Mb/s` · MAC física independiente |
| `show vlan` | VLAN predeterminada | `VLAN 1` (`default`), estado `active`, tipo `enet` |
| `show interface vlan 99` | Estado y ancho de banda de la SVI | `up / up` · Ancho de banda `100000 Kbit` (**100 Mbps**) |

---

## Puntos clave y reflexión técnica

- **¿Por qué iniciar por consola y no por red?** Un switch sin configuración en NVRAM carece de dirección IP y credenciales, por lo que requiere acceso físico fuera de banda (`RS-232` a `Console`) antes de habilitar la gestión remota.
- **Comportamiento de una SVI (`VLAN 1` vs. `VLAN 99`):** conectar un cable levanta la interfaz física, pero la SVI permanece apagada hasta ejecutar `no shutdown` y requiere al menos un puerto físico activo asignado (`Gig1/0/1-24`) para pasar a `up/up`.
- **¿Por qué migrar fuera de la `VLAN 1`?** Todos los puertos de fábrica pertenecen a la `VLAN 1`; mover la administración a la `VLAN 99` aísla el tráfico de gestión frente a conexiones no autorizadas en puertos sin configurar.
- **Control de acceso en líneas (`login` y `vty`):** `login` exige contraseña al iniciar sesión (sin contraseña en `vty`, el switch bloquea el acceso remoto), y `logging synchronous` evita que los mensajes del sistema interrumpan los comandos mientras se escriben.
- **Protección de credenciales y persistencia:** `service password-encryption` cifra las claves en texto plano dentro de `running-config`; luego se guardan en NVRAM con `copy running-config startup-config`.
- **Cierre de seguridad (Telnet vs. SSHv2):** en la Fase 1 se habilita Telnet solo para comprobar conectividad contra la SVI; en la Fase 2 se deshabilita por completo (`transport input ssh`) para evitar el envío de credenciales sin cifrar.
- **Comprobación de conectividad (`ping`):** en la primera prueba ICMPv4/ICMPv6 desde `PC-A`, el primer paquete puede perderse mientras se resuelve la dirección MAC mediante ARP/NDP; los siguientes responden con **0 % de pérdida**.

---

## Fase 2 — Acceso Remoto Seguro: Migración a SSHv2 (Lab 1.3.6)

Complementando el aprovisionamiento base del conmutador (Lab 1.1.7), esta segunda fase reemplaza el acceso administrativo de prueba por Telnet mediante **SSH versión 2**, garantizando el cifrado extremo a extremo de credenciales y comandos en tránsito.

### Scripts Modulares — Fase 2 (`Configs/`)

| Etapa | Archivo de Configuración | Función Técnica |
| :--- | :--- | :--- |
| **Tanda 4** | [`Configs/04-lab1.3.6-ssh-crypto-setup.cfg`](Configs/04-lab1.3.6-ssh-crypto-setup.cfg) | Bloqueo de búsquedas DNS (`no ip domain-lookup`), cifrado de claves locales (`service password-encryption`), dominio `netacad.pka` y generación de par **RSA de 1024 bits**. |
| **Tanda 5** | [`Configs/05-lab1.3.6-sshv2-vty-hardening.cfg`](Configs/05-lab1.3.6-sshv2-vty-hardening.cfg) | Habilitación exclusiva de **SSHv2** (`ip ssh version 2`), creación de credencial local (`username administrator secret cisco`) y bloqueo de Telnet (`transport input ssh` en `line vty 0 15`). |
| **Tanda 6** | [`Configs/06-lab1.3.6-ssh-audit-save.cfg`](Configs/06-lab1.3.6-ssh-audit-save.cfg) | Auditoría de servidor y sesiones cifradas (`show ip ssh`, `show ssh`) y respaldo persistente en NVRAM (`copy running-config startup-config`). |

### Validación de Cifrado y Bloqueo de Telnet

1. **Rechazo de conexiones en texto plano:** Al intentar reconectar mediante `telnet 10.10.10.2` desde `PC1`, el switch deniega el acceso al haberse eliminado `telnet` de las líneas virtuales.
2. **Sesión administrativa cifrada:** Ingreso remoto exitoso mediante `ssh -l administrator 10.10.10.2` sobre **SSHv2**, auditoría de túnel activo y validación **100 %** completada:

![Configuración y Validación de Acceso Remoto Seguro SSHv2 - Lab 1.3.6](04-lab1.3.6-sshv2-verification.jpg)

