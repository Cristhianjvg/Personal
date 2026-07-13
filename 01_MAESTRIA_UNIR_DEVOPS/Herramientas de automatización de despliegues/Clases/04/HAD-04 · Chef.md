# 🎓 Chef

---

## 🧠 Notas en tiempo real

| Idea clave | Desarrollo rápido |
| ---------- | ----------------- |
| Chef | Framework de automatización que permite gestionar infraestructura como código (IaC). |
| Objetivo | Automatizar configuración, despliegue y administración de servidores. |
| Ventajas | Facilita despliegues consistentes, pruebas automatizadas y buenas prácticas DevOps. |
| Lenguaje | Utiliza un DSL basado en Ruby para abstraer recursos del sistema. |
| Servidor Chef | Centraliza configuraciones, políticas, cookbooks y metadatos de los nodos. |
| Nodo | Máquina administrada por Chef mediante `chef-client`. |
| Chef Run | Proceso donde el nodo solicita y aplica configuraciones desde el servidor Chef. |
| Roles | Definen atributos y listas de recetas que se aplican a un nodo. |
| Run List | Lista de recetas y roles que ejecutará un nodo. |
| Chef Workstation | Entorno donde se desarrollan cookbooks, roles, pruebas y configuraciones. |
| Chef Repo | Repositorio que almacena cookbooks, roles, entornos y demás artefactos. |
| Cookbook | Conjunto reutilizable de configuraciones y recursos para los nodos. |
| Recipe | Archivo que define recursos y tareas específicas para configurar un nodo. |
| Recursos | Elementos configurables como paquetes, usuarios, archivos o servicios. |
| Atributos | Valores de configuración de los nodos, como nombres, versiones o parámetros. |
| Data Bags | Almacenes de datos globales compartidos entre nodos. |
| Chef Client | Agente que ejecuta recetas y aplica configuraciones en el nodo. |
| Chef Solo | Herramienta para ejecutar cookbooks sin necesidad de servidor Chef. |
| Knife | Herramienta CLI para administrar nodos, cookbooks y servidores Chef. |
| Test Kitchen | Herramienta para probar cookbooks en entornos aislados. |

---

## ⭐ Puntos importantes

- Chef aplica el concepto de Infraestructura como Código (IaC).
- Los cookbooks y recipes permiten reutilizar configuraciones.
- Chef utiliza Ruby DSL para abstraer recursos del sistema operativo.
- Los nodos ejecutan configuraciones mediante `chef-client`.
- Test Kitchen permite validar configuraciones antes de producción.

---

## ❓ Dudas

- ¿Cuándo conviene usar Chef Solo en lugar de un servidor Chef?
- ¿Cómo se organizan correctamente los cookbooks grandes?
- ¿Qué diferencias existen entre atributos y data bags?
- ¿Cómo funciona internamente el proceso de Chef Run?

---

## 🔗 Conexiones (muy importante)

- **Chef ↔ Puppet ↔ Ansible** → las tres son herramientas de **gestión de configuración**; Chef y Puppet usan agente/*pull*, Ansible es *agentless*/*push* → [[HAD-02 · Puppet - introducción e instalación]], [[HAD-07 · Ansible - introducción e instalación]].
- **Ruby DSL ↔ declarativo** → misma idea que el HCL de Terraform → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps).
- **`chef-client` (pull) ↔ modelo push de Ansible** → comparar paradigmas de despliegue.
- **Test Kitchen / ChefSpec** → pruebas del código de infraestructura → [[HAD-05 · Chef - Pruebas Unitarias con ChefSpec]], [[HAD-06 · Chef - Pruebas de Integración con Test Kitchen]].
- **IaC / DevOps / CI-CD** → misma familia que Terraform y CloudFormation → [[CDC-11 · Infraestructura como Código]] (Cloud Computing).

---

## 🧾 Resumen rápido (2–3 líneas)

Chef es una herramienta de automatización de infraestructura que permite configurar servidores mediante código reutilizable. Utiliza cookbooks, recipes y recursos para administrar nodos de forma centralizada y consistente dentro de entornos DevOps.