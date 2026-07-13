# 🎓 Monitorización

---

## 🧠 Notas en tiempo real

### 🔹 Monitorización

| Idea clave                                       | Desarrollo mejorado                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ¿Por qué se necesita?                            | La monitorización permite conocer el rendimiento real de un sistema, recibir alertas ante fallos, tomar acciones preventivas, mejorar la experiencia del usuario y observar tendencias en el consumo de recursos. Sin monitorización, los problemas suelen detectarse tarde, normalmente cuando ya afectan al usuario final.                           |
| Preguntas que ayuda a responder                  | La monitorización permite responder preguntas como: ¿qué tan rápido responde la aplicación?, ¿es más rápida ahora o antes?, ¿se mantiene el mismo rendimiento?, ¿cuántos errores ocurren al día?, ¿cuántas órdenes o transacciones se procesaron hoy?, ¿qué recurso está llegando a su límite?                                                         |
| Falta de monitorización                          | Muchas aplicaciones no cuentan con una monitorización adecuada. Esto provoca que los equipos técnicos trabajen de forma reactiva, es decir, solo actúan cuando el problema ya ocurrió. Una buena monitorización permite anticiparse a fallos y tomar mejores decisiones técnicas y de negocio.                                                         |
| ¿Qué se monitoriza?                              | Se pueden monitorizar distintos elementos: información del sistema, excepciones, eventos, errores 404, tiempo de respuesta, estado de las respuestas, cantidad de peticiones, latencia, uso de CPU, almacenamiento en disco, transferencia de datos, bases de datos, bloqueos o deadlocks, API Gateway, contenedores, servicios y microservicios.      |
| Retos de la monitorización                       | La monitorización moderna enfrenta varios retos: complejidad de entornos multicloud, microservicios y contenedores dinámicos, gran volumen de datos y alertas, variedad de fuentes de información, exceso de herramientas por departamento y dificultad para decidir en qué sistemas o métricas invertir más atención.                                 |
| Monitorización por capas                         | La monitorización puede aplicarse en varias capas del sistema: capa de presentación, capa de transacción o aplicación, capa de datos, infraestructura y red. Esto permite identificar si un problema viene del frontend, backend, base de datos, servidor, contenedor o red.                                                                           |
| Observabilidad                                   | La observabilidad permite conocer en tiempo real el estado de un ecosistema tecnológico. No solo muestra que algo falló, sino que ayuda a entender por qué falló. Su objetivo es reducir el tiempo de resolución de incidencias, correlacionar información de distintas fuentes y ofrecer una visión unificada mediante cuadros de mando o dashboards. |
| Diferencia entre monitorización y observabilidad | La monitorización indica qué está pasando mediante métricas, logs y alertas. La observabilidad permite entender por qué está pasando, relacionando datos de varias fuentes. En términos simples, la monitorización avisa del problema y la observabilidad ayuda a investigar su causa.                                                                 |
| Herramientas de observabilidad                   | Una herramienta de observabilidad debe permitir monitorear elementos del sistema, recopilar distintos tipos de información, analizar datos, generar alertas, visualizar tendencias y aportar beneficios técnicos y de negocio. No basta con mostrar datos; debe ayudar a tomar decisiones.                                                             |
| RCA: Root Cause Analysis                         | El **Análisis de Causa Raíz** o **Root Cause Analysis** es un proceso utilizado para investigar problemas, incidentes o fallos. Su objetivo no es solo corregir el síntoma, sino encontrar la causa original del problema para evitar que vuelva a ocurrir.                                                                                            |
| Origen del RCA                                   | El RCA surgió en investigaciones de accidentes y luego pasó a utilizarse en ingeniería, hardware, software, operaciones y administración de sistemas. En tecnología se usa para analizar incidentes, caídas de servicio, errores recurrentes o fallos de rendimiento.                                                                                  |
| Accidente, síntoma y causa                       | En un incidente, el síntoma es lo visible, por ejemplo: “la aplicación está lenta” o “el servidor no responde”. La causa raíz es el motivo real que genera ese síntoma, por ejemplo: falta de memoria, mala consulta SQL, saturación de red o error de configuración.                                                                                  |
| Pasos básicos del RCA                            | El proceso puede resumirse en cuatro preguntas: ¿qué ocurrió?, ¿cuándo ocurrió?, ¿por qué ocurrió? y ¿cómo se puede evitar que vuelva a pasar? Estas preguntas ayudan a ordenar el análisis y proponer una solución definitiva.                                                                                                                        |

---

## 🔹 Conclusiones

La monitorización es una práctica fundamental para administrar sistemas, aplicaciones e infraestructura tecnológica. Permite conocer el estado real de los servicios, detectar fallos, recibir alertas y actuar antes de que los problemas afecten gravemente a los usuarios.

En entornos modernos, como cloud, microservicios y contenedores, la monitorización debe complementarse con observabilidad. Esto permite no solo saber que algo falló, sino comprender la causa del problema mediante métricas, logs, eventos y trazas.

El análisis de causa raíz ayuda a resolver incidentes de forma más profunda, evitando soluciones superficiales. En lugar de corregir únicamente el síntoma, busca identificar el origen del fallo para prevenir que vuelva a ocurrir.

