# 🎓 Visualización y Alarmas

---

## 🧠 Notas en tiempo real

### 🔹 Herramientas de visualización

| Idea clave                                | Desarrollo mejorado                                                                                                                                                                                                                                                                                                              |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ¿Qué es una herramienta de visualización? | Una herramienta de visualización permite representar de manera gráfica la información obtenida de aplicaciones, servidores, bases de datos e infraestructura. Su objetivo es facilitar la comprensión de métricas, logs, eventos y estados del sistema para ayudar a los usuarios y equipos técnicos a tomar mejores decisiones. |
| Importancia de la visualización           | Los sistemas tecnológicos generan grandes cantidades de datos que pueden resultar difíciles de interpretar en formato de texto. La visualización convierte esos datos en gráficos, indicadores, paneles y tablas que permiten identificar rápidamente tendencias, errores, comportamientos anormales y problemas de rendimiento. |
| Dashboards o cuadros de mando             | Los dashboards agrupan diferentes gráficos, métricas e indicadores dentro de una misma pantalla. Permiten observar de forma general el estado de una aplicación o infraestructura, por ejemplo: uso de CPU, memoria, almacenamiento, peticiones recibidas, errores, latencia, disponibilidad y número de usuarios.               |
| Métricas                                  | Las métricas son valores numéricos que representan el comportamiento de un sistema durante un periodo determinado. Algunos ejemplos son el porcentaje de CPU utilizado, memoria disponible, tiempo de respuesta, cantidad de peticiones, número de errores y porcentaje de disponibilidad.                                       |
| Logs                                      | Los logs son registros generados por aplicaciones, servidores, servicios y dispositivos. Contienen información sobre eventos, errores, accesos, operaciones y cambios ocurridos dentro del sistema. Las herramientas de visualización permiten buscar, organizar y analizar estos registros.                                     |
| Visualización sencilla y útil             | Una característica fundamental de una buena herramienta es presentar información clara, sencilla y relevante. El exceso de datos puede dificultar el análisis, por lo que los dashboards deben mostrar únicamente los indicadores necesarios para cada usuario o área de trabajo.                                                |
| Información orientada a decisiones        | La visualización no debe limitarse a mostrar datos. Debe permitir identificar problemas, comparar periodos, analizar tendencias, medir resultados y tomar decisiones técnicas o de negocio.                                                                                                                                      |
| Personalización                           | Las herramientas de visualización suelen permitir crear paneles personalizados de acuerdo con las necesidades de cada organización. Un administrador de infraestructura puede necesitar métricas de CPU y memoria, mientras que un responsable comercial puede necesitar información sobre ventas, órdenes o usuarios activos.   |

---

### 🔹 Tipos de gráficos

|Tipo de gráfico|Uso principal|
|---|---|
|Gráficos de barras|Permiten comparar cantidades entre diferentes categorías, servicios, aplicaciones, servidores o periodos. Por ejemplo, comparar el número de errores generados por cada servicio.|
|Gráficos de líneas|Permiten observar la evolución de una métrica a lo largo del tiempo. Son útiles para analizar cambios en el consumo de CPU, memoria, latencia, tráfico o número de peticiones.|
|Gráficos circulares|Representan la proporción que ocupa cada categoría dentro de un total. Pueden utilizarse para mostrar la distribución de errores, tipos de respuestas HTTP o uso de recursos.|
|Mapas de calor|Representan valores mediante diferentes intensidades visuales. Permiten identificar rápidamente zonas, momentos o elementos con mayor actividad, consumo o número de errores.|
|Medidores o gauges|Muestran el valor actual de una métrica con relación a un límite establecido. Por ejemplo, pueden indicar el porcentaje de CPU, memoria, disco o disponibilidad de un servicio.|
|Tablas|Permiten presentar datos detallados y ordenados. Son útiles para mostrar registros, errores, usuarios, servicios, direcciones IP, tiempos de respuesta o resultados específicos.|
|Mapas geográficos|Permiten representar información según la ubicación de los usuarios, servidores, peticiones o incidentes. Son útiles para analizar tráfico, accesos o disponibilidad por región.|

---

### 🔹 Herramientas de rastreo

