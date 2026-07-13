# 🎓 Tecnologías de virtualización

> Tema 2 · Virtualización, hipervisores y máquinas virtuales

---

## 🧠 Notas en tiempo real

### 🔹 Virtualización

| Idea clave                         | Desarrollo                                                                                                                                                                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| introducción                       | Abstraer recursos físicos mediante software para ejecutar múltiples sistemas o servicios sobre un mismo hardware. Se aplica tanto en entornos locales como en la nube.                                                                                              |
| historia                           | Inicia hacia 1960 con la compartimentación de *mainframes*. Después VMware impulsó la virtualización sobre arquitecturas x86. En sus inicios el rendimiento era limitado y lento.                                                                                   |
| desencadenantes                    | Baja utilización de la infraestructura física (~10–15 %), altos costes de hardware, mala recuperación ante desastres, costes de mantenimiento y necesidad de administrar muchos equipos similares. Aparece el *overbooking / overprovisioning* (sobreasignación).  |
| cómo funciona                      | Inserta una capa ligera de software (el **hipervisor**) entre el hardware y el SO. Administra dinámicamente los recursos físicos y ejecuta varios SO a la vez de forma transparente.                                                                                |
| hipervisor                         | Software que crea y administra las máquinas virtuales. Dos tipos principales:<br>• **Tipo 1 (nativo)**: se ejecuta directamente sobre el hardware.<br>• **Tipo 2 (hosted)**: requiere un SO anfitrión.                                                              |
| hipervisor Tipo 1                  | Sobre el hardware físico; mayor rendimiento y eficiencia. Común en centros de datos y servidores empresariales.<br>![[HIPERVISOR TIPO 1.png]]                                                                                                                       |
| hipervisor Tipo 2                  | Sobre un SO existente; más usado en pruebas, laboratorios y aprendizaje.<br>![[HIPERVISOR TIPO 2.png]]                                                                                                                                                              |
| motivos para virtualizar           | Optimización de recursos, reducción de costes, ahorro de tiempo y mayor flexibilidad administrativa.                                                                                                                                                               |
| ventajas                           | Mejor aprovechamiento del hardware, menos consumo energético, menor tiempo de implementación, menos interrupciones, consolidación de hardware, administración centralizada y mayor disponibilidad.                                                                  |
| máquina virtual                    | Entorno aislado que funciona como un computador físico: disco, memoria y SO propios, ejecutándose sobre un hipervisor.                                                                                                                                             |
| ventajas de las VM                 | Compatibilidad con múltiples SO x86, aislamiento, encapsulamiento completo, portabilidad entre equipos e independencia del hardware.                                                                                                                               |
| virtualización de infraestructura  | Desacopla los elementos físicos (servidores, redes, almacenamiento), facilitando administración y escalabilidad.                                                                                                                                                   |
| Edge Computing                     | Acerca los servicios al usuario final para reducir latencia y mejorar el rendimiento en servicios cloud y aplicaciones críticas.                                                                                                                                    |

---

## 🔹 Conclusiones

La virtualización es la **base tecnológica de la nube**: mediante el **hipervisor** se ejecutan varias máquinas virtuales aisladas sobre un único hardware, resolviendo la baja utilización y los altos costes de la infraestructura física. Los hipervisores de **Tipo 1** dominan los centros de datos y los de **Tipo 2** los laboratorios. Sobre esta abstracción se construyen tanto el Cloud Computing como el Edge Computing.

---

## ⭐ Puntos importantes

- La virtualización permite ejecutar varios SO en un solo equipo físico.
- El **hipervisor** es el componente central (Tipo 1 nativo vs Tipo 2 *hosted*).
- Las máquinas virtuales están **aisladas** entre sí y son portables.
- Mejora el uso del hardware y reduce costes.
- **Edge Computing** reduce latencia acercando los servicios al usuario.

---

## ❓ Dudas

- ¿Cuándo conviene un hipervisor Tipo 1 frente a uno Tipo 2?
- ¿Qué diferencia hay entre una máquina virtual y un contenedor?
- ¿Qué riesgos tiene el *overprovisioning* de recursos?

---

## 🔗 Conexiones (muy importante)

- **Virtualización → Cloud Computing** → la nube ofrece VMs (instancias) bajo demanda → [[CDC-07 · Cloud Computing]].
- **Casos de uso** → consolidación, pruebas, recuperación ante desastres → [[CDC-06 · Casos de uso de la virtualización]].
- **VM ↔ instancia cloud** → una instancia EC2 es una VM gestionada (AWS) → [[CDC-10 · Introducción a AWS]].
- **VM vs contenedor** → contenedores como evolución ligera (Docker/Kubernetes, Herramientas DevOps).
- **Laboratorios (Tipo 2)** → Vagrant crea VMs de prueba → Herramientas de automatización ([[HAD-01 · Entornos de pruebas con Vagrant y WSL]]).
- **Independencia del hardware / imágenes** → enlaza con el despliegue por imágenes de Admin. de la Cloud → [[ASC-11 · Instalación y administración en cloud]].

---

## 🧾 Resumen rápido

Se estudió la virtualización: su historia, funcionamiento y ventajas. El **hipervisor** (Tipo 1 y Tipo 2) es el componente central que permite ejecutar máquinas virtuales aisladas sobre un mismo hardware, optimizando recursos. Es la base de tecnologías modernas como Cloud Computing y Edge Computing.
