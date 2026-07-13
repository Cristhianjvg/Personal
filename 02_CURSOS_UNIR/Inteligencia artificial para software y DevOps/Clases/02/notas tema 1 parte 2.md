# 🎓 Introducción al Aprendizaje Automático

---

## 🧠 Notas en tiempo real

### 🔹 Medidas de aprendizaje

|Idea clave|Desarrollo|
|---|---|
|evaluación de modelos|La evaluación permite determinar qué tan bien aprende un modelo a partir de los datos.Características:- los modelos se basan en relaciones matemáticas- el aprendizaje consiste en ajustar parámetros para mejorar resultados- el entrenamiento busca optimizar una métrica específica- las métricas permiten comparar distintos modelos de forma objetiva|
|objetivo de las métricas|Cuantificar el rendimiento de un modelo y determinar si es útil para resolver un problema real.|
|métricas para clasificación|Se utilizan cuando el objetivo es predecir categorías o etiquetas. La mayoría derivan de la **matriz de confusión**.|
|matriz de confusión|Tabla que compara valores reales frente a valores predichos.Componentes:- Verdaderos Positivos (VP)- Verdaderos Negativos (VN)- Falsos Positivos (FP)- Falsos Negativos (FN)|
|exactitud (Accuracy)|Mide el porcentaje total de predicciones correctas.Fórmula:`(VP + VN) / (VP + VN + FP + FN)`|
|precisión (Precision)|De todos los casos predichos como positivos, cuántos fueron realmente positivos.Fórmula:`VP / (VP + FP)`|
|recuperación o sensibilidad (Recall)|De todos los positivos reales, cuántos fueron detectados correctamente.Fórmula:`VP / (VP + FN)`|
|F1-Score|Media armónica entre precisión y sensibilidad.Muy útil cuando existen clases desbalanceadas.Fórmula:`2 × (Precision × Recall) / (Precision + Recall)`|
|especificidad|Mide la capacidad del modelo para identificar correctamente los casos negativos.Fórmula:`VN / (VN + FP)`|
|ejemplos|**Setas venenosas:** minimizar falsos negativos.**Reconocimiento de perros:** maximizar exactitud general.**Fraude bancario:** priorizar sensibilidad para detectar fraudes.**Diagnóstico médico:** equilibrar precisión y sensibilidad.|
|umbral de decisión|Muchos clasificadores devuelven probabilidades entre 0 y 1.Por defecto suele utilizarse 0.5:- Probabilidad > 0.5 → positivo- Probabilidad < 0.5 → negativo|
|importancia del umbral|Dependiendo del problema, el umbral puede ajustarse para reducir falsos positivos o falsos negativos.|

---

### 🔹 Curva ROC y AUC

|Idea clave|Desarrollo|
|---|---|
|curva ROC|Permite analizar el comportamiento del modelo utilizando distintos umbrales de decisión en lugar de usar únicamente 0.5.|
|eje Y|Tasa de Verdaderos Positivos (TPR o Recall).|
|eje X|Tasa de Falsos Positivos (FPR).|
|interpretación|Cuanto más cerca esté la curva de la esquina superior izquierda, mejor será el modelo.|
|AUC|Área bajo la curva ROC (_Area Under Curve_). Resume el rendimiento global del clasificador.|
|valor ideal|AUC = 1 → clasificador perfecto.|
|valor aleatorio|AUC ≈ 0.5 → rendimiento similar al azar.|
|utilidad|Ayuda a seleccionar el umbral óptimo para cada problema.|

---

### 🔹 Métricas para regresión

|Idea clave|Desarrollo|
|---|---|
|objetivo|Medir qué tan lejos están los valores predichos respecto a los valores reales.|
|MSE|Error Cuadrático Medio (_Mean Squared Error_). Penaliza fuertemente errores grandes.|
|RMSE|Raíz del Error Cuadrático Medio (_Root Mean Squared Error_). Tiene las mismas unidades que la variable predicha.|
|MAE|Error Absoluto Medio (_Mean Absolute Error_). Calcula el promedio de los errores absolutos.|
|MAPE|Error Porcentual Absoluto Medio. Expresa el error como porcentaje.|
|MPE|Error Porcentual Medio. Permite detectar sesgos sistemáticos en las predicciones.|
|RMSLE|Raíz del Logaritmo Cuadrático Medio. Útil cuando importan más las diferencias relativas que las absolutas.|
|ejemplo|Predicción del precio de viviendas, ventas, consumo eléctrico o temperatura.|

