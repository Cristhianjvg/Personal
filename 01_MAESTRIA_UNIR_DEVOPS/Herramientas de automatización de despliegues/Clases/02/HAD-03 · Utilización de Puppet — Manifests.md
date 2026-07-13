# 🎓 Utilización de Puppet — Manifests

> Tema 2 · Componentes de un manifest de Puppet

---

## 🧠 Notas en tiempo real

### 🔹 Componentes de un manifest

Los archivos **manifest** contienen la información de configuración. Sus componentes principales:

| Idea clave    | Desarrollo rápido                                                                              |
| ------------- | --------------------------------------------------------------------------------------------- |
| recursos      | Elementos de configuración individuales (el estado deseado de algo: paquete, servicio, archivo…). |
| archivos      | Archivos físicos que pueden servirse a los agentes.                                            |
| plantillas    | Se usan para rellenar/generar archivos de forma dinámica.                                      |
| nodos         | Especifican la configuración de cada agente.                                                   |
| clases        | Colecciones de recursos.                                                                       |
| definiciones  | Colecciones compuestas de recursos.                                                            |
| módulo        | Conjunto **portable y reutilizable** del manifiesto junto con otros componentes.              |

---

## 🔹 Conclusiones

Un **manifest** organiza la configuración en piezas reutilizables: los **recursos** son la unidad mínima (estado deseado), las **clases** y **definiciones** los agrupan, los **nodos** dicen qué se aplica a cada agente y los **módulos** empaquetan todo de forma portable. Esta estructura es la que hace que Puppet escale de una regla suelta a la gestión de infraestructuras completas.

---

## ⭐ Puntos importantes

- El **recurso** es la unidad básica de configuración (estado deseado).
- Las **clases** agrupan recursos; las **definiciones** los componen.
- Los **nodos** asignan configuración a cada agente.
- Los **módulos** son portables y reutilizables (empaquetan manifests + archivos + plantillas).
- Las **plantillas** generan archivos dinámicos.

---

## ❓ Dudas

- ¿Cuál es la diferencia práctica entre una clase y una definición?
- ¿Cómo se estructura un módulo reutilizable en Puppet?
- ¿Las plantillas de Puppet usan un motor tipo Jinja2/ERB?

---

## 🔗 Conexiones (muy importante)

- **Continúa [[HAD-02 · Puppet - introducción e instalación]]** → aquí se aplican los conceptos a la estructura de un manifest.
- **Módulos/roles reutilizables ↔ roles de Ansible** → misma idea de encapsular y reutilizar → [[HAD-12 · Tema 08 - Roles de Ansible]].
- **Plantillas ↔ Jinja2 de Ansible** → generar archivos de configuración con variables → [[HAD-13 · Variables de Ansible]].
- **Recurso declarativo ↔ Terraform/CloudFormation** → declarar el estado deseado → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps), [[CDC-11 · Infraestructura como Código]] (Cloud Computing).

---

## 🧾 Resumen rápido

Los **manifests** de Puppet organizan la configuración en recursos, archivos, plantillas, nodos, clases, definiciones y módulos. El recurso es la unidad mínima (estado deseado) y los módulos permiten empaquetar configuración de forma portable y reutilizable.
