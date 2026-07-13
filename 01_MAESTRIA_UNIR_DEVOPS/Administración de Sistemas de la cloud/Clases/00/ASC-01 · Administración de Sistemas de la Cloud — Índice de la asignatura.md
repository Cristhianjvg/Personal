# 🎓 Administración de Sistemas de la Cloud — Índice de la asignatura

> **Objetivo:** automatizar la administración, gestión y configuración de los despliegues e infraestructuras.

---

## 🗺️ Mapa de la asignatura

| Tema | Contenido                                          | Nota                                   |
| ---- | -------------------------------------------------- | -------------------------------------- |
| 1    | Introducción a la administración de sistemas       | [[ASC-02 · Administración de Sistemas de la Cloud — Introducción]]                      |
| 2    | Administración de servidores Linux (SSH)           | [[ASC-03 · Administración de servidores Linux]]                      |
| 3    | Guía de estudio de Bash                            | [[ASC-04 · Guía de estudio de Bash]]                      |
| 4    | Automatización de instalación y config. en Linux   | [[ASC-05 · Automatización de instalación y configuración en Linux]]                      |
| 5    | Administración básica del SO Linux                 | [[ASC-06 · Administración básica de sistemas operativos en Linux]]                      |
| 6    | Administración de servidores Windows               | [[ASC-07 · Administración de servidores Windows]]                      |
| 7    | Guía de estudio de PowerShell                      | [[ASC-08 · Guía de estudio de PowerShell]]                       |
| 8    | Automatización de instalación y config. en Windows | [[ASC-09 · Automatización de instalación y configuración en Windows]]                       |
| 9    | Administración básica del SO Windows               | [[ASC-10 · Administración básica de sistema operativo en Windows]]                       |
| 10   | Instalación y administración en cloud              | [[ASC-11 · Instalación y administración en cloud]]                       |
| —    | Repaso segunda mitad (temas 6–10)                  | [[ASC-12 · Repaso de los temas 6 al 10]]          |
| —    | Repaso y estructura del examen                     | [[ASC-13 · Repaso — Estructura del examen]]                 |

---

## 🧭 Hilos conductores de la asignatura

1. **Linux vs Windows en paralelo** — cada concepto tiene su versión en ambos mundos:
   - Acceso remoto: [[SSH (SECURE SHELL)]] ↔ RDP / PowerShell Remoting
   - Scripting: **Bash** ↔ **PowerShell**
   - Tareas programadas: `cron` ↔ Programador de tareas
   - Logs: `syslog` ↔ Visor de eventos
2. **De lo manual a lo automatizado** — comandos → scripts → infraestructura como código.
3. **Mascota vs ganado / inmutabilidad** — servidores reemplazables, desplegados desde imágenes.

---

## 🔗 Conexiones con otras materias

- **Cloud Computing & DevOps Culture** → el *porqué* del cambio a la nube y el modelo mascota vs ganado → [[CDC-07 · Cloud Computing]].
- **Herramientas de automatización de despliegues** → Terraform crea la infraestructura ([[HAD-07 · Ansible - introducción e instalación]]) y Ansible la configura de forma declarativa; aquí se hace la versión “a mano” con Bash/PowerShell.
- **SecDevOps y redes** → DNS, puertos y capa de aplicación que sustentan SSH, RDP y Active Directory → [[SDR-06 · Capa de aplicación]].
- **Herramientas DevOps** → contenedores y CI/CD como evolución de la administración de servidores.
- 🧠 **Mapa maestro de la maestría** → [[00_MOC Maestría DevOps]].

---

## 🧾 Resumen rápido

La asignatura enseña a administrar servidores **Linux y Windows** y a llevarlos a la **nube**, poniendo el foco en la **automatización** (Bash, PowerShell, imágenes de máquina) y en el paso de servidores únicos a infraestructura reproducible e inmutable.
