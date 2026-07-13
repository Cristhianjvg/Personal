# 🎓 Firewalls y VPN
---

## 🧠 Notas en tiempo real

### 🔹 VPN

| Idea clave             | Desarrollo rápido                                                                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| que es                 | es una red privada, no una privada (aunque si mucha confianza) y es virtual<br>conexión segura origen y destindo travez red public no segur <br>cifrado de datos: no acceso (datos descifrados), nomodificación (sin que se pueda detectar en destino) |
| objetivo               | situacion dos dispositiva fisicamente no misma red esto simula eso                                                                                                                                                                                     |
| trabajo a nivle de red | encapsular trafico modo tunel<br>encapsular ip dentro de ip: <br>trafico ip interno cifrado -> red privada<br>trafico ip extenor -> flujo a travez de la red no seguro                                                                                 |
| tipos                  |                                                                                                                                                                                                                                                        |


### 🔹 Tipos VPNs

| Idea clave      | Desarrollo rápido                                                                                        |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| vpn de acceso   | acceso seguoro a redes corporativas a usuarios remotos, teletrabajadores y sucrusales de oficinas        |
| VPN de INtranet | Permiten que las oficinas y sucrusales remotas esten vinculadas a las sedes corporativas de forma segura |
| VPN de extranet | permiten clientes proveedores y socios acceder a intrenet corporativa de manera segura                   |

### 🔹 Arquitectura VPN

| Idea clave                   | Desarrollo rápido                                                                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| cliente                      |                                                                                                                                                                                 |
| servidor de acceso a la red  | ISP                                                                                                                                                                             |
| servidor VPN                 | dispositivo que termina en un tueln  -> ISP o Corporate                                                                                                                         |
| Protocolo tunelización       |                                                                                                                                                                                 |
| PRotocolo VPN de cada de red | Protocolo de capa de red: IPSec<br>IPv4 -> por encia de la cabecera IP<br>IPV6 -> implementado por defecot                                                                      |
| IPSec                        | ofrece servicios de autenticación, confidencialidad,integridad, no repudio<br><br>Con uso de la criptografía<br>datagramas TCP y UDP -> cifrados con comprobación de integridad |

### 🔹 IPSec

| PRotocolo VPN de cada de red         | Protocolo de capa de red: IPSec<br>IPv4 -> por encia de la cabecera IP<br>IPV6 -> implementado por defecot                                                                                                                                                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IPSec                                | ofrece servicios de autenticación, confidencialidad,integridad, no repudio<br><br>Con uso de la criptografía<br>datagramas TCP y UDP -> cifrados con comprobación de integridad                                                                                                                                           |
| AUthenticación Header (AH)           | autenticación e integridad<br>compuesto por: next header, payload lenght, reserved, security parameter index, sequence number, authenticacion data (integrity checksum)<br><br>chekcsum: HASH {contenido + función criptográfica (clave secreta)}<br>no confidencialidad                                                  |
| Encapsulating security payload (ESP) | componentes: security parameter index (spi), sequence number, pyaload data - padding - padding lenght - next header (encrypted format), autentiaction data (option)<br><br>Autenticación, integridad y confidencialidad<br>datos cifrados por algoritmos de clave simétrica<br>clave compartida para cifrado / descifrado |

### 🔹 Firewall y VPNs

| Idea clave                       | Desarrollo rápido |
| -------------------------------- | ----------------- |
| firewall                         | limietar acceso   |
| vpn                              | privacidad        |
| comunemtne combiandos            |                   |
| configruar firewall con iptables |                   |
|                                  |                   |

### 🔹 FIrewal con iptables

