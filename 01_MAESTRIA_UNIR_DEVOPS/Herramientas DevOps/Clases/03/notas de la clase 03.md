# 🎓 Arquitectura de Aplicaciones

---

## 🧠 Notas en tiempo real

### 🔹 Tipos de aplicaciones

| Idea clave            | Desarrollo rápido                                                                                                                                                                |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Que es una aplicación | pieza desplegable que cubre una necesidad                                                                                                                                        |
| Tipos                 | Librerias (externas o internas), APlicaicones de escritorio, web, embebidos, api rest, etc                                                                                       |
| consideraciones       | puntos a considerar en la definición de una arquitectura de aplicaicones:<br>lugar de ejecución, coste de actualizaciones, tipos de clientes, disponibilidad y tamaño del equipo |


### 🔹 Tipos de arquitecturas

| Idea clave                            | Desarrollo rápido                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Conceptualización                     | debe dar respuesta a los requisitos funcionales y no funcionales de la aplicación.<br>Arquitecturas:<br>monolito, en capas y microservicios                                                                                                                                                                                                                                             |
| Arquitectura monoliticas              | Todo unificado en un paquete unico<br>Ventajas: simple implementación, estable y seguro, tecnología única, facil de probar<br>Desventajas: 1 error puede parar todo, escalabilidad "vertical", actuaización completa, Arranque pesado, dependencia proveedor                                                                                                                            |
| arquitectura multicapa                | un sistema esta distribuido en varias capas, cada una tiene un conjunto de responabilidades relacioneada con la capa en la que pertenece. Rekació cliente/servidor, <br>ventaja: Centralización control, escalabilidad, mantenimiento simple y seguridad<br>Por lo general en 3 capas: nivel de presentación, aplicación y datos<br><br>Capas y niveles son distinttos                  |
|                                       | ![[Ejemplo arquitectura multicapas.png]]                                                                                                                                                                                                                                                                                                                                                |
| microservicio                         | imprecindible par aun DevOps, no existe un estándar, ahorro tiempo modulos multifuncionales<br>Ventajas: libretad de desarrollo, integración y despliegue automático (Jenkins), y posibilidad de usar contenedores (docker)<br>Inconvenientes: introducen complejidad                                                                                                                   |
| Ejemplo:                              | ![[Ejemplo arquitetura de microservicios.png]]                                                                                                                                                                                                                                                                                                                                          |
| Ejemplo de migración a microservicios | ![[Ejemplo de migración a micorservicios.png]]                                                                                                                                                                                                                                                                                                                                          |
| mayas de servicios (Service MESH)     | Capa de infraestructura configurable. <br>Principales benefico:<br>  - Permite arquitecturas altamente escalabes<br>  - Acelera el desarrollo, prueba y despliegue de las aplciaciones.<br>  - Gestión de servicios de red.<br>  - Mayor libertad en la creación de aplicaicones innovadoras con entrono basados en contenedores.<br>  - Nos da el conjunto de infraestructura completo |
| microservicio + services mesh         | ![[MIcroservicios  + service MESH.png]]                                                                                                                                                                                                                                                                                                                                                 |

### 🔹 Conclusión
Es esencial conocer los tipos de arquitectura más famosas.
No hay una regla de oro cuando se piensa en la arquitectura de aquí es donde nosotros, tenemos que entender y porponer la solución correcta teniendo en cuenta el contexto global del problema que tengamos

---
## ⭐ Puntos importantes

- Una aplicación es una **unidad desplegable** diseñada para cubrir una necesidad específica del negocio. :contentReference[oaicite:0]{index=0}  
- Existen múltiples tipos de aplicaciones: **librerías, aplicaciones web, de escritorio, APIs, sistemas embebidos**, entre otros. :contentReference[oaicite:1]{index=1}  
- La arquitectura debe responder tanto a **requisitos funcionales como no funcionales** (rendimiento, escalabilidad, disponibilidad). :contentReference[oaicite:2]{index=2}  
- La **arquitectura monolítica** es simple y estable, pero limitada en escalabilidad y mantenimiento ante cambios. :contentReference[oaicite:3]{index=3}  
- La **arquitectura multicapa** separa responsabilidades (presentación, lógica, datos), facilitando mantenimiento y organización. :contentReference[oaicite:4]{index=4}  
- La arquitectura de **microservicios** permite independencia, despliegue continuo y escalabilidad, aunque introduce mayor complejidad. :contentReference[oaicite:5]{index=5}  
- El uso de **contenedores (Docker)** y herramientas de integración continua favorece la adopción de microservicios. :contentReference[oaicite:6]{index=6}  
- El **Service Mesh** añade una capa de infraestructura que gestiona la comunicación entre servicios, mejorando escalabilidad y control. :contentReference[oaicite:7]{index=7}  
- No existe una arquitectura única ideal; la elección depende del **contexto, equipo, costos y necesidades del sistema**. :contentReference[oaicite:8]{index=8}  

---

## 🔗 Conexiones

- **Docker / Kubernetes** → despliegue y gestión de microservicios  
- **Jenkins / CI-CD** → automatización de integración y despliegue  
- **Service Mesh (Istio, Linkerd)** → comunicación entre microservicios  
- **Cloud (AWS, Azure, GCP)** → infraestructura para arquitecturas escalables  
- **Bases de datos / APIs** → integración entre capas o servicios  

---

## 🧾 Resumen rápido

La arquitectura de aplicaciones define cómo se estructuran y comunican los distintos componentes de un sistema para cumplir objetivos funcionales y no funcionales.

Existen varios enfoques principales: el **monolítico**, que prioriza simplicidad; el **multicapa**, que organiza responsabilidades; y los **microservicios**, que ofrecen mayor flexibilidad y escalabilidad a costa de complejidad.

Además, tecnologías como contenedores y Service Mesh permiten gestionar de forma eficiente sistemas distribuidos. La elección de la arquitectura no sigue una regla única, sino que depende del contexto del proyecto, los recursos disponibles y los objetivos del negocio.

![[Resumen tema 3 - Arquitectura de aplicaciones.png]]