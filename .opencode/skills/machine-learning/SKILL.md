---

name: machine-learning

description: Metodología profesional de machine learning. Utilizar al preparar datos, seleccionar algoritmos, entrenar, optimizar, evaluar o desplegar modelos de inteligencia artificial.

---



# Machine Learning



## Objetivo



Establecer una metodología profesional y reproducible para desarrollar sistemas de machine learning.



Esta Skill debe aplicarse cuando se diseñen, entrenen, evalúen, optimicen o integren modelos de aprendizaje automático.



El objetivo es construir modelos fiables, reproducibles, eficientes y adecuados para resolver problemas reales.



## 1. Análisis del problema



Antes de desarrollar un modelo:



1\. Comprende el problema que se quiere resolver.

2\. Identifica el objetivo de predicción.

3\. Determina el tipo de problema:

&#x20;  - Clasificación binaria.

&#x20;  - Clasificación multiclase.

&#x20;  - Regresión.

&#x20;  - Clustering.

&#x20;  - Detección de anomalías.

&#x20;  - Series temporales.

&#x20;  - Sistemas de recomendación.

4\. Identifica las restricciones técnicas y de negocio.

5\. Comprueba qué datos están disponibles.

6\. Define cómo se medirá el éxito del modelo.



No selecciones algoritmos antes de comprender el problema.



## 2. Análisis y preparación de datos



Antes del entrenamiento:



- Inspecciona la estructura del dataset.

- Comprueba dimensiones, columnas y tipos de datos.

- Identifica valores nulos.

- Detecta duplicados.

- Analiza distribuciones y valores extremos.

- Comprueba posibles errores o inconsistencias.

- Identifica variables relevantes.

- Comprueba posibles desequilibrios entre clases.

- Investiga posibles fugas de información.



Utiliza pandas y NumPy para el análisis y procesamiento cuando corresponda.



Utiliza Pandera para validar los esquemas de datos cuando esté integrado en el proyecto.



No modifiques los datos originales sin una justificación clara.



## 3. Selección de algoritmos



Selecciona algoritmos según el problema, los datos, los recursos disponibles y los requisitos de rendimiento.



Considera, cuando corresponda:



### Clasificación



- Logistic Regression.

- Decision Tree.

- Random Forest.

- Extra Trees.

- Support Vector Machine.

- K-Nearest Neighbors.

- Naive Bayes.

- Gradient Boosting.

- HistGradientBoosting.

- XGBoost, LightGBM o CatBoost si se aprueba su incorporación.



### Regresión



- Linear Regression.

- Ridge y Lasso.

- Decision Tree Regressor.

- Random Forest Regressor.

- Gradient Boosting Regressor.

- HistGradientBoosting Regressor.



### Clustering



- K-Means.

- DBSCAN.

- Agglomerative Clustering.

- Gaussian Mixture Models.



### Deep Learning



Cuando el problema lo justifique, evalúa frameworks como PyTorch.



No incorpores deep learning cuando un modelo más sencillo pueda resolver el problema de forma adecuada.



No selecciones un algoritmo únicamente por su popularidad.



## 4. Modelo baseline



Establece siempre un modelo de referencia antes de realizar optimizaciones importantes.



El baseline debe:



- Ser sencillo.

- Ser reproducible.

- Permitir comparar mejoras posteriores.

- Utilizar una evaluación adecuada.

- Servir para detectar si la complejidad adicional aporta valor.



No optimices un modelo sin disponer de una referencia inicial.



## 5. División de datos



Separa correctamente los datos para evitar fugas de información.



Utiliza, cuando corresponda:



- Entrenamiento.

- Validación.

- Test.



En problemas supervisados:



- Ajusta el modelo utilizando únicamente los datos de entrenamiento.

- Utiliza validación para comparar modelos y ajustar hiperparámetros.

- Reserva test para la evaluación final.

- Utiliza estratificación en clasificación cuando resulte apropiado.

- Considera validación cruzada cuando aporte valor.



En series temporales, respeta el orden cronológico.



Nunca utilices información del conjunto de test para optimizar el modelo.



## 6. Preprocesamiento y pipelines



Utiliza pipelines de scikit-learn cuando sea apropiado.



Prioriza:



- StandardScaler.

- MinMaxScaler.

- OneHotEncoder.

- OrdinalEncoder.

- SimpleImputer.

- ColumnTransformer.

- Pipeline.



Las transformaciones deben ajustarse únicamente con los datos de entrenamiento.



Evita duplicar lógica de preprocesamiento entre entrenamiento e inferencia.



El preprocesamiento utilizado en producción debe ser compatible con el utilizado durante el entrenamiento.



## 7. Entrenamiento



Durante el entrenamiento:



- Utiliza semillas cuando corresponda.

- Registra la configuración del experimento.

- Comprueba que el entrenamiento finaliza correctamente.

- Controla el consumo de recursos.

- Identifica overfitting y underfitting.

- Comprueba la estabilidad del modelo.

- Conserva una referencia del modelo baseline.

- Documenta las decisiones importantes.



