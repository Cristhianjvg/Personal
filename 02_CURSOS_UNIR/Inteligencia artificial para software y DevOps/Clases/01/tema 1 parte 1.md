# 🎓 Introducción al Aprendizaje Automático

---

## 🧠 Notas en tiempo real

### 🔹 Origen IA

|Idea clave|Desarrollo|
|---|---|
|qué es|La Inteligencia Artificial (IA) es una rama de la informática que busca desarrollar sistemas capaces de realizar tareas que normalmente requieren inteligencia humana, como aprender, razonar, reconocer patrones y tomar decisiones.|
|aprendizaje automático|Subcampo de la IA que permite a los sistemas aprender a partir de datos y experiencia sin ser programados explícitamente para cada caso.Definición clásica (Tom Mitchell):Un programa aprende de una experiencia **E** respecto a una tarea **T** y una medida de rendimiento **P**, si su rendimiento en **T**, medido por **P**, mejora con la experiencia **E**.|
|aprendizaje supervisado|El algoritmo aprende utilizando datos de entrada junto con las respuestas correctas (etiquetas). Su objetivo es aprender una relación entre entradas y salidas para realizar predicciones futuras.|
|problemas de regresión|Se utilizan cuando la salida esperada es un valor numérico continuo.Ejemplos:- predecir precio de una vivienda- estimar ventas futuras- calcular temperaturaProceso:datos → entrenamiento → modelo → predicción|
|problemas de clasificación|Se utilizan cuando la salida pertenece a una categoría específica.Características:- asigna etiquetas a datos- predice categorías- trabaja con valores discretosTipos:- clasificación binaria (sí/no)- clasificación multiclase (varias categorías)|
|objetivo aprendizaje supervisado|General:utilizar ejemplos previamente etiquetados para predecir resultados en nuevos datos.Regresión:predice valores numéricos.Clasificación:predice categorías o etiquetas.|
|algoritmos de AS|Algoritmos comunes:- regresión lineal- regresión logística- análisis discriminante lineal (LDA)- análisis discriminante cuadrático (QDA)- support vector machines (SVM)- k-nearest neighbors (KNN)- decision trees (árboles de decisión)- random forest|
|aprendizaje no supervisado|Aprende sin etiquetas ni respuestas correctas.El objetivo es descubrir patrones, estructuras o relaciones ocultas dentro de los datos.|
|tipos de problemas no supervisados|- agrupamiento (clustering)- detección de anomalías- reducción de dimensionalidad- reglas de asociación|
|agrupamiento|Consiste en organizar datos similares dentro de grupos.Usos:- segmentación de clientes- análisis exploratorio de datos- descubrimiento de patrones ocultos- identificación de estructuras naturales en los datos|
|detección de anomalías|Busca identificar observaciones inusuales o comportamientos atípicos.Aplicaciones:- detección de fraude bancario- fallos en sistemas- intrusiones de seguridad- errores en datos|
|supervisado vs no supervisado|Supervisado:- existen etiquetas- conoce la respuesta correcta- busca predecir resultadosNo supervisado:- no existen etiquetas- descubre patrones ocultos- busca comprender la estructura de los datos|
|datasets|Conjunto de datos utilizado para entrenar y evaluar modelos. Generalmente se divide en entrenamiento, validación y prueba.|
|entrenamiento|Proceso mediante el cual el algoritmo ajusta sus parámetros utilizando ejemplos disponibles.|
|modelo|Representación matemática aprendida por el algoritmo a partir de los datos.|
|predicción|Resultado generado por un modelo cuando recibe nuevos datos de entrada.|
|evaluación|Permite medir el desempeño del modelo utilizando métricas específicas según el problema.|

---

### 🔹 Métricas comunes

|Idea clave|Desarrollo|
|---|---|
|accuracy|Porcentaje de predicciones correctas sobre el total.|
|precision|De las predicciones positivas, cuántas fueron realmente positivas.|
|recall|De todos los casos positivos reales, cuántos fueron detectados.|
|F1-score|Equilibrio entre precisión y recall.|
|RMSE|Error cuadrático medio utilizado en problemas de regresión.|
|MAE|Error absoluto medio en regresión.|

---

### 🔹 Flujo típico de Machine Learning

|Idea clave|Desarrollo|
|---|---|
|recopilación datos|Obtención de datos desde bases de datos, sensores, APIs o archivos.|
|limpieza datos|Corrección de errores, valores nulos y datos inconsistentes.|
|selección características|Elección de variables relevantes para el modelo.|
|entrenamiento|Construcción del modelo utilizando los datos disponibles.|
|evaluación|Medición del rendimiento mediante métricas.|
|despliegue|Publicación del modelo para uso real.|
|monitoreo|Seguimiento del desempeño del modelo en producción.|

---

### 🔹 Conclusiones

|Idea clave|Desarrollo|
|---|---|
|aprendizaje automático|Permite que las máquinas aprendan patrones a partir de datos sin programación explícita para cada situación.|
|aprendizaje supervisado|Utiliza ejemplos etiquetados para realizar predicciones futuras.|
|aprendizaje no supervisado|Descubre estructuras y relaciones ocultas sin conocer respuestas previas.|
|importancia|Es una de las tecnologías fundamentales de la Inteligencia Artificial moderna.|
|aplicaciones|Finanzas, medicina, marketing, industria, visión artificial, procesamiento de lenguaje natural y ciberseguridad.|

---

## ⭐ Puntos importantes

- Machine Learning es una rama de la Inteligencia Artificial.
    
- Los datos son el elemento más importante del aprendizaje automático.
    
- Existen dos enfoques principales: supervisado y no supervisado.
    
- Regresión predice números.
    
- Clasificación predice categorías.
    
- Clustering organiza datos similares.
    
- La calidad de los datos afecta directamente la calidad del modelo.
    

---

## ❓ Dudas

- ¿Cuál es la diferencia exacta entre IA y Machine Learning?
    
- ¿Cuándo utilizar regresión y cuándo clasificación?
    
- ¿Cómo elegir el algoritmo adecuado?
    
- ¿Qué cantidad de datos se necesita para entrenar un modelo?
    
- ¿Cómo evitar el sobreajuste (overfitting)?
    
- ¿Qué diferencia existe entre entrenamiento y evaluación?
    

---

## 🔗 Conexiones

- Inteligencia Artificial ↔ Machine Learning
    
- Machine Learning ↔ Ciencia de Datos
    
- Machine Learning ↔ Big Data
    
- Machine Learning ↔ Estadística
    
- Machine Learning ↔ DevOps (MLOps)
    
- Machine Learning ↔ AWS SageMaker
    
- Machine Learning ↔ Python
    

---

## 🧾 Resumen rápido

El Aprendizaje Automático (Machine Learning) es una rama de la Inteligencia Artificial que permite a los sistemas aprender a partir de datos. Los problemas más comunes son regresión y clasificación dentro del aprendizaje supervisado, y agrupamiento y detección de anomalías dentro del aprendizaje no supervisado. El objetivo principal es construir modelos capaces de identificar patrones y realizar predicciones útiles sobre nuevos datos.