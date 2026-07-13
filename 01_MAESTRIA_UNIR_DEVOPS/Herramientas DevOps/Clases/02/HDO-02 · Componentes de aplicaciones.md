# 🎓 Componentes de aplicaciones

---

## 🧠 Notas en tiempo real

### 🔹 Tipos de componentes

| Idea clave  | Desarrollo rápido                                                                                                                                                                                                                                                        |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| significado | Piezas despliegables que pueden tener estado o no                                                                                                                                                                                                                        |
| con estado  | Puede variar su respuesta a una misma pregunta (aplicaciones web, móviles) incluso sin hacer cambios:<br>Ej: Llamada a la base de datos (puede ser por problemas de red, no se han abierto todos los puertos, etc), colas de tareas, motores de busqueda, caches         |
| sin estado  | Son aquellas que realizando un cambio su respuesta no debe de variar                                                                                                                                                                                                     |
| Estado      | son cambios internos o externos que hemos realizados                                                                                                                                                                                                                     |
| reusables   | independientes y puede ser integrada en cualqueir parte de nuestra aplicación.<br>Ventajas: eficienca en el desarrollo, la consistencia funcional, facilida mantenimineto, mejora la legilibilidad en el código<br>Ej: BD, Queues, caches, balanceadores de carga, apis. |


### 🔹 Componentes reusables

| Idea clave        | Desarrollo rápido                                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| significado       | son componentes independientes y puede ser integrada en cualquier parte de nuestra aplicación, y son desacoplado                                          |
| ventajas          | eficiencia en el desarrollo, la consistencia funcional, facilidad mantenimiento, mejora la legibilidad en el código                                       |
| Ejemplos          | DB, Queues, caches, balaceadores de carga, apis, etc                                                                                                      |
| aprovisinoamiento | gestion de la configuración - Ansible<br>configuración de VMS - packer<br>despliegue de infraestructuras - terraform<br>contenedores - kubernetes, docker |

### 🔹 Componentes de computo

| Idea clave      | Desarrollo rápido                                                                                                                                                             |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| objetivo        | comunicar los resultados, herramientasdiseñadas                                                                                                                               |
| cuales          | azure, aws, google                                                                                                                                                            |
| caracteristicas | fácil **escalado horizontal** frente al **escalado vertical**<br>Monitorización de: CPU, memoria (componente con estado), disco, red, etc. Para definir que vamos a necesitar |


### 🔹 Componentes de computo - TIpos de enotrno

| Idea clave | Desarrollo rápido                                                                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IaaS       | Tecnologia basica para obtener computo en la nube, menor coste, Packer, monitorización obligatoria. Obligación de orquestación<br><br>AWS ECS2, WMWARE vCloud |
| Pass       | Heroku, BeanStalk, Google Cloud Engine                                                                                                                        |
| CaaS       | Contenedores como servicio:<br>Kubernetes, Nomad, Docker Swarm                                                                                                |
| FaaS       | FUnciones como servicio<br>AWS lambda, Azure funcions, google cloud functions, OpenFassS                                                                      |

### 🔹 Componentes de aplicaciones con estado

