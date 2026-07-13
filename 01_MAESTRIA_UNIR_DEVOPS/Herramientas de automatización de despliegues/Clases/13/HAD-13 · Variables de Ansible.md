# 🎓 Variables de Ansible

> Tema 9 · Ubicación de variables, facts y manipulación con Jinja2

---

## 🧠 Notas en tiempo real

### 🔹 Ubicación de variables

| Idea clave                | Desarrollo rápido                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| referenciar variables     | Con la sintaxis Jinja2 `{{ nombre_variable }}`.                                                                      |
| `set_fact`                | Módulo que permite crear variables **en directo**, durante la ejecución.                                             |
| valores por defecto       | En `defaults/main.yml` (p. ej. `nombre_usuario: Caracola`); baja prioridad, fáciles de sobrescribir.                 |
| variables de inventario   | Disponibles por host; se pueden usar en grupos o grupos de grupos.<br>![[Variable a nivel de grupo.png]] ![[Varaibles de hosts.png]] |
| facts de host             | Un **fact** es un dato de la máquina gestionada (IP, SO…). Son variables con la misma funcionalidad; los facts con el mismo nombre se sobrescriben. Ej.: `ansible_all_ipv4_addresses`. |
| variables registradas     | `register` guarda la salida de una tarea (p. ej. información de `/etc/hosts`) para usarla después.                   |
| facts definidos           | `set_fact: ejemplo_fact="hola mundo"`.                                                                               |
| variables de playbook     | Definidas directamente en el playbook (`vars:`).                                                                     |
| `vars_prompt`             | Pide un valor por consola: el programa se detiene y solicita, p. ej., el nombre de usuario para continuar.           |
| `vars_files`              | Carga ficheros de variables externos (`vars_files: - mas_variables.yml`).                                            |
| variables de bloque/tarea | Aplican a un `block` o a una tarea concreta (las de tarea son poco comunes).                                         |
| variables adicionales     | Pasadas como parámetro al ejecutar Ansible (`-e`), en formato JSON o como fichero.                                   |

### 🔹 Recopilación de facts

| Idea clave           | Desarrollo rápido                                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| módulo `setup`       | Recopila la información (facts) de la máquina gestionada; se expone en `ansible_facts` / `ansible_env`.                |
| deshabilitar facts   | Si no se necesitan, se desactivan para ahorrar tiempo de procesamiento.                                                |
| `facts.d`            | Facts **locales**: Ansible lee ficheros `*.fact` en `/etc/ansible/facts.d`, accesibles bajo `ansible_local`.          |
| cacheo de facts      | Se habilita en `ansible.cfg` para acelerar; el tiempo de validez de la caché es configurable.                          |
| `hostvars`           | Da acceso a la información de **otros hosts** ya visitados. Ej.: obtener la IP privada de la BD por su nombre de host:<br>`hostvars['basedatos.dominio.es']['ansible_eth0']['ipv4']['address']`. |

### 🔹 Manipulación de variables

| Idea clave              | Desarrollo rápido                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Jinja2                  | Motor de plantillas potente (y algo complejo). Permite filtros, bucles y condiciones sobre las variables.           |
| ejemplo (filtro + loop) | Filtrar una lista de empleados por departamento con `selectattr('departamento','equalto','Informatica')` y recorrerla con `loop`. |
| separar lógica y datos  | Idea clave: las plantillas/variables mantienen la **lógica separada de los datos**.                                  |
| filosofía de variables  | Ansible recomienda **definir cada variable una sola vez** y elegir bien su ubicación para no tener que sobrescribirla después (salvo excepciones como los `defaults` de un rol). |

---

## 🔹 Conclusiones

Las variables son el mecanismo de **parametrización** de Ansible: pueden vivir en muchos lugares (inventario, playbook, roles, `set_fact`, `vars_prompt`, `vars_files`, `-e`) con distintas prioridades. Los **facts** aportan datos reales de cada máquina (recopilados por el módulo `setup`), y **Jinja2** permite manipularlos con filtros, bucles y condiciones. La buena práctica es **definir cada variable una sola vez** en la ubicación adecuada para evitar sobrescrituras confusas.

---

## ⭐ Puntos importantes

- Las variables se referencian con `{{ variable }}` (Jinja2).
- Prioridad: `defaults/` (baja) < inventario/playbook < `set_fact`/`-e` (alta).
- Los **facts** son datos de la máquina (`ansible_facts`), recopilados por el módulo `setup`.
- `hostvars` accede a la información de otros hosts ya procesados.
- `set_fact`, `vars_prompt`, `vars_files` y `-e` son formas de definir variables.
- **Jinja2** manipula variables (filtros, bucles, condiciones) separando lógica y datos.
- Definir cada variable **una sola vez**.

---

## ❓ Dudas

- ¿Cuál es el orden de precedencia completo de las variables en Ansible?
- ¿Cuándo conviene cachear los facts?
- ¿Qué diferencia hay entre `set_fact` y `register`?

---

## 🔗 Conexiones (muy importante)

- **Variables de rol (`defaults`/`vars`)** → estructura de roles → [[HAD-12 · Tema 08 - Roles de Ansible]].
- **Se aplican sobre el inventario** → grupos y hosts → [[HAD-08 · Ansible - Inventario]].
- **Jinja2 ↔ plantillas de Puppet** → generar configuración con variables → [[HAD-03 · Utilización de Puppet — Manifests]].
- **`register`/facts ↔ outputs de Terraform** → exponer/reutilizar datos generados → [[HDO-08 · Terraform - infraestructura como código]].
- **Facts (IP, SO…) ↔ Facter de Puppet** → misma idea de descubrir datos de la máquina → [[HAD-02 · Puppet - introducción e instalación]].
- **Práctica** → [[HAD-14 · Práctica — Variables de Ansible (tema 9)]].

---

## 🧾 Resumen rápido

Las variables de Ansible parametrizan los playbooks y pueden definirse en múltiples ubicaciones con distintas prioridades (inventario, playbook, `defaults`, `set_fact`, `vars_prompt`, `vars_files`, `-e`). Los **facts** aportan datos reales de cada máquina y **Jinja2** permite manipularlos. La recomendación es definir cada variable una sola vez en el lugar adecuado.