---

## ⭐ Puntos importantes

- La monitorización permite medir el rendimiento y detectar problemas.
    
- Las alertas ayudan a actuar antes de que un fallo afecte a todos los usuarios.
    
- Se pueden monitorizar métricas técnicas y también métricas de negocio.
    
- En una aplicación se pueden revisar errores, tiempos de respuesta, peticiones, latencia y estado de servicios.
    
- En infraestructura se puede revisar CPU, memoria, disco, red, bases de datos y contenedores.
    
- La monitorización moderna es más compleja por el uso de cloud, multicloud, microservicios y contenedores.
    
- La observabilidad permite entender el estado completo del sistema.
    
- Monitorización y observabilidad no son lo mismo, pero se complementan.
    
- El RCA busca encontrar la causa raíz de un problema.
    
- No basta con reparar el síntoma; se debe evitar que el incidente vuelva a repetirse.
    

---

## ❓ Dudas

- ¿Por qué la monitorización es importante para mejorar la experiencia del usuario?
    
- ¿Qué elementos principales se pueden monitorizar en una aplicación o infraestructura?
    
- ¿Cuál es la diferencia entre monitorización y observabilidad?
    
- ¿Por qué el análisis de causa raíz ayuda a evitar que los incidentes se repitan?
    
- ¿Qué retos aparecen al monitorizar sistemas en cloud, microservicios o contenedores?
    

---

## 📎 Aclaración vista en clase: ¿Qué es IaC?

> (Nota: IaC pertenece al Tema 8 → [[CDC-11 · Infraestructura como Código]]; se aclaró aquí de pasada.)

**IaC** significa **Infrastructure as Code**, o **Infraestructura como Código**.

Es una forma de administrar infraestructura mediante archivos de configuración, en lugar de hacerlo manualmente desde una consola o interfaz gráfica.

Por ejemplo, en vez de crear servidores, redes, bases de datos o reglas de firewall manualmente, se escriben archivos que describen esa infraestructura. Luego una herramienta, como **Terraform**, **Ansible**, **CloudFormation** o **Pulumi**, aplica esos archivos y crea los recursos automáticamente.

Idea clave:

- La infraestructura se define como código.
    
- Permite automatizar despliegues.
    
- Reduce errores manuales.
    
- Facilita repetir la misma infraestructura en distintos entornos.
    
- Es muy usada en DevOps y cloud.
    

---

## 🔗 Conexiones (muy importante)

- **Cierra el ciclo DevOps** → la monitorización es la fase *monitor* del ciclo de [[CDC-01 · DevOps]].
- **Herramientas y visualización** → dashboards, métricas, logs y trazas → [[CDC-13 · Visualización y Alarmas]] (Grafana, Prometheus, alarmas).
- **RCA ↔ Scream Test** → ambas buscan la causa/dependencia de un fallo → [[CDC-06 · Casos de uso de la virtualización]].
- **Monitorización de infraestructura** → CPU/memoria/procesos ≈ `top`/`ps` en Linux ([[CDC-05 · Tecnologías de virtualización]]) y Administrador de tareas en Windows ([[ASC-10 · Administración básica de sistema operativo en Windows]]).
- **Observabilidad ↔ resiliencia cloud** → RTO/RPO, SLA y uptime → [[CDC-08 · Discusión sobre Cloud Computing]].
- **Logs y eventos** → Visor de eventos (Windows) / `syslog` (Linux) como fuentes de monitorización.
- La monitorización se relaciona con **DevOps**, porque permite mejorar el ciclo de vida de las aplicaciones.
    
- Se conecta con **cloud**, porque los recursos en la nube necesitan supervisión constante.
    
- Se relaciona con **microservicios**, ya que cada servicio puede generar métricas, logs y errores propios.
    
- Se conecta con **contenedores**, porque estos pueden crearse, eliminarse o escalarse dinámicamente.
    
- La observabilidad se relaciona con dashboards, logs, métricas, trazas y alertas.
    
- El RCA se conecta con la gestión de incidentes, porque ayuda a encontrar la causa real del problema.
    
- IaC se relaciona con automatización, despliegue repetible e infraestructura cloud.
    
- La monitorización ayuda a tomar decisiones técnicas y también decisiones de negocio.
    

---

## 🧾 Resumen rápido

La monitorización permite conocer el estado, rendimiento y comportamiento de aplicaciones, servidores e infraestructura. Sirve para detectar errores, recibir alertas, analizar tiempos de respuesta, revisar consumo de recursos y tomar acciones preventivas.

En sistemas modernos, la monitorización se complementa con la observabilidad. Mientras la monitorización muestra qué está ocurriendo, la observabilidad ayuda a entender por qué ocurre. Esto es especialmente importante en entornos cloud, multicloud, microservicios y contenedores.

También se estudió el análisis de causa raíz o RCA, que permite investigar incidentes para encontrar el origen real del problema. Su objetivo es evitar que los fallos se repitan y mejorar la estabilidad del sistema.

Finalmente, se aclaró el concepto de IaC, que significa Infraestructura como Código. Esta práctica permite administrar infraestructura mediante archivos, facilitando la automatización, la repetición de entornos y la gestión moderna de sistemas en cloud.