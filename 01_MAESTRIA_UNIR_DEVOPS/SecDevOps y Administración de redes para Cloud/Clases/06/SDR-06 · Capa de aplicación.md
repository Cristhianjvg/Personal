# 🎓 Capa de aplicación

> Tema 4 · Sockets, DNS, correo, FTP, HTTP/HTTPS y cifrado

---

## 🧠 Notas en tiempo real

### 🔹 Capa de aplicación

| Idea clave      | Desarrollo rápido                                                                                                                                                                                                                                                                                           |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| definición      | No se refiere a la interfaz gráfica de las aplicaciones.<br>La **capa de aplicación** proporciona servicios de comunicación para programas y usuarios a través de la red.                                                                                                                                 |
| ofrece          | Servicios de comunicación como:<br>- envío de correo electrónico<br>- navegación web<br>- transferencia de archivos<br>- resolución de nombres (DNS)                                                                                                                                                     |
| comunicación    | Permite que la comunicación entre aplicaciones sea **transparente**, ocultando la complejidad de la red y protocolos subyacentes.                                                                                                                                                                        |
| sockets         | Los **sockets** son una abstracción lógica que representa una conexión entre procesos o equipos.<br><br>![[Sockets.png]]<br><br>Permiten tratar una conexión remota como si fuera un recurso local.                                                                                                      |
| tipos de socket | **SOCK_STREAM** → asociado normalmente a **TCP**:<br>- orientado a conexión<br>- confiable<br>- mantiene orden y consistencia de datos<br><br>**SOCK_DGRAM** → asociado a **UDP**:<br>- sin conexión<br>- no garantiza entrega ni orden<br>- menor sobrecarga y mayor velocidad en ciertos escenarios |
| DNS             | **Domain Name System (DNS)** realiza la traducción entre nombres de dominio e IPs.<br>Es una base de datos distribuida mundialmente y organizada jerárquicamente.<br>Funciona como protocolo de capa de aplicación.<br><br>Distribución de carga:<br>- servidores replicados<br>- varias IPs para un mismo nombre<br><br>**ICANN:**<br>- gestiona dominios de primer nivel (TLD)<br>- coordina servidores raíz DNS |
| registros DNS   | Los DNS almacenan información mediante **registros de recurso**.<br>Ejemplos comunes:<br>- A → IPv4<br>- AAAA → IPv6<br>- MX → correo<br>- CNAME → alias<br><br>![[Registro de recurso DNS.png]]                                                                                                       |
| consultas       | Las consultas DNS pueden ser:<br>- **recursivas** → el servidor busca la respuesta completa.<br>- **iterativas** → devuelve referencias a otros servidores.<br><br>![[Consultas DNS.png]]<br><br>Las respuestas suelen almacenarse en **caché** para mejorar velocidad y reducir tráfico.            |

### 🔹 Protocolo de correo electrónico

