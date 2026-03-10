# Telecom X – Análisis y Predicción de Cancelación de Clientes

## Descripción del Proyecto

Este proyecto analiza la cancelación de clientes (Churn) en Telecom X utilizando técnicas de análisis de datos y machine learning.

El objetivo es comprender los factores que influyen en la cancelación de clientes y desarrollar modelos predictivos que permitan anticipar este comportamiento.

El proyecto se divide en dos partes:

Parte 1: Análisis exploratorio de datos
Parte 2: Modelos de machine learning para predicción de churn

---

## Tecnologías Utilizadas

Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

---

## Estructura del Proyecto

```
TelecomX-Churn
│
├── TelecomX_LATAM.ipynb
├── TelecomX_Data.json
├── TelecomX_clean.csv
├── TelecomX_diccionario.md
└── README.md
```

---

## Parte 1 – Análisis Exploratorio de Datos

En la primera etapa del proyecto se realizó el proceso ETL:

Extracción
Transformación
Carga

Posteriormente se desarrolló un análisis exploratorio de datos para identificar patrones relacionados con la cancelación de clientes.

Entre los análisis realizados se incluyen:

Distribución de churn
Relación entre contrato y cancelación
Análisis de permanencia del cliente
Análisis de facturación mensual

---

## Parte 2 – Modelos Predictivos

En la segunda etapa se desarrollaron modelos de machine learning para predecir la cancelación de clientes.

El proceso incluyó:

Preparación de datos para modelado
Codificación de variables categóricas
Análisis de correlación
División de datos en entrenamiento y prueba
Entrenamiento de modelos de clasificación

Los modelos utilizados fueron:

Regresión Logística
Random Forest

---

## Evaluación de Modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

Accuracy
Precision
Recall
F1-score
Matriz de confusión

Esto permitió comparar el desempeño de cada modelo y seleccionar el más adecuado para el problema.

---

## Resultados

El modelo Random Forest presentó el mejor desempeño en la predicción de cancelación de clientes.

Las variables más influyentes identificadas fueron:

Tipo de contrato
Tiempo de permanencia del cliente
Cargos mensuales
Servicios adicionales contratados

---

## Conclusión

El análisis permitió identificar patrones importantes relacionados con la cancelación de clientes y desarrollar modelos predictivos capaces de anticipar este comportamiento.

Estos resultados pueden ser utilizados por Telecom X para diseñar estrategias de retención de clientes y mejorar la toma de decisiones basada en datos.
