# 🎓 Guía de estudio de Bash

> Tema 3 · Shell, comandos y scripting en Linux

---

## 🧠 Notas en tiempo real

### 🔹 Shell — Bash

| Idea clave          | Desarrollo rápido                                                                                                                                                                                                                                                                                                 |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es              | Es el intérprete de comandos (GNU) y lenguaje de programación de la shell.<br>![[shell.png]]                                                                                                                                                                                                                       |
| modos               | - **interactivo**: acepta entrada desde el teclado.<br>- **no interactivo**: lee un script y ejecuta los comandos.<br>- **síncrono**: ejecuta un comando y espera a que termine para empezar otro.<br>- **asíncrono**: los comandos continúan ejecutándose en paralelo con la shell.                              |
| conceptos           | POSIX, *built-in*, *job control*, *name*, *process group*, *token*.                                                                                                                                                                                                                                               |
| operadores de control | ![[Control Operator LInux.png]]                                                                                                                                                                                                                                                                                 |

### 🔹 Comandos habituales

| Idea clave                          | Desarrollo rápido                                                                                                |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| directorios                         | `pwd`, `cd`, etc.                                                                                                |
| listado de ficheros                 | `ls`, `ls -al`, `ls -aR`, `ls -aR \| more`                                                                       |
| visualización de ficheros           | `less`, `cat`, `tail`, `tail -5`, `head`                                                                         |
| otros comandos                      | `cp`, `du -sh`, `du -sh *`, `whoami`                                                                             |
| editores                            | `vim`, `nano`, `pico`                                                                                            |
| redirección de salida               | `>`, `>>`, `\|`, `<`                                                                                             |
| `sudo`                              | Solicita permiso para ejecutar ciertos comandos a usuarios que no son root.                                      |
| variables de entorno                | Datos importantes asociados a una cadena de texto.                                                               |
| *heredocs*                          | Bloque de código que respeta la indentación; sirve para transmitir grandes cadenas de texto de forma sencilla.   |
| expresiones lógicas                 | `test` evalúa una condición lógica (devuelve 0 o 1).<br>![[Comandos tests para bash.png\|509]] combinable con `if`. |
| metacaracteres                      | Para completar nombres: `*`, `?`, `[abc]`, `[a-z]`.                                                              |
| expansión                           | Se utiliza para generar/manipular texto.                                                                          |
| bucle                               | `for (...)` / `do ... done`                                                                                      |

### 🔹 Scripts de Bash

| Idea clave       | Desarrollo rápido                                                              |
| ---------------- | ------------------------------------------------------------------------------ |
| inicio           | Deben empezar con el *shebang* `#!` (p. ej. `#!/bin/bash`).                     |
| fin              | Con `exit` se indica cuándo terminan.                                          |
| características   | Pueden invocarse en la línea de comandos como si fueran un archivo compilado.  |

---

## 🔹 Conclusiones

Bash es a la vez **intérprete de comandos** y **lenguaje de programación**. Dominar los comandos de ficheros, la redirección y las expresiones lógicas permite pasar de escribir comandos sueltos a construir **scripts** que automatizan tareas repetitivas de administración. Es la base práctica sobre la que se apoyan la instalación automatizada y las herramientas de configuración.

---

## ⭐ Puntos importantes

- Bash es el intérprete del *kernel* de Linux y un lenguaje de scripting.
- La **redirección** (`>`, `>>`, `|`, `<`) encadena la entrada/salida de comandos.
- Los *heredocs* facilitan inyectar grandes bloques de texto/configuración.
- Todo script empieza con `#!` (*shebang*) y define su intérprete.
- Los scripts convierten tareas manuales en procesos repetibles y fiables.

---

## ❓ Dudas

- ¿Cuándo conviene un modo síncrono frente a uno asíncrono?
- ¿Qué diferencia hay entre un *built-in* y un comando externo?
- ¿Cómo se manejan de forma segura las contraseñas dentro de un script?

---

## 🔗 Conexiones (muy importante)

- **Bash ↔ PowerShell** → mismo objetivo (automatización por scripting); comparativa en [[ASC-08 · Guía de estudio de PowerShell]]. En el examen entra un script de cada uno.
- **Scripting → instalación automatizada** → caso práctico MongoDB en [[ASC-05 · Automatización de instalación y configuración en Linux]] (usa *shebang*, *heredocs* y variables de entorno).
- **SSH + Bash** → ejecutar scripts en servidores remotos: [[SSH (SECURE SHELL)]], [[ASC-03 · Administración de servidores Linux]].
- **`cron` / tareas programadas** → automatización temporal en [[ASC-06 · Administración básica de sistemas operativos en Linux]] (procesos y servicios).
- **Bash como aprovisionador** → Terraform `local-exec`/`remote-exec` ([[HAD-07 · Ansible - introducción e instalación]]) y módulos de Ansible.

---

## 🧾 Resumen rápido

Bash es un intérprete y lenguaje de programación que funciona en distintos modos para ejecutar comandos y scripts. Los comandos habituales permiten crear, leer, escribir, buscar y eliminar ficheros, y combinados en scripts hacen posible automatizar la administración de sistemas Linux.