| Idea clave                        | Desarrollo rápido                                                                                                                                                                                                                                                                                                                 |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gestión de estado                 | La gestion del estado es una de las tareas más importantes y complicada en aplicaciones DevOps                                                                                                                                                                                                                                    |
| gestión de la configuración       | se ocupa del estado de cualquier infraestructura o sistema de software en un espacio de tiempo determinado                                                                                                                                                                                                                        |
| gestión del cambio                | se ocupa de como se realiza esos cambios en esas configuraciones (proponer revisar o implementar los cambios de unas configuraciones en especifico)                                                                                                                                                                               |
|                                   | ![[herramientas para la gestión de configuración.png]]                                                                                                                                                                                                                                                                            |
| Base de datos                     | Valoración previa<br>clasificación de las BBDD:<br>tipo de contenido (OLAP, data wareHouse)<br>tipo de interfaz (SQL, Orientadas a Documentos, Orientado a Grafo, Orientadas a Columnas).<br>tener en consideración la disponibilidad y recuperación: backups, migración de esquemas y datos, y redundancia y alta disponibilidad |
| Colas de mensaje                  | distribuir mensaje entre diferentes componentes<br>ventajas: redundancia, escalabilidad, desacoplamiento<br>Patrones de consumo: colas de trabajo, pub/sub, enrutado sofisticado, llamada a procedimiento remoto                                                                                                                  |
| Motores de busqueda               | Bases de datos focalizadas en la búsqueda, tenicas especificas al momento de buscar. Requieren implementar paginación, escalable<br>Ej: Elasticsearch                                                                                                                                                                             |
| caches                            | Cach respuesta completa: <br>  - Delante del servicio de computo, almacen de respuestas completas, Varnish<br>Cache en memoria:<br>  - Temporales, acceso por clave-valor. MemCacheD                                                                                                                                              |
| Información de ejecución y Sesión | Parte de una tarea de larga duración, no es lo mismo qeu cache. gran impacto en la perdida de información<br>Herramientas para tratar este tipo de información:<br>  - Redis,  MongoDB                                                                                                                                            |



### 🔹 Conclusión

es esencial conocer los tipos e componente mas famosos
Es necesario elegir un tipo de entorno adecuado para los componente que desarrollemos en nuestro equipo


---

## ⭐ Puntos importantes

- La **gestión del estado** es crítica en entornos DevOps, especialmente en bases de datos, colas, cachés y sesiones.  
- Los componentes **reusables y desacoplados** mejoran la mantenibilidad, escalabilidad y velocidad de desarrollo.  
- Existen distintos **modelos de computación en la nube** (IaaS, PaaS, CaaS, FaaS), con diferentes niveles de control y responsabilidad.  
- El **escalado horizontal** es clave en arquitecturas modernas frente al escalado vertical.  
- Herramientas como **Ansible, Terraform, Docker y Kubernetes** permiten automatizar configuración, infraestructura y despliegue.  
- Componentes como **colas de mensajes, motores de búsqueda y cachés** mejoran rendimiento, resiliencia y desacoplamiento.
---

## ❓ Dudas

- ¿Cómo se decide si un componente debe ser con estado o sin estado?
- ¿Cuándo elegir IaaS, PaaS, CaaS o FaaS?
- ¿Qué diferencia hay entre una caché en memoria y la información de sesión?

---

## 🔗 Conexiones (muy importante)

- **Aprovisionamiento por herramienta** (mapa mental de toda la maestría):
  - **Ansible** → gestión de configuración → [[HAD-07 · Ansible - introducción e instalación]] (Herramientas de automatización).
  - **Packer** → configuración/creación de imágenes de VM → [[HDO-04 · Packer - compilación de imágenes]].
  - **Terraform** → despliegue de infraestructura → [[HDO-06 · Terraform - infraestructura como código]] (Terraform, esta materia).
  - **Docker / Kubernetes** → contenedores (CaaS).
- **Estado y persistencia** → bases de datos y colas conectan con RDS/DynamoDB de AWS → [[CDC-10 · Introducción a AWS]].
- **Escalado horizontal / componentes con estado** → monitorización de CPU/memoria → [[CDC-12 · Monitorización]] (Cloud Computing).
- **Modelos de servicio (IaaS/PaaS/FaaS)** → mismos niveles que en Cloud Computing → [[CDC-07 · Cloud Computing]].

---

## 🧾 Resumen rápido


Los componentes de aplicaciones son la base de los sistemas modernos y se clasifican principalmente en **con estado** y **sin estado**, lo que influye en su diseño y comportamiento.En DevOps, la correcta **gestión del estado** es esencial para garantizar disponibilidad y consistencia. El uso de componentes **reusables y desacoplados** permite construir sistemas más escalables y mantenibles.La elección del modelo de infraestructura (**IaaS, PaaS, CaaS, FaaS**) define el nivel de control y automatización. Finalmente, el uso de herramientas y servicios como contenedores, bases de datos, colas y cachés permite diseñar arquitecturas eficientes, resilientes y preparadas para el escalado.


**![[Resumen tema 2 - Componentes de aplicación.png]]**