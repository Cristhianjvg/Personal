#  🎓 Tecnoogías de virtualización
---

## 🧠 Notas en tiempo real

### 🔹virtualización
| Idea clave                         | Desarrollo                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Introducción                       | La virtualización permite abstraer recursos físicos mediante software, posibilitando ejecutar múltiples sistemas o servicios sobre un mismo hardware. Puede implementarse tanto en entornos locales como en la nube.                                                                                                                                                                                            |
| Historia                           | La virtualización inició alrededor de la década de 1960 con la compartimentación de mainframes. Posteriormente, empresas como VMware impulsaron la virtualización sobre arquitecturas x86. En sus primeras versiones el rendimiento era limitado y lento.                                                                                                                                                       |
| Desencadenantes                    | Surgió debido a problemas como la baja utilización de infraestructura física (aproximadamente entre 10% y 15%), altos costos de hardware, insuficiente recuperación ante desastres, elevados costos de mantenimiento y necesidad de administrar múltiples equipos con configuraciones similares. También aparece el concepto de overbooking u overprovisioning, relacionado con la sobreasignación de recursos. |
| Cómo funciona                      | La virtualización inserta una capa ligera de software entre el hardware y el sistema operativo. Esta capa, denominada hipervisor, administra dinámicamente los recursos físicos y permite ejecutar varios sistemas operativos simultáneamente en un mismo equipo de forma transparente.                                                                                                                         |
| Hipervisor                         | Es el software encargado de crear y administrar las máquinas virtuales. Existen dos tipos principales:<br><br>• Tipo 1 (nativo): se ejecuta directamente sobre el hardware.<br>• Tipo 2 (hosted): requiere un sistema operativo anfitrión para funcionar.                                                                                                                                                       |
| Hipervisor Tipo 1                  | Se ejecuta directamente sobre el hardware físico, ofreciendo mayor rendimiento y eficiencia. Es común en centros de datos y servidores empresariales. <br><br>![[HIPERVISOR TIPO 1.png]]                                                                                                                                                                                                                        |
| Hipervisor Tipo 2                  | Funciona sobre un sistema operativo existente. Es más utilizado en entornos de pruebas, laboratorios o aprendizaje. <br><br>![[HIPERVISOR TIPO 2.png]]                                                                                                                                                                                                                                                          |
| Virtual Server                     | Permite ejecutar múltiples servicios virtuales dentro de un mismo servidor físico, optimizando recursos y reduciendo costos de infraestructura.                                                                                                                                                                                                                                                                 |
| Motivos para virtualizar           | • Optimización de recursos.<br>• Reducción de costos.<br>• Ahorro de tiempo.<br>• Mayor flexibilidad administrativa.                                                                                                                                                                                                                                                                                            |
| Ventajas de la virtualización      | • Mejor aprovechamiento del hardware y reducción de costos energéticos.<br>• Disminución del tiempo de implementación.<br>• Menor cantidad de interrupciones.<br>• Consolidación de hardware.<br>• Administración centralizada de infraestructura.<br>• Mayor disponibilidad.<br>• Flexibilidad operativa.                                                                                                      |
| Máquina virtual                    | Una máquina virtual es un entorno aislado que funciona como un computador físico. Posee disco virtual, memoria virtual y sistema operativo propio, ejecutándose sobre un hipervisor.                                                                                                                                                                                                                            |
| Ventajas de las máquinas virtuales | • Compatibilidad con múltiples sistemas operativos x86.<br>• Aislamiento entre máquinas virtuales.<br>• Encapsulamiento completo del entorno virtual.<br>• Portabilidad entre diferentes equipos físicos.<br>• Independencia del hardware.                                                                                                                                                                      |
| Virtualización de infraestructura  | Permite desacoplar los elementos físicos del entorno tecnológico, incluyendo servidores, redes y almacenamiento, facilitando su administración y escalabilidad.                                                                                                                                                                                                                                                 |
| Edge Computing                     | Modelo de procesamiento que busca acercar los servicios y aplicaciones al usuario final para disminuir latencia y mejorar el rendimiento en servicios cloud y aplicaciones críticas.                                                                                                                                                                                                                            |

  ---
  
## ⭐ Puntos importantes  
  
- La virtualización permite ejecutar varios sistemas operativos en un solo equipo físico.  
- El hipervisor es el componente central de la virtualización.  
- Existen hipervisores tipo 1 y tipo 2.  
- Las máquinas virtuales son independientes entre sí.  
- La virtualización mejora el uso del hardware y reduce costos.  
- Edge Computing busca reducir latencia acercando los servicios al usuario.  
  
---  
  
## 🔗 Conexiones  
  
- Virtualización → Cloud Computing  
- Hipervisor → Máquinas virtuales  
- Edge Computing → Baja latencia  
- Máquinas virtuales → Aislamiento de sistemas  
- Virtualización → Optimización de recursos  
- Dojo → Encaminamiento de paquetes  
  
---  
  
## 🧾 Resumen rápido  
  
En esta clase se estudió el concepto de virtualización, su historia, funcionamiento y ventajas principales. Se analizó el papel del hipervisor, los tipos de virtualización y las características de las máquinas virtuales. Además, se revisó la importancia de la virtualización en la optimización de infraestructura y su relación con tecnologías modernas como Cloud Computing y Edge Computing.  
  
También se revisaron aspectos relacionados con la realización de dojos y el uso de agentes de inteligencia artificial como apoyo para el desarrollo de tareas prácticas.