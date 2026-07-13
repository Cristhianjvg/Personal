# 🎓 Laboratorio — Instalación completa de WordPress con Ansible

> Tema 7 (práctica) · Actividad 3 — desplegar WordPress con Ansible

---

## 🧠 Notas en tiempo real

### 🔹 Enunciado de la actividad

| Idea clave   | Desarrollo rápido                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------- |
| objetivo     | Realizar la **Actividad 3**: instalación completa de WordPress con Ansible (tema 7) en un entorno compartido.        |
| duración     | 2 h; la sesión será grabada.                                                                                         |
| entregable   | Un `.zip` con todos los archivos, carpetas e informes: `Vagrantfile`, playbooks, roles, etc.                        |
| plazo        | Si no se termina en el laboratorio, hay tiempo hasta la fecha límite del aula.                                       |
| host         | No hace falta apuntar a `book.example.com`; con `localhost` es suficiente.                                           |
| dinámica     | Individual (no grupos). Dudas por chat. Se dan permisos para compartir pantalla y micrófono.                        |

---

## 🔹 Conclusiones

Práctica integradora del bloque de Ansible: partiendo de un entorno **Vagrant**, se automatiza con **playbooks/roles** la instalación completa de WordPress (servidor web, PHP, base de datos y la propia aplicación). Reúne inventario, roles, variables y plantillas en un caso realista de despliegue.

---

## ⭐ Puntos importantes

- Actividad **individual** con entrega en `.zip` (Vagrantfile + playbooks/roles).
- WordPress = web + PHP + base de datos → buen caso para **roles** de Ansible.
- Basta con `localhost`; entorno montado sobre Vagrant.

---

## ❓ Dudas

- ¿Se exige separar la instalación en varios roles (web, php, db)?
- ¿Qué se valora más en el informe: el código o la explicación?

---

## 🔗 Conexiones (muy importante)

- **Entorno de laboratorio** → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].
- **Piezas que se usan** → [[HAD-08 · Ansible - Inventario]] + [[HAD-12 · Tema 08 - Roles de Ansible]] + [[HAD-13 · Variables de Ansible]].
- **Base teórica** → [[HAD-07 · Ansible - introducción e instalación]].
- **WordPress = arquitectura multicapa** (web/app/datos) → [[HDO-03 · Arquitectura de Aplicaciones]] (Herramientas DevOps).

---

## 🧾 Resumen rápido

Laboratorio práctico (Actividad 3) para instalar WordPress completo con Ansible sobre un entorno Vagrant, integrando inventario, roles, variables y plantillas. Entrega individual en `.zip` con Vagrantfile y playbooks.
