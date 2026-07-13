# 🎓 Seguridad en DevOps (DevSecOps)

> Tema 2 · Seguridad integrada en el ciclo: aplicación, infraestructura, pipeline y respuesta

---

## 🧠 Notas en tiempo real

### 🔹Seguridad basada en pruebas
| Idea clave            | Desarrollo rápido                                                                                                                    |     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --- |
| concepto              | la seguridad en DevOps debe integrarse durante todo el ciclo de vida del software                                                    |     |
| tipos                 | seguridad a nivel de aplicación, infraestructura, pipeline y pruebas continuas                                                       |     |
| monitorización        | permite detectar amenazas, anomalías y responder rápidamente a incidentes                                                            |     |
| evaluación de riesgos | análisis continuo de vulnerabilidades y madurez de seguridad                                                                         |     |
| controles             | implementar controles que reduzcan vulnerabilidades débiles o fáciles de explotar                                                    |     |
| ejemplos de controles | inicio de sesión root deshabilitado<br>sistemas actualizados<br>HTTP redireccionado a HTTPS<br>paneles administrativos detrás de VPN |     |
| automatización        | automatizar pruebas y validaciones de seguridad dentro de CI/CD                                                                      |     |
| objetivo              | minimizar riesgos sin afectar la velocidad de desarrollo                                                                             |     |

---

### Seguridad a nivel de aplicación 
| Idea clave          | Desarrollo rápido                                                       |     |
| ------------------- | ----------------------------------------------------------------------- | --- |
| OWASP               | referencia principal sobre riesgos de seguridad en aplicaciones web     |     |
| ataques más comunes | inyecciones SQL<br>fallos criptográficos<br>diseño inseguro del sistema |     |
| autenticación       | proteger sesiones, contraseñas y control de acceso                      |     |
| validación          | validar y sanitizar entradas del usuario                                |     |
| dependencias        | mantener librerías y frameworks actualizados                            |     |
| principios          | aplicar mínimo privilegio y separación de responsabilidades             |     |
| pruebas             | realizar análisis estático y dinámico del código                        |     |

---

### Seguridad a nivel de infraestructura
  
| Idea clave      | Desarrollo rápido                                                       |     |
| --------------- | ----------------------------------------------------------------------- | --- |
| responsabilidad | usar nube pública no elimina la responsabilidad de configurar seguridad |     |
| herramientas    | los proveedores cloud ofrecen firewalls, IAM, monitoreo y cifrado       |     |
| configuración   | las herramientas solo son útiles si están correctamente configuradas    |     |
| ejemplo         | un firewall mal configurado deja expuesto el sistema                    |     |
| segmentación    | separar redes y servicios críticos                                      |     |
| actualizaciones | mantener sistemas operativos y servicios parchados                      |     |
| backups         | implementar copias de seguridad periódicas                              |     |

---

### Seguridad a nivel de pipeline
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| importancia | el pipeline es un objetivo crítico porque tiene acceso al código y despliegues |  
| automatización | automatizar validaciones y controles de seguridad |  
| secretos | proteger credenciales, tokens y llaves API |  
| integridad | verificar que el código no haya sido modificado maliciosamente |  
| acceso | limitar permisos según roles |  
| herramientas | escáneres de vulnerabilidades, análisis de dependencias y firmas digitales |

---

### Pruebas continuas

| Idea clave              | Desarrollo rápido                                                                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| test-driven development | las pruebas se implementan primero<br>se dearrolla la solución<br>se lanzan las pruebas                                                                                                     |
| meotodología            | se desarrolla la prueba y posteriormente la solución al error. El equipo de seguridad es el qeu implementa estas pruebas y el equipo de devops el que implementa el codigo para la solución |
|                         | ![[Pasted image 20260511012532.png]]                                                                                                                                                        |




---

### Monitorización y respuesta a ataques
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| realidad | cualquier servicio expuesto a internet puede recibir ataques |  
| ataques comunes | robo de credenciales<br>interrupción del servicio<br>ransomware<br>explotación de vulnerabilidades |  
| monitorización | recopilar métricas, eventos y registros en tiempo real |  
| detección | identificar comportamientos anómalos o sospechosos |  
| importancia | permite actuar rápidamente y reducir impacto |  
| áreas clave | registro y detección de fraude<br>detección de intrusiones<br>respuesta a incidentes |


---

### Registro y detección de fraude

