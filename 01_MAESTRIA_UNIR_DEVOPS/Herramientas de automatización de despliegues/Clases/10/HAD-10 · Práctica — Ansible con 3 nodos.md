# 🎓 Práctica — Ansible con 3 nodos

> Tema 7 (práctica) · Gestionar 3 nodos con Ansible desde un nodo de control

---

## 🧠 Notas en tiempo real

### 🔹 Montaje

| Idea clave        | Desarrollo rápido                                                                                          |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| topología         | Un **nodo de control** (con Ansible) gestiona **3 nodos** administrados vía SSH.                            |
| inventario        | Define los 3 hosts (y grupos, p. ej. `web`, `db`) → base de la ejecución.                                   |
| conexión          | *Agentless*: solo requiere SSH + Python en los nodos; modelo **push**.                                      |
| ejecución         | `ansible all -i inventory -m ping` para validar; luego playbooks/roles sobre los grupos.                    |

---

## 🔹 Conclusiones

Práctica base del modelo de Ansible: desde un único **nodo de control** se administran varios nodos a la vez usando el **inventario** y SSH, sin instalar agentes. Es el escenario típico previo a aplicar roles y variables sobre una flota de máquinas.

---

## ⭐ Puntos importantes

- Un nodo de control gestiona **N nodos** vía SSH (agentless, push).
- El **inventario** define y agrupa los nodos.
- `ping` (módulo) valida la conectividad antes de ejecutar tareas.

---

## ❓ Dudas

- ¿Cómo se distribuyen las claves SSH a los 3 nodos?
- ¿Se aplican distintos roles según el grupo de cada nodo?

---

## 🔗 Conexiones (muy importante)

- **Inventario y grupos** → [[HAD-08 · Ansible - Inventario]].
- **Qué se ejecuta en cada nodo** → [[HAD-12 · Tema 08 - Roles de Ansible]], [[HAD-13 · Variables de Ansible]].
- **Acceso por SSH** → [[SSH (SECURE SHELL)]] · [[ASC-03 · Administración de servidores Linux]] (Admin. de la Cloud).
- **Entorno** → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].

---

## 🧾 Resumen rápido

Práctica de Ansible con un nodo de control que administra 3 nodos por SSH (agentless, push). Se apoya en el inventario para agrupar los hosts y en roles/variables para configurarlos.
