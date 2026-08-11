# 🤖 Módulo 4 - Clasificación de Texto con DistilBERT + LoRA

## 📌 1. Descripción del proyecto

Este proyecto corresponde al Módulo 4 de NLP y Deep Learning y tiene como
objetivo desarrollar un modelo de clasificación automática de textos
utilizando un modelo Transformer preentrenado.

Se utiliza DistilBERT como modelo base y la técnica LoRA (Low-Rank
Adaptation) para realizar un fine-tuning eficiente sobre el dataset AG News.

El problema se plantea como una clasificación multiclase de noticias en
cuatro categorías: World, Sports, Business y Sci/Tech.

---

## 🎯 2. Objetivos

Los principales objetivos del proyecto son:

- Aplicar un modelo Transformer preentrenado para clasificación de texto.
- Utilizar DistilBERT como modelo base.
- Aplicar LoRA para realizar fine-tuning eficiente.
- Preparar y tokenizar los textos para su procesamiento mediante el modelo.
- Evaluar el desempeño mediante Accuracy, Precision, Recall y F1-score.
- Analizar la matriz de confusión.
- Identificar las clases con mayor dificultad de clasificación.
- Analizar los principales errores cometidos por el modelo.
- Documentar el proyecto para facilitar su reproducibilidad.

---

## 📰 3. Dataset

Se utiliza el dataset AG News, un conjunto de noticias clasificadas en cuatro
categorías:

1. World
2. Sports
3. Business
4. Sci/Tech

El problema corresponde a una tarea de clasificación multiclase.

El dataset no se incluye directamente en el repositorio debido a que los datos
pueden ocupar un tamaño considerable. El notebook contiene el código
necesario para cargar y preparar los datos durante la ejecución.

---

## 🧹 4. Preprocesamiento

El proyecto retoma el conocimiento adquirido en los módulos anteriores
respecto de limpieza, normalización y preparación de textos.

Para el modelo DistilBERT se conserva el texto en formato natural para
preservar la información lingüística que el modelo preentrenado utiliza para
generar representaciones contextuales.

El procesamiento utilizado por el modelo se encuentra integrado en el flujo
de preparación de los datos previo a la tokenización.

A diferencia de modelos tradicionales basados en frecuencias de palabras,
DistilBERT utiliza representaciones contextuales del lenguaje, por lo que no
se realiza una limpieza agresiva que pueda eliminar información relevante.

---

## 🔤 5. Tokenización

Los textos son procesados mediante el tokenizador correspondiente a
DistilBERT.

La tokenización transforma cada noticia en una representación numérica que
puede ser procesada por el modelo.

Entre los elementos generados se encuentran:

- input_ids
- attention_mask

Además, se establece una longitud máxima de secuencia para controlar el
costo computacional del entrenamiento.

---

## 🧠 6. Modelo DistilBERT

DistilBERT es una versión optimizada de BERT diseñada para reducir el costo
computacional manteniendo gran parte de su capacidad de representación
lingüística.

En este proyecto se utiliza DistilBERT como modelo base para realizar la
clasificación de las noticias del dataset AG News.

El modelo permite aprovechar representaciones contextuales, teniendo en
cuenta que una misma palabra puede adquirir diferentes significados según
el contexto en el que aparece.

---

## ⚡ 7. Fine-Tuning con LoRA

Para adaptar DistilBERT al problema específico de clasificación se utiliza
LoRA (Low-Rank Adaptation).

LoRA permite reducir la cantidad de parámetros que necesitan ser entrenados
durante el fine-tuning.

En lugar de actualizar todos los parámetros del modelo preentrenado, se
incorporan adaptaciones de bajo rango que permiten ajustar el modelo a la
nueva tarea.

Esta estrategia permite reducir el costo computacional y el consumo de
memoria durante el entrenamiento.

---

## 🚀 8. Entrenamiento

El entrenamiento se realiza sobre el dataset AG News utilizando DistilBERT
como modelo base y LoRA como técnica de adaptación.

El flujo general del pipeline es:

1. Carga del dataset.
2. Preparación de los textos.
3. Tokenización.
4. Preparación del dataset tokenizado.
5. Configuración de DistilBERT.
6. Configuración de LoRA.
7. Entrenamiento del modelo.
8. Generación de predicciones.
9. Evaluación mediante métricas.
10. Construcción y análisis de la matriz de confusión.

Los parámetros específicos utilizados durante el entrenamiento se encuentran
documentados en el notebook incluido en el repositorio.

---

## 📊 9. Evaluación

El desempeño del modelo se evaluó utilizando Accuracy, Precision, Recall y
F1-score.

Los resultados obtenidos fueron:

| 📊 Métrica | 🎯 Resultado |
|:----------|:------------:|
| Accuracy | **89,50%** |
| Precision | **89,60%** |
| Recall | **89,50%** |
| F1-score | **89,53%** |

### Interpretación de las métricas

**Accuracy:** representa el porcentaje total de predicciones correctas
realizadas por el modelo.

