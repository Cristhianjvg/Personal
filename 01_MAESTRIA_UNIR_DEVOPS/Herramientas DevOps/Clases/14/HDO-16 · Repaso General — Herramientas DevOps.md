# 🎓 Repaso General — Herramientas DevOps

> Síntesis de toda la asignatura, tema por tema, con enlaces a cada nota.

---

## 🧠 Notas en tiempo real

### 🔹 Fundamentos (temas 1–3)

| Idea clave              | Desarrollo                                                                                     | Nota |
| ----------------------- | --------------------------------------------------------------------------------------------- | ---- |
| Ciclo DevOps            | Bucle de 8 fases (plan → … → monitor); automatización y retroalimentación.                     | [[HDO-01 · Ciclo DevOps]] |
| Componentes             | Con estado / sin estado; reusables y desacoplados; IaaS/PaaS/CaaS/FaaS; escalado horizontal.   | [[HDO-02 · Componentes de aplicaciones]] |
| Arquitectura            | Monolito, multicapa, microservicios; contenedores y **Service Mesh**.                          | [[HDO-03 · Arquitectura de Aplicaciones]] |

### 🔹 Infraestructura como código (temas 4–6)

| Idea clave  | Desarrollo                                                                                              | Nota |
| ----------- | ------------------------------------------------------------------------------------------------------ | ---- |
| Packer      | Crea **imágenes inmutables** con builders + provisioners; no configura en vivo, sella imágenes.        | [[HDO-04 · Packer - compilación de imágenes]] |
| Terraform   | IaC declarativa con **HCL**; `init → plan → apply → destroy`; estado (`tfstate`), providers.           | [[HDO-06 · Terraform - infraestructura como código]] |
| Terraform+  | Provisioners y variables; outputs, **módulos**, **backends** (S3+DynamoDB); multinube.                 | [[HDO-07 · FUncionalidades avanzadas de terraform]] · [[HDO-08 · Terraform - infraestructura como código]] |

### 🔹 Observabilidad — Elastic Stack (temas 7–10)

| Idea clave       | Desarrollo                                                                                     | Nota |
| ---------------- | --------------------------------------------------------------------------------------------- | ---- |
| Elasticsearch    | Motor NoSQL orientado a documentos JSON; cluster/nodos/índices/shards/réplicas; índice invertido. | [[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]] |
| Beats + Logstash | Beats = agentes ligeros (Filebeat, Metricbeat…); Logstash = pipeline input→filter→output.      | [[HDO-11 · Tratamiento de logs y telemetría con Elasticsearch]] |
| Kibana           | Visualización: Discover, Visualize, dashboards; **KQL** (basado en Lucene).                    | [[HDO-12 · Dashboard Kibana]] · [[HDO-14 · Dashboard Kibana — Lenguaje de consultas (KQL)]] |
| APM              | Rendimiento de apps: transacciones, spans, errores y **rastreo distribuido**.                 | [[HDO-13 · Monitorización del rendimiento de aplicaciones con APM]] |

---

## 🔹 Conclusiones

La asignatura recorre las **herramientas** que hacen realidad el ciclo DevOps: primero el **diseño** (componentes y arquitectura), luego la **construcción reproducible** de infraestructura (Packer para imágenes, Terraform para orquestación) y, por último, la **observabilidad** con Elastic Stack (Elasticsearch + Beats/Logstash + Kibana + APM). El hilo conductor: **automatizar** la infraestructura y **observar** su comportamiento para cerrar el bucle de mejora continua.

---

## ⭐ Puntos importantes

- **Ciclo DevOps** = 8 fases automatizadas con retroalimentación.
- **Arquitecturas**: monolito, multicapa, microservicios (+ Service Mesh).
- **Packer** crea imágenes inmutables; **Terraform** las despliega (IaC declarativa, HCL, estado).
- Terraform es **multi-cloud** (ventaja sobre CloudFormation).
- **Elastic Stack**: Elasticsearch (almacena) + Beats/Logstash (recolectan) + Kibana (visualiza) + APM (rendimiento).
- **Rastreo distribuido** y **RCA** para investigar incidentes en microservicios.

---

## ❓ Dudas

- ¿Cuándo usar Packer+Terraform frente a solo Terraform con provisioners?
- ¿Cómo se dimensionan shards/réplicas en Elasticsearch?
- ¿Qué parte del stack ELK entra con más peso en la práctica?

---

## 🔗 Conexiones (muy importante)

- **Recorre la materia**: [[HDO-01 · Ciclo DevOps]] → [[HDO-02 · Componentes de aplicaciones]] → [[HDO-03 · Arquitectura de Aplicaciones]] → [[HDO-04 · Packer - compilación de imágenes]] → [[HDO-06 · Terraform - infraestructura como código]] → [[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]] → [[HDO-12 · Dashboard Kibana]] → [[HDO-13 · Monitorización del rendimiento de aplicaciones con APM]].
- **IaC ↔ Cloud Computing** → Terraform vs CloudFormation → [[CDC-11 · Infraestructura como Código]].
- **Observabilidad ↔ monitorización** → Grafana/Prometheus → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing).
- **Imágenes inmutables ↔ AMI/Sysprep** → [[ASC-11 · Instalación y administración en cloud]] (Admin. de la Cloud).
- 🧠 **Mapa maestro de la maestría** → [[00_MOC Maestría DevOps]].

---

## 🧾 Resumen rápido

Repaso integral de Herramientas DevOps: fundamentos (ciclo, componentes, arquitectura), Infraestructura como Código (Packer + Terraform) y observabilidad con Elastic Stack (Elasticsearch, Beats/Logstash, Kibana y APM). Todo articulado alrededor de **automatizar** la infraestructura y **observar** los sistemas en producción.
