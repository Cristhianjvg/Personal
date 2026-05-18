---

# 🎓 Administración de Sistemas de la Cloud

## 🧩 Tema: Contexto + Introducción

---
# 🎓 Administración de servidores Linux

---

## 🧠 Notas en tiempo real

### 🔹Distribuciones de linux

| Idea clave                  | Desarrollo rápido                                                                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| distribución de linux       | es un paquete que consiste en el nucleo del sistema operativo, con paquetes y aplicaciones                                               |
| distribuciones pago         | SUSE, Redhat (cobran por el soporte que ofrecen)                                                                                         |
| utilidades [[GNU en linux]] | se usa para manipular ficheros, su contendido, información del SO editores de texto, etc. Framework esencial para administrar servidores |

### 🔹Accesos remotos a servidores

| Idea clave             | Desarrollo rápido                                                                                                                                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[TELNET]]             | protocolo de capa de aplicaicón, usado en internet o red local para conectar a servidrores remotos                                                                                  |
| [[SSH (SECURE SHELL)]] | canal de comunicación cifrado (como telnet pero cifrado). Arquitectura cliente-servidor segura. En windows se usa putty. Soporta acceso por usuario, password o también certificado |
| mas formas de accesos  | vnc, teamViewer y logmain                                                                                                                                                           |

### Instalar SSH

| Idea clave               | Desarrollo rápido                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| instalación del servidor | ![[Instalación servidor ssh.png]]                                                                                       |
| Instalación cliente      | LInux - Mac: SSH<nombre_usuario>@ip<ip_servidor><br>Widnows: Usar putty o similares<br>![[Instalación cliente ssh.png]] |



### Servidor SSH

| Idea clave                   | Desarrollo rápido                                                                                                                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[instalacion]]              | protocolo de capa de aplicaicón, usado en internet o red local para conectar a servidrores remotos                                                                                       |
| Método SSH con clave privada | Generar un par de claves (pública y privada). Copiar la **clave pública** en el servidor y **guardar la clave privada en el cliente** de forma segura. Nunca compartir la clave privada. |
|                              |                                                                                                                                                                                          |


### Automatización de instalación y configuración

| Idea clave                 | Desarrollo rápido                                                            |
| -------------------------- | ---------------------------------------------------------------------------- |
| Ventajas de uso de scripts | mayor biabilidad, regularidad de horarios y eficiencia del sistema           |
| servdores en la nube       | NO se instalan, se despliegan. No se hablan de servidores sino de instancias |
| AMI                        | imagen de maquina que tienen SW instalado, configurado y listos              |



---

## ⭐ Puntos importantes

- Las conexiones con un servidor o instancia siempre debe ser segura mediante ssh 
- la conexcion ssh tienen arquitectura cliente-servidor
- Los servidores remotos deben manejarse con GNU de linux

---

## 🔗 Conexiones

- [[SSH (SECURE SHELL)]]
- [[GNU en linux]]
- [[Seguridad en la nube]]

---

## 🧾 Resumen rápido

Los servidore se manejan en linux, para esto hay varias distribuciones para escoger. Para conectarnos con estos servidores remotos se tiene que hacer mediante una conexión ssh (user, password o certificados). En la nube a estos servidores se les llaman instancias y no se crean sino que se despliegan