| Idea clave       | Desarrollo rápido                                                        |
| ---------------- | ------------------------------------------------------------------------ |
| logs             | fundamentales para auditoría, análisis forense y resolución de problemas |
| utilidad         | permiten identificar accesos sospechosos y patrones anómalos             |
| estadísticas     | ayudan a medir uso, retención y popularidad de funcionalidades           |
| logging pipeline | proceso de recopilación, transmisión, análisis y almacenamiento de logs  |
| fases            | recopilación → transmisión → análisis → almacenamiento → acceso          |
| almacenamiento   | bases de datos y sistemas de archivado                                   |
| análisis         | generación de alertas automáticas y correlación de eventos               |
|                  | ![[Pasted image 20260511013448.png]]                                     |


---

### Detección de intrusiones
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| concepto | detectar actividades maliciosas dentro de la infraestructura |  
| ataque típico | atacante instala payload → abre canal C2 → ejecuta comandos → roba información |  
| IDS | sistemas que detectan patrones sospechosos |  
| firewall | filtra tráfico según reglas definidas |  
| auditoría | monitoreo de conexiones y accesos al sistema |  
| objetivo | detectar intrusiones antes de comprometer completamente el sistema |

---

### Respuesta a incidentes
  
| Idea clave | Desarrollo rápido |  
| ---------- | ----------------- |  
| concepto | una violación de seguridad genera una situación crítica y caótica |  
| preparación | definir protocolos y procedimientos antes del incidente |  
| identificación | detectar y confirmar rápidamente el ataque |  
| contención | impedir que el ataque se siga propagando |  
| erradicación | eliminar malware, accesos o vulnerabilidades |  
| recuperación | restaurar sistemas y servicios afectados |  
| lecciones aprendidas | analizar el incidente para mejorar controles futuros |

---

### Evaluación de riesgos
| Idea clave        | Desarrollo rápido                                        |     |
| ----------------- | -------------------------------------------------------- | --- |
| objetivo          | analizar riesgos a la misma velocidad del ciclo DevOps   |     |
| dinamismo         | la seguridad debe evolucionar junto con el software      |     |
| automatización    | evitar que seguridad se convierta en cuello de botella   |     |
| participación     | involucrar desarrollo, operaciones y seguridad           |     |
| métricas          | medir vulnerabilidades, tiempos de respuesta e impacto   |     |
| pruebas regulares | auditorías internas y externas periódicas                |     |
| bug bounty        | recompensar investigadores que reporten vulnerabilidades |     |


---  
  
## ⭐ Puntos importantes  
  
- La seguridad debe integrarse durante todo el ciclo DevOps.  
- OWASP identifica las principales vulnerabilidades web.  
- Un firewall mal configurado puede dejar expuesta toda la infraestructura.  
- El pipeline CI/CD es un objetivo crítico para atacantes.  
- Los logs son esenciales para auditoría y análisis forense.  
- IDS y firewalls ayudan a detectar y bloquear ataques.  
- La respuesta a incidentes debe estar previamente planificada.  
- DevSecOps integra seguridad desde el inicio del desarrollo.  
  
---  
  
## ❓ Dudas

- ¿Cómo se evita que la seguridad se convierta en cuello de botella del pipeline?
- ¿Qué herramientas concretas hacen análisis estático (SAST) vs dinámico (DAST)?
- ¿Dónde se guardan de forma segura los secretos del pipeline?

---

## 🔗 Conexiones (muy importante)

- **DevSecOps = DevOps + seguridad** → extiende el ciclo de [[CDC-01 · DevOps]] (Cloud Computing & DevOps Culture).
- **Seguridad en el pipeline (secretos, CI/CD)** → conecta con la gestión de credenciales de Terraform (backend) y variables → [[HDO-08 · Terraform - infraestructura como código]].
- **Responsabilidad compartida / IAM / cifrado** → seguridad de infraestructura cloud → [[CDC-08 · Discusión sobre Cloud Computing]].
- **Logging y detección** → logs con Elastic Stack (Filebeat/Auditbeat) → [[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]] y monitorización → [[CDC-12 · Monitorización]].
- **Controles concretos** (root deshabilitado, HTTP→HTTPS, VPN) → prácticas de administración segura → [[ASC-03 · Administración de servidores Linux]] (Admin. de la Cloud) y [[SDR-07 · Firewalls y VPN]].
- **Respuesta a incidentes ↔ RCA** → investigar la causa raíz → [[CDC-12 · Monitorización]].
- **OWASP / IDS / bug bounty** → seguridad de aplicaciones e infraestructura.
  
---  
  
## 🧾 Resumen rápido  
  
La seguridad en DevOps busca integrar controles de seguridad durante todo el ciclo de vida del software mediante automatización, monitorización y pruebas continuas. La protección debe aplicarse a nivel de aplicación, infraestructura y pipeline CI/CD. Los logs, IDS y mecanismos de respuesta a incidentes permiten detectar y responder rápidamente a amenazas. DevSecOps incorpora la seguridad como parte fundamental del desarrollo moderno.