No afirmes haber entrenado un modelo si no has ejecutado realmente el entrenamiento.



## 8. Optimización de hiperparámetros



Optimiza los modelos cuando exista una justificación basada en resultados.



Prioriza herramientas como:



- GridSearchCV.

- RandomizedSearchCV.

- Optuna, si se aprueba su incorporación.



Buenas prácticas:



- Define espacios de búsqueda razonables.

- Selecciona una métrica adecuada.

- Utiliza validación cruzada cuando corresponda.

- Evita ajustar hiperparámetros sobre test.

- Compara el modelo optimizado con el baseline.

- Controla el coste computacional.



No realices búsquedas de hiperparámetros excesivamente grandes sin justificar su utilidad.



## 9. Evaluación de modelos



Selecciona métricas adecuadas al problema.



### Clasificación



Considera:



- Accuracy.

- Precision.

- Recall.

- F1-score.

- Confusion Matrix.

- ROC-AUC.

- PR-AUC.

- Log Loss.



En clasificación multiclase, analiza también las métricas por clase y los promedios macro, micro y weighted cuando sean relevantes.



### Regresión



Considera:



- MAE.

- MSE.

- RMSE.

- R².

- MAPE, cuando sea apropiado.



### Clustering



Considera:



- Silhouette Score.

- Davies-Bouldin Index.

- Calinski-Harabasz Index.



No utilices una única métrica para justificar que un modelo es el mejor.



Analiza los errores y las limitaciones de los resultados.



## 10. Interpretabilidad



Cuando sea relevante:



- Analiza la importancia de las variables.

- Estudia las características que influyen en las predicciones.

- Examina errores representativos.

- Utiliza herramientas de interpretabilidad cuando estén justificadas.

- Identifica posibles sesgos en los datos y resultados.



No presentes correlaciones como relaciones causales.



## 11. Experiment tracking con MLflow



Utiliza MLflow para registrar los experimentos cuando esté integrado en el proyecto.



Registra, cuando corresponda:



- Nombre del experimento.

- Parámetros.

- Métricas.

- Versiones de dependencias.

- Configuración del entrenamiento.

- Artefactos.

- Modelo entrenado.

- Información del dataset.

- Semillas y condiciones de ejecución.



Utiliza MLflow Model Registry como fuente de verdad de los modelos registrados, según la arquitectura aprobada.



No sobrescribas modelos registrados ni promociones versiones a producción sin autorización.



## 12. Reproducibilidad



Los experimentos deben poder repetirse de forma razonable.



Para conseguirlo:



- Registra las semillas.

- Conserva los parámetros.

- Identifica las versiones de las dependencias.

- Registra la procedencia de los datos.

- Conserva la configuración del experimento.

- Documenta las transformaciones aplicadas.

- Registra las métricas obtenidas.



No prometas reproducibilidad exacta cuando existan operaciones no deterministas o diferencias de hardware.



## 13. Inferencia y despliegue



Al preparar modelos para su utilización:



- Separa entrenamiento e inferencia.

- Reutiliza el mismo preprocesamiento.

- Valida las entradas.

- Comprueba el formato de las predicciones.

- Gestiona errores de carga del modelo.

- Identifica la versión del modelo.

- Comprueba la compatibilidad de dependencias.

- Evita cargar el modelo repetidamente de forma innecesaria.



Utiliza FastAPI cuando sea necesario exponer predicciones mediante una API.



No despliegues modelos en producción sin autorización.



## 14. Tecnologías prioritarias



Prioriza el stack aprobado:



- Python.

- pandas.

- NumPy.

- scikit-learn.

- MLflow.

- Pandera.

- pytest.

- uv.



No incorpores nuevas dependencias sin justificar su necesidad y solicitar aprobación al Project Manager.



## 15. Restricciones



- No utilices datos de test para ajustar modelos.

- No ocultes resultados negativos.

- No inventes métricas.

- No afirmes que un modelo es mejor sin comparaciones válidas.

- No introduzcas modelos complejos sin justificación.

- No modifiques datos originales sin autorización.

- No sobrescribas artefactos importantes sin comprobar las consecuencias.

- No despliegues modelos sin autorización.

- No confundas una buena métrica con una solución adecuada para producción.



## 16. Formato de entrega



Al finalizar una tarea de machine learning, informa de:



1\. Problema abordado.

2\. Dataset utilizado y procedencia.

3\. Preparación y validación de datos.

4\. Algoritmos seleccionados.

5\. Baseline establecido.

6\. Experimentos realizados.

7\. Hiperparámetros utilizados.

8\. Métricas obtenidas.

9\. Comparación de modelos.

10\. Problemas detectados.

11\. Modelo recomendado y justificación.

12\. Artefactos registrados en MLflow.

13\. Archivos creados o modificados.

14\. Mejoras propuestas.



## Principio final



El mejor modelo no es necesariamente el más complejo ni el que obtiene la métrica más alta en una única ejecución.



El objetivo es desarrollar modelos fiables, reproducibles, interpretables cuando sea necesario y capaces de generalizar correctamente a datos que no han visto.

