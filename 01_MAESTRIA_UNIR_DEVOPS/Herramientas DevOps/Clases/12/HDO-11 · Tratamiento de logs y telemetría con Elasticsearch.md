# 🎓 Tratamiento de logs y telemetría con Elasticsearch

---

## 🧠 Notas en tiempo real

### 🔹 Beats y Logstash

|Idea clave|Desarrollo mejorado|
|---|---|
|Beats|**Beats** son agentes ligeros de Elastic Stack que se instalan en servidores, máquinas virtuales, contenedores o estaciones de trabajo para recopilar información y enviarla a Elasticsearch o Logstash. Existen diferentes Beats según el tipo de dato que se quiera capturar.|
|Función de Beats|Los Beats permiten monitorizar, auditar y capturar datos de distintos sistemas. Pueden enviar información directamente a Elasticsearch o pasar primero por Logstash cuando se requiere transformar, filtrar o enriquecer los datos antes de almacenarlos.|
|Ventaja de Beats|Su principal ventaja es que son ligeros y especializados. No intentan hacer todo, sino cumplir una función concreta: leer logs, recopilar métricas, capturar tráfico de red, obtener eventos de seguridad o verificar disponibilidad.|
|Relación con Logstash|Beats puede enviar datos directamente a Elasticsearch, pero también puede enviarlos a **Logstash**. Logstash actúa como middleware o capa intermedia para procesar, transformar y consolidar datos provenientes de varias fuentes.|
|Logstash|**Logstash** es una herramienta de procesamiento de datos en tiempo real. Permite recibir información desde distintas fuentes, transformarla mediante filtros y enviarla a uno o varios destinos. Se usa para unificar datos de sistemas diferentes y prepararlos antes de almacenarlos o analizarlos.|
|Uso de Logstash|Logstash puede recibir datos desde Beats, archivos, bases de datos, APIs, colas de mensajes, servicios externos, Elasticsearch y fuentes no pertenecientes al ecosistema Elastic. Esto permite consolidar información de entornos heterogéneos.|
|Coste de Logstash|Aunque Logstash es muy potente, puede requerir más recursos y mantenimiento que Beats. Su procesamiento en memoria, sus filtros y sus pipelines pueden volverlo más pesado, especialmente cuando maneja grandes volúmenes de datos.|
|Logstash Pipeline|Un pipeline de Logstash se compone de tres partes principales: **input**, **filter** y **output**. Estas etapas permiten definir de dónde vienen los datos, cómo se procesan y hacia dónde se envían.|
|Input|La fase **input** define la fuente de entrada de los datos. Por ejemplo, Beats, archivos de log, bases de datos, sockets, APIs o colas de mensajes.|
|Filter|La fase **filter** permite transformar, limpiar, enriquecer o modificar los datos. Por ejemplo, se pueden convertir formatos, extraer campos, eliminar información innecesaria o agregar metadatos.|
|Output|La fase **output** define el destino final de los datos procesados. Normalmente puede ser Elasticsearch, aunque también pueden enviarse a archivos, otros sistemas, colas o servicios externos.|
|Suite Beats|La suite Beats incluye varios agentes especializados. Cada uno está diseñado para capturar un tipo específico de información operativa, de seguridad o de rendimiento.|
|Filebeat|**Filebeat** se usa para leer y enviar archivos de log. Es útil para recopilar logs de aplicaciones, servidores web, sistemas operativos, contenedores o servicios.|
|Metricbeat|**Metricbeat** recopila métricas del sistema y de servicios. Puede obtener información sobre CPU, memoria, disco, red, procesos, bases de datos y otros componentes.|
|Packetbeat|**Packetbeat** captura datos de red. Permite analizar tráfico, protocolos, tiempos de respuesta y comunicación entre servicios.|
|Auditbeat|**Auditbeat** recopila información de auditoría y seguridad. Ayuda a revisar actividad del sistema, cambios en archivos, eventos de usuarios y comportamiento potencialmente sospechoso.|
|Heartbeat|**Heartbeat** permite monitorear disponibilidad y tiempo de actividad. Sirve para comprobar si un servicio, sitio web, API o endpoint está respondiendo correctamente.|
|Functionbeat|**Functionbeat** fue diseñado para entornos serverless o sin servidor. Permite recolectar eventos desde servicios cloud.|
|Winlogbeat|**Winlogbeat** recopila logs de eventos de Windows. Es útil para analizar eventos del sistema, seguridad, aplicaciones y auditoría en servidores Windows.|
|Filebeat: funcionamiento básico|Filebeat lee archivos de log mediante entradas configuradas. Estas entradas indican qué archivos debe observar y cómo debe recolectar los eventos. Luego envía los datos a Logstash o directamente a Elasticsearch.|
|Filebeat: recolectores|Filebeat trabaja con recolectores o harvesters, que leen los archivos de log línea por línea. Cada recolector se encarga de un archivo y mantiene el seguimiento de la posición de lectura para evitar duplicados o pérdida de información.|
|Importancia en telemetría|Beats y Logstash permiten extraer datos operacionales de muchos sistemas. Estos datos pueden incluir consumo de recursos, logs operativos, eventos de seguridad, métricas de aplicaciones y datos de red. Luego se analizan para tomar acciones preventivas, correctivas o de seguridad.|

