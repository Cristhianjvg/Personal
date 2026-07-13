# 🎓 Fundamentos de redes 2

> Tema 3 · Capa de red — IP, enrutamiento, NAT, VPN y subredes

---

## 🧠 Notas en tiempo real

### 🔹Capa de red  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| función | encargada del direccionamiento lógico y encaminamiento de paquetes entre redes |  
| objetivo | permitir comunicación entre dispositivos incluso si están en redes diferentes |  
| direccionamiento lógico | utiliza direcciones IP para identificar origen y destino |  
| diferencia IP y MAC | IP identifica ubicación lógica dentro de una red, MAC identifica físicamente al dispositivo |  
| ejemplo IP y MAC | una persona puede cambiar de casa (IP) pero sigue siendo la misma persona (MAC) |  
| gateway | si un dispositivo necesita comunicarse fuera de su red local, envía el tráfico al gateway |  
| router | dispositivo encargado de reenviar paquetes entre redes |  
| tabla de rutas | contiene información sobre redes destino y siguiente salto |  
| comunicación | permite interconectar múltiples redes heterogéneas |  
| encapsulamiento | la capa de red encapsula los datos en paquetes IP |  
  
---  
  
### 🔹Tipos de direcciones de red  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| unicast | comunicación dirigida a un único host |  
| multicast | comunicación dirigida a un grupo específico de dispositivos |  
| broadcast | comunicación enviada a todos los dispositivos de una red |  
| anycast | comunicación enviada al host más cercano de un grupo |  
| uso multicast | streaming de audio y video |  
| uso broadcast | descubrimiento de dispositivos en red |  
  
---  
  
### 🔹Algoritmos de enrutamiento  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| objetivo | determinar la mejor ruta para enviar paquetes |  
| rutas estáticas | configuradas manualmente por el administrador |  
| rutas dinámicas | actualizadas automáticamente mediante protocolos |  
| shortest path | selecciona la ruta con menor número de saltos |  
| flooding | reenvía paquetes por todas las interfaces disponibles |  
| problema flooding | genera tráfico duplicado y sobrecarga de red |  
| TTL | número máximo de saltos permitidos para un paquete |  
| distance vector | cada router comparte con vecinos sus mejores rutas |  
| link state | cada router conoce la topología completa y calcula el mejor camino |  
| costo | criterio utilizado para determinar eficiencia de una ruta |  
| convergencia | tiempo necesario para actualizar rutas en toda la red |  
  
---
### 🔹Interconexión de redes  
  
| Idea clave        | Desarrollo rápido                                          |     |
| ----------------- | ---------------------------------------------------------- | --- |
| concepto          | permite que un paquete atraviese diferentes tipos de redes |     |
| capa de enlace    | maneja tecnologías específicas como Ethernet o Wi-Fi       |     |
| capa de red       | abstrae diferencias entre redes subyacentes                |     |
| protocolos enlace | Ethernet, MPLS, IEEE 802.11                                |     |
| objetivo          | lograr interoperabilidad entre redes heterogéneas          |     |
| ejemplo           | internet conecta millones de redes distintas               |     |
![[Pasted image 20260511121515.png]]

---

### 🔹Túneles y VPN  
  
| Idea clave  | Desarrollo rápido                                 |     |
| ----------- | ------------------------------------------------- | --- |
| túneles     | encapsular un protocolo dentro de otro            |     |
| objetivo    | transportar tráfico de manera segura o compatible |     |
| ejemplo     | IPv6 encapsulado sobre IPv4                       |     |
| VPN         | crea túneles seguros a través de internet         |     |
| ventaja VPN | privacidad y acceso remoto seguro                 |     |
| uso común   | empresas y acceso remoto de usuarios              |     |
![[Pasted image 20260511122025.png]]

---

### 🔹Fragmentación de paquetes  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| MTU | tamaño máximo de transmisión permitido en una red |  
| Ethernet | normalmente utiliza MTU de 1500 bytes |  
| fragmentación | dividir paquetes grandes en fragmentos más pequeños |  
| objetivo | adaptar paquetes al tamaño permitido por la red |  
| DF (Do Not Fragment) | evita que routers fragmenten paquetes |  
| problema | demasiada fragmentación reduce rendimiento |  
  
---

### 🔹Protocolos de capa de red  
  
| Idea clave        | Desarrollo rápido                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------- |
| ARP               | traduce direcciones IP en direcciones MAC<br>![[Pasted image 20260511122654.png]]         |
| tabla ARP         | almacena correspondencias IP ↔ MAC                                                        |
| importancia ARP   | permite comunicación dentro de la red local                                               |
| ICMP              | protocolo de control y diagnóstico                                                        |
| ping              | utiliza ICMP Echo y Echo Reply                                                            |
| utilidad ICMP     | detectar conectividad y errores de red                                                    |
| IP                | protocolo principal de encaminamiento de paquetes<br>![[Pasted image 20260511122957.png]] |
| funcionamiento IP | servicio no orientado a conexión                                                          |
| conmutación       | IP utiliza conmutación de paquetes                                                        |
| PDU               | unidad de datos llamada datagrama IP                                                      |
  
