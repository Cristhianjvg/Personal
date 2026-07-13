# 🎓 Entornos de pruebas con Vagrant y WSL

> Tema 0 · Preparación del laboratorio de la asignatura

---

## 🧠 Notas en tiempo real

### 🔹 Herramientas del entorno

| Idea clave  | Desarrollo rápido                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| VirtualBox  | Hipervisor **Tipo 2** que ejecuta las máquinas virtuales de prueba.                                    |
| Vagrant     | Automatiza la creación/configuración de VMs desde un `Vagrantfile` (entornos reproducibles).           |
| Puppet      | Herramienta de gestión de configuración que se practicará sobre esas VMs.                              |
| WSL         | En Windows, usar **únicamente WSL** para el entorno.                                                   |

### 🔹 Notas de configuración

| Idea clave           | Desarrollo rápido                                                                 |
| -------------------- | --------------------------------------------------------------------------------- |
| issues del entorno   | ![[Pasted image 20260420155031.png\|574]] ![[Pasted image 20260420155046.png\|588]] |
| issues en clase      | ![[Pasted image 20260420155144.png\|599]]                                          |
| entrega actividades  | ![[Pasted image 20260420155536.png]]                                              |

---

## 🔹 Conclusiones

Antes de automatizar despliegues hay que montar un **laboratorio reproducible**: VirtualBox como hipervisor, Vagrant para levantar/derribar las VMs desde código y (en Windows) WSL como entorno base. Este montaje es el que permite practicar Puppet, Chef y Ansible sin tocar máquinas reales.

---

## ⭐ Puntos importantes

- El laboratorio se apoya en **VirtualBox + Vagrant** (+ **WSL** en Windows).
- Vagrant crea entornos **reproducibles y desechables** desde un `Vagrantfile`.
- Sobre este entorno se practicarán Puppet, Chef y Ansible.

---

## ❓ Dudas

- ¿Qué caja base (*box*) de Vagrant se usa en las prácticas?
- ¿Cómo se comparten carpetas entre el host (WSL) y la VM?

---

## 🔗 Conexiones (muy importante)

- **Vagrant/VirtualBox ↔ virtualización Tipo 2** → [[CDC-05 · Tecnologías de virtualización]] (Cloud Computing).
- **Entornos de prueba** → mismo rol que en Test Kitchen (Chef) → [[HAD-06 · Chef - Pruebas de Integración con Test Kitchen]].
- **Base para practicar** → Puppet ([[HAD-02 · Puppet - introducción e instalación]]) y Ansible ([[HAD-07 · Ansible - introducción e instalación]]).
- **Entornos desechables ↔ Terraform** → misma idea de crear/destruir → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps).

---

## 🧾 Resumen rápido

Preparación del laboratorio de la asignatura: VirtualBox como hipervisor, Vagrant para levantar VMs reproducibles y WSL como entorno en Windows. Sobre esta base se practicarán las herramientas de gestión de configuración (Puppet, Chef, Ansible).
