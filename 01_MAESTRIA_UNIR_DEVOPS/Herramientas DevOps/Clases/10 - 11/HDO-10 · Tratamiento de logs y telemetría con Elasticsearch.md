# 🎓 Tratamiento de logs y telemetría con Elasticsearch

---

## 🧠 Notas en tiempo real

### 🔹 Elastic Stack

|Idea clave|Desarrollo mejorado|
|---|---|
|¿Qué es Elasticsearch?|**Elasticsearch** es un motor de búsqueda y análisis de datos distribuido. Permite almacenar, buscar y consultar grandes volúmenes de información de forma rápida. Se usa mucho para logs, métricas, telemetría, seguridad, observabilidad y búsquedas dentro de aplicaciones. Trabaja con documentos en formato JSON y pertenece al enfoque **NoSQL**.|
|Características principales|Elasticsearch se caracteriza por estar orientado a documentos, permitir indexación rápida, escalar horizontalmente, ofrecer acceso mediante API, facilitar consultas complejas y responder con alta velocidad. Puede trabajar con grandes cantidades de datos distribuidos entre varios nodos.|
|Elastic Stack|Elastic Stack es el conjunto de herramientas formado principalmente por **Elasticsearch**, **Logstash**, **Kibana** y **Beats**. Elasticsearch almacena y consulta los datos; Logstash procesa y transforma información; Kibana permite visualizar los datos mediante dashboards; y Beats recolecta datos desde servidores, aplicaciones o servicios.|
|Terminología básica|En Elasticsearch se usan varios conceptos importantes: **cluster**, **nodo**, **índice**, **documento**, **shard** y **réplica**. Estos elementos permiten organizar, distribuir y proteger los datos.|
|Cluster|Un **cluster** es un conjunto de uno o varios nodos que trabajan juntos. Permite distribuir datos, procesar consultas y ofrecer alta disponibilidad.|
|Nodo|Un **nodo** es una instancia de Elasticsearch que forma parte de un cluster. Puede cumplir distintos roles, como nodo master, nodo de datos, nodo de ingesta o nodo de machine learning.|
|Tipos de nodos|Un nodo **master-eligible** puede participar en la elección del nodo maestro. Un **data node** almacena datos y ejecuta búsquedas. Un **ingest node** procesa documentos antes de indexarlos. Un nodo de **machine learning** ejecuta tareas avanzadas de análisis.|
|Índice|Un **índice** es una colección optimizada de documentos relacionados. Puede compararse de forma general con una tabla en una base de datos relacional, aunque Elasticsearch no funciona exactamente igual que una base SQL.|
|Documento|Un **documento** es la unidad básica de información almacenada en Elasticsearch. Normalmente se representa en formato JSON y contiene pares clave/valor. Por ejemplo, un log puede ser un documento con campos como fecha, nivel, mensaje, servicio y dirección IP.|
|Tipo|El concepto de **tipo** se usaba en versiones antiguas de Elasticsearch para clasificar documentos dentro de un índice. En versiones actuales su uso fue eliminado o reducido, por lo que normalmente se trabaja con índices y documentos.|
|Sharding|El **sharding** consiste en dividir un índice en fragmentos llamados **shards**. Esto permite distribuir los datos en varios nodos, mejorar el rendimiento y escalar horizontalmente.|
|Réplicas|Las **réplicas** son copias de los shards principales. Sirven para aumentar la disponibilidad y permitir que el sistema siga funcionando si falla un nodo. También pueden ayudar a distribuir la carga de lectura.|
|Casos de uso|Elasticsearch se usa como buscador, sistema de análisis de métricas, análisis de logs, análisis de seguridad, monitoreo de aplicaciones, observabilidad, auditoría y análisis de eventos.|
|Documentos JSON|Los datos se almacenan como documentos JSON. Esto facilita representar información flexible y semiestructurada, como logs de aplicaciones, eventos de seguridad o métricas de infraestructura.|
|Distribución en cluster|Los documentos se distribuyen dentro del cluster mediante shards y réplicas. Una consulta puede enviarse a cualquier nodo del cluster, y Elasticsearch se encarga de coordinar la búsqueda y devolver los resultados.|
|Índice invertido|Elasticsearch usa un **índice invertido**, que permite buscar rápidamente palabras, términos o valores dentro de grandes volúmenes de documentos. Este mecanismo es clave para su velocidad en búsquedas de texto.|
|Creación de índices|Un índice almacena documentos optimizados para búsqueda. Para crear o insertar documentos se pueden usar solicitudes HTTP, por ejemplo mediante `PUT`, indicando el índice, el ID del documento y los pares clave/valor del contenido.|

![[Ejemplo indice ElasticSearch.png]]

