## 1. Contexto: ¿Qué es su algoritmo?
<img width="423" height="407" alt="image" src="https://github.com/user-attachments/assets/6ca01dac-4af4-42f7-9f74-091eac467a36" />

k-Nearest Neighbors (k-NN) / k vecinos más cercanos
En lugar de “aprender” reglas como otros modelos, k-NN simplemente guarda todos los datos.
Cuando llega un nuevo dato, el algoritmo mira quiénes son sus vecinos más cercanos (los más parecidos) y decide la respuesta según ellos, ante una consulta 𝑥, busca los k ejemplos más cercanos según una métrica.
k-NN no crea un modelo, solo compara y elige por similitud.

#### Complejidad Temporal

Fase de entrenamiento:
KNN no tiene una fase de entrenamiento real, ya que se trata de un algoritmo perezoso (lazy learner). Solo guarda los datos.

Complejidad: 𝑶(1)

Fase de predicción:
Para clasificar un nuevo punto, se calcula la distancia a todos los puntos del conjunto de entrenamiento.

Complejidad por predicción: 𝑶(𝑛 × 𝑑)
donde:

𝑛: número de instancias en el conjunto de entrenamiento.

𝑑: dimensión de los datos (número de características).

Si se ordenan las distancias para obtener los k vecinos más cercanos:

Con ordenamiento: 𝑶(𝑛 log 𝑛)

Con estructura de prioridad: 𝑶(𝑛)

## 2. ¿Qué hago con este algoritmo y dónde se clasifica?


* Clasificación: El KNN se define como un modelo de Aprendizaje automático supervisado que puede ser de clasificación o de regresión. 
En problemas de clasificación, KNN asigna una etiqueta al nuevo punto según la mayoría de votos entre sus vecinos más cercanos. Por ejemplo, si k=3 y dos de los vecinos pertenecen a la clase "A" y uno a la clase "B", el nuevo punto será clasificado como "A". En problemas de regresión, el valor del nuevo punto se calcula como el promedio de los valores de sus vecinos más cercanos.


* Uso en general: KNN se utiliza en sistemas de recomendación, reconocimiento de patrones, imputación de datos faltantes, predicción financiera y diagnósticos médicos. Por ejemplo, en el sector salud, puede predecir el riesgo de enfermedades basándose en datos genéticos

## 3. ¿Cómo lo aplico en mi proyecto?

* Nuestro proyecto consiste en un software educativo que ayuda a los estudiantes a desarrollar un mayor interés hacia el aprendizaje basándose en el uso de realidad aumentada. La aplicación ofrece materiales, cursos y recursos personalizados, con el fin de mejorar la eficiencia en el aprendizaje.


* Para mejorar la experiencia de los estudiantes, implementamos un sistema de recomendación basado en k-Nearest Neighbors (k-NN). Este algoritmo analiza las elecciones y calificaciones de cursos hechas por estudiantes con perfiles similares, y con base en ello sugiere cursos o materiales de estudio adaptados a cada tipo de  usuario.
De esta manera, el estudiante no pierde tiempo buscando entre múltiples recursos, sino que recibe sugerencias relacionadas con sus intereses y de mayor fiabilidad debido a las calificaciones de estudiantes previos.


* ¿Por que k-NN? Es sencillo de implementar y entender. Funciona bien en problemas de recomendación cuando hay información de usuarios con gustos/elecciones previas. Se adapta al crecimiento del sistema, ya que mientras más estudiantes participen, mejores y más precisas serán las recomendaciones.

## 4. Aplicación práctica del algoritmo – POC (Proof of Concept)
[• Implementación pequeña en Python o pseudocódigo GCL.](https://colab.research.google.com/drive/1-OzWXv3vXqBkwR2L87iL41GG9Y-EWk05?usp=sharing)
