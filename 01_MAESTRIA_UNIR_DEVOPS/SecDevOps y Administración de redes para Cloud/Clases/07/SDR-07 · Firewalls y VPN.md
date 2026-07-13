# 🎓 Firewalls y VPN
---

## 🧠 Notas en tiempo real

### 🔹 Objetivo

| Idea clave | Desarrollo rápido |
| ---------- | ----------------- |
| objetivo   | Seguridad en el acceso remoto y protección de redes.<br><br>Objetivos principales:<br>- permitir accesos remotos desde redes no seguras<br>- proteger la información y recursos internos<br>- controlar y restringir accesos según políticas definidas |

### 🔹 Firewall

| Idea clave                | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| concepto                  | Un **firewall** es un sistema que controla el acceso entre una red protegida y redes externas o públicas.<br>Se ubica normalmente en la interconexión entre ambas redes.<br>Puede ofrecer servicios adicionales como autenticación o control de acceso para usuarios remotos.<br>![[Firewall.png]]                                                                                   |
| política de seguridad red | Antes de configurar un firewall se debe definir una **política de seguridad**:<br>- identificar recursos a proteger<br>- identificar amenazas y riesgos<br>- definir uso permitido de los recursos<br>- establecer quién puede acceder<br>- definir acciones ante violaciones de seguridad<br><br>Las políticas se implementan mediante **reglas** en dispositivos de red. |
| tipos de firewall         | Existen dos grandes categorías:<br><br>**1. Firewalls de filtrado (Filters)**<br>- Packet Filters<br>- Stateful Packet Filters<br><br>**2. Firewalls Proxy**<br>- Application-Level Gateway<br>- Circuit-Level Gateway<br><br>Su capacidad depende de la capa de red o aplicación en la que operen.                                                                           |
| packet filters            | Trabajan principalmente en **capa de red y transporte**.<br>Inspeccionan paquetes individualmente mediante reglas basadas en:<br>- IP origen<br>- IP destino<br>- protocolo (TCP/UDP)<br>- puerto origen/destino<br><br>Ventajas:<br>- simples<br>- rápidos<br>- fáciles de implementar en routers<br><br>Limitaciones:<br>- menor seguridad<br>- poca inspección del contenido<br>- susceptibles a falsificación o evasión (ej. IP spoofing o ICMP tunneling). |
| stateful packet filters   | Realizan inspección con **seguimiento del estado de conexión**.<br>Trabajan sobre TCP observando procesos como:<br>- SYN / SYN-ACK<br>- FIN / ACK<br>- RST<br><br>Mantienen tablas con conexiones activas y eliminan estados inactivos tras cierto tiempo.<br>Proporcionan mayor seguridad que filtros simples.                                                            |
| proxy                     | Actúa como intermediario entre clientes y servidores.<br>Redirige solicitudes según políticas de seguridad.<br><br>Puede operar en:<br>- capa de aplicación → **Application-Level Gateway**<br>- capa de transporte/sesión → **Circuit-Level Gateway**                                                                                                                      |
| application-level gateway | Examina tráfico en capas superiores (aplicación).<br>Mayor inspección → mayor seguridad → mayor procesamiento.<br><br>Puede:<br>- analizar contenido completo<br>- ocultar información interna<br>- aplicar reglas específicas por protocolo<br><br>Ejemplo:<br>- permitir `GET` en FTP<br>- bloquear `PUT` en FTP                                                         |
| circuit-level gateway     | Valida sesiones TCP/UDP antes de permitir comunicación.<br>Opera cercano a la **capa de sesión/transporte**.<br><br>Características:<br>- participa en establecimiento de conexión<br>- mantiene tabla de sesiones válidas<br>- bloquea tráfico no autorizado<br>- el tráfico siempre pasa por el gateway                                                                |
| arquitectura del firewall | Puede incluir múltiples zonas:<br>- **red perimetral externa** → límite con redes públicas<br>- **red perimetral interna** → recursos que requieren protección adicional                                                                                                                                                                                                        |
| Dual-homed Host           | Arquitectura con **dos interfaces de red (NIC)**:<br>- NIC1 → red no confiable o Internet<br>- NIC2 → red protegida<br><br>Todo el tráfico atraviesa este host y no existe comunicación directa entre redes.<br>![[Dual-homed Host.png]]                                                                                                                                         |
| Screened host             | Arquitectura basada en **bastion host + screening router**.<br><br>**Bastion Host:**<br>- conectado a red privada<br>- único expuesto a Internet<br>- suele actuar como Application-Level Gateway<br>- equipo más expuesto → requiere mayor protección<br><br>**Screening Router:**<br>- actúa como Packet Filter<br>- impide acceso directo Internet → red privada<br><br>![[Screened Host.png]] |
| Screened Subnet           | Arquitectura con **dos routers**:<br>- router externo<br>- router interno<br><br>Entre ambos se ubica una red perimetral.<br>Incluso si se compromete el bastion host, la red privada continúa protegida por un nivel adicional de seguridad.<br>![[Screened Subnet.png]]                                                                                                    |
| DMZ                       | **Demilitarized Zone (DMZ)**.<br>Zona intermedia donde se ubican servidores accesibles desde Internet (web, correo, DNS).<br><br>Características:<br>- accesible desde Internet<br>- separada de la red privada<br>- limita impacto ante compromisos de seguridad<br><br>Puede implementarse con **Screened Host** o **Screened Subnet**.<br>![[DMZ.png]] |

