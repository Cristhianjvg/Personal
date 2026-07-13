# 🎓 Dashboard Kibana — Lenguaje de consultas (KQL)

> Tema 9 (parte 2) · Consultas, dashboards, métricas y logs en Kibana

---

## 🧠 Notas en tiempo real

### 🔹 Lenguaje de consultas (KQL)

| Idea clave         | Desarrollo rápido                                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| características     | Fácil de usar, basado en **Lucene**, lenguaje propio, rápido y ligero, muy flexible. Búsquedas por palabras, frases, expresiones complejas y exclusiones. |
| tipos de consultas | Consulta difusa; búsqueda de proximidad (`~`); amplificar/*boost* un término (`^`).                                    |
| dashboards         | Personalizables y centralizadores de visualización; existen paneles prepaquetizados y validados por Elastic.          |
| métricas           | App metrics; índices `metricbeat-*`.<br>Casos de uso: métrica de un host, histórico de métricas, agrupación personalizada, métricas de componentes específicos. |
| logs               | Información de servidores, contenedores y servicios; filtrar y buscar con Elasticsearch; **Filebeat**; aprendizaje automático. |
| monitoreo de logs  | Identificación de problemas.<br>Casos de uso: rendimiento de aplicaciones, monitoreo de infraestructura, en tiempo real y sintético. |

---

## 🔹 Conclusiones

Kibana permite explorar los datos de Elasticsearch de forma ágil mediante su **lenguaje de consultas (KQL)**, basado en Lucene. Con búsquedas flexibles (difusas, de proximidad, con *boost*), dashboards personalizables y vistas específicas de **métricas** y **logs**, se convierte en la herramienta central para investigar el comportamiento de aplicaciones e infraestructura en producción.

---

## ⭐ Puntos importantes

- **KQL** está basado en Lucene: rápido, ligero y flexible.
- Consultas especiales: difusa, proximidad (`~`), *boost* (`^`).
- Los **dashboards** son personalizables; hay paneles prepaquetizados.
- Vistas dedicadas de **métricas** (`metricbeat-*`) y **logs** (Filebeat).
- Sirve para monitoreo de aplicaciones, infraestructura, en tiempo real y sintético.

---

## ❓ Dudas

- ¿Qué diferencia hay entre KQL y el Query DSL (JSON) de Elasticsearch?
- ¿Cuándo conviene una consulta difusa frente a una exacta?
- ¿Qué aporta el aprendizaje automático sobre los logs?

---

## 🔗 Conexiones (muy importante)

- **Continúa [[HDO-12 · Dashboard Kibana]]** (Discover/Visualize/Dashboards) → aquí se profundiza en el lenguaje de consulta.
- **Datos consultados** → los almacena Elasticsearch ([[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]]) y los recolectan Beats/Logstash ([[HDO-11 · Tratamiento de logs y telemetría con Elasticsearch]]).
- **Métricas (`metricbeat-*`) / logs (Filebeat)** → recolección con Beats → [[HDO-11 · Tratamiento de logs y telemetría con Elasticsearch]].
- **KQL ↔ búsquedas** → complementa el rastreo de APM → [[HDO-13 · Monitorización del rendimiento de aplicaciones con APM]].
- **Dashboards ↔ visualización** → equivalente a Grafana → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing).

---

## 🧾 Resumen rápido

Segunda parte de Kibana centrada en el **lenguaje de consultas (KQL)**, basado en Lucene, y en las vistas de **métricas** y **logs**. Permite buscar de forma flexible (difusa, proximidad, *boost*), construir dashboards personalizables y monitorizar aplicaciones e infraestructura a partir de los datos de Elasticsearch.
