# Cisco IOS Switch: Hardening Inicial, SVI Dual-Stack (VLAN 99) y SSHv2

![Platform](https://img.shields.io/badge/Platform-Cisco%20IOS%2016.3.2%20(Catalyst%203650)-1BA0D7?style=flat-square&logo=cisco)
![Domain](https://img.shields.io/badge/Networking-Switching%20%26%20VLAN%20Security-2EA44F?style=flat-square)
![Stack](https://img.shields.io/badge/Protocol-Dual--Stack%20IPv4%20%2F%20IPv6-00BCEB?style=flat-square)
![Security](https://img.shields.io/badge/Remote%20Access-SSHv2%20Hardened-0A66C2?style=flat-square)

Guía técnica y scripts modulares de configuración para el aprovisionamiento inicial, aseguramiento (*hardening*) y administración remota cifrada de un conmutador Cisco IOS. El proyecto cubre la auditoría del estado base del equipo, la migración de la interfaz administrativa desde la `VLAN 1` nativa hacia una **SVI dedicada (`VLAN 99`)** con direccionamiento **Dual-Stack (IPv4 e IPv6)**, las pruebas de conectividad extremo a extremo y el reemplazo definitivo de Telnet por **SSHv2**.

---

## Tabla de Direccionamiento

| Dispositivo | Interfaz | Dirección IPv4 / Máscara | Dirección IPv6 Unicast Global | Dirección IPv6 Link-Local | Gateway Predeterminado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S1** | `VLAN 99` (SVI) | `192.168.1.2 /24` | `2001:db8:acad:1::2 /64` | `fe80::2` | `192.168.1.1` |
| **PC-A** | `FastEthernet0` | `192.168.1.10 /24` | `2001:db8:acad:1::10 /64` | Auto | `192.168.1.1` / `fe80::1` |

---

## Scripts de Configuración por Etapas — Fase 1 (Lab 1.1.7)

La configuración base está dividida en tres archivos independientes dentro de la carpeta [`Configs/`](Configs) para facilitar su aplicación progresiva y validación en cada etapa:

| Etapa | Archivo | Función Técnica |
| :--- | :--- | :--- |
| **Tanda 1** | [`Configs/01-lab1.1.7-svi-vlan1-audit.cfg`](Configs/01-lab1.1.7-svi-vlan1-audit.cfg) | Inspección de `running-config`, NVRAM, estado de puertos en `VLAN 1` y prueba de activación de SVI predeterminada. |
| **Tanda 2** | [`Configs/02-lab1.1.7-hardening-vlan99-dualstack.cfg`](Configs/02-lab1.1.7-hardening-vlan99-dualstack.cfg) | Hardening local (`enable secret`, `service password-encryption`, `banner motd`), creación de `VLAN 99` Dual-Stack, asignación de puertos `Gig1/0/1-24`, `ip default-gateway` y control de acceso en `console 0` y `vty 0 15`. |
| **Tanda 3** | [`Configs/03-lab1.1.7-verification-and-save.cfg`](Configs/03-lab1.1.7-verification-and-save.cfg) | Diagnóstico de interfaces IPv4/IPv6, auditoría de tabla MAC y guardado persistente en NVRAM (`copy running-config startup-config`). |

---

## Arquitectura de Seguridad y Operación

1. **Aislamiento de Administración (`VLAN 99`):** En estado de fábrica, todos los puertos físicos de un switch Cisco pertenecen a la `VLAN 1`. Migrar la SVI de gestión hacia una VLAN dedicada (`VLAN 99`) evita que cualquier equipo conectado a un puerto sin configurar alcance directamente la interfaz de administración.
2. **Activación Lógica de SVI:** Una interfaz virtual de switch (`interface vlan 99`) permanece en estado `down` aunque se ejecute `no shutdown` hasta que al menos un puerto físico activo sea asignado a dicha VLAN (`switchport access vlan 99`).
3. **Coexistencia Dual-Stack (IPv4 / IPv6):** Configuración simultánea de dirección IPv4 privada (`RFC 1918`), dirección IPv6 Unicast Global de documentación (`RFC 3849`) y dirección `Link-Local` estática (`fe80::2`) para gestión en el enlace local.
4. **Enrutamiento de Gestión (`ip default-gateway`):** Definición de puerta de enlace predeterminada en Capa 2 para permitir que el switch responda tráfico administrativo proveniente de subredes remotas detrás de un router.
5. **Cifrado de Administración Remota (`SSHv2`):** El acceso mediante Telnet se emplea únicamente en la Fase 1 para validar conectividad inicial y se reemplaza en la Fase 2 por **SSHv2** (`transport input ssh`) con claves RSA de 1024 bits.

---

## Topología Física y Configuración del Host

Implementación del switch `S1` en rack, cableado estructurado hacia `PC-A` y asignación de direccionamiento Dual-Stack (IPv4 e IPv6) en la interfaz de red del equipo:

![Topología Física y Configuración IP de PC-A](01-physical-rack-topology.jpeg)

## Prerrequisitos de Cableado y Ejecución en Terminal (CLI)

Antes de ejecutar cualquiera de los scripts de la carpeta `Configs/`, es indispensable realizar correctamente las conexiones físicas entre el host de administración (`PC-A`) y el conmutador (`S1`):

1. **Conexión de Administración Inicial (Consola):** Conectar un cable de consola desde el puerto **RS-232** de `PC-A` hacia el puerto **Console** de `S1`. Este enlace permite el acceso inicial fuera de banda cuando el switch aún no posee dirección IP ni servicios remotos activos.
2. **Conexión de Red (Ethernet):** Conectar un cable directo de cobre (*Copper Straight-Through*) desde la interfaz **FastEthernet0** de `PC-A` hacia el puerto **GigabitEthernet1/0/6** de `S1` para habilitar el tráfico de datos y la gestión remota contra la SVI (`VLAN 99`).

Una vez verificado el enlace físico y abierta la sesión de **Terminal** en `PC-A` (9600 bps), se aplican las configuraciones por etapas:

![Ejecución de Configuración y Verificación CLI en Terminal](Config-terminal-scrip.jpeg)

## Verificación de Conectividad Dual-Stack

Validación mediante pruebas ICMPv4 (`ping 192.168.1.2`) e ICMPv6 (`ping 2001:db8:acad:1::2`) desde `PC-A` hacia la SVI `VLAN 99` del switch `S1` con **0 % de pérdida de paquetes**:

![Verificación de Conectividad Dual-Stack IPv4 e IPv6](02-dualstack-ping-verification.jpeg)

---

## Auditoría de Configuración y Validación Técnica (27/27)

Comprobación integral de parámetros de Capa 1, Capa 2, Capa 3 (IPv4/IPv6), enrutamiento de gestión y control de acceso en consola y líneas VTY (**27/27 ítems validados**):

![Auditoría y Validación de Parámetros del Switch](03-assessment-verification.jpg)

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

---

## Auditoría de Hardware y Sistema (`show` Commands)

Resultados obtenidos durante la inspección inicial y final del conmutador **Cisco Catalyst 3650** mediante consola CLI:

| Comando Ejecutado | Parámetro Auditado | Resultado Verificado |
| :--- | :--- | :--- |
| `show version` | Versión de IOS, imagen y MAC base | IOS `16.3.2` · Imagen `CAT3K_CAA-UNIVERSALK9` · MAC `00:60:2F:DE:17:2D` |
| `dir flash:` | Archivo binario en memoria Flash | `cat3k_caa-universalk9.16.03.02.SPA.bin` |
| `show running-config` | Puertos físicos y líneas virtuales | **28 interfaces GigabitEthernet** (`Gig1/0/1-24`, `Gig1/1/1-4`) · Líneas VTY `0 4` (hasta `0 15`) |
| `show startup-config` | Configuración persistente en NVRAM | `startup-config is not present` (equipo limpio de fábrica) |
| `show interface gig1/0/6` | Estado físico, velocidad y dúplex | `up / up (connected)` · `Full-duplex, 100Mb/s` · MAC física independiente |
| `show vlan` | VLAN predeterminada | `VLAN 1` (`default`), estado `active`, tipo Ethernet estándar (`enet`) |
| `show interface vlan 99` | Estado y ancho de banda de SVI | `up / up` · Ancho de banda `100000 Kbit` (**100 Mbps**) |

---

## Puntos Clave de la Práctica y Reflexión Técnica

- **¿Por qué iniciar por Consola y no por red?** Un switch sin configuración en NVRAM carece de dirección IP y credenciales, por lo que requiere acceso físico fuera de banda (`RS-232` a `Console`) antes de habilitar la gestión remota.
- **Comportamiento de una SVI (`VLAN 1` vs. `VLAN 99`):** Conectar un cable levanta la interfaz física, pero una SVI permanece apagada hasta ejecutar `no shutdown` y requiere al menos un puerto físico activo asignado (`Gig1/0/1-24`) para pasar a estado `up/up`.
- **¿Por qué migrar fuera de la `VLAN 1`?** Todos los puertos de fábrica pertenecen a la `VLAN 1`; mover la administración a `VLAN 99` aísla el tráfico de gestión frente a conexiones no autorizadas en puertos sin configurar.
- **Control de acceso en líneas (`login` y `vty`):** El comando `login` exige contraseña al iniciar sesión (sin contraseña en `vty`, el switch bloquea el acceso remoto), mientras que `logging synchronous` evita que los mensajes del sistema interrumpan los comandos al escribir.
- **Protección de credenciales y persistencia:** `service password-encryption` cifra las claves en texto plano dentro de `running-config` antes de guardarlas en NVRAM (`copy running-config startup-config`).
- **Cierre de Seguridad (Telnet vs. SSHv2):** En la Fase 1 se habilita Telnet únicamente para comprobar conectividad remota contra la SVI; en la Fase 2 se deshabilita por completo (`transport input ssh`) para evitar el envío de credenciales en texto sin cifrar y asegurar las sesiones mediante **SSHv2**.
- **Comprobación de conectividad (`ping`):** En la primera prueba ICMPv4/ICMPv6 desde `PC-A`, el primer paquete puede perderse mientras se resuelve la dirección MAC mediante ARP/NDP; los paquetes siguientes responden con **0 % de pérdida**.

---

## Resumen del Laboratorio (CCNA 2)

Esta práctica replicada en Cisco Packet Tracer abarca el aprovisionamiento inicial (*hardening*), migración de SVI a **VLAN 99 Dual-Stack (IPv4/IPv6)**, enrutamiento de gestión (`ip default-gateway`) y validación remota de un switch Cisco IOS. Los scripts de la carpeta [`Configs/`](Configs) permiten ejecutar cada fase de forma ordenada y reproducible.

> **Nota de Seguridad — Telnet vs. SSH:**  
> En este laboratorio se habilita **Telnet** en las líneas VTY únicamente para validar conectividad remota contra la SVI. En redes de producción, Telnet se descarta porque transmite contraseñas y comandos en texto sin cifrar; como buena práctica de ciberseguridad (implementada en el siguiente laboratorio), se reemplaza por **SSHv2** (`transport input ssh`).

| **Fase 2 (Lab 1.3.6)** | [`Configs/04-lab1.3.6-sshv2-config.cfg`](Configs/04-lab1.3.6-sshv2-config.cfg) | **Acceso Remoto Seguro (SSHv2):** Cifrado de claves, dominio `netacad.pka`, par RSA de `1024` bits, usuario local `administrator` y bloqueo de Telnet en `vty 0 15`. |

---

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

