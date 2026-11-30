# Informe de ajuste de hiperparámetros — StreamLoop

## 1. Resumen del conjunto de datos y partición
- **Dataset**: Telco Customer Churn (`7043` filas, `21` columnas), con `1869` cancelaciones (`26.5%`) y `11` valores faltantes en `TotalCharges` tratados mediante conversión numérica e imputación por mediana.
- **Partición**: `5634` filas en entrenamiento (`80%`) y `1409` filas en test (`20%`), estratificadas por `Churn`.
- **Uso del conjunto de test**: reservado exclusivamente para evaluar la línea base y el modelo final ajustado.

## 2. Comparación en el conjunto de test

| Métrica | Línea base | Modelo ajustado | Cambio |
| --- | ---: | ---: | ---: |
| **F2** | 0.5761 | 0.7313 | +0.1552 |
| **Recall** | 0.5588 | 0.8556 | +0.2968 |
| **Precision** | 0.6572 | 0.4624 | -0.1948 |
| **Verdaderos positivos (TP)** | 209 | 320 | +111 |
| **Cancelaciones no detectadas (FN)** | 165 | 54 | -111 |
| **Falsas alarmas (FP)** | 109 | 372 | +263 |

## 3. Hiperparámetros finales y análisis de validación cruzada
- **Hiperparámetros seleccionados**:
  - `clasificador__C`: `72.2125` (`72.21251067562694`)
  - `clasificador__class_weight`: `{0: 1, 1: 4}`
- **Resultados en `GridSearchCV` (5 folds estratificados, métrica F2)**:
  - Media de F2 del ganador: `0.7419` (`std = 0.0244`).
  - Los tres valores de `C` probados con `class_weight={0: 1, 1: 4}` (`72.21`, `144.43` y `288.85`) obtuvieron exactamente la misma media (`0.7419`) y desviación (`0.0244`), por lo que la diferencia entre las dos mejores medias es `0.0000`.
  - **Justificación**: dado que la diferencia entre candidatos es nula frente a la variación entre folds (`0.0244`), el rendimiento está dominado por la ponderación de clases (`{0: 1, 1: 4}`) y es estable para valores altos de `C` (poca regularización). Se conserva `C ≈ 72.21` por ser el menor de los valores empatados (menor complejidad/regularización más prudente).

## 4. Intercambio entre detección de cancelaciones y falsas alarmas
Al priorizar la métrica **F2** (que pondera el *recall* por encima de la precisión) y asignar un peso de `4` a la clase positiva (`Yes`):
- **Beneficio**: el modelo pasa de detectar `209` a `320` cancelaciones reales (`+111` clientes retenibles identificados), reduciendo las cancelaciones no detectadas de `165` a `54` (`recall` del `55.9%` al `85.6%`).
- **Coste**: la precisión baja del `65.7%` al `46.2%` y las falsas alarmas aumentan de `109` a `372` (`+263`).
- **Implicación práctica**: este intercambio es adecuado si el coste de contactar o incentivar a un cliente que no iba a cancelar es claramente menor que el coste de perder a un cliente que sí cancela.
