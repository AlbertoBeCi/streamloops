# StreamLoop · Predicción de cancelación

![Banner de StreamLoop, análisis de predicción de cancelación](assets/streamloop-banner.png)

Proyecto de aprendizaje automático para identificar clientes con riesgo de cancelar su suscripción. El análisis compara una regresión logística inicial con una búsqueda sistemática de hiperparámetros usando el dataset público de cancelación de telecomunicaciones de IBM.

## Archivos

- [`streamloop_churn.ipynb`](streamloop_churn.ipynb) contiene la carga y preparación de los datos, el pipeline, las búsquedas y la evaluación final.
- [`tuning_report.md`](tuning_report.md) resume las métricas, la configuración elegida y el intercambio entre cancelaciones detectadas y falsas alarmas.
- `aprendiendo.md` ofrece una explicación introductoria en español. Está excluido de Git mediante `.gitignore`.

## Requisitos

Se necesita Python y las bibliotecas pandas, scikit-learn, SciPy y Jupyter. Puedes instalarlas con:

```bash
python -m pip install pandas scikit-learn scipy jupyter
```

Abre el notebook con:

```bash
jupyter notebook streamloop_churn.ipynb
```

El notebook descarga los datos directamente desde [IBM en GitHub](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv). Necesitas conexión a internet para ejecutarlo.

## Método

1. Separa los datos en entrenamiento y test, con estratificación de la variable `Churn`.
2. Procesa los valores numéricos y categóricos dentro de un pipeline para evitar filtraciones entre particiones.
3. Mide una línea base y explora hiperparámetros con `RandomizedSearchCV`, seguida de `GridSearchCV`, usando validación cruzada de cinco folds.
4. Optimiza F2, que da más peso al recall porque el objetivo de negocio prioriza detectar clientes que cancelan.
5. Evalúa el test una vez para la línea base y una vez para el modelo ajustado.

El informe documenta también la variación entre folds y las falsas alarmas generadas. La selección de F2 implica un intercambio entre detectar más cancelaciones y contactar a más clientes que finalmente no cancelan.
