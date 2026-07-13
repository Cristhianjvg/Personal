# 🎓 Infraestructura como Código

---

## 🧠 Notas en tiempo real

### 🔹 IaC

|Idea clave|Desarrollo|
|---|---|
|qué es|**Infraestructura como Código (IaC)** es la práctica de gestionar y provisionar infraestructura tecnológica mediante archivos de definición legibles por máquina, en lugar de procesos manuales o configuración interactiva. Cualquier proceso repetible puede convertirse en software.|
|IaC vs Op. manual|**IaC:** alta eficiencia, reutilización, control de versiones, minimización de costos, consistencia entre entornos. **Operación manual:** costos altos, inconsistencias entre entornos, falta de agilidad, dificultad para escalar y auditar cambios.|
|propiedades clave|**Atomicidad:** una operación se realiza completamente o no se realiza (no hay estados intermedios). **Idempotencia:** ejecutar la misma operación múltiples veces produce siempre el mismo resultado. **Declarativa:** se define _qué_ se quiere lograr, no _cómo_ hacerlo paso a paso.|
|herramientas|AWS CloudFormation (nativa de AWS), Terraform (multi-cloud), Ansible (gestión de configuración), Pulumi (IaC con lenguajes de programación).|
|beneficios clave|Reproducibilidad de entornos, auditoría de cambios mediante Git, velocidad de despliegue, reducción de errores humanos y colaboración en equipo.|

---

### 🔹 AWS CloudFormation

|Idea clave|Desarrollo|
|---|---|
|qué es|Servicio nativo de AWS que permite modelar, provisionar y gestionar recursos de AWS mediante plantillas declarativas en formato JSON o YAML.|
|plantillas|Archivos JSON o YAML que describen los recursos de AWS a crear. Pueden ser **anidadas** (una plantilla llama a otra). Admiten **parámetros** para reutilizarlas en distintos entornos (dev, staging, prod). Soportan **condiciones** para crear recursos de forma condicional según los parámetros recibidos.|
|stacks|Implementación de una plantilla combinada con sus parámetros. Una vez creado el stack, se puede acceder a su información: plantilla usada, parámetros, recursos creados, eventos y salidas (outputs). Los recursos del stack se gestionan como una unidad.|
|flujo|**1.** Escribir la infraestructura en una plantilla → **2.** Almacenarla en S3, Git u otro repositorio → **3.** AWS CloudFormation interpreta y provisiona los recursos → **4.** Outputs disponibles para otros servicios. Se puede integrar con **CI/CD** para despliegues automáticos al hacer push al repositorio.|
|change sets|Antes de aplicar cambios a un stack existente, se pueden previsualizar mediante **Change Sets**, que muestran exactamente qué recursos serán creados, modificados o eliminados.|
|buenas prácticas CF|**Planificación:** respetar límites de cuotas, reutilizar plantillas, usar plantillas anidadas para modularizar. **Creación de plantillas:** usar `cfn-init` para configuración en instancias, utilizar tipos de parámetros específicos de AWS (ej: `AWS::EC2::KeyPair::KeyName`), no incluir credenciales en las plantillas, validar con `cfn-lint` antes de desplegar. **Gestión de stacks:** usar políticas de pila para proteger recursos críticos, agrupar stacks por ciclo de vida y entorno.|

---

### 🔹 Conclusiones

|Idea clave|Desarrollo|
|---|---|
|impacto|IaC transformó la forma de construir y mantener infraestructura, llevándola al mismo estándar que el desarrollo de software.|
|ventaja principal|Elimina las inconsistencias entre entornos y reduce drásticamente los errores causados por configuración manual.|
|CloudFormation en AWS|Es la herramienta nativa y recomendada para IaC dentro del ecosistema AWS, con integración total con todos sus servicios.|
|importancia|IaC es una habilidad fundamental en DevOps, SRE y arquitectura cloud, cada vez más demandada en el mercado.|

---

## ⭐ Puntos importantes

- IaC convierte la gestión de infraestructura en software: versionable, reutilizable y automatizable.
- Las tres propiedades clave de IaC son **atomicidad**, **idempotencia** y **declaratividad**.
- CloudFormation usa **plantillas** (JSON/YAML) para definir recursos y **stacks** para agruparlos y gestionarlos.
- Las plantillas pueden ser **anidadas** y **parametrizadas** para adaptarse a distintos entornos.
- Los **Change Sets** permiten previsualizar cambios antes de aplicarlos a un stack.
- Integrar CloudFormation con **CI/CD** permite despliegues automáticos y controlados.
- Nunca se deben incluir credenciales dentro de las plantillas de CloudFormation.

---

## ❓ Dudas

- ¿Qué es IaC y qué problema resuelve frente a la operación manual?
- ¿Qué diferencia hay entre CloudFormation y Terraform?
- ¿Qué significa idempotencia en la práctica y por qué es importante?
- ¿Cómo funciona la integración de CloudFormation con un pipeline CI/CD?
- ¿Cuáles son los límites de cuotas en CloudFormation (número de stacks, recursos, etc.)?
- ¿Cuándo conviene usar plantillas anidadas y cuándo una plantilla única?
- ¿Cómo se gestionan los secretos y credenciales de forma segura con CloudFormation?

---

## 🔗 Conexiones (muy importante)

- **CloudFormation vs Terraform** → CloudFormation es nativo de AWS; **Terraform** es multi-cloud (misma idea de IaC declarativa) → [[HDO-06 · Terraform - infraestructura como código]] (Herramientas DevOps).
- **IaC vs configuración** → CloudFormation/Terraform *crean* la infraestructura; **Ansible** la *configura* de forma idempotente → [[HAD-07 · Ansible - introducción e instalación]] (Ansible).
- **Idempotencia y declaratividad** → mismos principios que Ansible/Terraform y que la administración “a mano” con scripts (Bash/PowerShell) → [[ASC-05 · Automatización de instalación y configuración en Linux]] (Admin. de la Cloud).
- **Recursos que provisiona** → EC2, S3, RDS, VPC de AWS → [[CDC-10 · Introducción a AWS]].
- **IaC ↔ Git ↔ CI/CD** → las plantillas se versionan y despliegan en pipelines → cultura DevOps [[CDC-01 · DevOps]].
- **Reproducibilidad ↔ infraestructura inmutable** → despliegue por imágenes → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).

---

## 🧾 Resumen rápido

La **Infraestructura como Código (IaC)** es la práctica de definir y gestionar la infraestructura tecnológica mediante archivos de código en lugar de procesos manuales. Sus propiedades fundamentales son la atomicidad, la idempotencia y el enfoque declarativo. **AWS CloudFormation** es el servicio nativo de AWS para IaC: permite describir recursos en plantillas JSON o YAML, agruparlos en stacks y desplegarlos de forma reproducible y automatizable. Integrado con CI/CD, CloudFormation permite construir pipelines de despliegue completos que reducen errores, aumentan la consistencia entre entornos y aceleran los ciclos de entrega.