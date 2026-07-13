# 🎓 Administración de servidores Windows

> Tema 6 · Ediciones, acceso remoto y Active Directory

---

## 🧠 Notas en tiempo real

### 🔹 Ediciones de Windows Server

| Idea clave           | Desarrollo rápido                                                                                                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ecosistema           | Windows Server; el **ciclo de soporte** es el periodo en que Microsoft facilita parches de funcionalidad, seguridad y asistencia.                                                            |
| edición Datacenter   | Para entornos de virtualización; puede alojar (prácticamente) infinitas máquinas virtuales y soporta **SDN** (redes definidas por software).                                                 |
| edición Standard     | Derechos de virtualización limitados (dos máquinas virtuales).                                                                                                                                |
| modos de ejecución   | - **Desktop Experience**: parecido a Windows escritorio (botón inicio, ventanas, consolas).<br>- **Server Core**: sin escritorio (sí ventanas); admin. remota.<br>- **Nano Server**: se ejecuta como contenedor, más limitado pero más ligero. |

### 🔹 Acceso remoto

| Idea clave                                | Desarrollo rápido                                                                                                       |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| escritorio remoto (RDP)                   | Protocolo sobre el puerto **TCP 3389**.                                                                                 |
| PowerShell                                | Consola nativa de Windows; ejecuta comandos en hosts remotos. Se habilita con `Enable-PSRemoting -Force`.              |
| Server Manager                            | Herramienta de administración del servidor; interfaz gráfica para tareas de configuración.                             |
| consola remota MMC                        | Ofrece *snap-ins* por funcionalidad; permite administrar un equipo con cada *snap-in*.                                  |
| RSAT (Remote Server Administration Tools) | Colección de herramientas de administración remota en un único paquete; incluye Server Manager.                        |

### 🔹 Directorio Activo (Active Directory)

| Idea clave  | Desarrollo rápido                                                                                                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| qué es      | Servicio de directorio para redes de equipos Windows. Desde W. Server 2000 cualquier equipo puede actuar como **controlador de dominio**. Es una base de datos con estructura jerárquica (dominio, árboles, bosques). |
| función     | Autentica y autoriza a usuarios y equipos de un dominio.                                                                                                                                                             |
| protocolos  | **DNS** → localiza dominios y equipos.<br>**LDAP** → almacena información de cuentas, máquinas y usuarios.<br>**Kerberos** → sistema de autenticación y autorización.<br>![[Directorio Activo Windows.png]]         |
| objetos     | Elementos básicos del dominio (ordenadores, servidores, carpetas compartidas), cada uno con su ID y atributos.                                                                                                     |
| dominio     | Área de red con su base de datos de autenticación y límites administrativos; al menos un controlador de dominio. DNS identifica los objetos del dominio; estructura en árbol.                                       |
| bosques     | Los árboles de directorios se agrupan en **bosques**.<br>![[Bosques - Directorio Activo Windows.png]]                                                                                                              |
| sitios      | Administran organizaciones con distintas localizaciones físicas dentro del mismo dominio; agrupaciones físicas de subredes.                                                                                        |

### 🔹 Creación de un dominio

- Configurar la tarjeta de red del servidor que se convertirá en controlador de dominio.
- Fijar el nombre de la máquina **antes** de promocionarla a controlador de dominio.
- Añadir el rol **Active Directory Domain Services** (Server Manager → *Add roles and features*).
- Terminada la instalación del rol, «Promocionar servidor».
- Elegir dónde promocionarlo: dominio existente, dominio nuevo en un bosque existente, o nuevo dominio en un nuevo bosque.
- Seleccionar los niveles funcionales del dominio y del bosque.
- Servicios disponibles para el controlador de dominio:
	- **DNS**: que un DC sea servidor DNS es habitual pero no obligatorio.
	- **Catálogo Global (GC)**: acelera las búsquedas de recursos en AD.
	- **Controlador de dominio de solo lectura (RODC)**: ideal para entornos poco seguros; garantiza la integridad de los datos.
- Detalles sobre la configuración DNS.
- Tras el reinicio, el equipo actuará como DC del nuevo dominio.

---

## 🔹 Conclusiones

Windows Server aporta el modelo de **administración centralizada** de redes empresariales, cuyo corazón es **Active Directory**: una base de datos jerárquica (dominio → árbol → bosque) que autentica y autoriza usuarios y equipos apoyándose en DNS, LDAP y Kerberos. La administración puede ser local o remota (RDP, PowerShell Remoting, RSAT, MMC), y las ediciones/modos (Standard/Datacenter, Core/Nano) permiten ajustar recursos y superficie de ataque según el entorno.

---

## ⭐ Puntos importantes

- Windows Server permite la administración centralizada de redes empresariales.
- **Active Directory** es fundamental para la autenticación y el control de usuarios.
- **PowerShell** facilita la automatización y la administración remota.
- **RDP** (TCP 3389) permite conectarse remotamente a servidores Windows.
- Los **controladores de dominio** almacenan y administran la información del dominio.
- **DNS, LDAP y Kerberos** son las tecnologías esenciales de Active Directory.
- **Server Core** y **Nano Server** reducen consumo de recursos y superficie de ataque.

---

## ❓ Dudas

- ¿Cuál es la diferencia entre un árbol y un bosque en AD?
- ¿Por qué RDP se considera menos seguro y cómo se protege (VPN, NLA)?
- ¿Qué ventaja de seguridad aporta un controlador de dominio de solo lectura (RODC)?

---

## 🔗 Conexiones (muy importante)

- **Active Directory ↔ DNS/LDAP/Kerberos** → DNS se estudia también como protocolo de red en SecDevOps → [[SDR-06 · Capa de aplicación]].
- **Administración remota** → paralelo Windows/Linux: RDP y PowerShell Remoting frente a [[SSH (SECURE SHELL)]] ([[ASC-03 · Administración de servidores Linux]]).
- **Automatización de AD** → se implementa por completo con PowerShell en [[ASC-09 · Automatización de instalación y configuración en Windows]] (`Install-ADDSForest`, OUs, usuarios y grupos).
- **PowerShell** → fundamentos en [[ASC-08 · Guía de estudio de PowerShell]]; comparativa con Bash ([[ASC-04 · Guía de estudio de Bash]]).
- **Nano Server / contenedores** → enlaza con Docker/Kubernetes (Herramientas DevOps) y con el modelo inmutable ([[ASC-11 · Instalación y administración en cloud]]).
- **Repaso integrador** → [[ASC-13 · Repaso — Estructura del examen]] cubre AD, PowerShell y despliegue en cloud (temas 6–10).

---

## 🧾 Resumen rápido

Windows Server administra redes empresariales, usuarios y recursos de forma centralizada. **Active Directory** gestiona autenticación y autorización mediante DNS, LDAP y Kerberos, con una estructura de dominios, árboles y bosques. La administración remota se realiza con RDP, PowerShell, RSAT y Server Manager, y las distintas ediciones y modos (Core, Nano) se adaptan a entornos físicos, virtualizados y cloud.
