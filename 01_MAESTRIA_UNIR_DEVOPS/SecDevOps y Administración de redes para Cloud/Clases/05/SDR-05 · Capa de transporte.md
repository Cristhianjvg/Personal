# 🎓 Capa de transporte

> Tema 3 · Capa 4 — puertos, TCP, UDP y QUIC

---

## 🧠 Notas en tiempo real

### 🔹 Capa de transporte

| Idea clave        | Desarrollo rápido                                                                        |
| ----------------- | ---------------------------------------------------------------------------------------- |
| objetivo          | Establecer una **conexión lógica de punto a punto** entre procesos.                      |
| funciones         | Comunicación entre procesos, control de errores, control de flujo y establecimiento de conexiones. |
| tipos de servicio | **UDP** (no orientado a conexión) y **TCP** (orientado a conexión).                       |
| capa              | Es la **capa 4** del modelo.<br>![[Pasted image 20260511140707.png]]                     |

### 🔹 Puertos (TSAP — Transport Service Access Point)

| Idea clave | Desarrollo rápido                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| qué es     | Identificador del **proceso** dentro de una máquina.                                                                                  |
| por qué    | Permiten la comunicación entre dos máquinas con múltiples procesos cada una. **65536** puertos posibles.                              |
| rangos (IANA) | *Well-known* 0–1023 · *Registered* 1024–49151 · *Dynamic* 49152–65535.                                                            |

### 🔹 TCP (Transmission Control Protocol)

| Idea clave                | Desarrollo rápido                                                                                                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es                    | Conexión virtual **bidireccional** entre procesos, con mecanismos de:<br>- **control de flujo**: evita que un emisor rápido sature a un receptor lento.<br>- **control de errores**: detecta segmentos corruptos.<br>- **control de congestión**: ajusta el volumen según el medio.<br>![[Pasted image 20260511142056.png]] |
| conexión                  | Se establece con **SYN**. Transferencia bidireccional con confirmación (**ACK**) por cada extremo.<br>![[Pasted image 20260511142206.png\|337]]                                       |
| 3-way handshake           | El cliente envía **SYN**; el servidor responde **SYN-ACK**; el cliente envía **ACK** → confirma la comunicación bidireccional.                                                        |
| errores y control de flujo | La **ventana** es la cantidad que se puede enviar sin confirmación (p. ej. de 1500 en 1500) sin sobrepasar al receptor.<br>![[Pasted image 20260511142701.png\|301]]                 |

### 🔹 UDP (User Datagram Protocol)

| Idea clave | Desarrollo rápido                                                                                                                                     |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es     | **No orientado a conexión** y **no fiable**. Reduce la sobrecarga → más veloz pero menos fiable (el receptor no genera ACK).<br>![[Pasted image 20260511143107.png]] |
| estructura | Cabecera fija de **8 bytes**; sin numeración ni relación entre datagramas.                                                                            |

### 🔹 QUIC

| Idea clave | Desarrollo rápido                                                                                                    |
| ---------- | -------------------------------------------------------------------------------------------------------------------- |
| qué es     | Desarrollado por Google (desde 2013). Orientado a conexión, con conexiones **multiplexadas sobre UDP**. Es como **TCP + TLS**. |
| ventaja    | En la primera conexión el cliente envía `HELLO` y el servidor responde con toda la información (token IP + certificados). La conexión queda **cacheada**, mientras que TCP debe repetir el handshake en cada conexión.<br>![[Pasted image 20260511143818.png]] |

---

## 🔹 Conclusiones

La **capa de transporte** conecta procesos (identificados por **puertos**) de extremo a extremo. Ofrece dos servicios opuestos: **TCP** (orientado a conexión, fiable, con handshake, control de flujo/errores/congestión) para cuando importa la integridad, y **UDP** (sin conexión, ligero y rápido) para cuando importa la velocidad. **QUIC** combina lo mejor de ambos: la fiabilidad y seguridad de TCP+TLS sobre la agilidad de UDP, evitando repetir el handshake.

---

## ⭐ Puntos importantes

- La capa de transporte conecta **procesos** mediante **puertos** (65536, definidos por la IANA).
- **TCP**: orientado a conexión, fiable, **3-way handshake** (SYN → SYN-ACK → ACK), control de flujo con **ventana**.
- **UDP**: sin conexión, sin ACK, cabecera de 8 bytes; más rápido pero no fiable.
- **QUIC** ≈ TCP + TLS sobre UDP; cachea la conexión y evita re-handshakes.

---

## ❓ Dudas

- ¿Cuándo conviene UDP frente a TCP (streaming, DNS, juegos…)?
- ¿Cómo ajusta TCP el tamaño de la ventana ante congestión?
- ¿Por qué QUIC mejora la latencia frente a TCP+TLS clásico?

---

## 🔗 Conexiones (muy importante)

- **Modelo por capas**: red ([[SDR-04 · Fundamentos de redes 2]]) → **transporte** (esta nota) → aplicación ([[SDR-06 · Capa de aplicación]]).
- **Puertos ↔ sockets** → `SOCK_STREAM` (TCP) y `SOCK_DGRAM` (UDP) de la capa de aplicación → [[SDR-06 · Capa de aplicación]].
- **TCP/UDP ↔ firewalls** → los packet filters filtran por puerto/protocolo → [[SDR-07 · Firewalls y VPN]] (Firewalls).
- **Handshake / puertos (22 SSH, 80 HTTP)** → base del acceso remoto → [[ASC-03 · Administración de servidores Linux]] (Admin. de la Cloud).
- **QUIC = TCP + TLS** → HTTPS y seguridad → [[SDR-06 · Capa de aplicación]].
- **Puertos conocidos** → RDP 3389, Puppet 8140, etc. → conexión transversal con las otras materias.

---

## 🧾 Resumen rápido

La capa de transporte establece una conexión lógica extremo a extremo entre procesos identificados por **puertos**. **TCP** es fiable y orientado a conexión (handshake, control de flujo/errores/congestión); **UDP** es ligero y sin conexión; y **QUIC** combina la fiabilidad de TCP+TLS con la agilidad de UDP, cacheando la conexión para reducir latencia.
