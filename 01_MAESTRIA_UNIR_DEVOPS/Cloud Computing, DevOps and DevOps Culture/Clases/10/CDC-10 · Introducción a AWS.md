# 🎓 Introducción a AWS

---

## 🧠 Notas en tiempo real

### 🔹 Cómo surgió AWS

|Idea clave|Desarrollo|
|---|---|
|de dónde surgió|AWS (**Amazon Web Services**) surgió desde Amazon como una solución para reutilizar y estandarizar la infraestructura tecnológica que la empresa había construido para soportar su enorme crecimiento.|
|problema de datacenters|Antes del cloud computing, las empresas necesitaban comprar servidores, instalar hardware y mantener datacenters propios, lo que implicaba alto costo, poca flexibilidad y tiempos largos de despliegue.|
|idea principal|Amazon detectó que muchas empresas tenían el mismo problema: infraestructura costosa y poco escalable. Decidió ofrecer esa infraestructura como servicio.|
|lanzamiento|AWS inició oficialmente en 2006 con servicios como S3 y EC2.|
|cloud computing|AWS impulsó el modelo de **computación en la nube**, donde los recursos se consumen bajo demanda y se pagan según uso.|
|libros que hablan de esto|Cloud Computing Concepts – Erl;Architecting the Cloud – Michael J. Kavis;AWS Certified Solutions Architect Study Guide;The Phoenix Project (infraestructura y DevOps).|

---

### 🔹 AWS

|Idea clave|Desarrollo|
|---|---|
|qué es|AWS es una plataforma de **cloud computing** que ofrece infraestructura, plataformas y servicios bajo demanda a través de Internet.|
|servicios|AWS tiene más de 200 servicios especializados.|
|regiones|Son ubicaciones geográficas físicas donde AWS posee datacenters independientes. Ej.: us-east-1, sa-east-1, eu-west-1.|
|availability zones|Cada región posee varias **Availability Zones (AZ)**, diseñadas para alta disponibilidad y tolerancia a fallos.|
|vistas globales de recursos|Algunos servicios son regionales y otros globales. IAM y Route53 son ejemplos de servicios globales.|
|consola AWS|AWS puede administrarse mediante consola web, CLI, SDKs y APIs.|
|modelo pago|Modelo **pay-as-you-go**: se paga únicamente por lo que se utiliza.|
|tipos de servicios|Compute, Containers, Storage, Database, Networking, Migration & Transfer, Analytics, Multimedia, Security & Identity, Machine Learning, IoT y Developer Tools.|

---

### 🔹 Servicios – Compute

|Idea clave|Desarrollo|
|---|---|
|EC2|**Elastic Compute Cloud**. Permite crear y administrar máquinas virtuales (instancias) en la nube.|
|Lambda|Servicio **serverless** que ejecuta código sin administrar servidores, cobrando por ejecución y tiempo usado.|
|Lightsail|VPS simplificado orientado a proyectos pequeños y despliegues rápidos.|
|Auto Scaling|Ajusta automáticamente la cantidad de instancias según demanda.|
|Elastic Beanstalk|Plataforma PaaS para desplegar aplicaciones sin administrar infraestructura detallada.|
|...|...|

---

### 🔹 Servicios – Containers

|Idea clave|Desarrollo|
|---|---|
|Elastic Container Service (ECS)|Servicio administrado para ejecutar y orquestar contenedores Docker.|
|Elastic Kubernetes Service (EKS)|Servicio administrado de Kubernetes que facilita despliegue y administración de clústeres.|
|Fargate|Motor serverless para ejecutar contenedores sin administrar servidores EC2.|
|Docker y AWS|AWS permite ejecutar aplicaciones basadas en contenedores usando ECS, EKS y Fargate.|
|...|...|

---

### 🔹 Servicios – Storage

|Idea clave|Desarrollo|
|---|---|
|S3|**Simple Storage Service**. Almacenamiento de objetos altamente escalable y duradero.|
|EBS|**Elastic Block Store**. Volúmenes de almacenamiento para EC2.|
|EFS|**Elastic File System**. Sistema de archivos compartido y escalable.|
|Glacier|Almacenamiento económico para respaldo y archivado a largo plazo.|
|...|...|

---

### 🔹 Servicios – Database

|Idea clave|Desarrollo|
|---|---|
|RDS|Servicio administrado para bases de datos relacionales como MySQL, PostgreSQL y MariaDB.|
|DynamoDB|Base de datos NoSQL totalmente administrada y altamente escalable.|
|Aurora|Motor compatible con MySQL/PostgreSQL optimizado por AWS.|
|Redshift|Data warehouse orientado a analítica y Big Data.|
|...|...|

---

### 🔹 Conclusiones

|Idea clave|Desarrollo|
|---|---|
|evolución|AWS transformó la forma tradicional de construir infraestructura tecnológica.|
|ventaja principal|Permite escalabilidad, disponibilidad y reducción de costos iniciales.|
|flexibilidad|Los servicios pueden combinarse según necesidades del proyecto.|
|importancia|AWS es uno de los principales proveedores cloud y una habilidad altamente demandada en tecnología y DevOps.|

---

## ⭐ Puntos importantes

- AWS nació para resolver problemas de infraestructura y escalabilidad.
    
- Utiliza modelo cloud y pago por uso.
    
- Las regiones y AZ mejoran disponibilidad.
    
- EC2 y Lambda representan dos modelos distintos: servidores y serverless.
    
- ECS y EKS permiten administrar contenedores.
    
- S3 es uno de los servicios más importantes de AWS.
    

---

## ❓ Dudas

- ¿Qué diferencia existe entre EC2 y Lambda?
    
- ¿Cuándo conviene usar contenedores y cuándo máquinas virtuales?
    
- ¿Qué significa serverless?
    
- ¿Qué diferencia existe entre región y Availability Zone?
    
- ¿Cómo se calcula el costo en AWS?
    
- ¿Qué servicios son globales y cuáles regionales?
    

---

## 🔗 Conexiones (muy importante)

- **Origen y modelo de AWS** → [[CDC-09 · Introducción a AWS — Origen y modelo]] (por qué nació, regiones, AZ, pago por uso).
- **EC2 ↔ virtualización/instancias** → una instancia EC2 es una VM ([[ASC-06 · Administración básica de sistemas operativos en Linux]]) y base del despliegue por imágenes/AMI → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).
- **ECS/EKS/Fargate ↔ contenedores** → Docker y Kubernetes se estudian en Herramientas DevOps.
- **S3 ↔ IaC** → almacena plantillas de CloudFormation → [[CDC-11 · Infraestructura como Código]].
- **IAM ↔ seguridad de responsabilidad compartida** → [[CDC-08 · Discusión sobre Cloud Computing]] y SecDevOps → [[SDR-06 · Capa de aplicación]].
- **Serverless (Lambda) ↔ arquitectura cloud-native** → [[CDC-07 · Cloud Computing]].
- **RDS/DynamoDB ↔ persistencia de datos** → los datos viven fuera de la instancia (inmutabilidad) → [[ASC-11 · Instalación y administración en cloud]].

---

## 🧾 Resumen rápido

AWS es la plataforma cloud de Amazon creada para ofrecer infraestructura y servicios bajo demanda. Surgió como respuesta a los altos costos y limitaciones de los datacenters tradicionales. Sus servicios se organizan en categorías como compute, containers, storage y databases, permitiendo construir aplicaciones escalables, flexibles y altamente disponibles mediante un modelo de pago por uso.