# 🎓 Discusión sobre Cloud Computing
---

## 🧠 Notas en tiempo real

### 🔹 Discusión de uso de nube

| Idea clave                            | Desarrollo                                                                                                                       |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| tipos de nube                         | pública, privada, híbrida, multicloud                                                                                            |
| en un hospital que se usaría          | combinación híbrida: nube privada para historias clínicas y datos sensibles; nube pública para portales, telemedicina y respaldo |
| en una universidad cuál se usaría     | modelo híbrido o multicloud: SaaS para correo y colaboración, nube pública para Moodle y laboratorios escalables, privada para datos académicos sensibles |
| migrar                                | no es copiar y pegar:<br>rehost (mover sin cambios)<br>replatform (pequeñas optimizaciones)<br>refactor (rediseñar)<br>repurchase (cambiar de producto)<br>retire (eliminar)<br>retain (mantener temporalmente) |
| arquitectura cloud-native             | contenedores<br>serverless<br>servicios gestionados<br>CI/CD + IaC + observabilidad + seguridad como código                      |
| seguridad: responsabilidad compartida | proveedor: infraestructura física y servicios base<br>cliente: datos, accesos y configuraciones<br>zona gris: depende del servicio contratado<br>imprescindibles: MFA, cifrado, backups y monitoreo |
| FinOps: el coste como métrica técnica | informar (visibilidad de costos)<br>optimizar (reducir desperdicios)<br>operar (control continuo y decisiones basadas en datos) |
| disponibilidad y resiliencia          | uso de redundancia, copias de seguridad, recuperación ante desastres y alta disponibilidad                                       |

### 🔹 Caso práctico

| Idea clave   | Desarrollo                                                                                                                                                 |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| introducción | universidad con laboratorios virtuales, Moodle, analítica académica y manejo de datos personales                                                           |
| contexto     | picos de demanda en exámenes, estudiantes remotos, necesidad de privacidad y presupuestos limitados                                                        |
| propuesta    | VDI o laboratorios efímeros, SaaS/PaaS para servicios comunes e IaC para entornos repetibles y automatizados                                               |
| riesgos      | costo por sobredimensionamiento, exposición de datos personales, lock-in del proveedor y continuidad en evaluaciones                                       |
| KPIs         | costo por alumno, tiempo de aprovisionamiento, disponibilidad del servicio y satisfacción del usuario                                                      |
| pregunta 1   | ¿Qué pondrías en nube pública, privada o SaaS?                                                                                                             |
| respuesta 1  | pública: Moodle y laboratorios temporales escalables<br>privada: bases de datos académicas y expedientes<br>SaaS: correo, videoconferencias y colaboración |
| pregunta 2   | ¿Qué controles mínimos exigirías antes de abrir el servicio?                                                                                               |
| respuesta 2  | MFA, control de accesos por roles, cifrado, copias de seguridad, monitoreo, auditoría y políticas de recuperación                                          |
| pregunta 3   | ¿Cómo evitarías una factura inesperada al final del semestre?                                                                                              |
| respuesta 3  | presupuestos y alertas de gasto, apagado automático de recursos, escalado adecuado y seguimiento FinOps continuo                                           |

---

## 🔹 Conclusiones

Migrar a la nube **no es copiar y pegar**: exige elegir estrategia (rehost, replatform, refactor, repurchase, retire, retain) según objetivos de negocio. En instituciones con datos sensibles (hospital, universidad) la nube **híbrida** suele ser el equilibrio: pública para lo escalable, privada para lo sensible, SaaS para lo común. En todo caso hay que asumir la **responsabilidad compartida** (MFA, cifrado, backups, monitoreo) y controlar el gasto con **FinOps** (informar → optimizar → operar).

---

## ⭐ Puntos importantes

- Cloud computing no significa solo mover servidores; implica rediseñar procesos y arquitectura.
- La nube híbrida suele ser la opción más equilibrada para instituciones con datos sensibles.
- Cloud-native prioriza automatización, escalabilidad y resiliencia.
- La seguridad es responsabilidad compartida entre proveedor y cliente.
- FinOps busca que el costo sea una variable técnica y no solo financiera.
- La migración debe alinearse con objetivos de negocio y no solo tecnológicos.

---

## ❓ Dudas

- ¿Cuándo conviene multicloud en lugar de nube híbrida?
- ¿Qué nivel de lock-in es aceptable?
- ¿Siempre es más barata la nube que infraestructura local?
- ¿Qué servicios deberían permanecer on-premise?

---

## 🔗 Conexiones (muy importante)

- **Amplía [[CDC-07 · Cloud Computing]]** → aquí se discuten modelos, migración, seguridad, FinOps y resiliencia con casos prácticos.
- **Estrategias de migración** → rehost/replatform/refactor… se conectan con el despliegue por imágenes de Admin. de la Cloud → [[ASC-11 · Instalación y administración en cloud]].
- **Responsabilidad compartida / IAM / cifrado** → SecDevOps y redes → [[SDR-06 · Capa de aplicación]].
- **VDI y laboratorios efímeros** → virtualización → [[HAD-05 · Chef - Pruebas Unitarias con ChefSpec]] y Vagrant → [[HAD-01 · Entornos de pruebas con Vagrant y WSL]].
- **IaC para entornos repetibles** → CloudFormation ([[HDO-11 · Tratamiento de logs y telemetría con Elasticsearch]]) y Terraform ([[HDO-06 · Terraform - infraestructura como código]]).
- **KPIs (coste por alumno, uptime)** → monitorización y SLA → [[CDC-13 · Visualización y Alarmas]].

---

## 🧾 Resumen rápido

Cloud computing ofrece flexibilidad, escalabilidad y rapidez, pero requiere planificación. La adopción adecuada depende del contexto: hospitales y universidades suelen beneficiarse de modelos híbridos donde los datos sensibles permanecen protegidos y los servicios escalables aprovechan la nube pública. Migrar implica elegir estrategias correctas, asegurar la responsabilidad compartida y controlar costos mediante FinOps.