|Idea clave|Desarrollo mejorado|
|---|---|
|¿Qué es el rastreo?|El rastreo o tracing permite seguir el recorrido completo de una petición mientras atraviesa diferentes aplicaciones, servicios, microservicios, bases de datos y componentes de infraestructura.|
|Rastreo distribuido|En una arquitectura de microservicios, una solicitud puede pasar por múltiples servicios antes de generar una respuesta. El rastreo distribuido permite conocer qué servicios participaron, cuánto tiempo tardó cada uno y en qué punto se produjo un error.|
|Seguimiento de peticiones|Cada petición puede recibir un identificador único que permite seguirla desde el inicio hasta el final. Esto facilita la búsqueda de problemas y la relación entre diferentes eventos, logs y servicios.|
|Detección de cuellos de botella|El rastreo permite identificar qué componente está provocando retrasos. Por ejemplo, puede mostrar que una aplicación responde lentamente porque una consulta a la base de datos tarda demasiado.|
|Análisis de dependencias|Las herramientas de rastreo permiten visualizar la relación entre aplicaciones, servicios, API, bases de datos y otros componentes. Esto ayuda a entender cómo está estructurado el sistema y cómo un fallo puede afectar a otros servicios.|
|Herramientas de rastreo|Algunas herramientas utilizadas para rastreo distribuido son Jaeger, Zipkin, OpenTelemetry y las soluciones de Application Performance Monitoring o APM.|

---

### 🔹 Herramientas de visualización

|Herramienta|Función principal|
|---|---|
|Grafana|Permite crear dashboards y visualizar métricas provenientes de diferentes fuentes de datos. Se utiliza para observar infraestructura, aplicaciones, contenedores, bases de datos y servicios.|
|Kibana|Permite buscar, analizar y visualizar logs almacenados principalmente en Elasticsearch. Es utilizada para investigar errores, eventos, accesos y comportamientos del sistema.|
|Prometheus|Recopila y almacena métricas de aplicaciones e infraestructura. Aunque su función principal es la recolección de métricas, suele utilizarse junto con Grafana para crear dashboards.|
|Elastic Stack|Conjunto de herramientas utilizado para recopilar, almacenar, buscar y visualizar logs. Sus componentes principales incluyen Elasticsearch, Logstash, Beats y Kibana.|
|Datadog|Plataforma de monitorización y observabilidad que integra métricas, logs, trazas, alertas y análisis del rendimiento de aplicaciones.|
|New Relic|Herramienta de observabilidad utilizada para analizar aplicaciones, infraestructura, experiencia del usuario, métricas, logs y rendimiento.|

---

### 🔹 Alarmas y alertas

|Idea clave|Desarrollo mejorado|
|---|---|
|¿Qué es una alarma?|Una alarma es una notificación que se genera cuando una métrica, evento o condición alcanza un valor determinado. Su finalidad es advertir que existe un problema o que una situación requiere atención.|
|Diferencia entre alerta y alarma|Una alerta informa sobre una condición que debe revisarse. Una alarma normalmente representa una situación más crítica que puede afectar la disponibilidad, seguridad o rendimiento del sistema. En la práctica, ambos términos pueden utilizarse de manera similar según la herramienta.|
|Condiciones de activación|Las alarmas pueden activarse cuando se supera un límite, ocurre un error, un servicio deja de responder, aumenta la latencia, se llena el disco o disminuye la disponibilidad.|
|Alarmas reducidas y significativas|Las alarmas deben ser pocas, claras y relevantes. Generar demasiadas notificaciones provoca fatiga de alertas, haciendo que los equipos ignoren mensajes importantes.|
|Niveles de severidad|Las alertas pueden clasificarse según su importancia, por ejemplo: informativa, advertencia, alta y crítica. Esto permite priorizar los incidentes que requieren atención inmediata.|
|Canales de notificación|Las herramientas pueden enviar alertas mediante correo electrónico, SMS, llamadas, aplicaciones de mensajería, Slack, Microsoft Teams, Telegram u otros canales.|
|Alertas preventivas|Algunas alarmas se configuran antes de que ocurra un fallo. Por ejemplo, se puede generar una advertencia cuando el disco alcanza el 80 % de su capacidad, evitando que llegue al 100 %.|
|Alertas críticas|Se generan cuando un servicio deja de funcionar, una aplicación no responde, una base de datos está caída o existe un problema que afecta directamente a los usuarios.|
|Umbrales|Un umbral es el valor utilizado para activar una alerta. Por ejemplo, se puede configurar una alarma cuando la CPU supera el 90 % durante más de cinco minutos.|
|Escalamiento|Cuando una alerta no es atendida dentro de un tiempo determinado, puede enviarse a otro responsable o a un nivel superior de soporte.|

---

### 🔹 Monitorización de disponibilidad o uptime

