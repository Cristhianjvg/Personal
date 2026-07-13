# 🎓 Arquitectura de Aplicaciones

> Tema 3 · Tipos de aplicaciones y de arquitecturas (monolito, capas, microservicios)

---

## 🧠 Notas en tiempo real

### 🔹 Tipos de aplicaciones

| Idea clave            | Desarrollo rápido                                                                                                                                                                |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| qué es una aplicación | Pieza desplegable que cubre una necesidad.                                                                                                                                        |
| tipos                 | Librerías (externas o internas), aplicaciones de escritorio, web, embebidos, API REST, etc.                                                                                      |
| consideraciones       | Al definir la arquitectura: lugar de ejecución, coste de actualizaciones, tipos de clientes, disponibilidad y tamaño del equipo.                                                 |

### 🔹 Tipos de arquitecturas

| Idea clave                        | Desarrollo rápido                                                                                                                                                                                                                                     |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| conceptualización                 | Debe responder a los requisitos funcionales y no funcionales. Arquitecturas: **monolito**, **en capas** y **microservicios**.                                                                                                                       |
| monolítica                        | Todo unificado en un paquete único.<br>Ventajas: implementación simple, estable, tecnología única, fácil de probar.<br>Desventajas: un error puede parar todo, escalabilidad "vertical", actualización completa, arranque pesado, dependencia del proveedor. |
| multicapa                         | Sistema distribuido en varias capas, cada una con responsabilidades propias (relación cliente/servidor).<br>Ventajas: control centralizado, escalabilidad, mantenimiento y seguridad.<br>Habitualmente 3 capas: presentación, aplicación y datos.<br>⚠️ Capas ≠ niveles.<br>![[Ejemplo arquitectura multicapas.png]] |
| microservicios                    | Imprescindible para DevOps; no hay un estándar; ahorra tiempo con módulos multifuncionales.<br>Ventajas: libertad de desarrollo, integración y despliegue automático (Jenkins), uso de contenedores (Docker).<br>Inconveniente: introducen complejidad.<br>![[Ejemplo arquitetura de microservicios.png]]<br>![[Ejemplo de migración a micorservicios.png]] |
| mallas de servicio (Service Mesh) | Capa de infraestructura configurable.<br>Beneficios: arquitecturas altamente escalables, acelera desarrollo/prueba/despliegue, gestión de servicios de red, más libertad con entornos basados en contenedores, conjunto de infraestructura completo.<br>![[MIcroservicios  + service MESH.png]] |

---

## 🔹 Conclusiones

No existe una **regla de oro** para elegir arquitectura: hay que entender el contexto global del problema y proponer la solución correcta. El **monolito** prioriza simplicidad; la **multicapa** organiza responsabilidades; los **microservicios** dan flexibilidad y escalabilidad a cambio de complejidad, y se apoyan en contenedores, CI/CD y *Service Mesh* para gestionar la comunicación entre servicios.

---

## ⭐ Puntos importantes

- Una aplicación es una **unidad desplegable** que cubre una necesidad del negocio.
- Tipos: librerías, web, escritorio, APIs, sistemas embebidos.
- La arquitectura debe responder a requisitos **funcionales y no funcionales**.
- **Monolito**: simple y estable, pero limitado en escalabilidad.
- **Multicapa**: separa presentación, lógica y datos.
- **Microservicios**: independencia y despliegue continuo, con más complejidad.
- **Docker/CI-CD** favorecen los microservicios; el **Service Mesh** gestiona su comunicación.
- La elección depende del contexto, equipo, costes y necesidades.

---

## ❓ Dudas

- ¿Cuándo conviene migrar de monolito a microservicios (y cuándo no)?
- ¿Qué diferencia real hay entre *capa* y *nivel*?
- ¿Qué aporta un Service Mesh (Istio/Linkerd) frente a llamar los servicios directamente?

---

## 🔗 Conexiones (muy importante)

- **Microservicios + contenedores** → Docker/Kubernetes (CaaS) y componentes desacoplados → [[HDO-02 · Componentes de aplicaciones]].
- **Despliegue e infraestructura** → Terraform crea la infraestructura multicapa → [[HDO-06 · Terraform - infraestructura como código]].
- **Imágenes reproducibles** → Packer construye las imágenes base → [[HDO-04 · Packer - compilación de imágenes]].
- **Observabilidad de microservicios** → rastreo distribuido y APM → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing) y ELK ([[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]]).
- **Cloud-native** → misma idea en Cloud Computing → [[CDC-07 · Cloud Computing]].
- **Escalabilidad / infraestructura** → AWS (ECS/EKS) → [[CDC-10 · Introducción a AWS]].

---

## 🧾 Resumen rápido

La arquitectura de aplicaciones define cómo se estructuran y comunican los componentes para cumplir objetivos funcionales y no funcionales. Los enfoques principales son **monolítico** (simplicidad), **multicapa** (organización) y **microservicios** (flexibilidad y escalabilidad, con más complejidad). Contenedores y *Service Mesh* ayudan a gestionar sistemas distribuidos, y la elección depende siempre del contexto.

![[Resumen tema 3 - Arquitectura de aplicaciones.png]]
