# 🎓 Introducción a AWS — Origen y modelo

> Tema 7 · Cómo surgió AWS y en qué consiste su modelo cloud
> 📎 Catálogo detallado de servicios en [[CDC-10 · Introducción a AWS]] (misma temática, versión ampliada).

---

## 🧠 Notas en tiempo real

### 🔹 Cómo surgió AWS

| Idea clave                 | Desarrollo rápido                                                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| de dónde surgió            | **Amazon Web Services** nace en Amazon al reutilizar y estandarizar la infraestructura que la empresa construyó para soportar su crecimiento. |
| problema de los datacenters | Antes del cloud había que comprar servidores, instalar hardware y mantener datacenters propios: alto coste, poca flexibilidad y despliegues lentos. |
| idea principal             | Muchas empresas tenían el mismo problema → Amazon decidió ofrecer su infraestructura **como servicio**.                                       |
| lanzamiento                | AWS inicia oficialmente en **2006** con servicios como **S3** y **EC2**.                                                                     |
| aporte                     | Impulsó el modelo de **computación en la nube**: recursos bajo demanda y pago por uso.                                                        |
| lecturas                   | *Cloud Computing Concepts* (Erl); *Architecting the Cloud* (Kavis); *AWS Certified Solutions Architect*; *The Phoenix Project* (DevOps).      |

### 🔹 El modelo AWS

| Idea clave          | Desarrollo rápido                                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| qué es              | Plataforma de **cloud computing** que ofrece infraestructura, plataformas y servicios bajo demanda por internet.        |
| catálogo            | Más de **200 servicios** especializados.                                                                                |
| regiones            | Ubicaciones geográficas con datacenters independientes (p. ej. `us-east-1`, `eu-west-1`).                               |
| Availability Zones  | Cada región tiene varias **AZ** para alta disponibilidad y tolerancia a fallos.                                         |
| global vs regional  | Algunos servicios son globales (IAM, Route 53) y otros regionales.                                                      |
| administración      | Consola web, **CLI**, **SDKs** y **APIs**.                                                                              |
| modelo de pago      | *pay-as-you-go*: se paga solo por lo que se usa.                                                                        |
| categorías          | Compute, Containers, Storage, Database, Networking, Analytics, Seguridad e Identidad, Machine Learning, IoT, Dev Tools. |

---

## 🔹 Conclusiones

AWS surgió cuando Amazon convirtió su propia infraestructura en un **producto**: ofrecer cómputo, almacenamiento y servicios **bajo demanda y con pago por uso**, eliminando la necesidad de comprar y mantener datacenters. Su organización en **regiones** y **zonas de disponibilidad** proporciona la base de alta disponibilidad, y su enorme catálogo se agrupa por categorías (compute, storage, database, containers…) que se detallan en [[CDC-10 · Introducción a AWS]].

---

## ⭐ Puntos importantes

- AWS nació para resolver el problema de datacenters caros y poco escalables.
- Modelo **cloud + pago por uso** (*pay-as-you-go*).
- Lanzamiento en 2006 con **S3** (storage) y **EC2** (compute).
- **Regiones** y **AZ** son la base de la alta disponibilidad.
- IAM y Route 53 son ejemplos de servicios **globales**.

---

## ❓ Dudas

- ¿Qué diferencia hay entre una **región** y una **Availability Zone**?
- ¿Por qué algunos servicios son globales y otros regionales?
- ¿Cómo se estima el coste real en un modelo *pay-as-you-go*?

---

## 🔗 Conexiones (muy importante)

- **Catálogo de servicios ampliado** → [[CDC-10 · Introducción a AWS]] (compute, containers, storage, database).
- **AWS = virtualización gestionada** → una instancia EC2 es una VM sobre hipervisor → [[CDC-05 · Tecnologías de virtualización]].
- **IaC en AWS** → CloudFormation define estos recursos como código → [[CDC-11 · Infraestructura como Código]].
- **Contexto cloud** → modelos y responsabilidad compartida → [[CDC-07 · Cloud Computing]], [[CDC-08 · Discusión sobre Cloud Computing]].
- **EC2 / AMI** → despliegue por imágenes en Admin. de la Cloud → [[ASC-11 · Instalación y administración en cloud]].

---

## 🧾 Resumen rápido

AWS es la plataforma cloud de Amazon, creada para ofrecer infraestructura y servicios bajo demanda ante el alto coste de los datacenters tradicionales. Se organiza en regiones y zonas de disponibilidad, se paga por uso y agrupa más de 200 servicios por categorías. El detalle servicio por servicio está en [[CDC-10 · Introducción a AWS]].
