## 1. Análisis preliminar del problema

### A. Clasificación del Problema y Variable Objetivo

El presente estudio aborda un problema de **clasificación binaria supervisada** en el ámbito del diagnóstico médico asistido por inteligencia artificial. La naturaleza binaria del problema deriva de la necesidad de discernir entre dos estados clínicos mutuamente excluyentes: la presencia o ausencia de la enfermedad de Alzheimer en pacientes evaluados.

**Fundamentación de la clasificación**: La variable objetivo `Diagnosis` presenta una distribución dicotómica discreta, donde:
- Valor 0: Representa el diagnóstico negativo de Alzheimer (clase negativa)
- Valor 1: Corresponde al diagnóstico positivo de Alzheimer (clase positiva)

Esta estructura binaria responde a la necesidad clínica fundamental de establecer un criterio diagnóstico claro que permita la toma de decisiones médicas. Desde la perspectiva del aprendizaje automático, la clasificación binaria permite implementar algoritmos especializados en distinguir entre dos categorías bien definidas, optimizando métricas específicas como sensibilidad y especificidad, cruciales en aplicaciones médicas.

**Variable objetivo (target)**: `Diagnosis` constituye la variable dependiente que los modelos predictivos buscarán estimar a partir de las variables predictoras. Su elección como target se fundamenta en su relevancia clínica directa, representando el desenlace diagnóstico que determina la intervención terapéutica y el manejo posterior del paciente.

### B. Taxonomía de Variables Predictoras

El dataset presenta un conjunto multivariado de 35 características que pueden clasificarse según su naturaleza y escala de medición:

### Variables Cuantitativas Continuas
- **Parámetros demográficos**: `Age` (edad en años)
- **Indicadores antropométricos**: `BMI` (índice de masa corporal)
- **Variables de estilo de vida**: 
  - `AlcoholConsumption` (consumo semanal de alcohol)
  - `PhysicalActivity` (horas de actividad física semanal)
  - `DietQuality` (calidad de dieta en escala 0-10)
  - `SleepQuality` (calidad de sueño en escala 0-10)
- **Mediciones clínicas**:
  - `SystolicBP` y `DiastolicBP` (presión arterial sistólica y diastólica)
  - Perfil lipídico: `CholesterolTotal`, `CholesterolLDL`, `CholesterolHDL`, `CholesterolTriglycerides`
- **Escalas de evaluación cognitiva**:
  - `MMSE` (Mini-Mental State Examination, 0-30 puntos)
  - `FunctionalAssessment` (evaluación funcional, 0-10 puntos)
  - `ADL` (Activities of Daily Living, 0-10 puntos)

### Variables Cualitativas Binarias
- **Factores de riesgo convencionales**:
  - `Gender` (género)
  - `Smoking` (tabaquismo)
  - `FamilyHistoryAlzheimers` (historia familiar de Alzheimer)
  - `CardiovascularDisease` (enfermedad cardiovascular)
  - `Diabetes` (diabetes mellitus)
  - `Depression` (depresión)
  - `HeadInjury` (traumatismo craneoencefálico)
  - `Hypertension` (hipertensión arterial)
- **Manifestaciones clínicas**:
  - `MemoryComplaints` (quejas de memoria)
  - `BehavioralProblems` (problemas conductuales)
  - `Confusion` (confusión)
  - `Disorientation` (desorientación)
  - `PersonalityChanges` (cambios de personalidad)
  - `DifficultyCompletingTasks` (dificultad para completar tareas)
  - `Forgetfulness` (olvidos)

