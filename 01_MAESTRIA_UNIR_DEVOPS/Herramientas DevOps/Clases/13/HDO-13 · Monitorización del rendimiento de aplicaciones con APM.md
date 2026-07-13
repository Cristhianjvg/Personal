# 🎓 Monitorización del rendimiento de aplicaciones con APM

> Tema 10 · Elastic APM — trazas, transacciones, spans y errores

---

## 🧠 Notas en tiempo real

### 🔹 Elastic APM

| Idea clave              | Desarrollo rápido                                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| qué monitoriza          | Media de latencias, rendimiento de la app, ratios de error, lista de errores y traza completa.                        |
| qué es APM              | *Application Performance Monitoring*: permite generar alertas y reglas; captura **tramos (spans)**, **transacciones** y **errores**. |
| gestión de APM          | Filtros globales (rango de tiempo, *query*, entorno) y filtros contextuales.                                           |

### 🔹 Arquitectura

| Idea clave                         | Desarrollo rápido                                                                                                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| representación                     | ![[Arquitectura APM, kibana.png]]                                                                                                            |
| instalación                        | Seguir los pasos para instalar el **APM Server**.                                                                                            |
| cuellos de botella                 | Puntos críticos cuyas limitaciones afectan al rendimiento del software. Tipos: recursos del sistema, software, base de datos.                |
| identificar cuellos de botella     | Monitoreo constante del rendimiento + herramienta APM + análisis de métricas clave.<br>APM aporta: eficiencia operativa, escalabilidad, confiabilidad, disponibilidad y competitividad. |
| trazas / rastreo distribuido       | Encuentra rutas críticas en la aplicación; trazas distribuidas punto a punto; apenas necesita configuración; análisis total.                |
| ejemplo de rastreo distribuido     | ![[Ejemplo Trazeo o rastreo distribuido.png]]                                                                                               |
| transacciones                      | Describen eventos capturados; aportan tiempo por tipo de tramo, gestión de solicitudes, tabla de transacciones, anotaciones, resumen RUM y detalle. |
| spans (tramos)                     | Contienen información de la ejecución de una ruta de código: `transaction.id`, `parent.id`, hora de inicio y duración, nombre, tipo/subtipo/acción y (opcional) *stack trace*. Config.: `elastic_apm_transaction_max_spans`. |
| gestión de errores                 | Cada error tiene un ID único generado a partir de excepciones. Incluye *stack trace*, *culprit*, `transaction.id`, servicio (host, proceso, URL, usuario) y metadatos; informes con *watcher*. |
| métricas                           | Métricas básicas por lenguaje: Go, Java, Node.js, Python, Ruby.                                                                             |

---

## 🔹 Conclusiones

**Elastic APM** completa la observabilidad del Elastic Stack aportando el **rendimiento de las aplicaciones**: latencias, errores y, sobre todo, **rastreo distribuido** que sigue una petición a través de servicios y detecta cuellos de botella. Sus unidades clave son **transacciones** (el evento completo) y **spans** (cada tramo de código), que permiten hacer análisis de causa raíz a nivel de aplicación.

---

## ⭐ Puntos importantes

- APM captura **transacciones**, **spans** y **errores**.
- El **rastreo distribuido** localiza cuellos de botella entre servicios.
- Requiere instalar el **APM Server** que envía datos a Elasticsearch.
- Un **span** describe la ejecución de una ruta de código (con `transaction.id`, duración, tipo…).
- Los errores llevan *stack trace*, *culprit* y metadatos del servicio.
- Aporta métricas por lenguaje (Go, Java, Node.js, Python, Ruby).

---

## ❓ Dudas

- ¿Cuál es la diferencia exacta entre una transacción y un span?
- ¿Cómo se limita el número de spans sin perder información útil?
- ¿APM sustituye a Metricbeat/logs o los complementa?

---

## 🔗 Conexiones (muy importante)

- **Cierra el stack de observabilidad** → Elasticsearch ([[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]]) + Beats/Logstash ([[HDO-11 · Tratamiento de logs y telemetría con Elasticsearch]]) + Kibana ([[HDO-12 · Dashboard Kibana]]) + **APM**.
- **Rastreo distribuido ↔ microservicios** → seguir una petición entre servicios → [[HDO-03 · Arquitectura de Aplicaciones]] (arquitectura).
- **APM ↔ RCA** → análisis de causa raíz a nivel de aplicación → [[CDC-12 · Monitorización]] (Cloud Computing).
- **Rastreo distribuido** → mismo concepto que Jaeger/Zipkin/OpenTelemetry → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing).
- **Fase monitor del ciclo DevOps** → [[HDO-01 · Ciclo DevOps]].

---

## 🧾 Resumen rápido

Elastic APM monitoriza el **rendimiento de las aplicaciones**: latencias, ratios de error y rastreo distribuido. Captura transacciones, spans y errores, y con el APM Server envía esos datos a Elasticsearch para visualizarlos en Kibana. Es la pieza que permite localizar cuellos de botella y hacer análisis de causa raíz dentro del código.

![[Resumen tema 10.png]]
