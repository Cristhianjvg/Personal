# 🎓 Repaso general — Cloud Computing, DevOps and DevOps Culture

> Síntesis de toda la asignatura, tema por tema, con enlaces a cada nota.

---

## 🧠 Notas en tiempo real

### 🔹 DevOps (cultura)

| Idea clave        | Desarrollo                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| qué es            | Cultura y metodología que une **Desarrollo + Operaciones**; ciclo continuo plan→…→monitor.        |
| principios        | Colaboración, responsabilidad extremo a extremo, mejora continua, automatización, foco en cliente. |
| metodología       | CI, CD, despliegue continuo, gestión de configuración y monitorización.                           |
| mitos             | No es solo herramientas ni un rol; es cambio cultural.                                            |
| métricas          | **DORA metrics**: frecuencia de despliegue, lead time, MTTR, tasa de fallos.                      |
| nota              | [[CDC-01 · DevOps]] · [[CDC-02 · Cultura de la colaboración]]                                                           |

### 🔹 DevOps — Dojos

| Idea clave           | Desarrollo                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------ |
| qué es               | Espacio de aprendizaje inmersivo para adoptar DevOps (mentalidad **proyecto → producto**). |
| cómo crear un dojo   | Espacio (físico/virtual), equipo de *coaches*, formato adecuado.                            |
| selección de equipos | Multidisciplinarios; criterios: velocidad, frecuencia de despliegue, MTTR.                  |
| formatos             | Desafío, *flashbuild*, talleres, talleres de líderes.                                       |
| medir éxito          | Con métricas DORA y objetivos de aprendizaje.                                               |
| nota                 | [[CDC-03 · DevOps dojos]] · [[CDC-04 · Desarrollo de la actividad del dojo]]                                                       |

### 🔹 Tecnologías de virtualización

| Idea clave                 | Desarrollo                                                                     |
| -------------------------- | ----------------------------------------------------------------------------- |
| virtualización de servidores | Abstrae hardware con software para ejecutar varias VMs en un equipo.         |
| tipos de hipervisores      | **Tipo 1** (nativo, sobre hardware) y **Tipo 2** (*hosted*, sobre un SO).      |
| desencadenantes            | Baja utilización (~10–15 %), coste hardware, mala recuperación, overprovisioning. |
| razones para virtualizar   | Optimizar recursos, reducir costes, flexibilidad, disponibilidad.             |
| casos de uso               | Consolidación, pruebas, recuperación ante desastres, escalabilidad, aislamiento. |
| nota                       | [[CDC-05 · Tecnologías de virtualización]] · [[CDC-06 · Casos de uso de la virtualización]]                                        |

### 🔹 Cloud Computing

| Idea clave                        | Desarrollo                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------- |
| qué es                            | Computación como **utilidad** bajo demanda por internet.                                     |
| tipos de nube                     | Pública, privada, híbrida, multicloud.                                                       |
| niveles de servicio               | IaaS, PaaS, SaaS.                                                                            |
| modelo tradicional vs nube        | De comprar/mantener hardware a pagar por uso y escalar dinámicamente.                        |
| ganado vs mascota                 | Servidores reemplazables y automatizados, no cuidados individualmente.                       |
| responsabilidad compartida        | Proveedor: infraestructura; cliente: datos, accesos y configuración.                         |
| FinOps                            | Informar → optimizar → operar el coste como métrica técnica.                                 |
| nota                              | [[CDC-07 · Cloud Computing]] · [[CDC-08 · Discusión sobre Cloud Computing]]                                                |

### 🔹 AWS

| Idea clave  | Desarrollo                                                                                          |
| ----------- | -------------------------------------------------------------------------------------------------- |
| origen      | Amazon convierte su infraestructura en servicio (2006: S3 y EC2); pago por uso.                     |
| regiones/AZ | Ubicaciones físicas + zonas de disponibilidad para alta disponibilidad.                             |
| servicios   | Compute (EC2, Lambda), Containers (ECS, EKS, Fargate), Storage (S3, EBS), Database (RDS, DynamoDB). |
| estudiar    | Para qué sirve cada servicio principal.                                                             |
| nota        | [[CDC-09 · Introducción a AWS — Origen y modelo]] · [[CDC-10 · Introducción a AWS]]                                                       |

### 🔹 Infraestructura como Código (IaC)