### Variables Cualitativas Ordinales
- `EducationLevel` (nivel educativo con codificación ordinal: 0-Ninguno, 1-High School, 2-Bachelor's, 3-Postgrado)

### Variables Cualitativas Nominales
- `Ethnicity` (grupo étnico: 0-Caucásico, 1-Afroamericano, 2-Asiático, 3-Otro)

### Variables Identificadoras (Excluidas del modelo)
- `PatientID` (identificador único del paciente)
- `DoctorInCharge` (médico responsable, formato texto)

Esta diversidad de tipos variables requiere estrategias de preprocesamiento diferenciadas, particularmente para las variables categóricas que necesitarán encoding apropiado antes de su incorporación a los algoritmos de machine learning.

### C. Protocolo de Generación de Datos

El dataset analizado constituye un conjunto de datos **sintético** generado computationalmente para simular las características epidemiológicas y clínicas de una población con riesgo de enfermedad de Alzheimer. Su procedencia de la plataforma Kaggle bajo la autoría de Rabie El Kharoua indica su naturaleza didáctica y de investigación metodológica.

**Metodología de generación**: Los datos fueron creados mediante algoritmos de simulación que replican las distribuciones estadísticas y correlaciones encontradas en la literatura médica especializada sobre Alzheimer. Este approach permite:

1. **Preservación de privacidad**: Al no utilizar datos de pacientes reales, se eliminan concerns éticos y de confidencialidad
2. **Control de calidad de datos**: Minimización de valores missing y outliers problemáticos
3. **Balance de clases**: Posibilidad de generar distribuciones equilibradas entre casos y controles
4. **Manipulación de variables**: Incorporación controlada de factores de riesgo con magnitudes específicas

**Limitaciones inherentes**: Si bien los datos sintéticos permiten desarrollar y validar metodologías analíticas, presentan limitaciones en cuanto a:
- Complejidad de interacciones biológicas reales
- Variabilidad natural presente en poblaciones clínicas
- Comorbilidades no modeladas adecuadamente
- Sesgos de selección que podrían estar presentes en datos reales

**Validez ecológica**: A pesar de su naturaleza sintética, el dataset mantiene coherencia clínico-epidemiológica con la literatura médica, representando adecuadamente los factores de riesgo establecidos y las manifestaciones clínicas típicas del Alzheimer, lo que permite su uso para el desarrollo de proof-of-concepts y validación de approaches analíticos.

## 2. Análisis exploratorio de datos (EDA)

### Distribuciones de las variables
El dataset contiene 2,149 pacientes con 35 características distribuidas en diferentes categorías:

**Variables demográficas y de estilo de vida:**
- Edad promedio 75 años (rango 60-90), con distribución equilibrada entre géneros (~50% cada uno).
- BMI promedio 27.66 (sobrepeso), consumo de alcohol promedio 10 unidades semanales, actividad física promedio 5 horas semanales.
- Calidad de dieta promedio 5/10, calidad de sueño promedio 7/10.

**Variables de historial médico:**
- Mayoría de pacientes caucásicos, nivel educativo más frecuente es High School (valor 1).
- Gran mayoría no presenta factores de riesgo: no fuman (valor 0), no tienen enfermedades cardiovasculares, diabetes, depresión, traumatismos craneales o hipertensión.

**Variables clínicas y de evaluación cognitiva:**
- MMSE promedio 14.76/30, evaluación funcional promedio 5.08/10, ADL promedio 5/10.
- Estos valores indican deterioro cognitivo moderado en la población estudiada.
- Variables de síntomas cognitivos (confusión, desorientación, etc.) presentan baja prevalencia.

### Estadísticos descriptivos
Los estadísticos descriptivos revelan características importantes del dataset:
- **Escalas muy diferentes**: Las variables presentan rangos muy dispares (ej. MMSE 0-30 vs colesterol total 150-300 mg/dL), lo que justifica la necesidad de estandarización para algoritmos sensibles a la escala.
- **Distribución de valores**: La mayoría de variables binarias (factores de riesgo) presentan baja prevalencia, mientras que las variables continuas muestran distribuciones relativamente normales.
- **Población objetivo**: Los valores promedio indican una población de adultos mayores (75 años promedio) con deterioro cognitivo moderado.

### Correlaciones entre variables
Las correlaciones más fuertes se concentran en variables cognitivas vs diagnóstico, confirmando que las 5 variables más importantes son todas de evaluación cognitiva y funcional:
1. FunctionalAssessment - Diagnosis: -0.36
2. ADL - Diagnosis: -0.33  
3. MemoryComplaints - Diagnosis: 0.31
4. MMSE - Diagnosis: -0.24
5. BehavioralProblems - Diagnosis: 0.22

### Relación entre variables predictoras y el target (Diagnosis)
Esta sección confirma y profundiza los hallazgos del análisis de correlaciones previo. Las variables con mayor correlación, por valor absoluto, con el diagnóstico son: FunctionalAssessment (0.36), ADL (0.33), MemoryComplaints (0.31), MMSE (0.24) y BehavioralProblems (0.22). Lo cual es consistente con el análisis de correlaciones previo, pero con valores absolutos.

**Interpretación de correlaciones:**
- **Correlaciones negativas** (FunctionalAssessment, ADL, MMSE): Menores puntajes en evaluaciones cognitivas predicen mayor probabilidad de Alzheimer, lo cual es clínicamente coherente ya que puntajes bajos indican deterioro cognitivo.
- **Correlaciones positivas** (MemoryComplaints, BehavioralProblems): La presencia de estos problemas incrementa el riesgo de diagnóstico de Alzheimer.

**Hallazgos relevantes:**
- Las 5 variables más predictivas pertenecen todas a la categoría de evaluaciones cognitivas y funcionales, confirmando que el deterioro cognitivo es el factor más determinante.
- Notablemente, el historial familiar de Alzheimer (FamilyHistoryAlzheimers) no tiene una correlación significativa con el diagnóstico de Alzheimer, lo cual resulta inesperado ya que se esperaba que fuera una variable más importante para predecir el diagnóstico. Para más detalles, ver la interpretación de la sección 2.5.

## 3. Procesamiento de datos

### Manejo de valores nulos
No se requirió imputación de datos ya que el análisis exploratorio confirmó que no existen valores NaN en el dataset (total_nan = 0). Todas las 35 columnas presentan 2149 valores no nulos.

### Codificación de variables categóricas
No se realizó codificación de variables categóricas porque todas las columnas relevantes ya están codificadas numéricamente. Según la interpretación de la sección 2.1, todas las columnas son numéricas excepto DoctorInCharge (que es de tipo object). Pero como DoctorInCharge no es relevante para el modelo (al igual que PatientID), no fue necesaria la conversión de variables categóricas a numéricas en el procesamiento de datos.

### Normalización o estandarización
Se implementó estandarización usando StandardScaler en un pipeline debido a que las variables presentan escalas muy diferentes (ej. edad 60-90 vs colesterol 150-300 mg/dL), tal como se justifica en la nota de la sección 2.2. Esto es crítico para algoritmos basados en distancias como KNN.

### Reducción de dimensionalidad
Se eliminaron 2 columnas irrelevantes: PatientID (identificador único) y DoctorInCharge (información confidencial en forma de string repetitivo "XXXConfid" para cada fila). No se aplicaron técnicas adicionales de reducción dimensional como PCA ya que el dataset tiene un número manejable de características (33 variables predictoras después de eliminar las columnas irrelevantes) y todas mostraron potencial valor predictivo (excluyendo a Diagnosis) en el análisis exploratorio.

## 4. Entrenamiento de modelos

En el archivo `alzheimer_ml_analysis.ipynb` desarrollamos un análisis extenso del desarrollo de cada uno de los modelos junto a las respuestas planteadas para esta sección de la entrega. A continuación incluimos un resumen de los resultados obtenidos.

### ¿Cuál modelo tuvo mejor desempeño?
El modelo de Random Forest fue el que mejor se desempeñó. Obtuvo un accuracy en test de 0.942, F1-score de 0.914 y AUC de 0.951, vemos que los valores de estas tres métricas son muy altos y representan un buen balance del modelo, que fue seguido en desempeño por la DNN, y finalmente KNN. 

### ¿Alguno presentó overfitting o underfitting? ¿Cómo lo detectó?
* **KNN:** Muestra overfitting. Bajo rendimiento general con declive de las métricas entre los conjuntos (train, val y test), esto indica que el modelo no logra capturar suficiente información de los datos.
* **Random Forest:** Presentó un leve overfitting. En train tiene métricas casi perfectas (accuracy = 0.983, AUC = 0.999), muy superiores a validación y test. Sin embargo, como el desempeño en test sigue siendo alto, el overfitting no es crítico.
* **DNN:** También tiene cierto overfitting, aunque más controlado que Random Forest. Por ejemplo, recall en train = 0.953 vs test = 0.855 y F1 en train = 0.883 vs test = 0.778. Se nota una disminución en estas métricas, pero el modelo generaliza de manera satisfactoria.

### ¿Cuál seleccionaría para producción y por qué?
Random Forest es el mejor candidato:
* Tiene las métricas más altas en test (Accuracy = 0.942, AUC = 0.951, F1 = 0.914).
* A pesar del overfitting, generaliza muy bien.

## 5. Prueba con muestra artificial

Esta sección evalúa el rendimiento del modelo Random Forest (seleccionado como el mejor modelo) utilizando un paciente artificial creado específicamente para analizar el comportamiento del algoritmo en casos límite. La muestra artificial fue diseñada con características que coinciden exactamente con los valores promedio del dataset en las variables más importantes.

### Características del paciente artificial
Se creó un paciente de 74 años con las siguientes características clave:
- **Variables cognitivas**: MMSE de 14.76, FunctionalAssessment de 5.08 y ADL de 5.0 (todos exactamente en los valores promedio del dataset).
- **Síntomas**: Presencia de quejas de memoria (MemoryComplaints = 1) pero sin problemas de comportamiento (BehavioralProblems = 0).
- **Perfil demográfico**: Mujer caucásica con educación universitaria (Bachelor's) y BMI de 26.8.
- **Historial médico**: Historia familiar de Alzheimer, diabetes e hipertensión, pero sin otras condiciones médicas.

### Resultados de la predicción
El modelo Random Forest clasificó al paciente como **"No Alzheimer"** con las siguientes probabilidades:
- Probabilidad de No Alzheimer: 59.4%
- Probabilidad de Alzheimer: 40.6%

### Análisis e interpretación
El resultado demuestra la capacidad del modelo para manejar casos límite de manera coherente. La clasificación como "No Alzheimer" con confianza moderada (59.4%) es apropiada considerando que:

1. **Valores promedio en evaluaciones cognitivas**: Al tener exactamente los valores promedio del dataset en MMSE, FunctionalAssessment y ADL, el paciente se sitúa en una zona de riesgo pequeña pero considerable (~10% de por sí).

2. **Factor determinante - quejas de memoria**: La presencia de quejas de memoria actúa como el elemento diferenciador clave que inclina la balanza hacia el riesgo, manteniendo al paciente en una zona de incertidumbre diagnóstica.

3. **Comportamiento conservador del modelo**: El algoritmo adopta una postura prudente al no emitir un diagnóstico definitivo en casos límite, lo cual es clínicamente apropiado.

### Validación de sensibilidad del modelo
Para validar la sensibilidad del modelo, se realizó una prueba adicional modificando únicamente la variable MemoryComplaints de 1 a 0. Los resultados mostraron:
- Probabilidad de Alzheimer se redujo drásticamente de 40.6% a 9.8% (reducción del ~30%)
- Probabilidad de No Alzheimer aumentó de 59.4% a 90.2%

Esta variación confirma que el modelo responde de manera lógica y coherente a los cambios en las variables más importantes, demostrando su capacidad para captar las sutilezas clínicas del diagnóstico de Alzheimer y su alta sensibilidad a las características que efectivamente distinguen entre pacientes con y sin la enfermedad.

Esta variación confirma que el modelo responde de manera lógica y coherente a los cambios en las variables más importantes, demostrando su capacidad para captar las sutilezas clínicas del diagnóstico de Alzheimer. La forma en que estas variables afectan el diagnóstico depende del tipo de correlación que tengan con la variable objetivo. Tal como se identificó en el EDA, las variables con correlación negativa (MMSE, FunctionalAssessment, ADL) reducen el riesgo cuando sus valores aumentan, mientras que las variables con correlación positiva (MemoryComplaints, BehavioralProblems) incrementan el riesgo cuando están presentes. Esto demuestra la alta sensibilidad del modelo a las características que efectivamente distinguen entre pacientes con y sin la enfermedad.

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
Al final, se calcula el promedio de los errores de las _n_ iteraciones; ese será el estimador del error de generalización del modelo.

### Beneficios:

* **Aprovecha al máximo los datos:** en cada entrenamiento se usan casi todas las observaciones, lo cual es muy valioso cuando el dataset es pequeño.
* **Menos sesgo en la estimación del error:** al entrenar con n-1muestras, el modelo se ajusta casi con todo el dataset.
* **Resultado determinista:** no depende de particiones aleatorias (como en k-fold con k más pequeño), por lo que el resultado es único.

## Preguntas:

### ¿Son aplicables estas estrategias al dataset en cuestión?

Sí, estas estrategias son aplicables al dataset de Alzheimer.
* Como se trata de un dataset médico, los datos suelen ser limitados por la complejidad de la recolección de muestras. En estos casos, aprovechar al máximo cada muestra es muy conveniente.
* LOOCV entrenaría el modelo tantas veces como pacientes haya en el dataset. Cada paciente sería dejado afuera una vez para ver cómo el modelo generaliza con respecto a él.
* K-fold también es aplicable y sería más eficiente computacionalmente que LOOCV.

### ¿Qué beneficios tendrían frente al esquema de validación tradicional (train/val/test)?

Con el esquema tradicional se pierden muchas muestras a la hora de entrenar el modelo. Además, los resultados dependen de cómo se hizo la partición (puede que un set de datos tenga más pacientes positivos o más datos ruidosos). Al implementar estrategias de validación cruzada como LOOCV o K-Fold cada muestra es usada en entrenamiento casi siempre, y también es usada alguna vez para validación. Por otro lado, al promediar resultados de múltiples particiones se reduce el riesgo de que las métricas de validación estén sesgadas por una mala partición.  

En conclusión, se pueden aplicar para aprovechar de mejor manera los datos de los pacientes. Lo más práctico sería usar K-Fold en lugar de train/val/test, y considerar LOOCV si el dataset es muy pequeño y el tiempo de cómputo no es una limitación.





