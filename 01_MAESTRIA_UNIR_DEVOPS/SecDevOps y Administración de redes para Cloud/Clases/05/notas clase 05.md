#  🎓 Capa de transporte 
---

## 🧠 Notas en tiempo real

### 🔹capa de transporte

| Idea clave        | Desarrollo rápido                                                                      |     |
| ----------------- | -------------------------------------------------------------------------------------- | --- |
| objetivo          | establecer una conexión logica de punto a punto                                        |     |
|                   | comunicación entre procesos, control de errores, flujo y establecimiento de conexinoes |     |
| tipos de servicio | no orientados a conexión UDP<br>orientados a conexión TCP                              |     |
4 es la capa de transporte
![[Pasted image 20260511140707.png]]


### 🔹Trasnport Service Access Point (TSAP) : Puertos

| Idea clave | Desarrollo rápido                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| que es     | idetnificador del proceso dentro de una maquina                                                                                       |
|            | fundamentales para la comunicación entre dos máquinas que pueden tener múltiples processo diferentes cada una. 65536 puertos posibles |
|            | Definidos por la IANA:<br>well-known ports del 0 al 1023<br>registered ports del 1024 a 49151<br>dynamic ports 49152 al 65535         |

### 🔹TCP transmission control Protocol

| Idea clave                 | Desarrollo rápido                                                                                                                                                                                                                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| que es                     | conexión virtual bidireccional entre procesos de dos máquinas, pero posee mecanismos de:<br> - control de flujo: evitar que un emisor rápido sature a un receptor lento<br> - control de errores: detectar segmentos corruptos<br> - control de congestión de red: volumen de datos depende también del medio |
|                            | ![[Pasted image 20260511142056.png]]                                                                                                                                                                                                                                                                          |
|                            | establece conexión (SYN)                                                                                                                                                                                                                                                                                      |
|                            | transferencias de datos:<br> - Bidireccional<br> - Con confirmación por cada extremo (ACK) - se debe confirmar por ambas partes para comunicación                                                                                                                                                             |
|                            | ![[Pasted image 20260511142206.png\|337]]                                                                                                                                                                                                                                                                     |
|                            | 3 way handshake (saludar de la mano): primero se envía un mensaje SYN para ver si el servidor queire hablar con el cliente, el servidor envia el SYN-ACK si quiere comunicación, y el cliente envía el ACK y envían el ACK y el SYN a 1 para confirmar comunicación bidireccional                             |
| errores y control de flujo | ![[Pasted image 20260511142701.png\|301]]<br><br>la ventana es la cantidad de lo que se puede enviar por ejemplo de 1500 en 1500 o 3000 o lo que permita sin sobrepasar                                                                                                                                       |


### 🔹UDP - User Datagram Protocol

| Idea clave | Desarrollo rápido                                                                                                                                                                                     |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| que es     | no es un protocolo orientado a conexión y no esfiable. Reduce la sobrecarga en la comunicación siendo mas veloz pero menos fiable (no genera ACK el receptor)<br>![[Pasted image 20260511143107.png]] |
| estructura | cabecera de tamaño fijo: 8 bytes<br>sin numeración y sin relación entre unos y otros                                                                                                                  |

### 🔹QUIC - 

| Idea clave | Desarrollo rápido                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| que es     | desarrollado por google desde el 2013                                                                          |
|            | protocolo orientado a conexión:<br> - conexiones multiplexadas utilizando UDP<br> - Mecanismo <br>             |
|            | es como una conexión de TCP + TLS                                                                              |
| ventaja    | primeración conexión envía HELLO, servidor contesta con toda la información (token IP + certificados servidor) |

![[Pasted image 20260511143818.png]]

en la primera coxión en quic queda cacheada, sin embargo en TCP se tiene que ovlver a hacer el handshaker en cada conexión

---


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
  
## 🔗 Conexiones  
  
- Capa de red → Encaminamiento de paquetes  
- Router → Gateway y tablas de rutas  
- ARP → Relación IP ↔ MAC  
- ICMP → Diagnóstico de conectividad  
- IPv4 → Direccionamiento clásico  
- IPv6 → Evolución de internet  
- NAT → Optimización de direcciones IPv4  
- VPN → Túneles seguros  
- Subredes → Segmentación de redes  
  
---  
  
## 🧾 Resumen rápido  
  
La capa de red se encarga del direccionamiento lógico y encaminamiento de paquetes mediante direcciones IP. Los routers utilizan tablas de rutas para determinar el mejor camino entre redes. Existen distintos tipos de direccionamiento como unicast, multicast y broadcast. Protocolos como ARP e ICMP permiten resolver direcciones y diagnosticar conectividad. IPv4 utiliza 32 bits y enfrenta limitaciones de direcciones, mientras IPv6 amplía enormemente la capacidad de internet. NAT permite compartir direcciones públicas y las VPN utilizan túneles para comunicaciones seguras.