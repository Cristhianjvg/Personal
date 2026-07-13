# 🎓 Packer: compilación de imágenes

---

## 🧠 Notas en tiempo real

### 🔹 Packer

| Idea clave | Desarrollo rápido                                                                                                                                                                                               |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| concepto   | Packer es una herramienta OpenSource de línea de comandos liviana que se puede ejecutar en casi todos los sistemas opertavios. No reemplaza herramientas de gestión de la configuración. Tiene muchos templates |
| Ventajas   | control de versiones, replicación, rapidez(Se puede replicar un entorno de manera idéntica),estabilidad, testing, portabilidad(se puede ejcutar en cualquier proveedor cloud). Depende del template.            |


### 🔹 Casos de uso de Packer

| Idea clave                      | Desarrollo rápido                                                                                                                                                                                                                                                                   |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| aceleración de despliegues      | Puede crear nuevos entornos e instancias de manera fácil, disminuy tiempos de escalado. Despliegue de entronos de prueba                                                                                                                                                            |
| infraestructura inmutable       | Paradigma de infraestructura, nuevos aprovisionamiento, consistencia y confiabilidad, implementación simple y predecible. Los servidores son mutables ya que se puede configurar por partes, pero con packet los hacemos inmutables.                                                |
| Integración continua            | Infraestructura desechable, herramienta perfecta para CI, estabilidad(al momento de llevar en producción) y mejor Testing.                                                                                                                                                          |
| Entornos de desarrollos locales | Paridad con el desarrollador, consistencia de entornos, depuración, calidad entregable                                                                                                                                                                                              |
| Creació appliens                | demos, dispositivos preinstalados,                                                                                                                                                                                                                                                  |
| resumen                         | crear una imagen base general (actaulizaciones de seguridad, software standard), crear un imagen base con los entornos necesarios (JVM, Puthon, Openssh), instalar el código de una aplicación en concreto, instalar un configurador de la aplciación tipo etcd, consul o similares |


### 🔹 Conceptos y nomenclatura

| Idea clave      | Desarrollo rápido                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------ |
| artifacts       | Resultado de una compilación, un conjunto de ids                                                 |
| builds          | producen una imagen para una unica plataforma. Tarea única, que queremos con que caracteristicas |
| Builder         | So los que construyen las iamgenes para plataforma específica, puede ser de virtual box, etc     |
| Commands        | comandos y subcomandos que pueden definirse dentro de su propia cli                              |
| Data SOurces    | obtención de datos fuera de Packer. Secrets manager en AWS                                       |
| Provisioners    | INstalan y configuran el software. Lo que hace que la maquina se contruya en lo que queremos     |
| Post-processors | Procesamiento resultado BUilder u otro Post-proccessors                                          |
| Templates       | Plantillas y utilizar esa información para crear múlitples imágenes de máquinas en paralelo      |

![[Ejemplo de Packer.png|381]]

### 🔹 Packer comandos

| Idea clave | Desarrollo rápido                                                                                                                                                                      |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| build      | comando de lanzamiento. <br>Subcomandos:<br> -color=false<br> -debug<br> -forcé<br> -only={compilación}<br> -except={compilación}<br> -parallel-builds={1 or 0}<br> -var<br> -var-file |
| inspect    | Analisis de la plantilla                                                                                                                                                               |
| validate   | -only={compilación}<br> -except={compilación}<br> ...                                                                                                                                  |
| init       |                                                                                                                                                                                        |
| fmt        |                                                                                                                                                                                        |


### 🔹 Conclusión

Packer es una herramienta clave dentro del ecosistema DevOps para la **creación automatizada de imágenes de máquina**. Su uso permite estandarizar entornos, reducir errores humanos y mejorar la velocidad de despliegue. No reemplaza herramientas de configuración, sino que se integra con ellas para construir infraestructuras más confiables, reproducibles y escalables.

---

## ⭐ Puntos importantes

- Packer permite crear **imágenes inmutables**, lo que mejora la consistencia y reduce errores en producción.  
- Se basa en **templates**, lo que facilita la automatización y reutilización de configuraciones.
- Utiliza componentes clave como **builders, provisioners y post-processors** para construir imágenes completas. 
- Es altamente compatible con múltiples plataformas (**cloud, virtualización, contenedores**). 
- Se integra fácilmente con pipelines de **CI/CD**, mejorando la calidad del software entregado. 
- Permite reducir tiempos de despliegue mediante la **preconfiguración de entornos**.  
- Favorece la **infraestructura como código (IaC)** y buenas prácticas DevOps.  

---

## ❓ Dudas

- ¿En qué se diferencia Packer de Terraform y de Ansible?
- ¿Qué es exactamente un *builder* frente a un *provisioner*?
- ¿Cómo encaja Packer en un pipeline de CI/CD?

---

## 🔗 Conexiones (muy importante)

- **Packer + Terraform** → Packer crea la **imagen** inmutable; Terraform la **despliega** → [[HDO-06 · Terraform - infraestructura como código]].
- **Packer + Ansible** → Ansible actúa como *provisioner* dentro de Packer para configurar la imagen → [[HAD-07 · Ansible - introducción e instalación]] (Ansible).
- **Infraestructura inmutable / imágenes maestras** → mismo concepto que AMI/Sysprep en Admin. de la Cloud → [[ASC-11 · Instalación y administración en cloud]].
- **Componentes reusables** → Packer aparece como "configuración de VMs" en [[HDO-02 · Componentes de aplicaciones]].
- **Terraform** → despliegue de infraestructura usando imágenes creadas con Packer  
- **Ansible** → configuración del sistema dentro de Packer (provisioners)  
- **Docker** → creación de imágenes base y contenedores  
- **CI/CD (GitHub Actions, Jenkins)** → automatización de builds de imágenes  
- **Cloud (AWS, Azure, GCP)** → uso de imágenes en entornos productivos  

---

## 🧾 Resumen rápido

Packer es una herramienta que permite construir **imágenes de máquina automatizadas e inmutables**, facilitando la creación de entornos consistentes en desarrollo, pruebas y producción.

Su funcionamiento se basa en plantillas que definen cómo construir una imagen mediante builders y provisioners. Esto permite integrar procesos de infraestructura dentro de pipelines de CI/CD, reduciendo tiempos y errores.

En conjunto con herramientas como Terraform y Ansible, Packer forma parte esencial de una arquitectura moderna basada en **infraestructura como código y automatización completa del ciclo de despliegue**.