| Idea clave           | Desarrollo                                                                    |
| -------------------- | ----------------------------------------------------------------------------- |
| qué es               | Gestionar/provisionar infraestructura mediante archivos de código.            |
| propiedades clave    | **Atomicidad**, **idempotencia**, **declaratividad**.                         |
| IaC vs op. manual    | Reutilizable, versionable, consistente vs costoso e inconsistente.            |
| herramientas         | CloudFormation (AWS), Terraform (multi-cloud), Ansible, Pulumi.               |
| CloudFormation       | Plantillas (JSON/YAML) → *stacks*; Change Sets; integración con CI/CD.        |
| nota                 | [[CDC-11 · Infraestructura como Código]]                                                              |

### 🔹 Monitorización y observabilidad

| Idea clave                   | Desarrollo                                                                       |
| ---------------------------- | -------------------------------------------------------------------------------- |
| por qué importa              | Detectar fallos, alertar, actuar de forma preventiva.                            |
| capas                        | Presentación, transacción/aplicación, datos, infraestructura, red.               |
| monitorización vs observab.  | Monitorización: *qué* pasa; observabilidad: *por qué* pasa (métricas+logs+trazas). |
| RCA                          | Root Cause Analysis: encontrar la causa raíz, no solo el síntoma.                |
| herramientas                 | Prometheus, Grafana, Kibana, Datadog, New Relic.                                 |
| nota                         | [[CDC-12 · Monitorización]]                                                                 |

### 🔹 Visualización y alarmas

| Idea clave                  | Desarrollo                                                                    |
| --------------------------- | ----------------------------------------------------------------------------- |
| visualización               | Dashboards, gráficos (líneas, barras, mapas de calor), medidores, tablas.     |
| rastreo distribuido         | Seguir una petición entre microservicios (Jaeger, Zipkin, OpenTelemetry).     |
| alarmas                     | Umbrales, severidad, canales; evitar **fatiga de alertas**.                   |
| uptime                      | Disponibilidad, checks HTTP/HTTPS/ping, certificados SSL (Pingdom, Uptime Kuma). |
| herramientas open source    | Kibana, Grafana.                                                              |
| nota                        | [[CDC-13 · Visualización y Alarmas]]                                                            |

---

## 🔹 Conclusiones

La asignatura recorre el **porqué** (cultura DevOps y dojos), el **dónde** (virtualización y Cloud Computing, con AWS como proveedor de referencia) y el **cómo** (IaC para construir infraestructura y monitorización/observabilidad para operarla). El hilo que une todo es el **ciclo DevOps**: automatizar la construcción (IaC/CI-CD) y cerrar el bucle con medición (monitorización, alarmas, RCA).

---

## ⭐ Puntos importantes

- DevOps = cultura Dev+Ops; se mide con **DORA metrics**.
- La **virtualización** (hipervisor Tipo 1/2) es la base de la nube.
- Cloud: tipos de nube, IaaS/PaaS/SaaS, **mascota vs ganado**, responsabilidad compartida, FinOps.
- **AWS**: EC2/Lambda, ECS/EKS, S3, RDS; regiones y AZ; pago por uso.
- **IaC**: atomicidad, idempotencia, declaratividad; CloudFormation vs Terraform.
- **Monitorización ≠ observabilidad**; RCA busca la causa raíz.
- Alarmas útiles: umbrales claros, severidad, sin fatiga de alertas.

---

## ❓ Dudas

- ¿Qué DORA metrics es la más relevante para evaluar madurez DevOps?
- ¿Cuándo elegir CloudFormation frente a Terraform?
- ¿Qué peso tiene AWS en el examen (memorizar servicios)?

---

## 🔗 Conexiones (muy importante)

- **Recorre toda la materia**: [[CDC-01 · DevOps]] → [[CDC-03 · DevOps dojos]] → [[CDC-05 · Tecnologías de virtualización]] → [[CDC-07 · Cloud Computing]] → [[CDC-10 · Introducción a AWS]] → [[CDC-11 · Infraestructura como Código]] → [[CDC-12 · Monitorización]] → [[CDC-13 · Visualización y Alarmas]].
- **IaC ↔ otras materias** → Terraform/Ansible en Herramientas DevOps → [[HDO-06 · Terraform - infraestructura como código]]; despliegue por imágenes en Admin. de la Cloud → [[ASC-11 · Instalación y administración en cloud]].
- **Seguridad/redes** → responsabilidad compartida y protocolos → SecDevOps → [[SDR-06 · Capa de aplicación]].
- 🧠 **Mapa maestro de la maestría** → [[00_MOC Maestría DevOps]].

---

## 🧾 Resumen rápido

Repaso integral de la asignatura: cultura DevOps y dojos, virtualización, Cloud Computing y AWS, Infraestructura como Código (CloudFormation) y, finalmente, monitorización, observabilidad, visualización y alarmas. Todo se articula alrededor del ciclo DevOps: **automatizar** la infraestructura y **medir** su comportamiento.
