## 1. Análisis preliminar del problema

## 2. Análisis exploratorio de datos (EDA)

## 3. Procesamiento de datos

## 4. Entrenamiento de modelos

## 5. Prueba con muestra artificial

## 6. Analisis de K-Fold and Leave-One-Out Cross Validations

## K-Fold Cross Validation

K-fold cross-validation es una técnica de machine learning que separa un conjunto de datos en _K_ subconjuntos(folds) del mismo tamaño con el objetivo de evaluar el comportamiento del modelo de manera mas robusta, esto se logra al entrenarlo con _k-1_ folds y evaluándolo en el fold sobrante, repitiendo este proceso _k_ veces. 

Este método de remuestreo brinda un estimado mas confiable y menos sesgado del comportamiento del modelo al asegurar que cada dato es usado tanto para entrenamiento como testeo en algún punto, siendo el puntaje final el promedio de las k iteraciones.

### ¿Como funciona?

1.  Elegir un valor para k: 
Este determina el número de subconjutnos (folds) en los que se dividirá el conjunto inicial de datos. 
2.  Separar los datos:
El conjunto de datos se particiona aleatoriamente en _k_subconjuntos o pliegues de igual tamaño.
3.  Iterar _k_ veces: 
En cada iteración:
  * Entrenar el modelo: Se utilizan _k-1_ folds para entrenar el modelo. 
  * Validar el modelo: El fold restante, sin usar, sirve como conjunto de validación o prueba. 
4.  Registrar el rendimiento: El rendimiento del modelo (por ejemplo, la precisión) se registra para esta iteración específica.

Después de _k _iteraciones, se promedian todos los puntajes de rendimiento para producir una única estimación de rendimiento más confiable para el modo.

### Beneficios:

* **Reducción del sesgo:** Al entrenar y probar en diferentes subconjuntos, se reduce el sesgo asociado con una única división entre entrenamiento y prueba.
* **Estimación de rendimiento más fiable:** Proporciona una estimación más robusta y consistente del rendimiento del modelo con datos nuevos e inéditos.
* **Uso eficiente de los datos:** Cada punto de datos tiene la oportunidad de estar tanto en el conjunto de entrenamiento como en el de validación.
* **Útil para conjuntos de datos pequeños:** Resulta especialmente útil cuando el conjunto de datos disponible es pequeño y no puede dividirse en conjuntos de entrenamiento y prueba grandes e independientes.

### Consideraciones:

* **Elección de _k_:** Un valor de _k_ bajo puede generar una estimación de rendimiento sesgada, mientras que un valor de _k_ muy alto puede aumentar el coste computacional y la variabilidad. Los valores comunes de _k_ son 5 o 10.
* **K-Fold estratificado:** Para conjuntos de datos desequilibrados, se utiliza una variante denominada K-Fold estratificado, que garantiza que cada pliegue tenga aproximadamente el mismo porcentaje de muestras para cada clase que el conjunto de datos original.


## Leave One Out Cross Validation (LOOCV)

Es un caso particular de K-Fold Cross Validation donde el número de pliegues k es igual al número total de observaciones en el dataset. Esto hace que se entrene el modelo tantas veces como número de muestras existan.

### ¿Cómo funciona?

Se toma un dataset con _n_ instancias.
Para cada observación _i_ en el dataset:
* Se entrena el modelo con las _n-1_ observaciones restantes.
* Se evalúa el modelo con la observación _i_ (que quedó afuera).
* Se guarda el error o métrica correspondiente.
Al final, se calcula el promedio de los errores de las _n_ iteraciones, ese será el estimador del error de generalización del modelo.

### Beneficios:

* **Aprovecha al máximo los datos:** en cada entrenamiento se usan casi todas las observaciones, lo cual es muy valioso cuando el dataset es pequeño.
* **Menos sesgo en la estimación del error:** al entrenar con n-1muestras, el modelo se ajusta casi con todo el dataset.
* **Resultado determinista:** no depende de particiones aleatorias (como en k-fold con k más pequeño), por lo que el resultado es único.

## Preguntas:

### ¿Son aplicables estas estrategias al dataset elegido?

Si, estas estrategias son aplicables al dataset de Alzheimer.
* Como se trata de un dataset médico, los datos suelen ser limitados por la complejidad de recolección de muestras. En estos casos, aprovechar al máximo cada muestra es muy conveniente.
* LOOCV entrenaría el modelo tantas veces como pacientes hayan en el dataset. Cada paciente sería dejado afuera una vez para ver cómo el modelo generaliza con respecto a él.
* K-fold también es aplicable y sería más eficiente computacionalmente que LOOCV.

### ¿Qué beneficios tendrían frente al esquema de validación tradicional (train/val/test)?

Con el esquema tradicional se pierden muchas muestras a la hora de entrenar el modelo. Además, los resultados dependen de cómo se hizo la partición (puede que un set de datos tenga más pacientes positivos o más datos ruidosos). Al implementar estrategias de validación cruzada como LOOCV o K-Fold cada muestra es usada en entrenamiento casi siempre, y también es usada alguna vez para validación. Por otro lado al promediar resultados de múltiples particiones se reduce el riesgo de que las métricas de validación estén sesgadas por una mala partición.  

En conclusión se pueden aplicar para aprovechar de mejor manera los datos de los pacientes. Lo más práctico sería usar K-Fold en lugar de train/val/test, y considerar LOOCV si el dataset es muy pequeño y el tiempo de cómputo no es una limitación.