---


### 🔹Direccionamiento IPv4  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| tamaño | 32 bits (4 bytes) |  
| estructura | identificador de red + identificador de host |  
| máscara de red | define qué parte corresponde a red y host |  
| bits 1 | identifican la red |  
| bits 0 | identifican hosts |  
| ejemplo máscara | 255.255.255.0 |  
| limitación | número limitado de direcciones disponibles |  
  
---


  ### 🔹NAT (Network Address Translation)  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| concepto | técnica que traduce direcciones IP privadas a públicas |  
| objetivo | ahorrar direcciones IPv4 públicas |  
| IP privada | utilizada dentro de redes internas |  
| IP pública | utilizada para comunicación en internet |  
| funcionamiento | el router NAT reemplaza IP privada por IP pública |  
| ventaja | múltiples dispositivos comparten una sola IP pública |  
| problema | complica algunas conexiones directas |  
  
---

### 🔹Direccionamiento IPv6  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| tamaño | 128 bits (16 bytes) |  
| ventaja principal | enorme cantidad de direcciones disponibles |  
| mejoras | elimina broadcast y optimiza eficiencia |  
| autoconfiguración | dispositivos pueden obtener dirección automáticamente |  
| seguridad | mejor soporte para IPsec |  
| transición | muchas redes aún dependen parcialmente de IPv4 |  
| compatibilidad | coexistencia mediante túneles y traducciones |

---  
  
### 🔹CIDR y subredes  
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| CIDR | método flexible de asignación de redes |  
| notación | ejemplo: 192.168.1.0/24 |  
| subredes | división de redes grandes en redes más pequeñas |  
| objetivo | optimizar uso de direcciones IP |  
| beneficio | mejora administración y seguridad |

---  
## ⭐ Puntos importantes  
  
- La capa de red trabaja con direccionamiento lógico mediante IP.  
- El gateway permite salir de la red local.  
- Los routers utilizan tablas de rutas para reenviar paquetes.  
- IPv4 utiliza 32 bits, mientras IPv6 utiliza 128 bits.  
- NAT permite compartir una IP pública entre varios dispositivos.  
- ICMP se usa para diagnóstico de red.  
- ARP relaciona direcciones IP con direcciones MAC.  
- VPN utiliza túneles para conexiones seguras.  
- La fragmentación ocurre cuando un paquete supera el MTU.  
  
---  
  
## ❓ Dudas

- ¿Cuál es la diferencia entre *distance vector* y *link state* en enrutamiento?
- ¿Por qué NAT complica las conexiones entrantes directas?
- ¿Qué ventaja real aporta IPv6 frente a IPv4 + NAT?

---

## 🔗 Conexiones (muy importante)

- **Continúa el modelo por capas**: enlace ([[SDR-03 · Fundamentos de redes 1]]) → **red** (esta nota) → transporte ([[SDR-05 · Capa de transporte]]).
- **IP / subredes / CIDR** → base del direccionamiento en la nube (VPC, subredes de AWS) → [[CDC-10 · Introducción a AWS]].
- **NAT / IP privada-pública** → mismo concepto que las instancias cloud tras un gateway → [[ASC-03 · Administración de servidores Linux]] (Admin. de la Cloud).
- **VPN / túneles / IPSec** → se profundiza en [[SDR-07 · Firewalls y VPN]] ([[SDR-08 · Firewalls y VPN]]).
- **Router / tablas de rutas** → los firewalls (packet filters) actúan aquí → [[SDR-07 · Firewalls y VPN]].
- **ARP (IP↔MAC)** → conecta con la capa de enlace → [[SDR-03 · Fundamentos de redes 1]].
- **DNS / gateway** → soporta Active Directory y el acceso a servicios → [[ASC-07 · Administración de servidores Windows]] (Admin. de la Cloud).
  
---  
  
## 🧾 Resumen rápido  
  
La capa de red se encarga del direccionamiento lógico y encaminamiento de paquetes mediante direcciones IP. Los routers utilizan tablas de rutas para determinar el mejor camino entre redes. Existen distintos tipos de direccionamiento como unicast, multicast y broadcast. Protocolos como ARP e ICMP permiten resolver direcciones y diagnosticar conectividad. IPv4 utiliza 32 bits y enfrenta limitaciones de direcciones, mientras IPv6 amplía enormemente la capacidad de internet. NAT permite compartir direcciones públicas y las VPN utilizan túneles para comunicaciones seguras.