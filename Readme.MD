# 🧠 Proyecto: Clasificación de Ingresos con Random Forest en R

## 📋 Descripción General

Este proyecto tiene como objetivo **predecir si una persona gana más de 50.000 USD anuales** utilizando información censal proveniente del dataset *Adult Income* (también conocido como *Census Income Dataset*).  
Se emplea un modelo de **clasificación Random Forest** implementado en **R**, siguiendo buenas prácticas de ciencia de datos y documentación reproducible.

---

## 🎯 Objetivo del Proyecto

Desarrollar un modelo predictivo que determine si un individuo tiene un ingreso superior a **$50K/año**, a partir de variables demográficas y laborales.

---

## 📚 Dataset

**Fuente:** UCI Machine Learning Repository – [Adult Data Set](https://archive.ics.uci.edu/ml/datasets/adult)

| Característica | Descripción |
|----------------|-------------|
| **Número de instancias:** | 48,842 |
| **Número de variables:** | 14 (más la variable objetivo) |
| **Tipo de problema:** | Clasificación binaria |
| **Variable objetivo:** | `income` (`<=50K` / `>50K`) |
| **Valores faltantes:** | Sí (en `workclass`, `occupation`) |

**Variables principales:**
- `age` – Edad  
- `workclass` – Tipo de trabajo  
- `education`, `education-num` – Nivel educativo  
- `marital-status` – Estado civil  
- `occupation` – Ocupación  
- `relationship` – Relación familiar  
- `race` – Raza  
- `sex` – Género  
- `hours-per-week` – Horas trabajadas por semana  
- `income` – Ingreso anual (variable objetivo)

---

## ⚙️ Metodología

1. **Carga de datos:** Importación del archivo `adult.csv` desde `/data/raw`.
2. **Limpieza:** Tratamiento de valores faltantes y conversión de variables categóricas a factores.
3. **Exploración:** Análisis descriptivo de las variables y visualizaciones.
4. **Partición:** División en conjuntos de entrenamiento (80%) y prueba (20%).
5. **Entrenamiento:** Construcción de un modelo **Random Forest** con ajuste de hiperparámetros (`ntree`, `mtry`).
6. **Evaluación:** Matriz de confusión, métricas de desempeño (Accuracy, Recall, Precision, F1), curva ROC y AUC.
7. **Visualización:** Importancia de variables y comparación de desempeño.

---

## 🧩 Estructura del Proyecto

