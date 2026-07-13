# 🎓 Dashboard Kibana

---

## 🧠 Notas en tiempo real

### 🔹 Kibana

|Idea clave|Desarrollo mejorado|
|---|---|
|¿Qué es Kibana?|**Kibana** es una plataforma web de análisis, administración y visualización de datos dentro de Elastic Stack. Permite explorar información almacenada en Elasticsearch, crear gráficos, construir dashboards, analizar eventos y administrar distintos componentes del stack.|
|Función principal|Kibana actúa como la interfaz visual de Elastic Stack. Mientras Elasticsearch almacena y consulta los datos, Kibana permite verlos, filtrarlos, analizarlos y representarlos mediante gráficos, tablas, mapas y paneles.|
|Nexo de Elastic Stack|Kibana funciona como punto de unión entre varios componentes de Elastic Stack, como Elasticsearch, Logstash, Beats y las herramientas de seguridad, observabilidad y machine learning.|

![[Kibana estructura.png]]

|Idea clave|Desarrollo mejorado|
|---|---|
|Ventajas|Kibana está basada en navegador, por lo que se puede acceder desde una interfaz web. Permite crear visualizaciones mediante funciones gráficas, arrastrar y soltar elementos, analizar datos complejos, revisar información histórica y trabajar con datos temporales.|
|Análisis temporal|Una de sus principales ventajas es el análisis de datos en el tiempo. Esto permite observar tendencias, picos, caídas, errores por hora, consumo de recursos, eventos de seguridad o comportamiento de aplicaciones durante un periodo determinado.|
|Desventajas|Algunas desventajas son la necesidad de añadir plugins para funcionalidades específicas y posibles complicaciones durante actualizaciones, especialmente cuando existen dependencias, dashboards personalizados o versiones diferentes entre componentes de Elastic Stack.|
|Casos de uso|Kibana se usa para explorar datos de Elasticsearch, analizar logs, revisar métricas, construir dashboards, realizar análisis de seguridad, apoyar tareas de data science, gestionar Elastic Stack y organizar contenido visual o analítico.|
|Discover|**Discover** es una sección de Kibana que permite buscar, filtrar y revisar documentos originales almacenados en Elasticsearch. Es útil para explorar logs, eventos, métricas o registros antes de construir visualizaciones.|
|Funciones de Discover|Discover permite realizar búsquedas de texto libre, aplicar filtros, seleccionar intervalos de tiempo, mostrar datos en formato tabular, revisar campos disponibles, ver el contexto de un documento y examinar el contenido completo de cada registro.|
|Elementos de Discover|Sus elementos principales son: patrones de índice, filtro de tiempo, cuadro de búsqueda, filtros por campos, tabla de resultados, vista de documento y opciones para analizar el contexto de un evento.|
|Visualize|**Visualize** permite crear visualizaciones a partir de los datos almacenados en Elasticsearch. Estas visualizaciones pueden integrarse luego en dashboards para analizar información de forma más clara y dinámica.|
|Utilidad de Visualize|Visualize permite detectar tendencias, picos, caídas, anomalías, variaciones de rendimiento, errores frecuentes o cambios en el comportamiento de los sistemas.|
|Conceptos importantes en Visualize|Para crear visualizaciones es importante comprender dos conceptos: **agregaciones de métricas** y **agregaciones de depósitos**. Las métricas calculan valores como conteos, promedios, máximos o mínimos. Los depósitos agrupan documentos por criterios como fecha, servicio, estado, usuario, categoría o tipo de evento.|
|Tipos de gráficos|Kibana permite crear gráficos de líneas, gráficos circulares, tablas, métricas, medidores, nubes de palabras, mapas, gráficos de barras, visualizaciones temporales y otros tipos de paneles.|
|Dashboards|Un dashboard en Kibana agrupa varias visualizaciones en una sola pantalla. Sirve para supervisar aplicaciones, infraestructura, seguridad, logs, métricas, errores, disponibilidad y comportamiento del sistema.|
|Compartir visualizaciones|Las visualizaciones y dashboards pueden compartirse en distintos formatos, como imagen PNG, PDF, código embebido, enlace directo de Kibana o reportes generados desde la plataforma.|
|Valor para DevOps|Kibana es útil en DevOps porque permite observar el comportamiento de aplicaciones e infraestructura en producción. Ayuda a detectar errores, revisar logs, analizar métricas y tomar decisiones rápidas ante incidentes.|