| Idea clave                                                                                                                                                                                | Desarrollo rápido                                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| funciona a nivel de red                                                                                                                                                                   | -L -> lista la reglas actuales en este casoninguna                                                                                                                                                                                                                     |
| input                                                                                                                                                                                     | trafico de red hacia host                                                                                                                                                                                                                                              |
| output                                                                                                                                                                                    | trafico de host hacia red                                                                                                                                                                                                                                              |
| forwards                                                                                                                                                                                  | trafico reencviado                                                                                                                                                                                                                                                     |
| CONFIGURAR FIREWAL CON IPTABLE                                                                                                                                                            | PROBLEMA - PERMITIR CONEXIONES SSH Y HTTP Y RECHAZAR LAS DEMAS                                                                                                                                                                                                         |
| aceptar conexiones ctuales -> asumiendo configuración remota para que acepte nuestra conexión SSH actua                                                                                   | $ sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT                                                                                                                                                                                          |
| acepta tráfico de netrada por puerto TCP 22 -> ssh<br><br>acepta trafico de entrada por puerto TCP -> HTTP                                                                                | $ sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT<br>$ sudo iptables -A INPUT -p tcp --dport 8@ -j ACCEPT                                                                                                                                                           |
| esto indrocue al regla en la cadena input como la primera -I INPUT 1                                                                                                                      | $ sudo iptables -I INPUT 1 -i lo -j ACCEPT                                                                                                                                                                                                                             |
| resultado <br>trafico entrada http, ssh aceptadas<br>el trafido entreada loopback aceptad<br>resto de trafiooc aceptado iualmente<br><br>Nota: si no hay regla aplica politica por defect | $ sudo iptables -s<br>-P INPUT ACCEPT<br>-P FORWARD ACCEPT<br>-P OUTPUT ACCEPT<br>-A INPUT -i lo -j ACCEPT<br>-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT -A INPUT -p tcp -m tcp --dport 22 -j ACCEPT<br>-A INPUT -p tcp -m tcp --dport 8@ -j ACCEPT |
| cambiar politicas por defecto<br>Si vaciamos las reglas, aceptamos                                                                                                                        | $ sudo iptables -P INPUT DROP                                                                                                                                                                                                                                          |
| descargar paquete para que no se borre la ocnfiguracion                                                                                                                                   | iptables-persistent                                                                                                                                                                                                                                                    |









---

## 🔹 Conclusiones

Una **VPN** crea un túnel **cifrado** sobre una red pública, simulando que dos equipos están en la misma red privada. A nivel de red se implementa con **IPSec**, que aporta autenticación e integridad (**AH**) y además confidencialidad (**ESP**). En la práctica, **firewall** (limitar acceso) y **VPN** (privacidad) se combinan; en Linux el firewall se configura con **iptables** definiendo reglas sobre las cadenas `INPUT`/`OUTPUT`/`FORWARD` y una política por defecto (normalmente `DROP`).

---

## ⭐ Puntos importantes

- Una **VPN** encapsula y **cifra** el tráfico (túnel) sobre una red no segura.
- Tipos: VPN de **acceso** (usuarios remotos), de **intranet** (sedes) y de **extranet** (socios).
- **IPSec** (capa de red): **AH** = autenticación + integridad; **ESP** = + confidencialidad (cifrado simétrico).
- **iptables**: cadenas `INPUT` (entrante), `OUTPUT` (saliente), `FORWARD` (reenviado).
- Regla típica: permitir SSH (22) y HTTP (80), aceptar conexiones `ESTABLISHED,RELATED` y `lo`, y política por defecto `DROP`.
- `iptables-persistent` conserva las reglas tras reiniciar.

---

## ❓ Dudas

- ¿Cuándo usar **AH** frente a **ESP** en IPSec?
- ¿Qué diferencia hay entre `DROP` y `REJECT` en iptables?
- ¿Cómo se ordena la evaluación de reglas dentro de una cadena?

---

## 🔗 Conexiones (muy importante)

- **Continúa [[SDR-07 · Firewalls y VPN]]** ([[SDR-07 · Firewalls y VPN]]) → aquí se añaden VPN, IPSec e iptables; y su aplicación en AWS → [[SDR-09 · Firewalls y VPN — aplicación en AWS]].
- **VPN / IPSec ↔ túneles de la capa de red** → [[SDR-04 · Fundamentos de redes 2]] (VPN, encapsulamiento IP en IP).
- **iptables ↔ puertos TCP (22 SSH, 80 HTTP)** → capa de transporte → [[SDR-05 · Capa de transporte]].
- **iptables en Linux ↔ administración de servidores** → [[ASC-06 · Administración básica de sistemas operativos en Linux]] (Admin. de la Cloud, servicios/red).
- **Cifrado simétrico/asimétrico** → misma criptografía que HTTPS/TLS y SSH → [[SDR-06 · Capa de aplicación]].
- **Firewall/VPN en cloud ↔ Security Groups / VPN de AWS** → [[CDC-10 · Introducción a AWS]].

---

## 🧾 Resumen rápido

Las **VPN** crean túneles cifrados sobre redes públicas (acceso, intranet, extranet), implementados a nivel de red con **IPSec** (AH para autenticación/integridad, ESP añade confidencialidad). Firewall y VPN se combinan; en Linux el firewall se configura con **iptables** sobre las cadenas INPUT/OUTPUT/FORWARD, permitiendo el tráfico deseado (SSH, HTTP) y aplicando una política por defecto `DROP`.