|Idea clave|Desarrollo mejorado|
|---|---|
|Uptime|El uptime representa el tiempo durante el cual una aplicación, página web, servidor o servicio permanece disponible y funcionando correctamente.|
|Pruebas de disponibilidad|Las herramientas de uptime realizan verificaciones periódicas para comprobar que un sitio web, API o servicio responde correctamente.|
|Tiempo de respuesta|Además de verificar si el servicio está activo, estas herramientas pueden medir cuánto tiempo tarda en responder.|
|Comprobaciones HTTP y HTTPS|Permiten verificar si una página web o API responde con un código de estado correcto, como 200, y detectar errores como 404, 500 o tiempos de espera agotados.|
|Comprobaciones mediante ping|Permiten verificar si un servidor o dispositivo responde a través de la red. Sin embargo, un servidor puede responder al ping y aun así tener una aplicación caída.|
|Monitorización desde varias ubicaciones|Algunas herramientas realizan verificaciones desde distintos países o regiones para comprobar si el servicio está disponible para diferentes usuarios.|
|Certificados SSL|Las herramientas de uptime pueden alertar cuando un certificado SSL está próximo a vencer o presenta algún problema.|
|Páginas de estado|Algunas plataformas permiten crear páginas públicas donde se informa a los usuarios sobre la disponibilidad de los servicios, mantenimientos e incidentes.|
|Herramientas de uptime|Entre las herramientas más utilizadas se encuentran Pingdom, UptimeRobot, Better Stack, StatusCake, Uptime Kuma y servicios de monitorización integrados en plataformas cloud.|

---

### 🔹 Buenas prácticas para visualización y alarmas

|Buena práctica|Explicación|
|---|---|
|Mostrar información relevante|Cada dashboard debe contener únicamente los datos necesarios para el usuario o equipo que lo utilizará.|
|Evitar exceso de gráficos|Demasiados gráficos pueden dificultar la comprensión y ocultar los indicadores realmente importantes.|
|Utilizar títulos claros|Cada gráfico debe indicar con precisión qué información representa, su unidad de medida y el periodo analizado.|
|Establecer umbrales adecuados|Los valores de alerta deben configurarse según el comportamiento real del sistema y no mediante valores arbitrarios.|
|Evitar falsas alarmas|Una alerta debe comprobar que el problema se mantiene durante un periodo razonable antes de enviar una notificación.|
|Clasificar la severidad|Las alertas deben indicar claramente si el problema es informativo, moderado, grave o crítico.|
|Incluir contexto|Una buena alerta debe explicar qué ocurrió, qué servicio está afectado, cuándo comenzó el problema y qué acción puede realizarse.|
|Revisar las alertas periódicamente|Las reglas deben ajustarse cuando cambian las aplicaciones, la infraestructura o los patrones de uso.|
|Relacionar métricas, logs y trazas|Para investigar correctamente un incidente se deben analizar conjuntamente los datos de monitorización, los registros y el rastreo de peticiones.|

---

## 🔹 Conclusiones

Las herramientas de visualización permiten transformar métricas, logs, eventos y trazas en información comprensible. Mediante dashboards, gráficos, tablas y medidores, los equipos pueden conocer el estado de sus aplicaciones e infraestructura y tomar decisiones con mayor rapidez.

El rastreo distribuido permite seguir una petición a través de diferentes servicios, aplicaciones y bases de datos. Esto resulta especialmente importante en sistemas modernos basados en microservicios, donde un problema puede originarse en cualquiera de los componentes que participan en una operación.

Las alarmas permiten advertir sobre fallos, comportamientos anormales o recursos próximos a alcanzar su límite. Sin embargo, deben configurarse de manera cuidadosa para evitar un exceso de notificaciones y garantizar que cada alerta sea clara, relevante y útil.

La monitorización de uptime permite conocer si un servicio se encuentra disponible y cuánto tarda en responder. También facilita la detección de caídas, errores HTTP, problemas de red y vencimientos de certificados de seguridad.

---

## ⭐ Puntos importantes

- La visualización convierte datos técnicos en información comprensible.
    
- Los dashboards permiten observar métricas, logs, eventos y estados del sistema.
    
- Los gráficos de líneas muestran la evolución de una métrica a lo largo del tiempo.
    
- Los gráficos de barras permiten comparar valores entre diferentes categorías.
    
- Los mapas de calor permiten identificar zonas o periodos con mayor actividad.
    
- El rastreo distribuido permite seguir una petición entre varios servicios.
    
- Grafana se utiliza principalmente para crear dashboards y visualizar métricas.
    
- Kibana se utiliza principalmente para buscar y visualizar logs.
    
- Las alarmas deben ser claras, reducidas y significativas.
    
- Demasiadas notificaciones pueden provocar fatiga de alertas.
    
