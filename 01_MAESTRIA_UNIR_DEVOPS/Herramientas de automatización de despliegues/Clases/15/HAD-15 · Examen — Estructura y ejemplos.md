# 🎓 Examen — Estructura y ejemplos

> Formato del examen de Herramientas de automatización de despliegues

---

## 🧠 Notas en tiempo real

### 🔹 Estructura del examen

| Parte            | Cantidad     | Puntos | Detalle                                                                                           |
| ---------------- | ------------ | ------ | ------------------------------------------------------------------------------------------------- |
| Test             | 10 preguntas | 2      | 4 opciones, solo 1 correcta. **Las incorrectas restan.** 0,2 pts por acierto.                     |
| Preguntas cortas | 5 preguntas  | 5      | Concretas: centrarse **solo** en responder lo que se pide. 1 pto cada una.                         |
| Caso práctico    | 1 caso       | 3      | Con **alguna de las 3 herramientas** estudiadas (Puppet, Chef, Ansible).                           |
| **Total**        |              | **10** | ⚠️ **TODOS los temas entran.**                                                                     |

### 🔹 Ejemplos de preguntas cortas

- ¿Qué son los **facts** y qué es **Facter** en Puppet?
- Describe las **carpetas que forman un rol** en Ansible.
- Escribe el código Puppet que asegura que el directorio `/home/algo/que/hacer` **existe**.
- Escribe el código Chef de una **prueba unitaria** que compruebe que una receta está incluida.
- **Identifica los errores** en el siguiente playbook.

### 🔹 Ejemplo de parte práctica

Describir la **estructura de carpetas** necesaria para el proyecto, además de:
- Contenido de todos los **ficheros de código** y su ubicación (manifest, role, recipes, etc.).
- Contenido del resto de ficheros (`*.txt`, `*.json`…) que se consideren necesarios y dónde van.

> 📌 Pendiente: **hacer el examen demo después de estudiar.**

---

## 🔹 Conclusiones

El examen cubre las **tres herramientas** (Puppet, Chef, Ansible) y pesa mucho la parte escrita: 5 pts de preguntas cortas + 3 pts de caso práctico. Conviene **memorizar la sintaxis mínima** de cada una (recurso Puppet, prueba ChefSpec, estructura de rol/playbook Ansible) y saber **detectar errores** en código. Ojo: en el test las respuestas incorrectas **restan**.

---

## ⭐ Puntos importantes

- **8 pts** dependen de escribir/razonar (cortas + práctica) → dominar sintaxis.
- En el test, **las incorrectas restan** (0,2 por acierto).
- El caso práctico pide **estructura de carpetas + contenido de ficheros**.
- Entran **todos los temas** y **las 3 herramientas**.

---

## ❓ Dudas

- ¿El caso práctico deja elegir la herramienta o la impone el enunciado?
- ¿Cuánto resta exactamente cada respuesta incorrecta del test?

---

## 🔗 Conexiones (muy importante)

- **Puppet** → [[HAD-02 · Puppet - introducción e instalación]], [[HAD-03 · Utilización de Puppet — Manifests]].
- **Chef** → [[HAD-04 · Chef]], [[HAD-05 · Chef - Pruebas Unitarias con ChefSpec]], [[HAD-06 · Chef - Pruebas de Integración con Test Kitchen]].
- **Ansible** → [[HAD-07 · Ansible - introducción e instalación]], [[HAD-08 · Ansible - Inventario]], [[HAD-12 · Tema 08 - Roles de Ansible]], [[HAD-13 · Variables de Ansible]].
- **Comparativa transversal** de las 3 herramientas → [[00_MOC Maestría DevOps]].

---

## 🧾 Resumen rápido

Examen sobre 10 puntos: test de 10 (2 pts, restan las incorrectas), 5 preguntas cortas (5 pts) y 1 caso práctico (3 pts) con una de las 3 herramientas. Entran todos los temas; hay que dominar la sintaxis de Puppet, Chef y Ansible y saber detectar errores. Pendiente hacer el examen demo.
