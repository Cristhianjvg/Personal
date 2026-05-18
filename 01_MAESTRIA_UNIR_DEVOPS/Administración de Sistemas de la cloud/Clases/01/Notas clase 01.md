---

# 🎓 Administración de Sistemas de la Cloud

## 🧩 Tema: Contexto + Introducción

---
# 🎓 Administración de Sistemas de la Cloud

## 🧩 Tema: Introducción

---

## 🧠 Notas en tiempo real

### 🔹 Objetivo del administrador

|Idea clave|Desarrollo rápido|
|---|---|
|rol|El administrador de sistemas es responsable de garantizar que los sistemas funcionen correctamente, sean seguros y estén disponibles.|
|entorno|En cloud, debe enfrentarse a entornos dinámicos, distribuidos y altamente automatizados.|
|habilidades|Debe conocer sistemas operativos, redes, automatización y formas de interacción con los sistemas.|

---

### 🔹 Migración

|Idea clave|Desarrollo rápido|
|---|---|
|objetivo|Consiste en trasladar sistemas desde infraestructuras locales (on-premise) hacia la nube (cloud).|
|solución simple|Copiar sistemas existentes a la nube es rápido, pero mantiene limitaciones del modelo tradicional.|
|problema|No permite gestionar adecuadamente el ciclo de vida ni aprovechar ventajas de la nube.|
|solución DevOps|Automatizar el despliegue desde cero permite sistemas más flexibles, reproducibles y escalables.|

---

### 🔹 Entornos híbridos

|Idea clave|Desarrollo rápido|
|---|---|
|integración|Se combinan sistemas tradicionales con nuevos entornos cloud, generando arquitecturas mixtas.|
|complejidad|Requiere compatibilidad entre tecnologías y conocimientos de redes.|
|automatización|Permite gestionar ambos entornos de forma eficiente si se implementa correctamente.|

---

### 🔹 Aprovisionamiento

|Idea clave|Desarrollo rápido|
|---|---|
|concepto|Se refiere a la creación y gestión de recursos (servidores, redes, etc.) bajo demanda.|
|ventaja|Permite crear y eliminar infraestructura rápidamente sin necesidad de hardware físico.|
|cambio clave|Introduce el coste como variable dinámica, ya que se paga por uso.|
|impacto|Reduce tiempos de despliegue y mejora la eficiencia operativa.|

---

### 🔹 Seguridad

|Idea clave|Desarrollo rápido|
|---|---|
|importancia|Es crítica en entornos cloud debido al acceso remoto constante.|
|control|Se basa en gestión de usuarios, roles, grupos y políticas de acceso.|
|objetivo|Minimizar riesgos mediante control granular de permisos.|
|automatización|Reduce errores humanos y mejora la consistencia en la seguridad.|

---

### 🔹 Disponibilidad

|Idea clave|Desarrollo rápido|
|---|---|
|objetivo|Mantener sistemas disponibles el mayor tiempo posible (uptime cercano a 100%).|
|problema|Aunque el hardware es gestionado por el proveedor, pueden existir interrupciones.|
|solución|Uso de múltiples instancias (flotas) que se reemplazan automáticamente.|
|tecnologías|Autoescalado en AWS y orquestación con Kubernetes.|
|paradigma|“Mascotas vs ganado”: sistemas reemplazables en lugar de únicos.|

---

### 🔹 Servidores vs escritorio

|Idea clave|Desarrollo rápido|
|---|---|
|servidor|Sistema operativo diseñado para ejecutar servicios y aplicaciones para otros sistemas.|
|acceso|Generalmente remoto, sin interfaz gráfica.|
|herramienta clave|Uso de línea de comandos para administración.|
|ventaja|Permite automatizar tareas mediante scripts.|

---

### 🔹 Linux vs Windows

|Idea clave|Desarrollo rápido|
|---|---|
|diferencia|Linux ofrece mayor flexibilidad y soporte para contenedores; Windows facilita la gestión centralizada.|
|elección|Depende del tipo de aplicación y necesidades del negocio.|
|recomendación|Un administrador moderno debe manejar ambos sistemas.|

---

### 🔹 Tareas tradicionales

|Idea clave|Desarrollo rápido|
|---|---|
|actividades|Instalación, mantenimiento, soporte, seguridad, backups y redes.|
|organización|Se dividen en roles especializados dentro de equipos IT.|
|automatización|Cada vez más importante para reducir carga operativa.|

---

### 🔹 Comunicación

|Idea clave|Desarrollo rápido|
|---|---|
|flujo|Debe existir comunicación entre equipos y con usuarios.|
|conocimiento|Creación de bases de conocimiento (KB) para documentar soluciones.|
|modelo|Regla 90-8-2: usuarios resuelven la mayoría de problemas, reduciendo carga del administrador.|

---

### 🔹 Tareas en la nube

|Idea clave|Desarrollo rápido|
|---|---|
|cambio|De gestionar hardware a gestionar servicios mediante API.|
|ventaja|Mayor flexibilidad, escalabilidad y optimización de costes.|
|DevOps|Permite iterar rápidamente y gestionar infraestructura como código.|
|impacto|Equipos pequeños pueden manejar sistemas grandes y complejos.|

---

## ⭐ Puntos importantes

- La automatización es el núcleo del enfoque DevOps
- La infraestructura pasa de física a programable
- El coste en la nube es dinámico
- El administrador evoluciona hacia un rol más estratégico y técnico
- Los sistemas deben ser reemplazables, no únicos

---

## 🔗 Conexiones

- Docker → empaquetado de aplicaciones
- Kubernetes → orquestación y disponibilidad
- CI/CD → automatización del desarrollo
- AWS / Azure → provisión de infraestructura
- Bash / PowerShell → automatización

---

## 🧾 Resumen rápido

La administración de sistemas ha evolucionado hacia entornos cloud donde la automatización, escalabilidad y eficiencia son fundamentales.  
El enfoque DevOps redefine el rol del administrador, orientándolo hacia la gestión automatizada de infraestructuras y servicios distribuidos.