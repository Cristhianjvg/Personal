# 🎓 Administración de servidores Linux

> Tema 2 · Distribuciones, acceso remoto y SSH

---

## 🧠 Notas en tiempo real

### 🔹 Distribuciones de Linux

| Idea clave                  | Desarrollo rápido                                                                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| distribución de Linux       | Paquete que reúne el núcleo (*kernel*) del sistema operativo junto con paquetes y aplicaciones.                                          |
| distribuciones de pago      | SUSE, Red Hat (cobran por el **soporte** que ofrecen, no por el software).                                                               |
| utilidades [[GNU en linux]] | Sirven para manipular ficheros, su contenido, información del SO, editores de texto, etc. Framework esencial para administrar servidores. |

### 🔹 Accesos remotos a servidores

| Idea clave             | Desarrollo rápido                                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[TELNET]]             | Protocolo de capa de aplicación usado en internet o red local para conectar a servidores remotos. **Sin cifrado** (obsoleto por seguridad).                         |
| [[SSH (SECURE SHELL)]] | Canal de comunicación **cifrado** (como Telnet, pero seguro). Arquitectura cliente-servidor. En Windows se usa PuTTY. Soporta acceso por usuario/password o por certificado. |
| más formas de acceso   | VNC, TeamViewer y LogMeIn.                                                                                                                                          |

### 🔹 Instalar SSH

| Idea clave               | Desarrollo rápido                                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| instalación del servidor | ![[Instalación servidor ssh.png]]                                                                                       |
| instalación del cliente  | Linux/Mac: `ssh <usuario>@<ip_servidor>`<br>Windows: PuTTY o similares<br>![[Instalación cliente ssh.png]]              |

### 🔹 Servidor SSH y claves

| Idea clave                   | Desarrollo rápido                                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| autenticación con claves     | SSH permite conectarse usando un par de claves criptográficas: **pública** y **privada**.                                                                                              |
| clave pública                | Se copia en el **servidor** para autorizar el acceso del cliente.                                                                                                                       |
| clave privada                | Se guarda **solo en el cliente** y nunca se comparte.                                                                                                                                    |
| generación de claves         | Se generan con `ssh-keygen` en Linux o macOS.                                                                                                                                            |
| conexión mediante clave      | `ssh -i ruta_clave usuario@ip_servidor`                                                                                                                                                  |
| ventajas                     | Mayor seguridad, acceso automatizado y menor riesgo frente a ataques de contraseña.                                                                                                     |

### 🔹 Automatización y servidores en la nube

| Idea clave                   | Desarrollo rápido                                                             |
| ---------------------------- | ---------------------------------------------------------------------------- |
| ventajas de los scripts      | Mayor fiabilidad, regularidad de horarios y eficiencia del sistema.          |
| servidores en la nube        | NO se instalan, se **despliegan**. No se habla de servidores sino de **instancias**. |
| AMI                          | Imagen de máquina con software ya instalado, configurado y listo.            |
| infraestructura como código  | Define servidores y configuraciones mediante archivos de código reutilizables. |
| herramientas comunes         | Bash, Ansible, Docker y Terraform.                                           |

### 🔹 Acceso remoto en la nube

| Idea clave            | Desarrollo rápido                                                             |
| --------------------- | ---------------------------------------------------------------------------- |
| instancias cloud      | Servidores virtuales desplegados en proveedores como AWS o Azure.            |
| acceso remoto         | Generalmente mediante SSH usando claves privadas.                            |
| seguridad             | Limitar puertos abiertos, usar firewalls y autenticación segura.             |
| elasticidad           | Las instancias pueden aumentarse o reducirse según la necesidad.             |
| administración remota | Todo el control se realiza desde cualquier lugar mediante terminal SSH.      |

---

## 🔹 Conclusiones

Los servidores Linux se administran principalmente por **línea de comandos y acceso remoto**. La forma segura de conectarse es **SSH**, preferiblemente con par de claves en lugar de contraseña. En la nube el servidor deja de ser una máquina que se instala a mano y pasa a ser una **instancia** que se despliega desde una imagen (AMI), lo que abre la puerta a la automatización y a la infraestructura como código.

---

## ⭐ Puntos importantes

- La conexión con un servidor o instancia siempre debe ser segura mediante **SSH**.
- SSH tiene arquitectura **cliente-servidor** y cifra la comunicación (a diferencia de Telnet).
- La autenticación por **clave** es más segura que por contraseña.
- Los servidores remotos se manejan con las **utilidades GNU** de Linux.
- En la nube los servidores no se instalan, se **despliegan** como instancias.

---

## ❓ Dudas

- ¿Qué ventaja concreta aporta la autenticación por clave frente a la contraseña?
- ¿Por qué Telnet está en desuso si cumple la misma función que SSH?
- ¿Qué diferencia hay entre una AMI y un *snapshot*?

---

## 🔗 Conexiones (muy importante)

- [[SSH (SECURE SHELL)]] → protocolo transversal: base del acceso remoto en cloud y del modelo **push** de Ansible → [[HAD-07 · Ansible - introducción e instalación]].
- [[GNU en linux]] → utilidades usadas después en [[ASC-04 · Guía de estudio de Bash]] ([[ASC-04 · Guía de estudio de Bash]]).
- **AMI / imágenes de máquina** → se profundiza en [[ASC-11 · Instalación y administración en cloud]] (despliegue por imágenes y Sysprep en Windows).
- **Infraestructura como código** → Terraform ([[HDO-06 · Terraform - infraestructura como código]]) crea las instancias; SSH permite después el `remote-exec`.
- **Telnet / puertos / capa de aplicación** → SecDevOps y redes → [[SDR-06 · Capa de aplicación]].
- **Seguridad del acceso** → gestión de usuarios y firewalls, se retoma en [[ASC-06 · Administración básica de sistemas operativos en Linux]].

---

## 🧾 Resumen rápido

Los servidores se manejan sobre Linux, con varias distribuciones para elegir. La conexión a servidores remotos debe hacerse mediante **SSH** (usuario/password o, mejor, certificados). En la nube estos servidores se llaman **instancias** y no se crean a mano, sino que se despliegan desde imágenes preparadas (AMI), habilitando la automatización.
