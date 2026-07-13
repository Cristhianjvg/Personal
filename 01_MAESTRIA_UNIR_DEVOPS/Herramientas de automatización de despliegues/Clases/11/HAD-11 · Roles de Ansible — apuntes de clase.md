# 🎓 Roles de Ansible — apuntes de clase

> Tema 8 · Estructura de un rol, includes/imports, roles envoltorio y módulos
> 📎 Versión detallada en [[HAD-12 · Tema 08 - Roles de Ansible]].

---

## 🧠 Notas en tiempo real

### 🔹 Roles

| Idea clave         | Desarrollo rápido                                                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ansible Galaxy     | Repositorio web donde la comunidad publica y descarga **roles**. En el playbook, los roles se ejecutan **antes** que las tareas.                          |
| crear un rol       | Convención de nombres `<identificador>.<nombreRol>` (p. ej. `ansibleunir.php`):<br>`ansible-galaxy init ansibleunir.php`<br>![[Estructura de roles.png]] |
| estructura del rol | Carpetas con un `main.yml` de entrada:<br>• `README.md` (propósito/variables)<br>• `defaults/main.yml` (variables por defecto, baja prioridad)<br>• `vars/main.yml` (variables de mayor prioridad)<br>• `files/` (copiar archivos tal cual)<br>• `handlers/main.yml` (tareas notificadas, p. ej. reiniciar servicio)<br>• `meta/main.yml` (metadatos y dependencias)<br>• `tasks/main.yml` (punto de entrada de tareas)<br>• `templates/` (plantillas Jinja2) |
| includes/imports   | **`include_tasks`** = carga **dinámica** (en ejecución, admite variables calculadas y condiciones).<br>**`import_tasks`** = carga **estática** (antes de ejecutar). |
| roles envoltorio   | Rol que **envuelve** otro para adaptarlo a un caso concreto (p. ej. fijar variables para Debian).                                                         |
| flexibles vs rígidos | Flexibles (Ansible Galaxy, reutilizables) vs rígidos (propios, específicos de un cliente/aplicación).                                                   |
| módulos            | Fragmentos de código que ejecutan una acción concreta en el nodo remoto (`apt`, `copy`, `template`, `service`…). Se usan desde CLI o dentro de tareas.    |
| ¿rol o módulo?     | **Rol** para organizar varias tareas (instalar+configurar+arrancar un servicio); **módulo** para una acción concreta o integrar con una API/servicio externo. |

---

## 🔹 Conclusiones

Los **roles** organizan la automatización de Ansible en una estructura estándar y reutilizable (tareas, variables, archivos, plantillas, handlers y metadatos), evitando playbooks largos e inmantenibles. Se comparten vía **Ansible Galaxy**, se cargan con `include_tasks` (dinámico) o `import_tasks` (estático) y pueden adaptarse con **roles envoltorio**. Frente a ellos, los **módulos** resuelven acciones concretas: la regla es *rol para agrupar tareas, módulo para una acción específica*.

---

## ⭐ Puntos importantes

- Un rol agrupa tareas, variables, archivos, plantillas, handlers y metadatos.
- `ansible-galaxy init` crea la estructura base; `tasks/main.yml` es el punto de entrada.
- `defaults/` (baja prioridad) vs `vars/` (alta prioridad).
- `include_tasks` (dinámico) vs `import_tasks` (estático).
- **Rol envoltorio** adapta un rol general a un caso concreto.
- Rol = varias tareas; módulo = acción concreta.

---

## ❓ Dudas

- ¿Cuándo conviene `include_tasks` frente a `import_tasks`?
- ¿Cuándo usar un rol propio en vez de uno de Ansible Galaxy?
- ¿Cuál es la diferencia entre un rol y un módulo?

---

## 🔗 Conexiones (muy importante)

- **Versión detallada** → [[HAD-12 · Tema 08 - Roles de Ansible]].
- **Los roles ejecutan sobre el inventario** → [[HAD-08 · Ansible - Inventario]].
- **Variables del rol (`defaults`/`vars`)** → [[HAD-13 · Variables de Ansible]].
- **Roles ↔ módulos de Puppet** → misma idea de reutilización → [[HAD-03 · Utilización de Puppet — Manifests]].
- **Plantillas Jinja2** → generar configuración con variables.
- **Handlers ↔ `systemctl`** → gestión de servicios de Linux → [[ASC-06 · Administración básica de sistemas operativos en Linux]] (Admin. de la Cloud).

---

## 🧾 Resumen rápido

Los roles de Ansible estructuran la automatización en carpetas reutilizables (tasks, vars, files, templates, handlers, meta). Se comparten con Ansible Galaxy, se cargan con `include_tasks`/`import_tasks` y se adaptan con roles envoltorio. Un rol agrupa tareas; un módulo ejecuta una acción concreta.
