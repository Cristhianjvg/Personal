# 🎓 Terraform: infraestructura como código

---

## 🧠 Notas en tiempo real

### 🔹 Variables de salida

| Idea clave      | Desarrollo rápido                                                                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| organizar datos | Los **outputs** permiten organizar y exponer información generada por Terraform, facilitando reutilización y lectura del despliegue.                |
| fácil consulta  | Permiten consultar rápidamente datos relevantes como IPs públicas, IDs, DNS o nombres de recursos creados.                                          |
| scripts         | Los valores de salida pueden ser consumidos por scripts, pipelines CI/CD u otras herramientas de automatización.                                    |
| definición      | Se definen mediante `output` y exponen atributos de recursos o módulos.<br>Ejemplo:<br>`output "ip_publica" { value = aws_instance.web.public_ip }` |
| comunicación    | Facilitan comunicación entre módulos e integración entre distintas partes de la infraestructura.                                                    |


### 🔹 Módulos

| Idea clave                      | Desarrollo rápido                                                                                                                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| aprovisionadores de recursos    | Los módulos permiten agrupar y reutilizar lógica de infraestructura, encapsulando múltiples recursos relacionados.                                                                           |
| no hay sintaxis                 | Un módulo no tiene sintaxis especial; cualquier conjunto organizado de archivos `.tf` puede convertirse en módulo.                                                                           |
| no hay nomenclatura             | No existe una nomenclatura obligatoria, aunque se siguen convenciones para mantener claridad y reutilización.                                                                                |
| Filosofía Envoltorio o Wrapper  | Los módulos funcionan como **wrappers** o envoltorios: abstraen complejidad y exponen únicamente variables y outputs necesarios.                                                             |
| Librerías de Módulos            | Terraform dispone de repositorios y librerías públicas de módulos reutilizables.<br>**Browse Modules** → Terraform Registry.                                                                 |
| Utilización según fuente origen | Los módulos pueden cargarse desde distintas fuentes (**Module Sources**):<br>- local (`./modules/vpc`)<br>- Git (`github.com/...`)<br>- Terraform Registry<br>- URLs y repositorios remotos. |
| estructura                      | Organización típica:<br>Variables.tf<br>Main.tf<br>Output.tf<br>Version.tf<br>README.md                                                                                                      |
| reutilización                   | Un módulo permite reutilizar infraestructura en varios entornos sin duplicar código, por ejemplo: red VPC, cluster Kubernetes o servidores web repetibles.                                   |

### 🔹 Backend

| Idea clave              | Desarrollo rápido                                                                                                                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| determinan carga estado | Los **backends** determinan dónde Terraform almacena y carga el fichero de estado (`terraform.tfstate`).                                                                                             |
| abstracción             | Funcionan como capa de abstracción para persistencia del estado, separando infraestructura del almacenamiento del estado.                                                                            |
| defecto "backend local" | Terraform usa por defecto **backend local**, almacenando el estado en la máquina donde se ejecuta.                                                                                                   |
| backend remotos         | Los **backends remotos** permiten:<br>- trabajo en equipo<br>- descentralización del estado e información sensible<br>- bloqueo de estado (*state locking*)<br>- ejecución remota y mayor seguridad. |
| opcionales              | Son opcionales, aunque recomendables en proyectos colaborativos o productivos.                                                                                                                       |
| ejemplos                | Ejemplos comunes:<br>- S3 + DynamoDB (AWS)<br>- Terraform Cloud<br>- Azure Storage<br>- Google Cloud Storage.                                                                                        |

### 🔹 Flujos de trabajo

| Idea clave                    | Desarrollo rápido                                                                                                                                                                                                                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| desarrollo de nuevos entornos | Creación de nueva estructura Terraform.<br>Beneficios IaC: control de versiones, repetibilidad y documentación.<br>Inicio del estado.<br>Definición de providers, variables y recursos.<br>`plan` para validar cambios y detectar recursos contaminados.<br>`apply` para desplegar uno o múltiples entornos. |
| despliegue de nuevos entornos | Muy útil para entornos de desarrollo, testing o PoC (*Proof of Concept*).<br>Pueden tener fecha de caducidad o recursos mínimos para reducir costos.<br>Uso de `workspace` para separar entornos como dev, test y producción.                                                                                |
| mantenimiento                 | Terraform permite actualizar infraestructura existente mediante cambios controlados en código y revisión previa mediante `plan`.                                                                                                                                                                             |
| destrucción controlada        | El comando `destroy` elimina infraestructura cuando ya no es necesaria, favoreciendo entornos temporales y reducción de costos.                                                                                                                                                                              |
| flujo                         | write:                                                                                                                                                                                                                                                                                                       |

### 🔹 Casos de uso

| Idea clave               | Desarrollo rápido                                                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| infraestructura reusable | Crear componentes reutilizables como VPC, bases de datos o clusters.                                                                                              |
| trabajo en equipo        | Backends remotos permiten colaboración y control del estado.                                                                                                       |
| entornos múltiples       | Crear dev, staging y producción reutilizando módulos y variables.                                                                                                  |
| automatización DevOps    | Integración con CI/CD para crear infraestructura automáticamente antes del despliegue.                                                                             |
| multinube                | Gestionar infraestructura en distintos proveedores desde una misma herramienta.                                                                                    |

### 🔹 Conclusión

Durante esta y las sesiones anteriores se han cubierto funcionalidades comunes y avanzadas de Terraform. La herramienta permite optimizar tiempos, costes y esfuerzo al definir infraestructura como código, automatizar despliegues y mantener entornos reproducibles, escalables y consistentes según las necesidades del proyecto.

---

## ⭐ Puntos importantes

- Los **outputs** organizan y exponen datos útiles.
- Los **módulos** permiten reutilización y encapsulamiento.
- Los **backends** gestionan almacenamiento del estado.
- El backend local es el predeterminado.
- Los backends remotos facilitan trabajo colaborativo.
- El flujo principal sigue: `init → plan → apply → destroy`.

---

## ❓ Dudas

- ¿Cuándo conviene usar módulos frente a un único proyecto `.tf`?
- ¿Qué riesgos existen al usar backend local en equipos?
- ¿Por qué el estado (`tfstate`) es tan importante?
- ¿Cómo funcionan los `workspace` y cuándo conviene utilizarlos?
- ¿Qué diferencias existen entre outputs y variables?
- ¿Terraform Cloud reemplaza completamente un backend S3?

---

## 🔗 Conexiones (muy importante)

- **Backend remoto = S3 + DynamoDB** → usa servicios AWS de storage/BD → [[CDC-10 · Introducción a AWS]].
- **Módulos ↔ componentes reusables** → misma filosofía de reutilización → [[HDO-02 · Componentes de aplicaciones]].
- **Continúa de** [[HDO-06 · Terraform - infraestructura como código]] (Terraform base) y [[HDO-07 · FUncionalidades avanzadas de terraform]] (provisioners/variables).
- **`workspace` (dev/test/prod)** → separación de entornos, como los `.tfvars`; enlaza con despliegues por entorno de Cloud → [[CDC-08 · Discusión sobre Cloud Computing]].
- **State locking / trabajo en equipo** → cultura DevOps y CI/CD → [[HDO-01 · Ciclo DevOps]].
- **Reproducibilidad ↔ infraestructura inmutable** → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).

---

## 🧾 Resumen rápido

Terraform utiliza **outputs, módulos y backends** para organizar, reutilizar y gestionar infraestructura como código. Los módulos reducen duplicación, los outputs facilitan integración y los backends administran el estado, permitiendo trabajo colaborativo y despliegues reproducibles.
![[Resumen de terraform.png]]