# 🎓 Administración básica de sistemas operativos en Linux

---

## 🧠 Notas en tiempo real

### 🔹 Sistemas de archivos

| Idea clave | Desarrollo rápido |
|---|---|
| archivos | En Linux prácticamente todo se maneja como un archivo, incluyendo dispositivos, procesos y configuraciones del sistema. |
| pwd | El comando `pwd` permite conocer la ruta actual de trabajo dentro del sistema. |
| árbol de directorios | Linux utiliza una estructura jerárquica en forma de árbol donde todo parte desde el directorio raíz `/`. |
| montaje de unidades | Las unidades externas no reciben letras como en Windows; se montan dentro de un directorio del sistema de archivos. |
| rutas | Existen rutas absolutas y relativas para acceder a archivos y carpetas. |
| tipos de archivos | En `ls -l`, el primer carácter indica el tipo de archivo: `d` directorio, `-` archivo normal, `l` enlace simbólico, entre otros. |
| permisos | Los permisos determinan qué pueden hacer usuarios y grupos sobre un archivo. Se representan con `rwx`. |
| chmod | La representación octal es una de las formas más utilizadas para asignar permisos. Ejemplo: `chmod 764 archivo`. |
| enlaces | Los enlaces permiten acceder a archivos desde distintas ubicaciones sin duplicarlos. |
| enlaces fuertes | Son referencias directas al archivo original. Mientras exista un enlace fuerte, el archivo permanece disponible. |
| enlaces simbólicos | Funcionan como accesos directos, similares a Windows, apuntando a la ubicación original del archivo. |

---

### 🔹 Usuarios y grupos

| Idea clave | Desarrollo rápido |
|---|---|
| Linux multiusuario | Linux permite múltiples usuarios trabajando simultáneamente con distintos niveles de acceso. |
| grupos | Todo usuario pertenece al menos a un grupo, lo que facilita la administración de permisos. |
| directorio home | Cada usuario posee un directorio personal dentro de `/home`. |
| sudo | Permite ejecutar comandos administrativos sin iniciar sesión directamente como `root`. |
| ventajas de sudo | Mejora la seguridad, permite auditoría de acciones y otorga control granular sobre permisos administrativos. |
| root | Algunas distribuciones deshabilitan el acceso directo a `root` por seguridad. |
| useradd | Comando utilizado para crear nuevos usuarios especificando shell, directorio personal y otros parámetros. |
| passwd | Se utiliza para asignar o modificar contraseñas de usuarios. |
| administración de grupos | Al crear un usuario normalmente también se crea un grupo con el mismo nombre. |

---

### 🔹 Procesos y servicios

| Idea clave | Desarrollo rápido |
|---|---|
| procesos | Un proceso es un programa en ejecución dentro del sistema operativo. |
| servicios | Son procesos que se ejecutan continuamente en segundo plano. |
| ps aux | Muestra todos los procesos activos del sistema. |
| PID | Cada proceso tiene un identificador único denominado PID. |
| PID 1 | El proceso con PID 1 es el primero en iniciar y administra otros procesos del sistema. |
| top | Permite monitorizar procesos en tiempo real, mostrando consumo de CPU y memoria. |
| kill | Finaliza procesos mediante su PID. Ejemplo: `kill 4996`. |
| señales | `kill` puede enviar señales específicas como `SIGTERM (15)` o `SIGKILL (9)`. |
| systemctl | Herramienta de administración de servicios en sistemas que utilizan `systemd`. |
| acciones de systemctl | Permite iniciar, detener, reiniciar y consultar el estado de servicios. |

---

### 🔹 Herramientas del sistema

| Idea clave | Desarrollo rápido |
|---|---|
| ps aux | Lista detallada de procesos en ejecución. |
| top | Monitor interactivo del sistema en tiempo real. |
| kill PID | Finaliza procesos utilizando su identificador. |
| systemctl | Gestiona servicios del sistema operativo. |
| at | Programa tareas para ejecutarse una sola vez en un momento específico. |
| cron | Permite automatizar tareas repetitivas programadas. |
| crontab | Archivo o comando utilizado para administrar tareas programadas con `cron`. |

---

## ⭐ Puntos importantes

- Linux utiliza una estructura jerárquica única basada en el directorio raíz `/`.
- Todo en Linux se maneja mediante permisos y propietarios.
- `sudo` es fundamental para la administración segura del sistema.
- Los procesos pueden monitorearse y administrarse mediante herramientas como `top`, `ps` y `kill`.
- `systemctl` es una herramienta esencial para el manejo de servicios modernos.
- La automatización de tareas es una característica clave en entornos Linux.

---

## 🔗 Conexiones

- Administración de servidores Linux.
- Seguridad informática y control de accesos.
- Virtualización y DevOps.
- Automatización de tareas administrativas.
- Gestión de infraestructura y servicios en la nube.

---

## 🧾 Resumen rápido

Linux es un sistema operativo multiusuario basado en una estructura jerárquica de archivos y permisos. Su administración se centra en el manejo eficiente de usuarios, procesos y servicios mediante herramientas de consola. El conocimiento de comandos como `chmod`, `systemctl`, `top`, `cron` y `sudo` es fundamental para gestionar servidores y sistemas modernos de forma segura y automatizada.