---

### 🔹 Conclusión

Beats y Logstash son componentes importantes dentro del tratamiento de logs y telemetría con Elastic Stack.

Los Beats permiten recopilar información de forma ligera y especializada desde distintos sistemas. Cada Beat cumple una función concreta, como leer logs, capturar métricas, revisar tráfico de red, auditar eventos o monitorear disponibilidad.

Logstash permite recibir datos de varias fuentes, transformarlos, filtrarlos y enviarlos a destinos como Elasticsearch. Aunque puede ser más pesado de mantener, resulta muy útil cuando se necesita procesar o consolidar información antes de almacenarla.

En conjunto, estas herramientas permiten extraer datos operacionales de gran variedad de sistemas, analizar su consumo de recursos, revisar logs, detectar incidentes y tomar acciones preventivas, correctivas y de seguridad.

---

## ⭐ Puntos importantes

- Beats son agentes ligeros de recolección de datos.
    
- Cada Beat tiene un propósito específico.
    
- Beats puede enviar datos directamente a Elasticsearch.
    
- Beats también puede enviar datos a Logstash para procesarlos antes.
    
- Logstash actúa como una capa intermedia de procesamiento.
    
- Un pipeline de Logstash tiene tres fases: input, filter y output.
    
- Filebeat se usa para recolectar archivos de log.
    
- Metricbeat se usa para recolectar métricas.
    
- Packetbeat se usa para analizar datos de red.
    
- Auditbeat se usa para auditoría y seguridad.
    
- Heartbeat se usa para revisar disponibilidad.
    
- Winlogbeat se usa para eventos de Windows.
    
- Logstash es potente, pero puede requerir más recursos y mantenimiento.
    
- Beats y Logstash ayudan a centralizar información operativa y de seguridad.
    

---

## ❓ Dudas

- ¿Cuál es la diferencia entre Beats y Logstash dentro de Elastic Stack?
    
- ¿Por qué Filebeat es útil para el tratamiento de logs?
    
- ¿Qué función cumplen las fases input, filter y output en un pipeline de Logstash?
    
- ¿Cuándo conviene enviar datos directamente a Elasticsearch y cuándo conviene pasarlos primero por Logstash?
    
- ¿Qué tipo de información puede recolectarse con la suite Beats?
    

---

## 🔗 Conexiones (muy importante)

- **Pipeline ELK** → Beats/Logstash **recolectan** → Elasticsearch **almacena** ([[HDO-10 · Tratamiento de logs y telemetría con Elasticsearch]]) → Kibana **visualiza** ([[HDO-12 · Dashboard Kibana]]).
- **Metricbeat ↔ métricas de sistema** → CPU/memoria/disco como `top`/`vmstat` en Linux → [[ASC-06 · Administración básica de sistemas operativos en Linux]].
- **Winlogbeat ↔ Visor de eventos de Windows** → [[ASC-10 · Administración básica de sistema operativo en Windows]] (Admin. de la Cloud).
- **Heartbeat ↔ uptime** → monitorización de disponibilidad → [[CDC-13 · Visualización y Alarmas]] (Cloud Computing).
- **Logstash filter (input→filter→output)** → transformación de datos, base de la observabilidad DevOps → [[CDC-01 · DevOps]].
- Beats se conecta con **monitorización**, porque permite recopilar datos del sistema y servicios.
    
- Logstash se relaciona con **procesamiento de datos**, porque transforma y filtra información antes de enviarla a Elasticsearch.
    
- Filebeat se relaciona con el análisis de logs de aplicaciones, servidores y contenedores.
    
- Metricbeat se conecta con métricas de infraestructura, como CPU, memoria, disco y red.
    
- Winlogbeat se relaciona con la administración y auditoría de servidores Windows.
    
- Heartbeat se conecta con disponibilidad, uptime y monitoreo de servicios.
    
- Beats y Logstash se relacionan con **observabilidad**, porque permiten alimentar dashboards, alertas y análisis en Elasticsearch y Kibana.
    
- Esta parte se conecta con DevOps porque permite obtener información del comportamiento real de los sistemas en producción.
    

---

## 🧾 Resumen rápido

En esta parte se estudiaron Beats y Logstash dentro del tratamiento de logs y telemetría con Elastic Stack.

Beats son agentes ligeros que recopilan información desde servidores, aplicaciones, redes o sistemas operativos. Existen varios tipos, como Filebeat para logs, Metricbeat para métricas, Packetbeat para red, Auditbeat para auditoría, Heartbeat para disponibilidad y Winlogbeat para eventos de Windows.

Logstash permite procesar datos en tiempo real mediante pipelines compuestos por input, filter y output. Gracias a esto, puede recibir datos de distintas fuentes, transformarlos y enviarlos a Elasticsearch u otros destinos.

En conjunto, Beats y Logstash permiten centralizar datos operacionales, logs, métricas y eventos de seguridad para analizarlos posteriormente y tomar acciones preventivas, correctivas o de seguridad.
![[Resumen tema 8.png]]