|Idea clave|Desarrollo mejorado|
|---|---|
|Tamaño recomendado de índices|En los apuntes se señala como referencia un tamaño operativo pequeño de **1000 a 5000 documentos** o **5 a 15 MB**, aunque en entornos reales el tamaño óptimo depende del caso de uso, volumen de datos, hardware, número de shards y política de retención.|
|Bulk API|La operación `_bulk` permite indexar muchos documentos en una sola petición. Es más eficiente que enviar documentos uno por uno y se usa cuando se necesita cargar grandes volúmenes de logs, métricas o eventos.|
|Índices congelados|Los índices congelados o de acceso frío permiten conservar datos históricos reduciendo el consumo de recursos. Se usan cuando los datos ya no se consultan con frecuencia, pero deben mantenerse por razones operativas, legales o regulatorias.|
|Acumulación de datos|Los sistemas de logs y telemetría generan grandes cantidades de información. Por eso se necesitan políticas de retención que definan cuánto tiempo se conservan los datos, qué datos se eliminan, cuáles se resumen y cuáles se trasladan a almacenamiento externo.|
|Políticas de retención|Las políticas de retención equilibran costo, tiempo de conservación y necesidad regulatoria. No siempre conviene guardar todo indefinidamente, porque el almacenamiento y procesamiento pueden volverse costosos.|
|Coste vs. calidad de datos|Mientras más datos se conservan, mayor puede ser el costo. Sin embargo, eliminar demasiada información puede afectar análisis históricos, auditorías o investigaciones de incidentes. Por eso se debe buscar un equilibrio entre coste y utilidad.|
|Rollup de datos históricos|El **rollup** permite resumir datos históricos y almacenarlos de forma más compacta. En lugar de guardar cada evento individual, se conservan agregados o resúmenes que permiten analizar tendencias con menor costo.|
|Consultas sobre rollups|Las consultas sobre datos resumidos pueden realizarse mediante mecanismos como `/_rollup_search`. Sin embargo, tienen limitaciones: no todas las consultas o agregaciones son compatibles, porque se trabaja con datos previamente resumidos.|
|Consultas permitidas en rollup|Entre las consultas permitidas pueden estar `term query`, `terms query`, `range query`, `match_all query` y consultas compuestas de tipo booleano, boosting o constant score, según la configuración y versión utilizada.|
|Búsqueda de datos|Elasticsearch permite realizar búsquedas estructuradas y búsquedas de texto. Puede buscar términos individuales, frases, similitudes, prefijos, rangos y combinaciones de criterios.|
|Formas de consulta|Las búsquedas pueden hacerse mediante el lenguaje de consulta JSON de Elasticsearch, mediante consultas tipo SQL o a través de aplicaciones de terceros que se conectan a la API.|
|API `_search`|La API `_search` permite ejecutar búsquedas sobre índices. Normalmente se usa una consulta en formato JSON con criterios definidos mediante **Query DSL**.|
|Query DSL|**Query DSL** es el lenguaje de consulta de Elasticsearch basado en JSON. Permite definir condiciones obligatorias, deseables o excluyentes. Es muy flexible para buscar documentos, filtrar resultados y combinar criterios.|
|Criterios de búsqueda|En consultas booleanas se pueden usar criterios como `must`, `should` y `must_not`. `must` indica condiciones obligatorias; `should` indica condiciones deseables; y `must_not` indica condiciones que deben excluirse.|
|Campo `took`|En las respuestas de búsqueda, el campo `took` indica el tiempo que tardó Elasticsearch en ejecutar la consulta, normalmente expresado en milisegundos. Es útil para evaluar rendimiento.|
|Agregaciones|Las agregaciones permiten analizar datos y obtener estadísticas. Son fundamentales para construir dashboards, resúmenes, métricas y reportes sobre logs o telemetría.|
|Agregaciones métricas|Las agregaciones métricas calculan valores sobre campos numéricos o específicos. Pueden devolver un valor único, como promedio, mínimo, máximo o suma; o varios valores, como estadísticas completas.|
|Agregaciones de agrupación|Las agregaciones de agrupación, también llamadas **bucket aggregations**, agrupan documentos según criterios. Por ejemplo, pueden agrupar logs por servicio, estado HTTP, país, usuario, fecha o nivel de error.|
|Tipos de agrupación|Las agrupaciones pueden ser simples, de número fijo o dinámicas. También pueden contener subagregaciones para obtener análisis más detallados dentro de cada grupo.|
|Agregaciones pipeline|Las agregaciones pipeline se calculan a partir de otras agregaciones. Permiten obtener métricas derivadas, comparar resultados, calcular diferencias, promedios móviles o procesar resultados agregados.|
|`bucket_path`|En agregaciones pipeline, `bucket_path` indica de qué agregación previa se tomarán los datos para calcular una nueva métrica.|
|Datos incompletos|En agregaciones se debe decidir cómo tratar datos incompletos. Algunas estrategias son omitir valores faltantes o insertar ceros, según el análisis que se necesite realizar.|

---

### 🔹 Conclusión

