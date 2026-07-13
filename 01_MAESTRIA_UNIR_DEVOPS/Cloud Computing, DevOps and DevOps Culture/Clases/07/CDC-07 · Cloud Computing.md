# 🎓 Cloud Computing

> Tema 6 · Fundamentos, modelos de nube y arquitectura cloud-native

---

## 🧠 Notas en tiempo real

### 🔹 Cloud Computing

| Idea clave               | Desarrollo                                                                                                                                                                                                                                                                                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| nube                     | Facilita el despliegue continuo, el acceso rápido a recursos y la creación de entornos similares a producción durante el desarrollo y pruebas.<br>Un desarrollador puede solicitar un entorno de producción o pruebas con mínima intervención del equipo de operaciones.                                                                                          |
| historia                 | Surge a partir del crecimiento de grandes servicios de internet como Google y Amazon, que desarrollaron infraestructuras masivas para ofrecer recursos tecnológicos bajo demanda.                                                                                                                                                                                 |
| definición               | Consiste en utilizar la computación como una utilidad o servicio, obteniendo recursos computacionales desde cualquier lugar y en cualquier momento mediante internet.                                                                                                                                                                                             |
|                          | ![[Cloud Computing.png]]                                                                                                                                                                                                                                                                                                                                          |
| características          | - autoreparable: recuperación automática ante fallos.<br>- escalable: el sistema y la arquitectura pueden crecer o reducirse según la demanda mediante nuevas instancias.<br>- virtualización: permite utilizar máquinas con diferentes sistemas operativos, configuraciones y versiones.<br>- distribución de recursos: asignación dinámica acorde a la demanda. |
| tipos de Cloud Computing | ![[Tipos de Cloud Computing segun infraestructura.png]]                                                                                                                                                                                                                                                                                                           |
|                          | ![[Tipos de cloud computing segun acceso.png]]                                                                                                                                                                                                                                                                                                                    |
| revolución               | Cambio de administrar servidores como *mascotas* a tratarlos como *ganado* o recursos reemplazables, automatizados y reproducibles.                                                                                                                                                                                                                               |
| permite                  | Facilita el desarrollo y validación rápida de MVPs (*Minimum Viable Products*), reduciendo costos y tiempo de salida al mercado.                                                                                                                                                                                                                                  |
| edge cloud               | Infraestructura ubicada cerca del usuario final para reducir latencia y mejorar el tiempo de respuesta de aplicaciones y servicios.                                                                                                                                                                                                                               |
| informática sin servidor | (*Serverless*) proporciona servicios de backend donde el proveedor administra la infraestructura y el usuario paga únicamente por el uso de los servicios informáticos o eventos ejecutados.                                                                                                                                                                      |
|                          |                                                                                                                                                                                                                                                                                                                                                                   |

### 🔹 Discusión sobre Cloud Computing

| Idea clave                            | Desarrollo                                                                                                                                                                                                                                                                 |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| nube pública                          | Ofrece elasticidad, velocidad de implementación y capacidad de adaptarse a demandas variables. Ideal para experimentación y crecimiento rápido.                                                                                                                          |
| privada                               | Proporciona mayor control, seguridad y residencia de datos. Encaja cuando existen restricciones normativas o requerimientos estrictos.                                                                                                                                   |
| híbrida                               | Integra centros de procesamiento de datos (CPD) con servicios en la nube. Útil para migraciones graduales, manejo de datos sensibles y reducción de latencia.                                                                                                            |
| multi-cloud                           | Utiliza varios proveedores cloud para evitar dependencia de uno solo, aunque incrementa la complejidad operativa y de seguridad.                                                                                                                                         |
| migración                             | - rehost: migración rápida con pocos cambios (*lift and shift*).<br>- replatform: mantener la aplicación con ajustes mínimos aprovechando servicios cloud.<br>- refactor: rediseñar para arquitectura *cloud-native*.<br>- repurchase: sustituir por SaaS.<br>- retire: eliminar sistemas sin valor.<br>- retain: mantener temporalmente. |
| arquitectura cloud-native             | - contenedores: empaquetado portable y consistente.<br>- serverless: ejecución basada en eventos y pago por uso.<br>- servicios gestionados: bases de datos, colas, cachés, IAM y monitorización.<br><br>CI/CD + observabilidad + seguridad como código (*Security as Code*). |
| seguridad: responsabilidad compartida | El proveedor cloud tiene responsabilidades sobre la infraestructura, mientras que el cliente debe configurar correctamente accesos, datos y servicios utilizados.                                                                                                        |
| FinOps: coste y métricas              | - informar: visibilidad de costos por equipo y proyecto.<br>- optimizar: apagado de recursos, reservas y almacenamiento eficiente.<br>- operar: alertas, presupuestos y control financiero continuo.                                                                  |
| resiliencia y continuidad             | Incluye conceptos como RTO/RPO, Multi-AZ, backups, recuperación ante desastres (DR) y observabilidad.<br><br>Permite asegurar continuidad y verificar si el sistema podrá recuperarse ante fallos o caídas.                                                           |

