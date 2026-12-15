# Cisco IOS Switch: Hardening Inicial y SVI Dual-Stack (VLAN 99)

![Platform](https://img.shields.io/badge/Platform-Cisco%20IOS%2016.3.2%20(Catalyst%203650)-1BA0D7?style=flat-square&logo=cisco)
![Course](https://img.shields.io/badge/CCNA%202-Switching%2C%20Routing%20%26%20Wireless-2EA44F?style=flat-square)
![Stack](https://img.shields.io/badge/Protocol-Dual--Stack%20IPv4%20%2F%20IPv6-00BCEB?style=flat-square)

Implementación práctica de aprovisionamiento y aseguramiento básico de un conmutador multicapa/capa 2 Cisco IOS en modo físico (**PTPM**). El laboratorio cubre la auditoría inicial del dispositivo, migración de la interfaz administrativa desde la `VLAN 1` nativa hacia una **SVI dedicada (`VLAN 99`)** con direccionamiento **Dual-Stack (IPv4 e IPv6)**, control de acceso en consola y líneas VTY, y pruebas de conectividad extremo a extremo.

---

## Tabla de Direccionamiento

| Dispositivo | Interfaz | Dirección IPv4 / Máscara | Dirección IPv6 Unicast Global | Dirección IPv6 Link-Local | Gateway Predeterminado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S1** | `VLAN 99` (SVI) | `192.168.1.2 /24` | `2001:db8:acad:1::2 /64` | `fe80::2` | `192.168.1.1` |
| **PC-A** | `FastEthernet0` | `192.168.1.10 /24` | `2001:db8:acad:1::10 /64` | Auto | `192.168.1.1` / `fe80::1` |

---

## Fases de Implementación

### Parte 1: Cableado Físico y Auditoría de Estado Base
1. **Conexión inicial por consola:** Al tratarse de un equipo sin configuración previa (`startup-config is not present` en NVRAM), el primer acceso se realiza físicamente mediante cable de consola (`RS-232` a puerto `Console`), ya que el equipo carece de dirección IP y credenciales para sesiones remotas.
2. **Inspección de Capa 1, 2 y 3:**
   * En estado predeterminado, los 28 puertos GigabitEthernet (`Gig1/0/1-24` y `Gig1/1/1-4`) pertenecen a la `VLAN 1` (`default`).
   * Conectar el cable directo Ethernet a `Gig1/0/6` levanta el estado físico y el protocolo de línea del puerto (`up/up`), pero la SVI `VLAN 1` permanece en `administratively down` hasta ejecutar `no shutdown`, y sin procesamiento IPv4 hasta asignar una dirección IP.

### Parte 2: Hardening y Migración de Gestión a `VLAN 99`
* **Seguridad local:** Desactivación de búsqueda DNS ante comandos mal escritos (`no ip domain-lookup`), cifrado fuerte MD5 Type 5 para modo privilegiado (`enable secret`), ofuscación Type 7 para claves en texto plano (`service password-encryption`) y aviso legal previo al login (`banner motd`).
* **Aislamiento de SVI (`VLAN 99`):** Creación de una VLAN de administración separada de la `VLAN 1` por defecto para reducir exposición ante conexiones en puertos no configurados. La interfaz virtual `VLAN 99` pasa a estado `up/up` únicamente cuando se le asignan puertos físicos activos (`interface range GigabitEthernet1/0/1 - 24`).
* **Enrutamiento entre subredes:** Configuración de `ip default-gateway 192.168.1.1` para permitir que el switch responda paquetes de administración provenientes de redes remotas detrás de un router.
* **Control de líneas:** Protección con contraseña (`login`) y sincronización de mensajes de consola (`logging synchronous`) en `line console 0` para evitar interrupciones al tipear comandos, junto con habilitación de acceso remoto en `line vty 0 15`.

### Parte 3: Verificación de Conectividad y Persistencia
* **Pruebas ICMPv4 e ICMPv6:** Ejecución de `ping 192.168.1.2` y `ping 2001:db8:acad:1::2` desde `PC-A` con **0 % de pérdida de paquetes**.
* **Administración remota y despliegue:** Acceso remoto mediante cliente Telnet desde `PC-A` hacia la SVI `192.168.1.2`, guardado de configuración activa hacia NVRAM (`copy running-config startup-config`) y retiro del cable de consola para operación en producción.
* **Nota de seguridad (Próximo paso):** Telnet transmite credenciales y comandos en texto plano; en entornos productivos y en el siguiente laboratorio de esta serie se reemplaza por **SSHv2** (`transport input ssh`) con generación de claves RSA.

---

## Evidencia de Ejecución

* **Topología física en Rack y Mesa:** [`img/01-physical-rack-topology.png`](img/01-physical-rack-topology.png)
* **Verificación Dual-Stack IPv4/IPv6:** [`img/02-dualstack-ping-verification.png`](img/02-dualstack-ping-verification.png)
* **Validación de laboratorio al 100 %:** [`img/03-lab-completion-100.png`](img/03-lab-completion-100.png)

---

## Scripts del Laboratorio
* [`configs/S1-lab-1.1.7-por-partes.cfg`](configs/S1-lab-1.1.7-por-partes.cfg): Secuencia completa de comandos Cisco IOS organizada por bloques funcionales.