**Precision:** indica qué proporción de las predicciones realizadas para una
determinada clase fueron correctas.

**Recall:** indica qué proporción de los ejemplos pertenecientes a una clase
fueron identificados correctamente.

**F1-score:** combina Precision y Recall mediante su media armónica y permite
evaluar el equilibrio entre ambas métricas.

---

## 🔲 10. Matriz de confusión

La matriz de confusión permite analizar el comportamiento del modelo para
cada una de las cuatro categorías.

Los valores de la diagonal representan las predicciones correctas, mientras
que los valores fuera de la diagonal representan errores de clasificación.

La matriz obtenida fue:

| Real / Predicción | 🌍 World | ⚽ Sports | 💼 Business | 💻 Sci/Tech |
|:-----------------:|:--------:|:--------:|:-----------:|:-----------:|
| 🌍 **World**      | 🟩 **442** | 🟥 10 | 🟨 36 | 🟨 12 |
| ⚽ **Sports**     | 🟥 3 | 🟩 **487** | 🟥 6 | 🟥 4 |
| 💼 **Business**   | 🟥 19 | 🟥 5 | 🟩 **425** | 🟥 **51** |
| 💻 **Sci/Tech**   | 🟥 11 | 🟥 2 | 🟥 **51** | 🟩 **436** |

La matriz también se encuentra disponible como imagen en:

`results/matriz_confusion.png`

---

## 🔍 11. Análisis de errores

El análisis de la matriz de confusión permite identificar las principales
dificultades del modelo.

La categoría **Sports** presenta un desempeño particularmente alto, con
487 de 500 ejemplos correctamente clasificados.

La principal confusión se produce entre las categorías **Business** y
**Sci/Tech**.

Se observan:

- 51 noticias de Business clasificadas como Sci/Tech.
- 51 noticias de Sci/Tech clasificadas como Business.

Esto representa la principal fuente de error del modelo.

También se observa una confusión relevante entre **World** y **Business**,
con 36 ejemplos de World clasificados como Business.

Estas confusiones pueden explicarse por la similitud temática existente entre
determinadas noticias. Por ejemplo, una noticia sobre empresas, mercados,
tecnología o economía puede compartir vocabulario y características
semánticas con otra categoría.

---

## 📈 12. F1-score por clase

El análisis de las predicciones permite observar el desempeño individual
de cada categoría.

| 📰 Clase | 📈 F1-score |
|:---------|:-----------:|
| 🌍 World | **0,907** |
| ⚽ Sports | **0,970** 🏆 |
| 💼 Business | **0,835** ⚠️ |
| 💻 Sci/Tech | **0,869** |

La categoría con menor F1-score es **Business**, con un valor aproximado de
0,835.

Por el contrario, **Sports** presenta el mejor desempeño, con un F1-score
aproximado de 0,970.

La menor puntuación de Business está relacionada con las confusiones
observadas principalmente con Sci/Tech.

---

## 🏆 13. Resultados

El modelo DistilBERT ajustado mediante LoRA obtuvo un Accuracy de 89,50% y
un F1-score global de 89,53%.

Estos resultados muestran una buena capacidad para distinguir las cuatro
categorías del dataset AG News.

El comportamiento de la matriz de confusión muestra que la mayoría de las
predicciones se concentran sobre la diagonal, lo que indica una elevada
proporción de clasificaciones correctas.

La principal dificultad se encuentra en diferenciar noticias de Business y
Sci/Tech.

---

## ✅ 14. Conclusiones

El modelo DistilBERT + LoRA obtuvo un desempeño general satisfactorio,
alcanzando un Accuracy de 89,50% y un F1-score global de 89,53%.

El análisis por categoría muestra que **Sports** fue la clase con mejor
desempeño, mientras que **Business** presentó el menor F1-score.

La matriz de confusión permitió identificar que los principales errores
ocurren entre **Business y Sci/Tech**, con 51 ejemplos de Business
clasificados como Sci/Tech y 51 ejemplos de Sci/Tech clasificados como
Business.

También se identificó una confusión relevante entre World y Business.

Estos errores pueden estar relacionados con la similitud temática y
semántica de determinadas noticias. La utilización de DistilBERT permite
capturar relaciones contextuales del lenguaje que resultan útiles para este
tipo de clasificación.

La utilización de LoRA permite adaptar el modelo preentrenado reduciendo la
cantidad de parámetros que deben actualizarse durante el fine-tuning, lo
que constituye una alternativa eficiente frente a un ajuste completo del
modelo.

En conclusión, el modelo presenta un buen desempeño general, aunque Business
continúa siendo la categoría que requiere mayor atención debido a su menor
F1-score y a las confusiones que presenta principalmente con Sci/Tech.

---

## 🔁 15. Reproducibilidad

Para facilitar la reproducción del proyecto fuera de Google Colab se incluye
el archivo `requirements.txt` en la raíz del repositorio.

El archivo contiene las versiones de las principales librerías utilizadas
durante el desarrollo.

Para instalar las dependencias se puede ejecutar:

```bash
pip install -r requirements.txt
