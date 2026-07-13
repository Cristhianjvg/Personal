# 🎓 Ansible: Inventario

---

## 🧠 Notas en tiempo real

| Idea clave                           | Desarrollo rápido                                                                                                                                                                                                                                                                                         |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es inventario                    | Es el conjunto de máquinas o nodos que Ansible gestionará.<br>Puede incluir servidores físicos, máquinas virtuales, contenedores o servicios cloud.                                                                                                                                                    |
| fichero inventario                   | Ansible lee por defecto el inventario desde `/etc/ansible/hosts`.<br>Es recomendable especificar el fichero mediante la opción `-i` para mayor control y portabilidad.<br>`ansible all -i /path/inventory -m ping`<br><br>Los inventarios pueden escribirse en formato **INI, YAML o JSON** e incluir puertos personalizados y rangos de hosts. |
| opciones de configuración inventario | Permiten definir parámetros específicos de conexión para cada host.<br>Ejemplo:<br>`alpha ansible_host=192.168.1.10`<br><br>Otras opciones frecuentes incluyen:<br>`ansible_user`, `ansible_port`, `ansible_ssh_private_key_file`.                                                                   |
| variables                            | Se pueden definir variables dentro del inventario, aunque no siempre es la mejor práctica para configuraciones complejas.<br>Es posible manejar múltiples ficheros de inventario.<br>Ejemplos de variables: `vhost`, `database_name`, `app_env`.                                                    |
| grupos inventario                    | Permiten agrupar servidores según función o rol, por ejemplo: balanceadores de carga, servidores web o bases de datos.<br><br>Las variables de grupo se definen usando el sufijo `:vars`.<br>También pueden existir **grupos de grupos** (*children*).<br>Un inventario bien estructurado funciona además como documentación del entorno.      |
| inventarios dinámicos                | Utilizados principalmente en entornos grandes o cloud donde las máquinas cambian constantemente.<br>Se generan normalmente en formato JSON.<br>Es posible implementar scripts o ejecutables (por ejemplo en Python) que generen estos inventarios dinámicamente.<br>Existen scripts y plugins oficiales como ejemplo. |
| inventarios múltiples                | Permiten combinar diferentes inventarios, por ejemplo máquinas físicas y servidores cloud.<br>Puede pasarse un directorio completo como parámetro y Ansible leerá y fusionará automáticamente la información encontrada.                                                                              |
| host patterns                        | Ansible permite seleccionar hosts mediante patrones.<br>Ejemplos:<br>`all` → todos los hosts<br>`webservers` → grupo específico<br>`web*` → coincidencias por nombre<br>`webservers:dbservers` → combinación de grupos.                                                                             |
| validación                           | Es recomendable validar el inventario antes de ejecutar tareas.<br>Comandos como `ansible-inventory --list -i inventory` ayudan a visualizar y comprobar la estructura del inventario.                                                                                                                |

---

## ⭐ Puntos importantes

- El inventario define las máquinas administradas por Ansible.
- Puede escribirse en INI, YAML o JSON.
- Es recomendable usar `-i` en lugar del inventario por defecto.
- Los grupos permiten organizar servidores y reutilizar variables.
- Los inventarios dinámicos son comunes en cloud y grandes infraestructuras.
- Un buen inventario también sirve como documentación técnica.

---

## ❓ Dudas

- ¿Cuándo conviene usar inventarios dinámicos en lugar de estáticos?
- ¿Qué ventajas tiene YAML frente a INI para inventarios grandes?
- ¿Es recomendable guardar variables directamente en el inventario?
- ¿Cómo se fusionan múltiples inventarios y qué conflictos pueden surgir?
- ¿Qué diferencias existen entre variables de host y variables de grupo?
- ¿Cómo funcionan los plugins de inventario para AWS o cloud providers?

---

## 🔗 Conexiones (muy importante)

- **El inventario es la base** → los **playbooks** y **roles** ([[HAD-12 · Tema 08 - Roles de Ansible]]) ejecutan sobre los hosts/grupos definidos aquí.
- **Inventario dinámico ↔ cloud** → generado desde AWS/proveedores (como los inventarios dinámicos de EC2) → [[CDC-10 · Introducción a AWS]].
- **Grupos/vars ↔ variables de grupo/host** → se amplía en [[HAD-13 · Variables de Ansible]].
- [[SSH (SECURE SHELL)]] → conexión a cada host (modelo *push* de Ansible) → [[ASC-03 · Administración de servidores Linux]].
- **`ansible_ssh_private_key_file`** → autenticación por clave, igual que en Admin. de la Cloud.
- **Python** → scripts de inventarios dinámicos.

---

## 🧾 Resumen rápido (2–3 líneas)

El inventario en Ansible define las máquinas y grupos que serán administrados. Puede ser estático o dinámico y permite organizar hosts, configurar conexiones y definir variables, constituyendo la base sobre la que los playbooks ejecutan tareas automatizadas.