---

## ⭐ Puntos importantes

- Un firewall implementa políticas de seguridad mediante reglas.
- Packet Filters y Stateful Filters trabajan en red/transporte.
- Los proxies inspeccionan tráfico y actúan como intermediarios.
- Las arquitecturas firewall aumentan seguridad mediante segmentación.
- La DMZ protege la red interna aislando servicios públicos.
- El bastion host suele ser el punto más expuesto y crítico.

---

## ❓ Dudas

- ¿Cuál es la diferencia práctica entre Packet Filter y Stateful Firewall?
- ¿Por qué un proxy ofrece mayor seguridad pero mayor procesamiento?
- ¿Qué riesgos existen si un bastion host es comprometido?
- ¿Cuándo conviene implementar una DMZ?
- ¿Qué ventajas ofrece Screened Subnet frente a Screened Host?
- ¿Por qué los firewalls modernos combinan múltiples técnicas?

---

## 🔗 Conexiones (muy importante)

- **Los firewalls operan sobre las capas de red/transporte** → packet filters usan IP/puertos/TCP → [[SDR-04 · Fundamentos de redes 2]] (capa de red), [[SDR-05 · Capa de transporte]] (transporte).
- **Stateful filters ↔ 3-way handshake (SYN/ACK)** → siguen el estado TCP → [[SDR-05 · Capa de transporte]].
- **ALG (proxy) ↔ capa de aplicación** → filtran HTTP/FTP → [[SDR-06 · Capa de aplicación]].
- **Continúa en [[SDR-07 · Firewalls y VPN]]** ([[SDR-08 · Firewalls y VPN]]) → VPN, IPSec e **iptables**, y su aplicación en AWS → [[SDR-09 · Firewalls y VPN — aplicación en AWS]].
- **DMZ / bastion host / segmentación** → seguridad de infraestructura de DevSecOps → [[SDR-02 · Seguridad en DevOps (DevSecOps)]].
- **Firewall en cloud ↔ Security Groups de AWS** → mismo control de puertos/IPs → [[CDC-10 · Introducción a AWS]].
- **IDS/IPS ↔ detección de intrusiones** → [[SDR-02 · Seguridad en DevOps (DevSecOps)]] (Seguridad en DevOps).

---

## 🧾 Resumen rápido

Los firewalls controlan el acceso entre redes mediante políticas de seguridad y reglas de filtrado. Existen filtros simples, firewalls con estado y proxies, así como arquitecturas como Dual-Homed Host, Screened Host, Screened Subnet y DMZ, todas orientadas a proteger recursos internos y controlar accesos externos.