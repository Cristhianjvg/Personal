# Ciclo DevOps
---

## 🧠 Notas en tiempo real

### Ciclo de vida DevOps

| Idea clave                                 | Desarrollo rápido                                                                                                                                                                                                 |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Integración Dev y Ops                      | Desarrollo y operaciones trabajan como un solo equipo, eliminando silos y permitiendo procesos paralelos en lugar de secuenciales.                                                                              |
| Ciclo estructurado en fases                | El ciclo DevOps se organiza en 8 etapas que permiten control, automatización y mejora continua en cada fase del desarrollo.                                                                                    |
| Mejora continua                            | El ciclo permite iterar constantemente mediante retroalimentación, automatización y monitoreo.                                                                                                                  |
| Automatización del proceso                 | Se automatizan tareas como pruebas, integración y despliegue para reducir errores y aumentar velocidad.                                                                                                         |
| Retroalimentación constante                | Cada fase genera información que permite mejorar el producto en ciclos posteriores.                                                                                                                              |

---

## 🔹 Conclusiones

El ciclo DevOps convierte el desarrollo de software en un **bucle continuo de 8 fases** (plan → dev → build → test → release → deploy → operate → monitor) donde Dev y Ops trabajan como un único equipo. Las claves son la **automatización** de cada fase y la **retroalimentación** que alimenta la mejora continua. Esta asignatura recorre las **herramientas** que hacen posible ese ciclo (IaC, contenedores, observabilidad).

---

## ⭐ Puntos importantes

- Integración entre desarrollo y operaciones  
- Ciclo dividido en 8 fases  
- Automatización como eje central  
- Mejora continua basada en retroalimentación  

---

## ❓ Dudas

- ¿Qué diferencia hay entre *release* y *deploy* dentro del ciclo?
- ¿Qué herramienta cubre cada fase del ciclo?
- ¿Cómo se mide la eficacia del ciclo? (→ DORA metrics)

---

## 🔗 Conexiones (muy importante)

- **Mismo ciclo, visión cultural** → [[CDC-01 · DevOps]] (Cloud Computing & DevOps Culture) y su repaso [[CDC-15 · Repaso general — Cloud Computing, DevOps and DevOps Culture]].
- **IaC (fases build/deploy)** → Packer ([[HDO-04 · Packer - compilación de imágenes]]), Terraform ([[HDO-06 · Terraform - infraestructura como código]]).
- **Fase monitor** → observabilidad con Elastic Stack → [[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]].
- [[DevOps]] → integración de equipos y cultura de automatización  
- [[CI/CD]] → automatiza integración, pruebas y despliegue  
- Docker → facilita despliegue y portabilidad  
- Jenkins → automatización de pipelines  

---

## 🧾 Resumen rápido

### DevOps: Concepto general  

DevOps es un enfoque que integra desarrollo (Dev) y operaciones (Ops) en un solo flujo de trabajo colaborativo, con el objetivo de automatizar, acelerar y mejorar la calidad del desarrollo de software.

### Proceso DevOps  

El ciclo de vida DevOps se compone generalmente de 8 etapas:

1. Planificación  
2. Desarrollo  
3. Integración (Build)  
4. Pruebas (Test)  
5. Liberación (Release)  
6. Despliegue (Deploy)  
7. Operación (Operate)  
8. Monitoreo (Monitor)  

Cada fase está conectada y permite retroalimentación continua para mejorar el sistema.

### Componentes clave  

- **Infraestructura como código (IaC):** automatiza la gestión de servidores e infraestructura  
- **Diseño y arquitectura:** garantiza escalabilidad y mantenibilidad  
- **Integración y despliegue continuo:** permite entregas rápidas y seguras  
- **Monitoreo continuo:** detecta errores y mejora el rendimiento del sistema  

### Objetivo  

Lograr un proceso de desarrollo ágil, automatizado y en constante mejora, reduciendo errores y acelerando la entrega de software.

![[Resumen tema 1 - Ciclo de vida DevOps.png]]