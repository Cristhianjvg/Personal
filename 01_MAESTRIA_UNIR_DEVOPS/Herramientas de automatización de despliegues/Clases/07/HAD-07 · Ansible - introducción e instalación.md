# 🎓 Ansible: introducción e instalación

---

## 🧠 Notas en tiempo real

| Idea clave                             | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| origen                                 | Proyecto de código abierto muy popular y ampliamente utilizado en GitHub.<br>Utiliza **YAML** como lenguaje de configuración.<br>Está escrito en **Python**, permitiendo ampliar funcionalidades mediante módulos o scripts en este lenguaje.<br>Aprovecha [[SSH (SECURE SHELL)]] para ejecutar comandos y administrar sistemas de forma remota sin necesidad de instalar agentes en los equipos administrados.                   |
| herramientas                           | Existen herramientas similares como **Chef, Puppet y CFEngine**.<br>La mayoría son herramientas **declarativas**, es decir, se define el estado deseado del sistema y la herramienta se encarga de alcanzarlo.<br>Ansible comparte similitudes con **SaltStack**.<br>Trabaja principalmente bajo un modelo **push**, donde el servidor Ansible envía y aplica los cambios sobre los nodos administrados.                          |
| creación de entorno de pruebas Vagrant | Para pruebas es común utilizar **Vagrant**.<br>Se puede tener Ansible instalado en la máquina **host** y administrar las máquinas virtuales desde allí.<br>También es posible instalar Ansible dentro de la propia máquina virtual según las necesidades del laboratorio o entorno de práctica.                                                                                                                                   |
| introducción playbooks                 | Utiliza **YAML** como formato de archivos para definir configuraciones; estos archivos se denominan **playbooks**.<br>En ellos se definen tareas compuestas por módulos, comandos y argumentos.<br>Las tareas pueden ejecutarse de forma síncrona o asíncrona dependiendo del escenario.<br>El objetivo es definir el **estado deseado** del sistema y permitir que Ansible garantice dicho estado en las máquinas administradas. |
| configuración                          | Los archivos YAML suelen comenzar con `---`.<br>Luego se define el grupo de **hosts** donde se ejecutarán las tareas.<br>Dentro de `tasks` se agregan tareas con nombres descriptivos y atributos específicos.<br>`become: true` permite ejecutar acciones con privilegios elevados o permisos de administrador.                                                                                                                  |
| inventario                             | El **inventario** contiene la lista de hosts o grupos de máquinas que Ansible administrará.<br>Puede definirse en archivos estáticos o generarse dinámicamente desde proveedores cloud o scripts.                                                                                                                                                                                                                                 |
| módulos                                | Ansible trabaja mediante **módulos** que ejecutan tareas específicas, como instalar paquetes, administrar servicios, copiar archivos o gestionar usuarios.<br>Ejemplos comunes: `apt`, `yum`, `service`, `copy`, `user`.                                                                                                                                                                                                          |
| agentless                              | Una característica importante es que Ansible es **agentless**, es decir, no requiere instalar agentes permanentes en los nodos administrados; normalmente basta con acceso SSH y Python disponible en el sistema remoto.                                                                                                                                                                                                          |
| idempotencia                           | Ansible busca ser **idempotente**: ejecutar el mismo playbook varias veces no debería producir cambios innecesarios si el sistema ya se encuentra en el estado deseado.                                                                                                                                                                                                                                                           |
|                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                   |

---

## ⭐ Puntos importantes

- Ansible utiliza YAML y está escrito en Python.
- Administra sistemas remotamente mediante SSH.
- Funciona bajo un modelo declarativo y push.
- Los **playbooks** definen el estado deseado del sistema.
- No requiere agentes instalados (*agentless*).
- La **idempotencia** evita cambios repetitivos e innecesarios.

---

## ❓ Dudas

- ¿Cuál es la diferencia entre Ansible y Puppet o Chef?
- ¿Cuándo conviene usar un modelo push frente a uno pull?
- ¿Qué ventajas reales ofrece que Ansible sea *agentless*?
- ¿Cómo funcionan los inventarios dinámicos en entornos cloud?
- ¿Qué sucede si una tarea del playbook falla durante la ejecución?
- ¿Cuándo es recomendable usar `become: true`?

---

## 🔗 Conexiones (muy importante)

- **Ansible vs Puppet/Chef** → Ansible es **agentless + push** (solo SSH); Puppet/Chef usan **agente + pull** → [[HAD-02 · Puppet - introducción e instalación]], [[HAD-04 · Chef]] (Chef).
- **Ansible (configura) vs Terraform (crea)** → gestión de configuración vs orquestación de infraestructura → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps).
- [[SSH (SECURE SHELL)]] → base del modelo push; mismo acceso remoto de [[ASC-03 · Administración de servidores Linux]] (Admin. de la Cloud).
- **Ansible como *provisioner*** → dentro de Packer/Terraform para configurar la imagen → [[HDO-04 · Packer - compilación de imágenes]].
- **Idempotencia / declarativo** → principio compartido con Puppet, Chef, Terraform y CloudFormation → [[CDC-11 · Infraestructura como Código]].
- **Vagrant** → laboratorio de prueba → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].
- **YAML / Python** → sintaxis de playbooks y base del lenguaje.

---

## 🧭 Ruta Ansible en esta asignatura

Inventario → Playbooks → **Roles** ([[HAD-12 · Tema 08 - Roles de Ansible]]) → **Variables** ([[HAD-13 · Variables de Ansible]]) → Prácticas.

---

## 🧾 Resumen rápido (2–3 líneas)

Ansible es una herramienta de automatización y gestión de configuración basada en YAML y Python que utiliza SSH para administrar sistemas remotamente. Mediante playbooks permite definir el estado deseado de servidores y aplicaciones, automatizando tareas de forma declarativa, repetible e idempotente.