---

### 🔹 Métricas para agrupamiento

|Idea clave|Desarrollo|
|---|---|
|objetivo|Evaluar la calidad de los grupos creados por algoritmos de clustering.|
|índice de silueta|Mide qué tan bien se encuentra un elemento dentro de su grupo respecto a otros grupos.Valores cercanos a 1 indican agrupamiento de calidad.|
|índice Davies-Bouldin|Evalúa similitud entre grupos.Valores bajos indican mejores agrupamientos.|
|índice Dunn|Relaciona separación entre grupos y compactación interna.Valores altos son mejores.|
|índice Calinski-Harabasz|También llamado índice de razón de varianza.Valores altos indican grupos bien definidos.|
|ejemplo|Segmentación de clientes, agrupación de documentos o análisis exploratorio de datos.|

---

### 🔹 Métricas resumen

|Tipo de problema|Métricas principales|
|---|---|
|clasificación|Matriz de confusión, Accuracy, Precision, Recall, F1-Score, Specificity, ROC y AUC|
|regresión|MSE, RMSE, MAE, MAPE, MPE, RMSLE|
|agrupamiento|Silhouette Score, Davies-Bouldin, Dunn, Calinski-Harabasz|
|selección de modelos|Comparación de métricas para elegir el modelo más adecuado para el problema|

---

### 🔹 Conclusiones

|Idea clave|Desarrollo|
|---|---|
|evaluación|Un modelo no puede considerarse útil sin una evaluación adecuada.|
|clasificación|La matriz de confusión es la base de la mayoría de métricas de clasificación.|
|regresión|El error mide la distancia entre valores reales y predichos.|
|agrupamiento|Se busca obtener grupos compactos y bien separados.|
|importancia|La elección de la métrica depende del problema y de las consecuencias de los errores.|
|criterio real|No siempre la métrica más alta es la mejor; depende del contexto del negocio o aplicación.|

---

## ⭐ Puntos importantes

- Toda IA debe evaluarse mediante métricas objetivas.
    
- La métrica correcta depende del tipo de problema.
    
- Accuracy no siempre es suficiente.
    
- F1-Score es útil para clases desbalanceadas.
    
- ROC y AUC ayudan a elegir umbrales adecuados.
    
- En regresión se mide el error entre realidad y predicción.
    
- En clustering se mide la calidad de los grupos generados.
    

---

## ❓ Dudas

- ¿Cómo medir la inteligencia artificial?
    
- ¿Cómo medir el aprendizaje automático?
    
- ¿Cuándo usar Accuracy y cuándo F1-Score?
    
- ¿Por qué una Accuracy alta puede ser engañosa?
    
- ¿Cómo elegir el umbral de decisión adecuado?
    
- ¿Qué métrica es más importante en un problema médico?
    
- ¿Qué diferencia existe entre MAE y RMSE?
    

---

## 🔗 Conexiones

- Machine Learning ↔ Evaluación de modelos
    
- Clasificación ↔ Matriz de confusión
    
- Clasificación ↔ ROC y AUC
    
- Regresión ↔ Errores de predicción
    
- Clustering ↔ Descubrimiento de patrones
    
- Inteligencia Artificial ↔ Métricas de rendimiento
    
- Ciencia de Datos ↔ Evaluación estadística
    

---

## 🧾 Resumen rápido

La calidad de un modelo de aprendizaje automático se mide mediante métricas específicas según el tipo de problema. En clasificación destacan Accuracy, Precision, Recall, F1-Score y AUC; en regresión se utilizan MSE, RMSE y MAE; y en agrupamiento índices como Silhouette y Davies-Bouldin. La selección adecuada de métricas es fundamental para determinar si un modelo realmente resuelve el problema para el que fue diseñado.