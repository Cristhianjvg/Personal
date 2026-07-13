# 🎓 Puppet: introducción e instalación

> Tema 1 · Qué es Puppet, sus componentes y su configuración

---

## 🧠 Notas en tiempo real

### 🔹 ¿Qué es Puppet?

| Idea clave        | Desarrollo rápido                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| definición        | *Framework* de **gestión de la configuración** de sistemas informáticos.                                                                 |
| arquitectura      | Cliente-servidor (también puede ejecutarse *stand-alone*).                                                                               |
| plataformas       | Gestiona la configuración de servidores UNIX/Linux y también Windows.                                                                    |
| uso               | Gestión a lo largo de **todo el ciclo de vida** de las máquinas.                                                                          |
| 3 componentes     | 1) Despliegue · 2) Lenguaje de configuración y capa de abstracción de recursos · 3) Capa transaccional.                                   |

### 🔹 Componentes básicos

| Idea clave                | Desarrollo rápido                                                                                                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| despliegue                | Modelo **cliente-servidor**: el servidor (**Puppet Master**) se conecta con los **agentes** de cada máquina; el host se define como un **nodo**. Los agentes se conectan por **SSL** y pueden correr como *daemon* o manualmente. |
| lenguaje de configuración | **Declarativo**: se declara el **estado deseado**. Un **recurso** se compone de un *tipo* (clase de recurso), un *título* (nombre) y una serie de *atributos* (valores del estado).<br>![[sintaxis de puppet.png]] |
| capa de abstracción       | Puppet se encarga del **cómo**. Con **Facter** obtiene información de cada agente; tras la ejecución, reporta el resultado al Master.                                                     |
| capa transaccional        | Una transacción de configuración: **interpretación y compilación** → **transmisión** de la configuración compilada a cada agente → **aplicación** en el agente → **informe** al Puppet Master. |

### 🔹 Configuración de Puppet

| Idea clave     | Desarrollo rápido                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| manifests      | Los ficheros de configuración son **manifests** con extensión `.pp`.                                          |
| site.pp        | Contiene las máquinas a gestionar y su configuración; se almacena en `/etc/puppet/manifests`.                 |
| puerto         | Puppet Master escucha en el puerto **TCP 8140**, que debe estar abierto a los clientes.                       |

---

## 🔹 Conclusiones

Puppet es una herramienta de **gestión de configuración declarativa** con arquitectura **cliente-servidor**: el administrador declara el *estado deseado* en **manifests** (`.pp`) y el Puppet Master compila esa configuración y la distribuye a los **agentes**, que la aplican e informan del resultado. Facter aporta los datos de cada máquina y la capa transaccional garantiza un proceso ordenado y auditable.

---

## ⭐ Puntos importantes

- Puppet gestiona la configuración de forma **declarativa** (estado deseado).
- Arquitectura **cliente-servidor** (Puppet Master + agentes), conexión por **SSL**.
- Sus 3 componentes: despliegue, lenguaje/abstracción y capa transaccional.
- Un **recurso** = tipo + título + atributos.
- **Facter** recopila datos de los agentes; los **manifests** (`.pp`) definen la configuración.
- Puerto del Master: **TCP 8140**.

---

## ❓ Dudas

- ¿En qué se diferencia el modo cliente-servidor del *stand-alone*?
- ¿Qué hace exactamente Facter y qué datos devuelve?
- ¿Cómo firma/aprueba el Master los certificados SSL de los agentes?

---

## 🔗 Conexiones (muy importante)

- **Puppet ↔ Chef ↔ Ansible** → las tres son gestión de configuración; Puppet/Chef usan **agente + pull**, Ansible es **agentless + push** → [[HAD-04 · Chef]] (Chef), [[HAD-07 · Ansible - introducción e instalación]].
- **Declarativo / estado deseado ↔ idempotencia** → mismo principio que Ansible y Terraform → [[HDO-06 · Terraform - infraestructura como código]].
- **Agentes por SSL / puerto 8140** → acceso remoto seguro, compárese con [[SSH (SECURE SHELL)]] ([[ASC-03 · Administración de servidores Linux]] de Admin. de la Cloud).
- **Manifests (`.pp`)** → uso práctico en [[HAD-03 · Utilización de Puppet — Manifests]].
- **Laboratorio** → se practica sobre Vagrant → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].

---

## 🧾 Resumen rápido

Puppet es un framework de gestión de configuración declarativa con arquitectura cliente-servidor. El **Puppet Master** compila los **manifests** (`.pp`) donde se declara el estado deseado y los distribuye a los **agentes**, que aplican la configuración e informan del resultado. Usa **Facter** para conocer cada máquina y el puerto **TCP 8140** para la comunicación.
