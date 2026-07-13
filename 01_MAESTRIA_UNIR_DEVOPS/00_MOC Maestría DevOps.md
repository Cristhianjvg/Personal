# 🧠 MOC — Maestría DevOps (mapa maestro)

> Mapa de contenidos (*Map of Content*) que conecta las **5 materias**. Punto de partida para estudiar y ver cómo se relaciona todo de cara al examen.

---

## 🗺️ Las 5 materias

| # | Materia | De qué va | Índice / Repaso |
|---|---------|-----------|-----------------|
| 1 | **Administración de Sistemas de la Cloud** | Administrar servidores Linux/Windows y llevarlos a la nube; automatizar con Bash/PowerShell e imágenes. | [[ASC-01 · Administración de Sistemas de la Cloud — Índice de la asignatura]] · [[ASC-12 · Repaso de los temas 6 al 10]] |
| 2 | **Cloud Computing, DevOps & DevOps Culture** | El *porqué*: cultura DevOps, virtualización, cloud, AWS, IaC y monitorización. | [[CDC-15 · Repaso general — Cloud Computing, DevOps and DevOps Culture]] |
| 3 | **Herramientas DevOps** | El *cómo*: arquitectura, Packer, Terraform y observabilidad con Elastic Stack. | [[HDO-16 · Repaso General — Herramientas DevOps]] |
| 4 | **Herramientas de automatización de despliegues** | Gestión de configuración: Vagrant, Puppet, Chef y Ansible. | [[HAD-15 · Examen — Estructura y ejemplos]] |
| 5 | **SecDevOps y Administración de redes para Cloud** | Redes por capas (OSI/TCP-IP) y seguridad (DevSecOps, firewalls, VPN). | [[SDR-01 · Introducción de SecDevOps]] |

---

## 🧵 El hilo que une toda la maestría

> **Objetivo común:** dejar de administrar servidores a mano (mascotas) y pasar a **infraestructura automatizada, reproducible e inmutable** (ganado), construida como código y vigilada con monitorización.

```
CULTURA          CONSTRUIR (IaC)             OPERAR / OBSERVAR         PROTEGER
DevOps  ───►  Terraform · Packer  ───►  Monitorización · ELK  ───►  SecDevOps
(mat. 2)      CloudFormation·Ansible      (mat. 2 y 3)              redes · firewalls
              Puppet·Chef (mat. 3 y 4)                              VPN (mat. 5)
                     │
              se ejecuta sobre
                     ▼
        Servidores / instancias cloud (mat. 1) — Linux/Windows, AWS
```

---

## 🔗 Conceptos compartidos entre materias (¡lo que más cae en conexiones!)

### 🧱 Infraestructura como Código (IaC)
El concepto estrella, presente en **4 materias**:
- **Terraform** (crea infraestructura, multi-cloud) → [[HDO-06 · Terraform - infraestructura como código]] (mat. 3), [[HDO-07 · FUncionalidades avanzadas de terraform]], [[HDO-08 · Terraform - infraestructura como código]]
- **CloudFormation** (IaC nativa de AWS) → [[CDC-11 · Infraestructura como Código]] (mat. 2)
- **Ansible / Puppet / Chef** (gestión de configuración) → [[HAD-07 · Ansible - introducción e instalación]], [[HAD-02 · Puppet - introducción e instalación]], [[HAD-04 · Chef]] (mat. 4)
- **Packer** (imágenes inmutables) → [[HDO-04 · Packer - compilación de imágenes]] (mat. 3)
- Versión "a mano" con **Bash/PowerShell** → [[ASC-04 · Guía de estudio de Bash]], [[ASC-08 · Guía de estudio de PowerShell]] (mat. 1)

### 🐄 Mascota vs Ganado / Infraestructura inmutable
- Origen del concepto → [[ASC-02 · Administración de Sistemas de la Cloud — Introducción]] (mat. 1) y [[CDC-07 · Cloud Computing]] (mat. 2)
- Despliegue por imágenes / AMI / Sysprep → [[ASC-11 · Instalación y administración en cloud]] (mat. 1)
- Imágenes con Packer, recreación de recursos *tainted* en Terraform → mat. 3

### 🔑 Acceso remoto y SSH
- **SSH** (Linux) ↔ **RDP / PowerShell Remoting** (Windows) → [[ASC-03 · Administración de servidores Linux]], [[ASC-10 · Administración básica de sistema operativo en Windows]] (mat. 1)
- Ansible usa SSH (modelo *push*, agentless) → [[HAD-08 · Ansible - Inventario]] (mat. 4)
- Terraform `remote-exec` sobre SSH → [[HDO-07 · FUncionalidades avanzadas de terraform]] (mat. 3)