Elasticsearch es una herramienta clave para el tratamiento de logs y telemetría porque permite almacenar, indexar, buscar y analizar grandes volúmenes de datos de forma rápida. Su arquitectura basada en clusters, nodos, índices, shards y réplicas permite escalar y mantener disponibilidad.

En el contexto de observabilidad, Elasticsearch ayuda a centralizar logs, métricas y eventos, facilitando la búsqueda de errores, análisis de rendimiento, detección de incidentes y construcción de dashboards.

Sin embargo, al trabajar con grandes volúmenes de datos, es necesario definir políticas de retención, estrategias de almacenamiento histórico, uso de rollups y criterios de optimización para evitar costos excesivos.

---

## ⭐ Puntos importantes

- Elasticsearch es un motor de búsqueda y análisis orientado a documentos.
    
- Trabaja principalmente con documentos JSON.
    
- Es una tecnología NoSQL.
    
- Un cluster está formado por uno o varios nodos.
    
- Los nodos pueden cumplir diferentes roles: master, data, ingest o machine learning.
    
- Un índice agrupa documentos relacionados.
    
- Los shards dividen los índices para distribuir la carga.
    
- Las réplicas permiten alta disponibilidad y tolerancia a fallos.
    
- Elasticsearch usa índice invertido para acelerar búsquedas.
    
- `_bulk` permite indexar grandes cantidades de documentos.
    
- Las políticas de retención ayudan a controlar costos.
    
- Los rollups permiten resumir datos históricos.
    
- `_search` permite consultar datos mediante Query DSL.
    
- `must`, `should` y `must_not` permiten construir búsquedas booleanas.
    
- Las agregaciones permiten obtener estadísticas y agrupaciones.
    
- Las agregaciones pipeline se calculan a partir de otras agregaciones.
    

---

## ❓ Dudas

- ¿Qué diferencia existe entre un índice, un documento y un shard en Elasticsearch?
    
- ¿Por qué Elasticsearch es útil para tratar logs y telemetría?
    
- ¿Qué problema resuelven las políticas de retención y los rollups?
    
- ¿Para qué sirven las agregaciones en Elasticsearch?
    
- ¿Qué función cumplen `must`, `should` y `must_not` en una consulta?
    

---

## 🔗 Conexiones (muy importante)

- **Elastic Stack (ELK)** → esta nota es la base; sigue con **Beats/Logstash** ([[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]] tema 8) y **Kibana** ([[HDO-12 · Dashboard Kibana]]).
- **Observabilidad ↔ monitorización** → misma familia que Grafana/Prometheus → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing).
- **Cierra el ciclo DevOps (fase monitor)** → [[HDO-01 · Ciclo DevOps]].
- **Índice invertido / NoSQL** → distinto a las BD relacionales (RDS) → [[CDC-10 · Introducción a AWS]].
- **Análisis de logs ↔ Visor de eventos / syslog** → fuentes de logs de Admin. de la Cloud → [[ASC-10 · Administración básica de sistema operativo en Windows]], [[ASC-06 · Administración básica de sistemas operativos en Linux]].
- Elasticsearch se relaciona con **observabilidad**, porque permite analizar logs, métricas y eventos.
    
- Elastic Stack se conecta con **monitorización**, porque ayuda a recopilar, almacenar y visualizar datos del sistema.
    
- Kibana se relaciona con dashboards y análisis visual de información.
    
- Logstash y Beats se relacionan con la recolección y procesamiento de datos.
    
- Elasticsearch se conecta con **DevOps**, porque facilita el análisis de sistemas en producción.
    
- Las políticas de retención se relacionan con costos de almacenamiento y cumplimiento regulatorio.
    
- Los rollups se relacionan con análisis histórico y optimización de recursos.
    
- Las agregaciones se relacionan con reportes, métricas de negocio y análisis técnico.
    
- El análisis de logs se relaciona con seguridad, auditoría, rendimiento y resolución de incidentes.
    

---

## 🧾 Resumen rápido

Elasticsearch es un motor de búsqueda y análisis de datos orientado a documentos JSON. Se utiliza para almacenar, buscar y analizar grandes volúmenes de información, especialmente logs, métricas, eventos y telemetría.

Su arquitectura funciona mediante clusters, nodos, índices, documentos, shards y réplicas. Esto permite distribuir datos, mejorar el rendimiento y mantener disponibilidad ante fallos.

En el tratamiento de logs, Elasticsearch permite realizar búsquedas rápidas, aplicar filtros, usar Query DSL y analizar información mediante agregaciones. Además, puede trabajar junto con otras herramientas de Elastic Stack, como Logstash, Beats y Kibana.

Cuando el volumen de datos crece, es necesario aplicar políticas de retención, almacenamiento externo, índices fríos o congelados y rollups para conservar información histórica sin elevar demasiado los costos.

En resumen, Elasticsearch permite transformar grandes cantidades de logs y telemetría en información útil para monitoreo, observabilidad, seguridad y toma de decisiones.
![[Resumen tema 7.png]]