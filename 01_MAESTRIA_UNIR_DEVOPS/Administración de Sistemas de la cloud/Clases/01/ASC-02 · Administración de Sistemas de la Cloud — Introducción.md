# 🎓 Administración de Sistemas de la Cloud — Introducción

> Tema 1 · Contexto y rol del administrador en entornos cloud

---

## 🧠 Notas en tiempo real

### 🔹 Objetivo del administrador

| Idea clave  | Desarrollo rápido                                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| rol         | El administrador de sistemas garantiza que los sistemas funcionen correctamente, sean seguros y estén disponibles.                    |
| entorno     | En cloud debe enfrentarse a entornos dinámicos, distribuidos y altamente automatizados.                                              |
| habilidades | Debe conocer sistemas operativos, redes, automatización y formas de interacción con los sistemas.                                     |

### 🔹 Migración

| Idea clave       | Desarrollo rápido                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| objetivo         | Trasladar sistemas desde infraestructuras locales (*on-premise*) hacia la nube (*cloud*).           |
| solución simple  | Copiar sistemas existentes a la nube es rápido, pero mantiene las limitaciones del modelo tradicional. |
| problema         | No permite gestionar adecuadamente el ciclo de vida ni aprovechar las ventajas de la nube.          |
| solución DevOps  | Automatizar el despliegue desde cero da sistemas más flexibles, reproducibles y escalables.         |

### 🔹 Entornos híbridos

| Idea clave     | Desarrollo rápido                                                                       |
| -------------- | --------------------------------------------------------------------------------------- |
| integración    | Se combinan sistemas tradicionales con nuevos entornos cloud, generando arquitecturas mixtas. |
| complejidad    | Requiere compatibilidad entre tecnologías y conocimientos de redes.                     |
| automatización | Permite gestionar ambos entornos de forma eficiente si se implementa correctamente.     |

### 🔹 Aprovisionamiento

| Idea clave  | Desarrollo rápido                                                                     |
| ----------- | ------------------------------------------------------------------------------------- |
| concepto    | Creación y gestión de recursos (servidores, redes, etc.) bajo demanda.                |
| ventaja     | Permite crear y eliminar infraestructura rápidamente sin hardware físico.             |
| cambio clave | Introduce el coste como variable dinámica: se paga por uso.                           |
| impacto     | Reduce tiempos de despliegue y mejora la eficiencia operativa.                        |

### 🔹 Seguridad

| Idea clave     | Desarrollo rápido                                                            |
| -------------- | ---------------------------------------------------------------------------- |
| importancia    | Es crítica en cloud por el acceso remoto constante.                          |
| control        | Se basa en gestión de usuarios, roles, grupos y políticas de acceso.         |
| objetivo       | Minimizar riesgos mediante control granular de permisos.                     |
| automatización | Reduce errores humanos y mejora la consistencia de la seguridad.             |

### 🔹 Disponibilidad

| Idea clave  | Desarrollo rápido                                                              |
| ----------- | ------------------------------------------------------------------------------ |
| objetivo    | Mantener sistemas disponibles el mayor tiempo posible (*uptime* cercano al 100 %). |
| problema    | Aunque el hardware lo gestiona el proveedor, pueden existir interrupciones.    |
| solución    | Uso de múltiples instancias (flotas) que se reemplazan automáticamente.        |
| tecnologías | Autoescalado en AWS y orquestación con Kubernetes.                             |
| paradigma   | “Mascotas vs ganado”: sistemas reemplazables en lugar de únicos.               |

### 🔹 Servidores vs escritorio

| Idea clave        | Desarrollo rápido                                                       |
| ----------------- | ---------------------------------------------------------------------- |
| servidor          | SO diseñado para ejecutar servicios y aplicaciones para otros sistemas. |
| acceso            | Generalmente remoto, sin interfaz gráfica.                             |
| herramienta clave | Uso de línea de comandos para administración.                          |
| ventaja           | Permite automatizar tareas mediante scripts.                           |

### 🔹 Linux vs Windows

