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

| Idea clave            | Desarrollo rápido                                                                      |
| --------------------- | -------------------------------------------------------------------------------------- |
| procesos              | Un proceso es un programa en ejecución dentro del sistema operativo.                   |
| servicios             | Son procesos que se ejecutan continuamente en segundo plano.                           |
| ps aux                | Muestra todos los procesos activos del sistema.                                        |
| PID                   | Cada proceso tiene un identificador único denominado PID.                              |
| PID 1                 | El proceso con PID 1 es el primero en iniciar y administra otros procesos del sistema. |
| top                   | Permite monitorizar procesos en tiempo real, mostrando consumo de CPU y memoria.       |
| kill                  | Finaliza procesos mediante su PID. Ejemplo: `kill 4996`.                               |
| señales               | `kill` puede enviar señales específicas como `SIGTERM (15)` o `SIGKILL (9)`.           |
| systemctl             | Herramienta de administración de servicios en sistemas que utilizan `systemd`.          |
| acciones de systemctl | Permite iniciar, detener, reiniciar y consultar el estado de servicios.                |
| uptime                | Muestra el tiempo que el sistema lleva encendido, usuarios conectados y carga promedio. |
| vmstat                | Proporciona estadísticas del sistema como memoria, procesos, CPU y entrada/salida.     |
| df                    | Muestra el espacio usado y disponible en los sistemas de archivos del disco.           |
| directorio /proc      | Sistema de archivos virtual que contiene información sobre procesos y el kernel.       |


---

### 🔹 Herramientas del sistema

| Idea clave             | Desarrollo rápido                                                                |
| ---------------------- | -------------------------------------------------------------------------------- |
| ps aux                 | Lista detallada de procesos en ejecución.                                        |
| top                    | Monitor interactivo del sistema en tiempo real.                                  |
| kill PID               | Finaliza procesos utilizando su identificador.                                   |
| systemctl              | Gestiona servicios del sistema operativo.                                        |
| at                     | Programa tareas para ejecutarse una sola vez en un momento específico.           |
| cron                   | Permite automatizar tareas repetitivas programadas.                              |
| crontab                | Archivo o comando utilizado para administrar tareas programadas con `cron`.      |
| estructura de cron     | La sintaxis básica es: `minuto hora día_mes mes día_semana comando`.             |
| ejemplo cron           | `0 5 * * * /scripts/miscript.sh` ejecuta el script todos los días a las 5:00 AM. |
| cron cada minuto       | `* * * * * comando` ejecuta una tarea cada minuto.                               |
| cron cada 15 minutos   | `0,15,30,45 * * * * comando` ejecuta una tarea cada 15 minutos.                  |
| cron mensual           | `0 3 1 * * comando` ejecuta una tarea el día 1 de cada mes a las 3:00 AM.        |
| listar tareas cron     | `crontab -l` muestra todas las tareas programadas del usuario actual.            |
| archivo `/etc/crontab` | Contiene tareas programadas del sistema y configuraciones globales de `cron`.    |

---

## 🔹 Conclusiones

La administración básica de Linux gira en torno a tres ejes: el **sistema de archivos** (todo es un archivo, con permisos y propietarios), los **usuarios y grupos** (control de acceso y `sudo`) y los **procesos y servicios** (`ps`, `top`, `kill`, `systemctl`). Sobre estos fundamentos se apoya la **automatización de tareas** con `cron`, que convierte acciones repetitivas en procesos programados y fiables.

---

## ⭐ Puntos importantes

- Linux utiliza una estructura jerárquica única basada en el directorio raíz `/`.
- Todo en Linux se maneja mediante permisos y propietarios.
- `sudo` es fundamental para la administración segura del sistema.
- Los procesos pueden monitorearse y administrarse mediante herramientas como `top`, `ps` y `kill`.
- `systemctl` es una herramienta esencial para el manejo de servicios modernos.
- La automatización de tareas es una característica clave en entornos Linux.

---

## ❓ Dudas

- ¿Cuándo conviene un enlace fuerte frente a uno simbólico?
- ¿Qué diferencia práctica hay entre `SIGTERM (15)` y `SIGKILL (9)`?
- ¿Por qué muchas distribuciones deshabilitan el login directo de `root`?

---

## 🔗 Conexiones (muy importante)

- **Permisos, usuarios y `sudo`** → base de la seguridad de acceso vista en [[ASC-03 · Administración de servidores Linux]] (SSH) y del control de accesos en cloud.
- **`cron` / tareas programadas** → equivalente en Windows es el **Programador de tareas** ([[ASC-10 · Administración básica de sistema operativo en Windows]]); se automatiza también con Bash ([[ASC-04 · Guía de estudio de Bash]]).
- **`systemctl` y servicios** → los playbooks de Ansible gestionan servicios con el módulo `service` → [[HAD-07 · Ansible - introducción e instalación]].
- **Procesos (`ps`, `top`, `kill`)** → equivalen a Administrador de tareas / Process Explorer en Windows ([[ASC-10 · Administración básica de sistema operativo en Windows]]).
- **Estructura de ficheros y `/proc`** → sustento de contenedores y virtualización (Docker/Kubernetes en Herramientas DevOps).
- **Automatización administrativa** → hilo conductor con DevOps e Infraestructura como Código ([[HDO-06 · Terraform - infraestructura como código]], Terraform/Ansible).

---

## 🧾 Resumen rápido

Linux es un sistema operativo multiusuario basado en una estructura jerárquica de archivos y permisos. Su administración se centra en el manejo eficiente de usuarios, procesos y servicios mediante herramientas de consola. El conocimiento de comandos como `chmod`, `systemctl`, `top`, `cron` y `sudo` es fundamental para gestionar servidores y sistemas modernos de forma segura y automatizada.