---

### 🔹 Conclusión

Kibana es una herramienta fundamental dentro de Elastic Stack porque permite transformar los datos almacenados en Elasticsearch en información visual y comprensible.

A través de Discover, se pueden explorar documentos originales, revisar logs, aplicar filtros y analizar eventos específicos. Mediante Visualize, se pueden construir gráficos y paneles que ayudan a identificar tendencias, errores, picos de consumo o comportamientos anormales.

Los dashboards permiten reunir varias visualizaciones en una sola vista, facilitando la monitorización, observabilidad, análisis de seguridad y toma de decisiones técnicas.

---

## ⭐ Puntos importantes

- Kibana es la interfaz web de análisis y visualización de Elastic Stack.
    
- Permite explorar datos almacenados en Elasticsearch.
    
- Discover sirve para buscar, filtrar y revisar documentos originales.
    
- Visualize permite crear gráficos y representaciones visuales.
    
- Los dashboards agrupan varias visualizaciones en una sola pantalla.
    
- Kibana permite analizar datos temporales.
    
- Es útil para detectar tendencias, picos, caídas y errores.
    
- Puede usarse en observabilidad, seguridad, logs, métricas y data science.
    
- Las visualizaciones pueden compartirse como PNG, PDF, enlaces o código embebido.
    
- Las actualizaciones pueden ser complejas si existen plugins o dashboards personalizados.
    

---

## ❓ Dudas

- ¿Para qué sirve Kibana dentro de Elastic Stack?
    
- ¿Cuál es la diferencia entre Discover y Visualize?
    
- ¿Por qué los dashboards son útiles para monitorizar aplicaciones e infraestructura?
    
- ¿Qué tipo de información se puede analizar visualmente en Kibana?
    
- ¿Qué ventajas tiene Kibana para equipos DevOps o de observabilidad?
    

---

## 🔗 Conexiones (muy importante)

- **Kibana = capa visual de ELK** → sobre Elasticsearch ([[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]]) alimentado por Beats/Logstash ([[HDO-11 · Tratamiento de logs y telemetría con Elasticsearch]]).
- **Continúa en** [[HDO-12 · Dashboard Kibana]] (KQL, dashboards) y APM → [[HDO-13 · Monitorización del rendimiento de aplicaciones con APM]].
- **Dashboards ↔ Grafana** → misma función de visualización → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing).
- **Discover/Visualize ↔ observabilidad** → detectar tendencias y anomalías, cerrar el ciclo DevOps → [[HDO-01 · Ciclo DevOps]].
- Kibana se conecta con **Elasticsearch**, porque permite visualizar y consultar los datos almacenados allí.
    
- Se relaciona con **Beats** y **Logstash**, porque estos envían datos que luego pueden analizarse en Kibana.
    
- Discover se conecta con el análisis de logs y eventos individuales.
    
- Visualize se relaciona con agregaciones, métricas, gráficos y análisis temporal.
    
- Los dashboards se conectan con monitorización y observabilidad.
    
- Kibana se relaciona con DevOps porque permite revisar sistemas en producción.
    
- También se conecta con seguridad, porque permite analizar eventos, alertas y comportamientos sospechosos.
    

---

## 🧾 Resumen rápido

Kibana es la plataforma web de Elastic Stack utilizada para explorar, analizar y visualizar datos almacenados en Elasticsearch. Permite trabajar con logs, métricas, eventos, datos de seguridad y telemetría.

La sección Discover permite buscar documentos originales, aplicar filtros, revisar campos y analizar eventos concretos. La sección Visualize permite crear gráficos, tablas, métricas y otros elementos visuales para comprender mejor los datos.

Los dashboards agrupan varias visualizaciones en una sola pantalla, facilitando la supervisión de aplicaciones, infraestructura, seguridad y rendimiento.

En resumen, Kibana convierte los datos técnicos almacenados en Elasticsearch en información visual útil para análisis, monitorización, observabilidad y toma de decisiones.