- Los umbrales determinan cuándo debe activarse una alerta.
    
- Las herramientas de uptime comprueban si una aplicación o servicio está disponible.
    
- Pingdom, UptimeRobot y Uptime Kuma son herramientas utilizadas para monitorización de disponibilidad.
    
- Las métricas, logs y trazas deben analizarse conjuntamente para investigar incidentes.
    

---

## ❓ Dudas

- ¿Cuál es la función principal de una herramienta de visualización?
    
- ¿Qué información puede mostrarse dentro de un dashboard?
    
- ¿Cuál es la diferencia entre una métrica, un log y una traza?
    
- ¿Para qué se utiliza un gráfico de líneas?
    
- ¿Qué información puede representar un mapa de calor?
    
- ¿Qué permite identificar el rastreo distribuido?
    
- ¿Cuál es la diferencia principal entre Grafana y Kibana?
    
- ¿Qué es un umbral de alerta?
    
- ¿Por qué las alarmas deben ser reducidas y significativas?
    
- ¿Qué consecuencias puede producir la fatiga de alertas?
    
- ¿Qué significa uptime?
    
- ¿Qué elementos pueden verificar las herramientas de monitorización de disponibilidad?
    
- ¿Por qué es recomendable realizar comprobaciones desde diferentes ubicaciones?
    
- ¿Qué información debería contener una alerta correctamente configurada?
    

---

## 🔗 Conexiones (muy importante)

- **Continúa [[CDC-12 · Monitorización]]** → la visualización es la cara visible de la monitorización/observabilidad.
- **Grafana ↔ Prometheus** y **Kibana ↔ Elasticsearch** → recolección vs visualización de métricas/logs.
- **Uptime ↔ SLA / disponibilidad** → RTO/RPO y resiliencia cloud → [[CDC-08 · Discusión sobre Cloud Computing]].
- **Comprobaciones HTTP/HTTPS/ping** → conecta con la capa de aplicación y de red → [[SDR-06 · Capa de aplicación]] (SecDevOps).
- **Alarmas ↔ gestión de incidentes / RCA** → cerrar el bucle detectar → investigar → prevenir ([[CDC-12 · Monitorización]]).
- **Fatiga de alertas / severidad** → buenas prácticas operativas de la cultura DevOps ([[CDC-01 · DevOps]]).
- La visualización se relaciona con la monitorización porque permite interpretar las métricas recopiladas.
    
- Los dashboards se conectan con la observabilidad porque integran información de diferentes fuentes.
    
- Grafana se relaciona con Prometheus, ya que Prometheus recopila métricas y Grafana permite visualizarlas.
    
- Kibana se relaciona con Elasticsearch porque permite buscar y representar los logs almacenados.
    
- El rastreo distribuido se conecta con los microservicios porque permite seguir una petición entre varios componentes.
    
- OpenTelemetry se relaciona con métricas, logs y trazas porque permite recopilar información de observabilidad de forma estandarizada.
    
- Las alarmas se conectan con la gestión de incidentes porque permiten detectar y comunicar problemas.
    
- El uptime se relaciona con los acuerdos de nivel de servicio o SLA.
    
- Las alertas preventivas se conectan con la gestión de capacidad porque permiten actuar antes de que un recurso se agote.
    
- La visualización también puede relacionarse con métricas de negocio, como ventas, órdenes, transacciones y usuarios activos.
    
- Las páginas de estado permiten comunicar a los usuarios la disponibilidad de los servicios y los incidentes existentes.
    

---

## 🧾 Resumen rápido

Las herramientas de visualización permiten representar métricas, logs, eventos y trazas mediante dashboards, gráficos, tablas, mapas de calor y medidores. Su finalidad es facilitar la interpretación de los datos y apoyar la toma de decisiones técnicas y de negocio.

El rastreo distribuido permite seguir el recorrido de una petición a través de aplicaciones, microservicios, bases de datos y otros componentes. Esto ayuda a localizar errores, retrasos y cuellos de botella.

Las alarmas notifican cuando ocurre un problema o cuando una métrica alcanza un valor determinado. Deben configurarse con umbrales adecuados y clasificarse según su severidad para evitar notificaciones innecesarias.

Las herramientas de uptime verifican periódicamente si una página web, API, servidor o servicio está disponible. También pueden medir tiempos de respuesta, revisar certificados SSL y detectar errores HTTP.

Grafana, Kibana, Prometheus, Datadog, New Relic, Pingdom, UptimeRobot y Uptime Kuma son ejemplos de herramientas utilizadas para visualizar, monitorizar y generar alertas sobre aplicaciones e infraestructura.