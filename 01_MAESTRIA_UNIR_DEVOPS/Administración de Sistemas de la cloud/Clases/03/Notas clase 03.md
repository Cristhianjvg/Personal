# 🎓 Guía de estudio de Bash

---

## 🧠 Notas en tiempo real

### 🔹shell - bash

| Idea clave | Desarrollo rápido                                                                                                                                                                                                                                                                                                 |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| que es     | es el interprete de comandos (GNU) y lenguaje de programación<br>![[shell.png]]                                                                                                                                                                                                                                   |
| modos      | - modo interctivo: acepta entrada desde le teclado<br>- modo no interactivo: la shell lee un script y ejecuta los comandos<br>- modo sincrono: la chell acepta un comando, lo ejecuta y espera a que   termine para empezar otro.<br>- modo asincrono: los comandos continuan ejecutando en paralelo con la shell |
| conceptos  | POSIX, buil-in, job control, name, Process group, token                                                                                                                                                                                                                                                           |
|            |                                                                                                                                                                                                                                                                                                                   |
### 🔹comandos habituales

| Idea clave                          | Desarrollo rápido                                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------- |
| comandos de directorio              | pwd, cd, etc                                                                                            |
| listado de ficheros                 | ls, ls -al, ls -aR, ls -aR \| more                                                                      |
| visualización de ficheros           | less, cat, tail, tail -5, head                                                                          |
| otros comandos                      | cp, du -sh, du -sh*, whoami                                                                             |
| editores                            | vim, nano, pico                                                                                         |
| Redireccion de salida de un comando | >, >>, \|, <                                                                                            |
| sudo                                | soliita permiso para ejecutar ciertos comandos                                                          |
| variables de entorno                | datos importantes asociadas a una cadena de texto                                                       |
| heredocs                            | es un bloque de código que respeta la identación, para transmitir grandes cadenas de una forma sencilla |
| exrpesiones logicas                 | test evalua una condifionc logica, return 0 o 1)<br>![[Comandos tests para bash.png\|509]]if,        |
| metacaracteres                      | metacaracteres para completar nombres: *, ?, [ abc ] , [a-z]                                            |
| expasión                            | Se utiliza para texto                                                                                   |

### 🔹Scripts de bash

| Idea clave     | Desarrollo rápido                                                              |
| -------------- | ------------------------------------------------------------------------------ |
| inicio         | debe de empezar con #!                                                         |
| fin            | con exit se indica cuando se termian                                           |
| caracteristias | puden ser invocados en la linea de comandos como si fuera un archivo compilado |


---

## ⭐ Puntos importantes

- Shell bash como interprete del kernel de linux
- comanods importantes de bash

---

## 🔗 Conexiones

- [[SSH (SECURE SHELL)]]
- [[GNU en linux]]

---

## 🧾 Resumen rápido

Bash es un lenguaje de programación que funciona de distintas maneras para ejecutar scripts. Los comandos importantes nos permites modificar, leer, escribir y eliminar ficheros ademas d ehacer busquedas avanzadas y mas funciones