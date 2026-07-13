# 🎓 Repaso — Estructura del examen

> Formato de la prueba y plan de estudio de la asignatura

---

## 🧠 Notas en tiempo real

### 🔹 Estructura del examen

| Parte                    | Cantidad     | Puntos | Detalle                                              |
| ------------------------ | ------------ | ------ | ---------------------------------------------------- |
| Test                     | 8 preguntas  | 2      | Teoría de todos los temas.                           |
| Preguntas de desarrollo  | 2 preguntas  | 3      | Explicar/relacionar conceptos con tus palabras.      |
| Práctica                 | 2 preguntas  | 5      | **Un script en Bash y otro en PowerShell.**          |
| **Total**                |              | **10** |                                                      |

> La práctica pesa la mitad de la nota → priorizar dominar scripting en **ambas** shells.

### 🔹 Plan de estudio por bloques

| Bloque              | Qué repasar                                          | Notas                                   |
| ------------------- | --------------------------------------------------- | --------------------------------------- |
| Fundamentos         | Rol del admin, migración, mascota vs ganado          | [[ASC-02 · Administración de Sistemas de la Cloud — Introducción]]                       |
| Linux + acceso      | Distribuciones, SSH, claves                          | [[ASC-03 · Administración de servidores Linux]]                       |
| Bash                | Comandos, redirección, *heredocs*, scripts          | [[ASC-04 · Guía de estudio de Bash]], [[ASC-05 · Automatización de instalación y configuración en Linux]]   |
| Linux SO básico     | Ficheros, permisos, usuarios, procesos, `cron`      | [[ASC-06 · Administración básica de sistemas operativos en Linux]]                       |
| Windows Server + AD | Ediciones, RDP, MMC, Active Directory               | [[ASC-07 · Administración de servidores Windows]]                       |
| PowerShell          | Cmdlets, objetos, tuberías, scripts `.ps1`          | [[ASC-08 · Guía de estudio de PowerShell]]                        |
| Automatización Win  | Automatizar AD, usuarios y grupos                   | [[ASC-09 · Automatización de instalación y configuración en Windows]]                        |
| Windows SO básico   | GPO, PowerShell Remoting, herramientas del sistema  | [[ASC-10 · Administración básica de sistema operativo en Windows]]                        |
| Cloud               | Despliegue por instancias/imágenes, inmutabilidad, Sysprep | [[ASC-11 · Instalación y administración en cloud]]                  |
| Repaso integrador   | Temas 6–10 resumidos                                 | [[ASC-12 · Repaso de los temas 6 al 10]]           |

---

## 🔹 Conclusiones

El examen combina teoría (test + desarrollo, 5 pts) y práctica (5 pts). La práctica exige escribir **un script en Bash y otro en PowerShell**, por lo que conviene practicar ambos: parámetros, validación, bucles, condicionales y automatización de una tarea concreta (instalar un servicio, crear usuarios, etc.).

---

## ⭐ Puntos importantes

- La práctica vale **5 puntos**: dominar Bash **y** PowerShell es decisivo.
- Repasar la comparación **Bash vs PowerShell** (texto vs objetos).
- Tener claros los conceptos transversales: mascota vs ganado, inmutabilidad, automatización.
- Saber automatizar tareas típicas: instalación de servicios (Bash) y creación de AD/usuarios (PowerShell).

---

## ❓ Dudas

- ¿La práctica pide un script desde cero o completar/corregir uno dado?
- ¿Se permite consultar la ayuda (`man`, `Get-Help`) durante la práctica?

---

## 🔗 Conexiones (muy importante)

- **Índice completo de la materia** → [[ASC-01 · Administración de Sistemas de la Cloud — Índice de la asignatura]].
- **Repaso de la segunda mitad (temas 6–10)** → [[ASC-12 · Repaso de los temas 6 al 10]].
- **Scripting Bash** → [[ASC-04 · Guía de estudio de Bash]] · **PowerShell** → [[ASC-08 · Guía de estudio de PowerShell]].
- **Transversal con otras materias** → automatización e IaC en Herramientas DevOps y Terraform/Ansible ([[HAD-07 · Ansible - introducción e instalación]]).

---

## 🧾 Resumen rápido

Examen sobre 10 puntos: test (2), desarrollo (3) y práctica (5) con un script en Bash y otro en PowerShell. Estudiar la teoría de los 10 temas y practicar scripting en ambas shells, apoyándose en el repaso integrador de los temas 6–10.
