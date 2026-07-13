# 🎓 Fundamentos de Redes Neuronales y Arquitectura

---

## 🧠 Notas en tiempo real

### 🔹 Neuronas

|Idea clave|Desarrollo|
|---|---|
|neurona artificial|![[Neurona Artificial.png]]Es la unidad básica de una red neuronal artificial. Recibe entradas, las multiplica por pesos, suma un sesgo (_bias_) y aplica una función de activación para producir una salida.|
|inspiración biológica|Está inspirada en las neuronas del cerebro humano, aunque es una simplificación matemática de su funcionamiento.|
|componentes|Entradas (**x**), pesos (**w**), sesgo (**bias**), función de activación y salida (**y**).|
|perceptrón|Es la forma más simple de red neuronal.Características:- una única neurona- una única capa de procesamiento- aprendizaje supervisado- clasificación linealSu objetivo es encontrar los pesos que mejor relacionan entradas y salidas.|
|pesos iniciales|El entrenamiento comienza con pesos aleatorios, normalmente entre -1 y 1 o valores pequeños cercanos a cero.|
|función de pérdida|La diferencia entre la salida esperada y la salida obtenida se mide mediante una **Loss Function (Función de pérdida)** o error.|
|regla de aprendizaje|Permite ajustar los pesos para reducir progresivamente el error cometido por la red.|
|tasa de aprendizaje (Learning Rate)|Parámetro que controla cuánto se modifican los pesos en cada actualización.LR ∈ (0,1)Valores altos aceleran el aprendizaje pero pueden provocar inestabilidad.Valores bajos generan aprendizaje más lento pero más estable.|

---

### 🔹 Entrenamiento del perceptrón

|Idea clave|Desarrollo|
|---|---|
|paso 1|Inicializar pesos con valores aleatorios.|
|paso 2|Calcular la salida de la neurona utilizando las entradas y la función de activación.|
|paso 3|Comparar la salida obtenida con la salida esperada.|
|paso 4|Calcular el error.|
|paso 5|Actualizar pesos mediante la regla de aprendizaje del perceptrón.|
|paso 6|Repetir el proceso hasta alcanzar un error aceptable o un número máximo de iteraciones.|
|objetivo|Minimizar progresivamente el error para mejorar la capacidad predictiva del modelo.|

---

### 🔹 Ejemplo de entrenamiento

|Idea clave|Desarrollo|
|---|---|
|problema|Entrenar un perceptrón para resolver una operación lógica o una suma binaria simple.|
|pesos iniciales|w1 = 0.3w2 = -0.1|
|función de activación|Función signo (Sign Function).|
|tasa de aprendizaje|LR = 0.1|
|entrenamiento|En cada iteración los pesos se ajustan utilizando el error obtenido.|
|objetivo final|Conseguir que la salida generada coincida con la salida esperada para todos los ejemplos de entrenamiento.|

---

### 🔹 Iteraciones del entrenamiento

|Idea clave|Desarrollo|
|---|---|
|iteración 1 y 2|![[Iteración 1 y 2 Entrenamiento perceptron.png]]|
|iteración 3, 4 y 5|![[Iteración 3, 4 y 5 entrenamiento perceptron.png]]|
|iteración 6|![[Iteración 6 entrenamiento perceptron.png]]|
|convergencia|Si el error disminuye progresivamente, el modelo converge hacia una solución adecuada.|
|no convergencia|Puede ocurrir cuando los datos no son linealmente separables o cuando los hiperparámetros son inadecuados.|

---

### 🔹 Conceptos importantes del entrenamiento

|Idea clave|Desarrollo|
|---|---|
|época (Epoch)|Una época corresponde a una pasada completa por todos los datos de entrenamiento.|
|batch size|Número de ejemplos procesados antes de actualizar los pesos.|
|mini-batch|Estrategia intermedia entre procesar todo el conjunto y procesar una sola muestra.|
|error promedio|El error suele calcularse promediando los errores de todas las muestras del batch.|
|conjunto de entrenamiento|Datos utilizados para aprender los patrones del problema.|
|conjunto de validación|Datos utilizados para ajustar hiperparámetros y detectar sobreentrenamiento.|
|conjunto de prueba|Datos nunca vistos por el modelo y utilizados para medir el rendimiento final.|
|generalización|Capacidad del modelo para funcionar correctamente con datos nuevos.|

