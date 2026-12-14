# Machine Learning desde cero

[![Tecnologías](https://skillicons.dev/icons?i=py,sklearn)](https://skillicons.dev)

Los fundamentos del machine learning implementados a mano con NumPy, en cuatro notebooks.

![Machine Learning desde cero](docs/preview.jpg)

## Qué hace

- Descenso de gradiente: búsqueda de paso con backtracking y comparación con el paso óptimo.
- Descenso de gradiente estocástico aplicado a un problema real de regresión.
- Regresión logística con métricas de evaluación y fronteras de decisión.
- SVD, compresión de imágenes, PCA y clustering sobre MNIST.

## Resultados

**Tamaño del paso.** En una función cuadrática alargada, con curvatura 1 en un eje y 25 en el otro, el descenso de gradiente converge con pasos de 0,02 y 0,05. Con 0,1 la trayectoria se dispara, porque supera el límite de estabilidad del eje más curvado (2/25 = 0,08).

![Trayectorias del descenso de gradiente con tres tamaños de paso](docs/paso-aprendizaje.jpg)

**Tamaño del lote en SGD.** La varianza del gradiente cae al usar lotes más grandes: 0,84 con 1 ejemplo, 0,13 con 5, 0,025 con 20 y 0 con los 200 del conjunto.

**Regresión logística con el dataset de diabetes** (768 pacientes). Medido sobre los mismos datos del entrenamiento, Adam llega a una exactitud de 0,785 y SGD a 0,764. Los dos tienen un recall de 0,59: se les escapan cuatro de cada diez diabéticos.

**Compresión con SVD.** Una foto de 512 × 512 se reconoce bien guardando solo 50 valores singulares, un 80 % menos de datos.

![Foto reconstruida con 5, 20, 50, 100 y 200 valores singulares](docs/compresion-svd.jpg)

**PCA y clasificación con MNIST.** Proyectando los 784 píxeles en solo 2 componentes principales, se distinguen pares de dígitos con esta exactitud en test:

| Dígitos | Regresión logística | Centroide más cercano |
|---|---|---|
| 3 y 4 | 0,970 | 0,972 |
| 1 y 7 | 0,969 | 0,958 |
| 2 y 3 | 0,913 | 0,908 |
| 5 y 8 | 0,685 | 0,764 |

El 5 y el 8 se parecen demasiado para separarlos con dos componentes.

![Dígitos 3 y 4 proyectados en las dos primeras componentes](docs/pca-3-vs-4.jpg)

## Cómo ejecutarlo

```bash
pip install numpy pandas matplotlib scikit-learn scikit-image jupyter
jupyter notebook
```

El último notebook necesita el dataset MNIST de Kaggle, que se descarga aparte.

## Contenido

| Fichero | Qué es |
|---|---|
| `Homework 1 Gradient Descent.ipynb` | Descenso de gradiente |
| `Homework 2/` | SGD y dataset `insurance.csv` |
| `Homework 3/` | Aprendizaje supervisado y dataset `diabetes.csv` |
| `Homework 4/` | Aprendizaje no supervisado |
| `docs/` | Captura y gráficas del README, sacadas de las salidas de los notebooks. Si se vuelven a ejecutar, cambian las cifras y hay que rehacerlas |

---

Ejercicios del Máster en Inteligencia Artificial, Università di Bologna (Erasmus+). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