| Idea clave                       | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| correo electrónico               | Sistema de comunicación **asíncrono**, donde un emisor puede enviar mensajes a uno o varios destinatarios, incluyendo archivos adjuntos.<br><br>Se implementa en la capa de aplicación.<br><br>En **webmail**, el navegador utiliza HTTP/HTTPS hacia el servidor y este emplea SMTP para envío de correo.                                                                                                                                                                                       |
| protocolos de correo electrónico | Existen protocolos diferenciados:<br><br>**Recepción:**<br>- POP3 → descarga mensajes localmente.<br>- IMAP → sincroniza correo entre dispositivos.<br><br>**Envío:**<br>- SMTP → envío y transferencia de correos.<br><br>![[Protocolo correo electronico.png]]                                                                                                                                                                                                                                   |
| transacción SMTP                 | Flujo básico SMTP:<br>1. Cliente establece conexión SMTP (`HELO/EHLO`).<br>2. Servidor responde `220` (*service ready*) o error.<br>3. Cliente envía `MAIL FROM`.<br>4. Servidor responde `250 OK`.<br>5. Cliente envía `RCPT TO`.<br>6. Servidor valida destinatario (`250` o `550`).<br>7. Cliente envía `DATA`.<br>8. Servidor responde `354`.<br>9. Cliente transmite mensaje y finaliza con `<CRLF>.<CRLF>`.<br>10. Servidor responde `250 OK`.<br>11. Cliente envía `QUIT`.<br><br>![[Transacción SMTP.png]] |
| FTP                              | **File Transfer Protocol (FTP)**.<br>Estándar definido por **IETF RFC 959**.<br>Permite carga y descarga de archivos mediante comunicación cliente-servidor basada en comandos.                                                                                                                                                                                                                                                                                                                      |
| conexiones FTP                   | FTP utiliza **dos conexiones**:<br><br>**Control (puerto 21):**<br>- cliente envía comandos<br>- servidor devuelve estado<br><br>**Datos (puerto 20 clásico):**<br>- transferencia de archivos<br>- conexiones múltiples e independientes<br>- detección de errores durante transferencia                                                                                                                                                                                                      |
| HTTP                             | **HyperText Transfer Protocol (HTTP)** permite transferencia de información entre navegador y servidor web.<br><br>Funciona sobre TCP/IP.<br><br>Transacción HTTP típica:<br>1. Usuario escribe URL<br>2. Cliente establece conexión<br>3. Cliente solicita recurso<br>4. Servidor responde<br>5. Conexión puede cerrarse o mantenerse (*keep-alive*)<br><br>![[Peticion HTTP.png]]                                                                                                           |
| formato de mensajes HTTP         | Un mensaje HTTP se compone de:<br>- línea de solicitud o estado<br>- cabeceras (*headers*)<br>- cuerpo (*body*)<br><br>![[Formato mensajes HTTP.png]]<br><br>Métodos comunes:<br>- GET<br>- POST<br>- HEAD<br>- PUT<br>- DELETE                                                                                                                                                                                                                                                                       |
| HTTPS                            | **HTTPS** proporciona comunicación segura y confidencial.<br>Combina **HTTP + TLS**.<br>Utiliza criptografía para proteger autenticidad, integridad y confidencialidad de la comunicación.                                                                                                                                                                                                                                                                                                             |
| cifrado                          | **Clave simétrica:**<br>- misma clave para cifrar y descifrar<br>- rápida y eficiente<br>- ejemplos: AES, DES, Blowfish<br><br>**Clave asimétrica:**<br>- usa clave pública y privada<br>- mayor seguridad para intercambio de claves y autenticación                                                                                                                                                                                                                                                 |
| algoritmos de clave asimétrica   | Ejemplos de criptografía asimétrica:<br>- RSA<br>- ECC<br>- DSA<br><br>![[Algoritmo de clave asimétrica.png]]                                                                                                                                                                                                                                                                                                                                                                                          |

---

## ⭐ Puntos importantes

- La capa de aplicación proporciona servicios de comunicación.
- Los sockets representan conexiones entre procesos.
- DNS traduce nombres de dominio a IPs.
- SMTP envía correo; POP3 e IMAP lo reciben.
- HTTP y HTTPS permiten navegación web.
- HTTPS agrega seguridad mediante TLS y cifrado.

---

## ❓ Dudas

- ¿Cuál es la diferencia práctica entre TCP y UDP en sockets?
- ¿Cuándo conviene usar POP3 frente a IMAP?
- ¿Cómo DNS distribuye carga usando múltiples IPs?
- ¿Por qué HTTPS usa TLS y no solo HTTP?
- ¿Qué diferencia existe entre cifrado simétrico y asimétrico?
- ¿HTTP siempre cierra la conexión después de responder?

---

## 🔗 Conexiones (muy importante)

- **Cima del modelo por capas**: transporte ([[SDR-05 · Capa de transporte]]) → **aplicación** (esta nota). Los sockets se apoyan en TCP/UDP.
- **DNS** → sostiene Active Directory ([[ASC-07 · Administración de servidores Windows]] de Admin. de la Cloud) y la resolución en cloud → [[ASC-05 · Automatización de instalación y configuración en Linux]].
- **HTTP/HTTPS** → base de las comprobaciones de *uptime* y APIs REST → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing), [[HDO-03 · Arquitectura de Aplicaciones]] (arquitectura).
- **HTTPS = HTTP + TLS / cifrado** → seguridad de aplicaciones (OWASP) → [[SDR-02 · Seguridad en DevOps (DevSecOps)]] (Seguridad en DevOps).
- **Criptografía simétrica/asimétrica** → misma base que **SSH** (claves) y **IPSec** (VPN) → [[ASC-03 · Administración de servidores Linux]] (Admin. de la Cloud), [[SDR-07 · Firewalls y VPN]] ([[SDR-08 · Firewalls y VPN]]).
- **SMTP/FTP/HTTP + puertos** → filtrado por firewalls (ALG) → [[SDR-07 · Firewalls y VPN]].

---

## 🧾 Resumen rápido

La capa de aplicación proporciona servicios de red utilizados por usuarios y programas, como DNS, correo electrónico, transferencia de archivos y navegación web. Protocolos como HTTP, SMTP y DNS operan en esta capa, mientras HTTPS y TLS incorporan mecanismos de seguridad y cifrado.