---

## 🔹 Conclusiones

Cloud Computing convierte la computación en una **utilidad** que se consume bajo demanda por internet, sostenida por la **virtualización**. Sus pilares (autoreparación, escalabilidad, virtualización, distribución de recursos) y su cambio de paradigma —de *mascota* a *ganado*— habilitan MVPs rápidos y arquitecturas *cloud-native*. Trabajar en la nube exige entender los **modelos** (pública/privada/híbrida/multicloud), la **seguridad de responsabilidad compartida**, el control de coste (**FinOps**) y la **resiliencia** (RTO/RPO, Multi-AZ).

---

## ⭐ Puntos importantes

- Cloud Computing permite acceder a recursos tecnológicos bajo demanda.
- La escalabilidad y virtualización son pilares fundamentales.
- Existen diferentes modelos de nube según infraestructura y acceso.
- La seguridad funciona bajo un modelo de responsabilidad compartida.
- FinOps ayuda a controlar y optimizar costos en la nube.
- La resiliencia y continuidad del negocio son esenciales en arquitecturas cloud.

---

## ❓ Dudas

- ¿Cuál es la diferencia práctica entre nube pública, privada e híbrida?
- ¿En qué casos conviene usar multi-cloud y cuándo puede ser un problema?
- ¿Serverless elimina totalmente la necesidad de administrar servidores?
- ¿Cómo se calcula y controla el costo real de infraestructura en cloud?
- ¿Qué nivel de responsabilidad mantiene el cliente en la seguridad cloud?
- ¿Qué estrategia de migración (*rehost, refactor, repurchase, etc.*) sería más adecuada para distintos tipos de aplicaciones?
- ¿Cómo influyen RTO y RPO en los planes de continuidad del negocio?
- ¿Qué diferencias existen entre infraestructura tradicional y arquitectura cloud-native?

---

## 🔗 Conexiones (muy importante)

- **Virtualización → Cloud Computing** → la nube se construye sobre hipervisores y VMs → [[CDC-05 · Tecnologías de virtualización]].
- **Discusión y casos prácticos** (público/privado/híbrido, FinOps, migración) → [[CDC-08 · Discusión sobre Cloud Computing]].
- **Mascota vs ganado / inmutabilidad** → mismo concepto clave en Admin. de la Cloud → [[ASC-02 · Administración de Sistemas de la Cloud — Introducción]] y [[ASC-11 · Instalación y administración en cloud]].
- **Cloud-native**: contenedores + serverless + servicios gestionados → AWS ([[CDC-10 · Introducción a AWS]]) e IaC ([[CDC-11 · Infraestructura como Código]]).
- **Seguridad de responsabilidad compartida** → IAM, cifrado y MFA; conecta con SecDevOps y redes → [[SDR-06 · Capa de aplicación]].
- **Resiliencia/observabilidad** → monitorización y alarmas → [[CDC-12 · Monitorización]], [[CDC-13 · Visualización y Alarmas]].
- **DevOps + CI/CD** → el porqué cultural está en [[CDC-01 · DevOps]].

---

## 🧾 Resumen rápido

El Cloud Computing transforma la computación en un servicio accesible bajo demanda, permitiendo escalabilidad, automatización y reducción de costos. Sus modelos de despliegue y estrategias de migración ofrecen flexibilidad para empresas y desarrolladores, mientras que conceptos como seguridad compartida, FinOps y resiliencia garantizan operación eficiente y sostenible.