| Idea clave    | Desarrollo rápido                                                                            |
| ------------- | ------------------------------------------------------------------------------------------- |
| diferencia    | Linux ofrece más flexibilidad y soporte para contenedores; Windows facilita la gestión centralizada. |
| elección      | Depende del tipo de aplicación y necesidades del negocio.                                    |
| recomendación | Un administrador moderno debe manejar ambos sistemas.                                        |

### 🔹 Tareas tradicionales

| Idea clave     | Desarrollo rápido                                                     |
| -------------- | -------------------------------------------------------------------- |
| actividades    | Instalación, mantenimiento, soporte, seguridad, backups y redes.     |
| organización   | Se dividen en roles especializados dentro de equipos IT.             |
| automatización | Cada vez más importante para reducir la carga operativa.             |

### 🔹 Comunicación

| Idea clave  | Desarrollo rápido                                                                    |
| ----------- | ------------------------------------------------------------------------------------ |
| flujo       | Debe existir comunicación entre equipos y con usuarios.                              |
| conocimiento | Creación de bases de conocimiento (KB) para documentar soluciones.                   |
| modelo      | Regla 90-8-2: los usuarios resuelven la mayoría de problemas, reduciendo la carga del administrador. |

### 🔹 Tareas en la nube

| Idea clave | Desarrollo rápido                                                          |
| ---------- | ------------------------------------------------------------------------- |
| cambio     | De gestionar hardware a gestionar servicios mediante API.                 |
| ventaja    | Mayor flexibilidad, escalabilidad y optimización de costes.               |
| DevOps     | Permite iterar rápido y gestionar la infraestructura como código (IaC).   |
| impacto    | Equipos pequeños pueden manejar sistemas grandes y complejos.             |

---

## 🔹 Conclusiones

La administración de sistemas evolucionó de gestionar hardware físico y único a gestionar servicios reproducibles bajo demanda. El eje de este cambio es la **automatización**: convierte al administrador en un rol estratégico que define infraestructura como código en lugar de configurar máquinas a mano. El paradigma **mascota vs ganado** resume la nueva mentalidad: los sistemas deben ser reemplazables, no cuidados individualmente.

---

## ⭐ Puntos importantes

- La automatización es el núcleo del enfoque DevOps.
- La infraestructura pasa de física a programable (*IaC*).
- El coste en la nube es dinámico (se paga por uso → **FinOps**).
- El administrador evoluciona hacia un rol más estratégico y técnico.
- Los sistemas deben ser reemplazables, no únicos (*mascota vs ganado*).

---

## ❓ Dudas

- ¿Qué diferencia práctica hay entre migrar “copiando” (*lift and shift*) y automatizar el despliegue desde cero?
- ¿Cuándo conviene un entorno híbrido frente a uno 100 % cloud?
- ¿Cómo se mide realmente el *uptime* y qué SLA ofrece cada proveedor?

---

## 🔗 Conexiones (muy importante)

- **Mascota vs ganado / inmutabilidad** → se retoma en [[ASC-11 · Instalación y administración en cloud]] (despliegue por imágenes) y en Cloud Computing → [[CDC-07 · Cloud Computing]].
- **Aprovisionamiento bajo demanda** → base de la Infraestructura como Código: [[HDO-06 · Terraform - infraestructura como código]] (Terraform) y Ansible → [[HAD-07 · Ansible - introducción e instalación]].
- **Acceso remoto seguro** → [[SSH (SECURE SHELL)]], desarrollado en [[ASC-03 · Administración de servidores Linux]].
- **Automatización con scripts** → [[ASC-04 · Guía de estudio de Bash]] y [[ASC-08 · Guía de estudio de PowerShell]].
- **Disponibilidad y autoescalado** → Kubernetes y flotas de instancias (Herramientas DevOps).
- **Coste dinámico** → FinOps y responsabilidad compartida en Cloud Computing → [[CDC-07 · Cloud Computing]].
- **Redes en cloud** → capa de aplicación/transporte en SecDevOps → [[SDR-06 · Capa de aplicación]].

---

## 🧾 Resumen rápido

La administración de sistemas se ha desplazado hacia entornos cloud donde la automatización, la escalabilidad y la eficiencia son fundamentales. El enfoque DevOps redefine el rol del administrador: de cuidar servidores únicos a gestionar de forma automatizada infraestructuras y servicios distribuidos, reproducibles y reemplazables.