### ⚙️ Gestión de configuración (comparativa clave del examen mat. 4)
| Herramienta | Modelo | Lenguaje |
|-------------|--------|----------|
| **Ansible** | push, *agentless* (SSH) | YAML (playbooks) |
| **Puppet** | pull, agente | declarativo (`.pp`) |
| **Chef** | pull, agente (`chef-client`) | Ruby DSL |
→ [[HAD-07 · Ansible - introducción e instalación]] · [[HAD-02 · Puppet - introducción e instalación]] · [[HAD-04 · Chef]]

### 📊 Monitorización y observabilidad
- Teoría (métricas, logs, trazas, RCA) → [[CDC-12 · Monitorización]], [[CDC-13 · Visualización y Alarmas]] (mat. 2)
- **Elastic Stack** (Elasticsearch + Beats/Logstash + Kibana + APM) → [[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]] (mat. 3)
- Fuentes de logs: `syslog` / Visor de eventos → [[ASC-06 · Administración básica de sistemas operativos en Linux]], [[ASC-10 · Administración básica de sistema operativo en Windows]] (mat. 1)
- Cierra el **ciclo DevOps** (fase *monitor*) → [[HDO-01 · Ciclo DevOps]] (mat. 3)

### 🌐 Redes (base de todo lo cloud)
- Modelo por capas: física/enlace → red → transporte → aplicación → [[SDR-03 · Fundamentos de redes 1]], [[SDR-04 · Fundamentos de redes 2]], [[SDR-05 · Capa de transporte]], [[SDR-06 · Capa de aplicación]] (mat. 5)
- **DNS** → resolución de nombres (redes) + Active Directory → [[ASC-07 · Administración de servidores Windows]] (mat. 1)
- **Puertos** (22 SSH, 80 HTTP, 3389 RDP, 8140 Puppet) → transversales
- **Firewalls / VPN** → [[SDR-07 · Firewalls y VPN]] (mat. 5) ↔ Security Groups de AWS → [[CDC-10 · Introducción a AWS]] (mat. 2)

### ☁️ Cloud y AWS
- Fundamentos, modelos, FinOps, responsabilidad compartida → [[CDC-07 · Cloud Computing]], [[CDC-08 · Discusión sobre Cloud Computing]] (mat. 2)
- AWS (EC2, S3, Lambda, ECS/EKS, RDS) → [[CDC-10 · Introducción a AWS]] (mat. 2)
- Virtualización (base de la nube) → [[CDC-05 · Tecnologías de virtualización]] (mat. 2)
- EC2 = instancia = VM gestionada → [[ASC-03 · Administración de servidores Linux]], [[ASC-11 · Instalación y administración en cloud]] (mat. 1)

### 🔒 Seguridad (transversal)
- **DevSecOps** (seguridad en el pipeline) → [[SDR-02 · Seguridad en DevOps (DevSecOps)]] (mat. 5)
- Responsabilidad compartida, IAM, cifrado → [[CDC-08 · Discusión sobre Cloud Computing]] (mat. 2)
- Criptografía simétrica/asimétrica → SSH, TLS/HTTPS, IPSec → [[SDR-06 · Capa de aplicación]], [[SDR-08 · Firewalls y VPN]] (mat. 5)

### 📈 Cultura y métricas DevOps
- Ciclo DevOps (8 fases) → [[CDC-01 · DevOps]] (mat. 2) y [[HDO-01 · Ciclo DevOps]] (mat. 3)
- **DORA metrics** (frecuencia despliegue, lead time, MTTR, tasa de fallos) → [[CDC-02 · Cultura de la colaboración]], [[CDC-03 · DevOps dojos]] (mat. 2)

---

## 🎯 Rutas de estudio para el examen

1. **Empieza por el porqué** → cultura DevOps y cloud (mat. 2): [[CDC-01 · DevOps]] → [[CDC-07 · Cloud Computing]].
2. **Aprende a construir** → IaC (mat. 3 y 4): Terraform [[HDO-06 · Terraform - infraestructura como código]] · Packer [[HDO-04 · Packer - compilación de imágenes]] · Ansible/Puppet/Chef.
3. **Aprende a administrar** → servidores y nube (mat. 1): [[ASC-01 · Administración de Sistemas de la Cloud — Índice de la asignatura]].
4. **Aprende a observar** → monitorización + ELK (mat. 2 y 3): [[CDC-12 · Monitorización]] → [[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]].
5. **Aprende a proteger** → redes y seguridad (mat. 5): [[SDR-03 · Fundamentos de redes 1]] → [[SDR-07 · Firewalls y VPN]].

> 💡 En cada nota, la sección **🔗 Conexiones (muy importante)** enlaza con las demás materias. Si te preguntan "relaciona X con Y", ahí tienes el puente.

---

## ✅ Estado de las notas

Las 5 materias están **reformateadas a la plantilla**, con secciones completas (Conclusiones · Puntos importantes · Dudas · Conexiones · Resumen) y **conexiones cruzadas** entre clases, conceptos y materias.
