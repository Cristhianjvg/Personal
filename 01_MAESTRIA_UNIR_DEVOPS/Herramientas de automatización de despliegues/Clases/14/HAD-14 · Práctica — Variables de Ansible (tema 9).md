# 🎓 Práctica — Variables de Ansible (tema 9)

> Tema 9 (práctica) · Usar variables, facts y plantillas Jinja2

---

## 🧠 Notas en tiempo real

### 🔹 Objetivo de la práctica

| Idea clave        | Desarrollo rápido                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| meta              | Aplicar los distintos tipos de variables y facts de [[HAD-13 · Variables de Ansible]] en un playbook.  |
| variables         | Definir valores en `defaults`, inventario, `vars`, `set_fact` y `-e`, observando su prioridad.        |
| facts             | Recopilar con el módulo `setup` y usar datos como IP/SO en las tareas.                                 |
| plantillas Jinja2 | Generar un archivo de configuración sustituyendo variables con `template`.                             |

---

## 🔹 Conclusiones

Práctica para consolidar el manejo de **variables y facts** en Ansible: dónde declararlas, cómo se sobrescriben según su prioridad y cómo usarlas dentro de plantillas **Jinja2** para generar configuración dinámica. Refuerza la teoría de [[HAD-13 · Variables de Ansible]].

---

## ⭐ Puntos importantes

- Practicar la **precedencia** de variables (defaults < inventario < `-e`).
- Usar **facts** (`ansible_*`) dentro de tareas y plantillas.
- Generar archivos con **`template`** + Jinja2.

---

## ❓ Dudas

- ¿Qué variable "gana" cuando coinciden inventario y `set_fact`?
- ¿Cómo se depura el valor final de una variable? (`debug`)

---

## 🔗 Conexiones (muy importante)

- **Teoría** → [[HAD-13 · Variables de Ansible]].
- **Roles y sus variables** → [[HAD-12 · Tema 08 - Roles de Ansible]].
- **Inventario (variables de grupo/host)** → [[HAD-08 · Ansible - Inventario]].
- **Jinja2 ↔ plantillas de Puppet** → [[HAD-03 · Utilización de Puppet — Manifests]].

---

## 🧾 Resumen rápido

Práctica del tema 9: declarar variables en distintas ubicaciones observando su prioridad, usar facts recopilados con `setup` y generar configuración con plantillas Jinja2. Aplica directamente la teoría de [[HAD-13 · Variables de Ansible]].
