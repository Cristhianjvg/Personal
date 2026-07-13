# 🎓 Terraform multinube — Práctica

> Tema 6 (práctica) · Desplegar en varios proveedores (AWS, Azure, GCP) con módulos
> 📎 Teoría en [[HDO-07 · FUncionalidades avanzadas de terraform]] y [[HDO-08 · Terraform - infraestructura como código]].

---

## 🧠 Notas en tiempo real

### 🔹 Ejemplo multinube con módulos

| Idea clave        | Desarrollo rápido                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| idea              | Un mismo proyecto Terraform gestiona infraestructura en **AWS, Azure y GCP** desde un lenguaje único. |
| módulos por nube  | Cada proveedor se encapsula en su **módulo** (variables + recursos propios de ese *provider*).        |
| providers         | Se declara un `provider` por nube; los módulos reciben sus variables.                                 |
| ventaja           | Evita el *lock-in* de un solo proveedor y reutiliza la misma lógica.                                  |

![[Multinube proveedores.png]]
![[MUltinub modulos.png]]
![[Multinube Azure modulo.png]]
![[Multinube GCP modulo.png]]

---

## 🔹 Conclusiones

La práctica muestra la principal ventaja de Terraform frente a herramientas nativas (como CloudFormation): con **módulos** y varios **providers** se puede desplegar en **múltiples nubes** desde un único código HCL, reduciendo la dependencia de un proveedor. Cada nube se aísla en su módulo, manteniendo el proyecto ordenado y reutilizable.

---

## ⭐ Puntos importantes

- Terraform es **multi-cloud**: un solo lenguaje para AWS, Azure y GCP.
- Cada proveedor se encapsula en su **módulo**.
- Reduce el *vendor lock-in*.
- Reutiliza lógica y variables entre entornos y nubes.

---

## ❓ Dudas

- ¿Cómo se gestiona un único `tfstate` con recursos de varias nubes?
- ¿Cómo se manejan las credenciales de cada proveedor de forma segura?

---

## 🔗 Conexiones (muy importante)

- **Módulos y backends** → [[HDO-08 · Terraform - infraestructura como código]] (tema 6 parte 2).
- **Provisioners y variables** → [[HDO-07 · FUncionalidades avanzadas de terraform]].
- **Multinube ↔ multicloud** → estrategia vista en Cloud Computing → [[CDC-08 · Discusión sobre Cloud Computing]].
- **Ventaja frente a CloudFormation** (solo AWS) → [[CDC-11 · Infraestructura como Código]].

---

## 🧾 Resumen rápido

Práctica de Terraform **multinube**: usando módulos y varios *providers* se despliega infraestructura en AWS, Azure y GCP desde un único proyecto HCL, evitando la dependencia de un proveedor y reutilizando la misma lógica.

![[Resumen tema 6 parte 2.png]]
