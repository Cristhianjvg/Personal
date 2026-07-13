# 🎓 Packer — Overview y ejemplos

> Tema 4 (práctica) · Repaso visual de Packer y ejemplos de plantillas
> 📎 Teoría completa en [[HDO-04 · Packer - compilación de imágenes]] ([[HDO-04 · Packer - compilación de imágenes]]).

---

## 🧠 Notas en tiempo real

### 🔹 Packer en la práctica

| Idea clave        | Desarrollo rápido                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| flujo de trabajo  | Escribir *template* → `packer init` → `packer validate` → `packer build` → imagen (*artifact*).          |
| estructura básica | `source` (builder + plataforma) + `build` (provisioners que configuran la imagen).                       |
| provisioners      | Shell, Ansible, etc.: configuran el software dentro de la imagen antes de sellarla.                       |
| resultado         | Imagen inmutable, versionable y portable entre proveedores (AWS, Azure, VirtualBox…).                     |

![[Resumen tema Packer.png]]

---

## 🔹 Conclusiones

Sesión práctica que repasa cómo se estructura y ejecuta una plantilla de **Packer**. Refuerza la idea clave del tema: Packer **no configura servidores en vivo**, sino que produce **imágenes inmutables** listas para desplegar, integrándose con provisioners (Ansible/shell) y con Terraform para el despliegue posterior.

---

## ⭐ Puntos importantes

- El flujo es `init → validate → build`.
- Una plantilla combina un **builder** (plataforma) con **provisioners** (configuración).
- El resultado es una **imagen inmutable** reutilizable.
- Packer se apoya en provisioners como Ansible o shell.

---

## ❓ Dudas

- ¿Cómo se parametriza una plantilla para varios entornos (dev/prod)?
- ¿Cómo se versionan las imágenes generadas?

---

## 🔗 Conexiones (muy importante)

- **Teoría de Packer** → [[HDO-04 · Packer - compilación de imágenes]] ([[HDO-04 · Packer - compilación de imágenes]]).
- **Despliegue de la imagen** → Terraform → [[HDO-06 · Terraform - infraestructura como código]].
- **Provisioning** → Ansible → [[HAD-07 · Ansible - introducción e instalación]] (Herramientas de automatización).
- **Imagen inmutable ↔ AMI** → despliegue por imágenes → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).

---

## 🧾 Resumen rápido

Repaso práctico de Packer: estructura de una plantilla, flujo `init → validate → build` y generación de imágenes inmutables. Complementa la teoría de [[HDO-04 · Packer - compilación de imágenes]] y enlaza con Terraform (despliegue) y Ansible (configuración).
