# Producto 1 — Predicción de la resistencia a la compresión del concreto

Proyecto del curso Machine Learning y Deep Learning. El objetivo es predecir la resistencia a la compresión del concreto en megapascales (MPa) a partir de las cantidades de siete componentes de la mezcla y su edad al momento del ensayo. Se compara un modelo de regresión por k vecinos más cercanos (k-NN) con un modelo de referencia que siempre predice la media de entrenamiento.

## Datos

Se usa el conjunto [Concrete Compressive Strength](https://archive.ics.uci.edu/dataset/165/concrete-compressive-strength), de I‑Cheng Yeh, publicado por UCI Machine Learning Repository bajo licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). DOI [10.24432/C5PK67](https://doi.org/10.24432/C5PK67). El cuaderno lee el [CSV oficial](https://archive.ics.uci.edu/static/public/165/data.csv) directamente desde UCI. El repositorio incluye una [copia del CSV original](datos/concreto.csv).

La base original contiene 1 030 registros, ocho predictores numéricos y una variable de respuesta. Tras retirar 25 filas duplicadas exactas, se usan 1 005 registros. La partición principal usa la semilla 2026 y se divide en entrenamiento (603), validación (201) y prueba (201). La estandarización se ajusta con entrenamiento. El valor de k se elige por MSE en validación y se repite la selección con cinco semillas adicionales para examinar su variabilidad.

## Ejecutar en Google Colab

1. Descarga [S01_Producto1_Plantilla.ipynb](notebooks/S01_Producto1.ipynb) desde este repositorio y súbelo en [Google Colab](https://colab.research.google.com/) con **Archivo → Subir cuaderno**.
2. Pulsa **Ejecutar todo**. El cuaderno carga el CSV desde UCI y ejecuta el análisis de principio a fin.
3. Revisa la tabla de la sección 7 para comparar ambos modelos en prueba. El archivo [requirements.txt](requirements.txt) registra las versiones de las librerías que se usaron.

## Resultados en el conjunto de prueba

| Modelo | RMSE (MPa) | MAE (MPa) |
| --- | ---: | ---: |
| Trivial (media de entrenamiento) | 16,214 | 12,907 |
| k-NN (k = 5) | 9,299 | 7,194 |

El k-NN redujo el RMSE un 42,6 % frente al modelo trivial.

## Semana 3

- Se reutilizaron los 1 005 registros sin duplicados del Producto 1. SVR con kernel RBF obtuvo un RMSE de prueba de 6,133 MPa, frente a 11,233 MPa de Ridge.
- Cinco componentes principales explicaron 87,44 % de la varianza. k-means con siete grupos mostró una silueta de 0,297 y un ARI medio de 0,931.
- Consulta el [cuaderno ejecutado](notebooks/S03_Avance_no_lineal_no_supervisado.ipynb), el [informe en Word](informes/S03_Interpretaciones.docx) y las [figuras y tablas](resultados/semana3/). El cuaderno carga el CSV público de UCI directamente y genera la carpeta de resultados al ejecutarlo.
