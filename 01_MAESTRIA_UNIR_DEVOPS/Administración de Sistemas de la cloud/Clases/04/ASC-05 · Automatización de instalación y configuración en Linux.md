# 🎓 Automatización de instalación y configuración en Linux

> Tema 4 · Caso práctico — instalar y configurar MongoDB con Bash

---

## 🧠 Notas en tiempo real

### 🔹 Caso práctico: instalación de MongoDB

| Idea clave                       | Desarrollo rápido                                                                                              |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| ejecución                        | `bash install.sh -u usuario -p password -n puerto` (parámetros de entrada del script).                         |
| *shebang*                        | `#!/bin/bash` en la primera línea define el intérprete.                                                         |
| captura de comandos              | ![[captura de ocmandos - bash monogDB.png\|227]]                                                               |
| validación                       | Validar el usuario, la contraseña, el puerto y demás argumentos antes de continuar.                            |
| repositorios e instalación       | Se descargan las versiones del software necesario (MongoDB) y luego se instalan en el servidor.                |
|                                  | ![[Instalación con bash.png\|249]]                                                                             |
| configuración                    | Se configuran los directorios que alojarán los archivos de la base de datos.<br>![[configuración 1 mongodb.png\|257]] |
| configuración (fichero)          | La configuración se realiza mediante un fichero de MongoDB inyectado con **HEREDOCS**.<br>![[configuración 2 mongodb.png\|142]] |
| creación del usuario por defecto | Se usan **variables de entorno** para el usuario y la contraseña.<br>![[configuracion usuario Mongodb.png\|160]]        |

---

## 🔹 Conclusiones

Este caso práctico muestra cómo un único script de **Bash** cubre todo el ciclo de instalación de un servicio: recibe parámetros, valida entradas, descarga e instala paquetes, escribe la configuración con *heredocs* y crea el usuario inicial usando variables de entorno. Es el ejemplo concreto del principio de **automatizar en lugar de configurar a mano**, evitando errores y haciendo el despliegue repetible.

---

## ⭐ Puntos importantes

- Un script parametrizado (`-u`, `-p`, `-n`) permite reutilizar la instalación en distintos entornos.
- La **validación** de argumentos evita configuraciones inválidas.
- Los **heredocs** inyectan el fichero de configuración de MongoDB dentro del script.
- Las **variables de entorno** mantienen las credenciales fuera del código fijo.
- Automatizar la instalación reduce errores humanos y agiliza el despliegue.

---

## ❓ Dudas

- ¿Cómo se protege la contraseña para que no quede visible en el historial ni en el script?
- ¿Qué pasa si el puerto indicado ya está ocupado? ¿El script lo comprueba?
- ¿Cómo se haría este mismo despliegue con Ansible en vez de Bash?

---

## 🔗 Conexiones (muy importante)

- **Fundamentos usados aquí** → *shebang*, *heredocs*, variables de entorno y validación de [[ASC-04 · Guía de estudio de Bash]] (Bash).
- **Mismo objetivo, otra herramienta** → Ansible instala y configura servicios de forma declarativa e idempotente → [[HAD-07 · Ansible - introducción e instalación]].
- **Instalación desde imagen** → alternativa al script: empaquetar el servicio ya instalado en una AMI/imagen → [[ASC-11 · Instalación y administración en cloud]].
- **Bases de datos y persistencia** → los datos deben vivir fuera de la instancia (discos/servicios externos), ver inmutabilidad en [[ASC-11 · Instalación y administración en cloud]].
- **Despliegue automatizado en cloud** → el script se ejecuta en el arranque de la instancia (*user data* / *cloud-init*).

---

## 🧾 Resumen rápido

Se automatiza la instalación y configuración de MongoDB con un script de Bash parametrizado: valida entradas, instala el software desde repositorios, escribe la configuración mediante *heredocs* y crea el usuario inicial con variables de entorno. Es la aplicación directa del scripting a la administración de servicios.
