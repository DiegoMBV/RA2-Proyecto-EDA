# Proyecto RA2 - Análisis Exploratorio de Datos (EDA)

**Alumno:** Diego Martínez Barranco
**Módulo:** Sistemas de Aprendizaje Automático (CE Inteligencia Artificial y Big Data)

Análisis exploratorio del dataset **Customer Churn Model**: clientes de una compañía telefónica y si se dieron de baja o no (*churn*).

## Archivos

| Archivo | Qué es |
|---|---|
| `RA2_diego_martinez_barranco.ipynb` | El cuaderno de Colab, ya ejecutado |
| `Customer Churn Model.txt` | El dataset (en formato CSV) |

## Qué se hace en el cuaderno

1. Extracción de datos
2. Variables y tipos de datos
3. Datos missing (creados a propósito y rellenados con media, mediana y moda)
4. One-Hot Encoding evitando la trampa de las variables dummy
5. Distribución de variables (skewness y kurtosis)
6. Outliers
7. Correlación entre variables
8. Ingeniería de variables
9. Transformación logarítmica y estandarización
10. Importancia de variables (árbol de decisión y SelectFromModel)
11. Balanceo con SMOTE y comparación de resultados

## Cómo abrirlo

Abre el `.ipynb` en Google Colab y sube el archivo `Customer Churn Model.txt` a la carpeta `/content` antes de ejecutarlo.
