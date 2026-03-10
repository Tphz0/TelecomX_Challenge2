## Descripción del proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los clientes de TelecomX y desarrollar un modelo de Machine Learning capaz de predecir la probabilidad de que un cliente abandone el servicio (churn).
A través del análisis exploratorio de datos, la limpieza y transformación del dataset, así como el entrenamiento de distintos modelos de clasificación, se busca identificar los principales factores asociados al churn y generar información útil para la toma de decisiones estratégicas de la empresa.
El proyecto incluye visualizaciones, análisis estadístico y modelos predictivos que permiten comprender mejor el comportamiento de los clientes y anticipar posibles cancelaciones del servicio.


## Tecnologías utilizadas

El proyecto fue desarrollado en Python utilizando las siguientes bibliotecas:
- pandas y numpy para manipulación y procesamiento de datos
- matplotlib, seaborn y plotly para visualización de datos
- scikit-learn para preparación de datos, entrenamiento y evaluación de modelos
- XGBoost para modelos de clasificación basados en boosting


## Desarrollo del proyecto:

### 1a. Carga y exploración de datos
Se carga el dataset y se realiza una revisión inicial para comprender su estructura. En esta etapa se analizan:
-Tipos de datos
-Estadísticas descriptivas
-Distribución de la variable objetivo
-Balance entre clases
Esto permite identificar posibles problemas como desbalance de datos o inconsistencias en el dataset.

### b. Análisis exploratorio de datos (EDA)
Se realizan visualizaciones para comprender mejor el comportamiento del churn dentro del dataset.
Entre los análisis realizados se encuentran:
- Distribución absoluta y porcentual de clientes que abandonan el servicio
- Identificación de variables numéricas y categóricas
- Revisión de valores nulos
- Análisis de correlación entre variables y churn
Esto ayuda a identificar qué variables tienen mayor relación con la cancelación del servicio.

### c. Limpieza y preparación de datos
Antes de entrenar los modelos se realizan varias transformaciones al dataset.
Las principales tareas incluyen:
- Eliminación de registros con valores faltantes en la variable objetivo
- Codificación de variables categóricas
-Aplicación de Label Encoding para variables binarias
- Aplicación de One-Hot Encoding para variables con múltiples categorías
- Eliminación de variables no relevantes como identificadores de cliente
- Normalización de variables numéricas mediante StandardScaler
Estas transformaciones permiten que los algoritmos de Machine Learning puedan trabajar correctamente con los datos.

### d. División del dataset
El dataset se divide en dos subconjuntos:
- Datos de entrenamiento (80%)
- Datos de prueba (20%)
Esta división permite evaluar el rendimiento de los modelos en datos que no fueron utilizados durante el entrenamiento.

### e. Entrenamiento de modelos
Se entrenaron dos modelos de clasificación para predecir el churn.

#### e.1. Random Forest
Este modelo utiliza múltiples árboles de decisión para mejorar la capacidad de generalización y reducir el sobreajuste.

#### e.2. XGBoost
Un modelo basado en boosting que combina múltiples árboles para mejorar el rendimiento predictivo.
Ambos modelos permiten identificar qué variables tienen mayor importancia en la predicción del churn.

### f. Interpretación de resultados
Además del rendimiento del modelo, también se analizó la importancia de las variables para comprender qué factores influyen más en la cancelación del servicio.
Entre los resultados más relevantes se encuentran las variables con mayor impacto en el churn, lo cual puede ayudar a la empresa a diseñar estrategias de retención de clientes.


## Visualizaciones incluidas

El proyecto genera varias visualizaciones que ayudan a interpretar los resultados, entre ellas:
- Distribución del churn en el dataset
- Análisis de correlación con la variable objetivo
- Importancia de variables en los modelos Random Forest y XGBoost
Estas visualizaciones facilitan la comprensión del comportamiento del churn dentro del dataset.


## Cómo ejecutar el proyecto

Clonar o descargar el repositorio.
Instalar las dependencias necesarias:
- python -m pip install pandas numpy matplotlib seaborn plotly scikit-learn xgboost shap
- Asegurarse de que el archivo TelecomX_Data.csv se encuentre en la misma carpeta que el script o notebook.
Ejecutar el archivo de Python o el notebook paso a paso para reproducir el análisis y entrenamiento del modelo.