---

### 🔹 Problemas habituales

|Idea clave|Desarrollo|
|---|---|
|no convergencia|El modelo no logra encontrar una solución estable durante el entrenamiento.|
|overfitting|También llamado sobreentrenamiento o memorización.El modelo aprende demasiado los datos de entrenamiento y pierde capacidad de generalización.|
|underfitting|El modelo es demasiado simple y no logra aprender correctamente los patrones presentes en los datos.|
|learning rate alto|Puede provocar oscilaciones e impedir la convergencia.|
|learning rate bajo|Puede hacer que el entrenamiento sea excesivamente lento.|
|datos insuficientes|Una cantidad pequeña de datos puede afectar negativamente el rendimiento del modelo.|

---

### 🔹 Evolución hacia redes neuronales profundas

|Idea clave|Desarrollo|
|---|---|
|limitación del perceptrón|Solo puede resolver problemas linealmente separables.|
|multilayer perceptron (MLP)|Añade capas ocultas para aprender relaciones más complejas.|
|capa de entrada|Recibe los datos originales.|
|capas ocultas|Extraen patrones y características internas.|
|capa de salida|Produce la predicción final.|
|deep learning|Utiliza múltiples capas ocultas para aprender representaciones complejas de los datos.|
|aplicaciones|Visión artificial, procesamiento de lenguaje natural, reconocimiento de voz y sistemas generativos.|

---

### 🔹 Conclusiones

|Idea clave|Desarrollo|
|---|---|
|neurona artificial|Constituye el bloque básico de todas las redes neuronales modernas.|
|perceptrón|Es el modelo más simple de aprendizaje supervisado basado en neuronas artificiales.|
|entrenamiento|Consiste en ajustar pesos para minimizar el error.|
|aprendizaje|La red mejora progresivamente mediante iteraciones sucesivas.|
|deep learning|Surge al combinar múltiples neuronas y capas para resolver problemas complejos.|
|importancia|Las redes neuronales son uno de los pilares fundamentales de la Inteligencia Artificial moderna.|

---

## ⭐ Puntos importantes

- La neurona artificial es la unidad básica de una red neuronal.
    
- El perceptrón es la red neuronal más simple.
    
- Los pesos determinan la influencia de cada entrada.
    
- La función de pérdida mide el error del modelo.
    
- La tasa de aprendizaje controla la velocidad del aprendizaje.
    
- Una época representa una pasada completa por los datos.
    
- El overfitting es uno de los problemas más comunes.
    
- Deep Learning utiliza múltiples capas neuronales.
    

---

## ❓ Dudas

- ¿Por qué el perceptrón no puede resolver XOR?
    
- ¿Qué función cumple el bias?
    
- ¿Cómo se selecciona la tasa de aprendizaje adecuada?
    
- ¿Qué diferencia existe entre epoch y batch?
    
- ¿Cómo detectar overfitting?
    
- ¿Qué diferencia existe entre una red neuronal y un perceptrón?
    
- ¿Por qué Deep Learning requiere grandes cantidades de datos?
    

---

## 🔗 Conexiones

- Redes Neuronales ↔ Machine Learning
    
- Perceptrón ↔ Clasificación
    
- Función de pérdida ↔ Optimización
    
- Learning Rate ↔ Entrenamiento
    
- Deep Learning ↔ Inteligencia Artificial
    
- Redes Neuronales ↔ Visión Artificial
    
- Redes Neuronales ↔ Procesamiento de Lenguaje Natural (NLP)
    

---

## 🧾 Resumen rápido

Las redes neuronales artificiales están formadas por neuronas matemáticas inspiradas en el cerebro humano. El perceptrón representa el modelo más simple y aprende ajustando pesos mediante una regla de aprendizaje supervisado. Durante el entrenamiento se minimiza el error mediante múltiples iteraciones, épocas y actualizaciones de pesos. La incorporación de capas ocultas dio origen al Deep Learning, capaz de resolver problemas complejos en visión artificial, lenguaje natural y sistemas inteligentes.