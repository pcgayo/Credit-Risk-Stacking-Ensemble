# Sistema de Originación de Crédito: Arquitectura Stacking Ensemble

## Descripción del Proyecto
Este proyecto desarrolla un sistema avanzado de **Machine Learning para la detección de impagos financieros (Credit Risk Assessment)**. El objetivo principal es la implementación de una arquitectura jerárquica de **Stacking Classifier** que maximiza la capacidad de detección de riesgos (Recall) en una cartera crediticia, manteniendo la integridad estadística y la interpretabilidad técnica.

El sistema fue diseñado para resolver el reto del desbalanceo de clases en datos financieros mediante técnicas de sobremuestreo sintético (SMOTE) encapsuladas en *pipelines* modulares y un meta-aprendizaje avanzado mediante Regresión Logística calibrada.

## Características Técnicas
- **Arquitectura:** Stacking Classifier de dos niveles.
- **Modelos Base:** Random Forest (Bagging), XGBoost (Gradient Boosting), y SVM con SMOTE (Geometric Margin).
- **Meta-Aprendiz:** Regresión Logística con balanceo de clases.
- **Calibración:** Implementación de Escalamiento de Platt para probabilidades estadísticamente significativas.
- **Validación:** Implementación de flujos de trabajo (*Pipelines*) para evitar *data leakage*, utilizando validación cruzada (`cross_val_predict`) y pruebas *out-of-sample*.

## Resultados Clave
- **Métrica objetivo:** Recall (priorizando la detección de impagos).
- **Desempeño final:** Alcanzado un **90% de Recall** en datos no vistos (`X_test`), superando significativamente a los clasificadores individuales.
- **Calibración:** Transformación de salidas probabilísticas de un rango reducido a un espectro [0, 1] auditable.

## Estructura del Repositorio
- `notebooks/`: Contiene la libreta de Jupyter con el flujo completo de experimentación, desde el preprocesamiento hasta la evaluación final del modelo Stacking.
- `src/`: Módulos de transformación de datos y utilidades.
- `models/`: Exportación de los clasificadores entrenados.

## Requisitos
Para ejecutar el entorno, asegúrate de contar con:
- `scikit-learn`
- `xgboost`
- `imbalanced-learn`
- `pandas` & `numpy`
- `matplotlib` & `seaborn`

---

## ¿Cómo visualizarlo?
Puedes ver la libreta de experimentación con todos los resultados, gráficas y matrices de confusión directamente en este repositorio. Alternativamente, puedes usar [nbviewer](https://nbviewer.org/) para una visualización estética del notebook.

## Autor
**José Francisco Gayosso Cejudo**
Actuario | Especialista en Ciencia de Datos Financieros y Gestión de Riesgos.
---
