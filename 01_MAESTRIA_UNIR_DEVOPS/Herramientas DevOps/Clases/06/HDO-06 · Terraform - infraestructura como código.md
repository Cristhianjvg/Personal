# 🎓 Terraform: infraestructura como código

> Tema 5 · Fundamentos de Terraform (HCL, estado, providers, ciclo de vida)

---

## 🧠 Notas en tiempo real

### 🔹 Terraform

| Idea clave     | Desarrollo rápido                                                                                                                                                                                                                                                                      |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IaC            | **Infrastructure as Code (IaC)** permite administrar infraestructura mediante código.<br>Beneficios: reducción de costos operativos, testing y validación, entornos estables y escalables, versionado, consistencia entre ambientes, documentación implícita y seguridad mejorada. |
| beneficios     | Terraform se enfoca en la **orquestación de infraestructura**, no únicamente en configuraciones.<br>Permite infraestructura inmutable, uso de código declarativo, portabilidad entre proveedores y automatización del aprovisionamiento y cambios.                                |
| funciona       | Funciona mediante dos componentes principales:<br>**fuente de datos y definición**: archivos `.tf` y fichero de estado (`terraform.tfstate`).<br>**proveedores (providers)**: AWS, Azure, Google Cloud, Kubernetes y otros servicios compatibles.                                |
| características | - IaC (*Infrastructure as Code*)<br>- planificación previa de ejecución (*plan*)<br>- grafo de dependencias entre recursos<br>- automatización y control de cambios<br>- gestión del estado de infraestructura<br>![[Terraform Caracteristicas.png]]                           |
| lenguaje HCL   | Terraform utiliza **HCL (HashiCorp Configuration Language)**, un lenguaje declarativo diseñado para describir infraestructura de forma legible y reutilizable.                                                                                                                        |
| estado         | El fichero de estado (`terraform.tfstate`) almacena la infraestructura creada y su relación con el código Terraform.<br>Permite saber qué recursos existen y qué cambios deben aplicarse.                                                                                            |
| providers      | Los **providers** permiten que Terraform interactúe con servicios externos.<br>Ejemplos: AWS, Azure, DigitalOcean, Docker, Kubernetes, GitHub y otros.                                                                                                                               |

### 🔹 Casos de uso

| Idea clave                   | Desarrollo rápido                                                                                                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| aplicaciones multicapa       | Terraform permite desplegar arquitecturas multicapa, integrando servidores, bases de datos, balanceadores y redes.<br>![[Terraform Aplicación multicapa.png]]                                         |
| entornos desechables         | Permite crear y destruir entornos temporales para testing, QA o laboratorios de práctica de manera rápida y reproducible.<br>![[Terraform Entornos deshechable.png]]                                  |
| redes definidas por software | Automatiza la creación de redes, subredes, reglas de firewall y componentes de networking.<br>![[Terraform en redes definidas por Software.png]]                                                     |
| despliegue multinube         | Facilita la administración de infraestructura en múltiples proveedores cloud desde un único lenguaje declarativo.<br>![[Terraform en Multinube.png]]                                                  |
| estructura de Terraform      | Se recomienda organizar proyectos mediante **módulos**, separando recursos y responsabilidades para mejorar mantenimiento y reutilización.<br>![[Estructura de terraform.png]]                        |
| ciclo de vida                | `init`: inicializa directorio y descarga providers.<br>`plan`: muestra acciones previstas.<br>`apply`: ejecuta cambios.<br>`destroy`: elimina infraestructura creada cuando ya no es necesaria.      |
| recomendaciones              | Buenas prácticas: modularización, manejo adecuado de dependencias, uso de variables y outputs, control del estado, revisión del `plan`, y tratar la infraestructura como código versionado y evolutivo. |
| integración DevOps           | Terraform suele integrarse con CI/CD y herramientas DevOps para automatizar creación de infraestructura antes del despliegue de aplicaciones.                                                         |

### 🔹 Conclusión

Terraform transforma la infraestructura en código reproducible y versionable. En lugar de crear servidores, redes o servicios manualmente, permite describirlos declarativamente y automatizar su ciclo de vida, favoreciendo entornos consistentes y escalables.

---

## ⭐ Puntos importantes

- Terraform implementa **Infrastructure as Code (IaC)**.
- Utiliza **HCL** y archivos `.tf`.
- Trabaja mediante **providers** para interactuar con servicios externos.
- Mantiene un **fichero de estado** para rastrear infraestructura.
- El flujo principal es: `init → plan → apply → destroy`.
- Favorece automatización, consistencia y reproducibilidad.

---

## ❓ Dudas

- ¿Cuál es la diferencia entre Terraform y Ansible?
- ¿Por qué Terraform necesita un fichero de estado?
- ¿Qué ocurre si el `terraform.tfstate` se pierde o se corrompe?
- ¿Cuándo conviene usar módulos en lugar de un único archivo `.tf`?
- ¿Terraform crea infraestructura o también configura aplicaciones?
- ¿Qué ventajas tiene Terraform en entornos multinube?
- ¿Cómo se maneja el estado compartido cuando trabaja un equipo?

---

## 🔗 Conexiones (muy importante)

- **Terraform vs CloudFormation** → misma idea de IaC declarativa; CloudFormation es solo AWS, Terraform es **multi-cloud** → [[CDC-11 · Infraestructura como Código]] (Cloud Computing).
- **Terraform (crea) vs Ansible (configura)** → orquestación vs gestión de configuración → [[HAD-07 · Ansible - introducción e instalación]] (Ansible, Herramientas de automatización).
- **Terraform + Packer** → Packer construye la imagen, Terraform la despliega → [[HDO-04 · Packer - compilación de imágenes]].
- **Continúa en** → [[HDO-07 · FUncionalidades avanzadas de terraform]] (provisioners/variables) y [[HDO-08 · Terraform - infraestructura como código]] (outputs/módulos/backends).
- **Estado (tfstate) ↔ inmutabilidad** → reproducibilidad y despliegue por imágenes → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).
- **HCL declarativo ↔ idempotencia** → mismos principios que Ansible y CloudFormation.
- **Git ↔ versionado de infraestructura** → cultura DevOps → [[HDO-01 · Ciclo DevOps]] (Ciclo DevOps).

---

## 🧾 Resumen rápido

Terraform es una herramienta de **Infrastructure as Code** que permite crear y administrar infraestructura mediante archivos declarativos `.tf`. Utiliza providers y un fichero de estado para automatizar recursos cloud, facilitando entornos reproducibles, escalables y versionados.

![[Resumen tema 5 Terraform.png]]