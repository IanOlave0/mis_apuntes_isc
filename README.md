# mis_apuntes_isc

> [English](#setup) · [Versión en español](#versión-en-español)

Study notes (in Spanish) for Computer Systems Engineering: Git/GitHub,
Machine Learning fundamentals (from linear regression to classification
with logistic regression) and neural networks with TensorFlow. The
notebooks are meant to run end to end with the pinned environment below.

## Setup

Requirements: Python 3.12 and a fresh clone. The virtual environment is
intentionally **not** tracked in git.

```bash
git clone https://github.com/IanOlave0/mis_apuntes_isc.git
cd mis_apuntes_isc

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python -m ipykernel install --user --name mis_apuntes_isc
```

Then open any notebook in `apuntes_ML/` with the `mis_apuntes_isc` kernel
and run all cells.

## Layout

- `apuntes_ML/Regression_and_Classification/` — course 1 (10 notebooks):
  `01` intro to ML, `02` regression model, `03` gradient descent,
  `04` multiple linear regression, `05` gradient descent in practice
  (scaling, polynomial features), `06` intro to classification,
  `07` cost function for logistic regression, `08` gradient descent for
  logistic regression, `09` overfitting and generalization, `10`
  regularization.
- `apuntes_ML/Advanced_learning_Algorithms/` — course 2 (neural networks,
  8 notebooks so far): `01` intro to neural networks, `02` notation and
  forward propagation, `03` TensorFlow intro, `04` Dense, Sequential and
  vectorization, `05` training workflow compared with course 1, `06`
  activation functions and ReLU, `07` multiclass classification with
  softmax (including one-hot and multi-label), `08` derivatives, gradient
  descent and backpropagation (computation graph).
- `apuntes_ML/Resources/` — images used by the notebooks.
- `apuntes_gitgithub/` — Git and GitHub notes.
- `requirements.txt` — pinned versions (NumPy, Matplotlib, ipykernel,
  tensorflow-cpu) that the notebooks were verified against.

## Reproducibility

`requirements.txt` pins the exact versions the notebooks were executed
with. There is no automated check, so verification is manual. To run
every notebook from scratch without modifying the repo (outputs go to a
temporary folder), from the activated virtualenv:

```bash
pip install nbconvert
mkdir -p /tmp/verificacion
find apuntes_ML -name '*.ipynb' -exec jupyter nbconvert --to notebook --execute --output-dir /tmp/verificacion {} +
```

A notebook is verified when this completes without errors. `nbconvert` is
not in `requirements.txt`, so it is installed separately.

---

## Versión en español

Apuntes de estudio (en español) para Ingeniería en Sistemas
Computacionales: Git/GitHub, fundamentos de Machine Learning (desde
regresión lineal hasta clasificación con regresión logística) y redes
neuronales con TensorFlow. Los notebooks están pensados para correr de
principio a fin con el entorno fijado abajo.

## Instalación

Requisitos: Python 3.12 y un clon fresco. El entorno virtual
intencionalmente **no** está trackeado en git.

```bash
git clone https://github.com/IanOlave0/mis_apuntes_isc.git
cd mis_apuntes_isc

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python -m ipykernel install --user --name mis_apuntes_isc
```

Luego abre cualquier notebook en `apuntes_ML/` con el kernel
`mis_apuntes_isc` y ejecuta todas las celdas.

## Estructura

- `apuntes_ML/Regression_and_Classification/` — curso 1 (10 notebooks):
  `01` intro a ML, `02` modelo de regresión, `03` descenso del gradiente,
  `04` regresión lineal múltiple, `05` descenso del gradiente en la
  práctica (escalamiento, features polinomiales), `06` intro a
  clasificación, `07` función de costo para regresión logística, `08`
  descenso del gradiente para regresión logística, `09` overfitting y
  generalización, `10` regularización.
- `apuntes_ML/Advanced_learning_Algorithms/` — curso 2 (redes
  neuronales, 8 notebooks por ahora): `01` intro a redes neuronales, `02`
  notación y forward propagation, `03` intro a TensorFlow, `04` Dense,
  Sequential y vectorización, `05` flujo de entrenamiento comparado con
  el curso 1, `06` funciones de activación y ReLU, `07` clasificación
  multiclase con softmax (incluye one-hot y multi-label), `08` derivadas,
  descenso del gradiente y backpropagation (computation graph).
- `apuntes_ML/Resources/` — imágenes usadas por los notebooks.
- `apuntes_gitgithub/` — apuntes de Git y GitHub.
- `requirements.txt` — versiones fijadas (NumPy, Matplotlib, ipykernel,
  tensorflow-cpu) contra las que se verificaron los notebooks.

## Reproducibilidad

`requirements.txt` fija las versiones exactas con las que se ejecutaron
los notebooks. No hay verificación automática, así que la comprobación es
manual. Para ejecutar todos los notebooks desde cero sin modificar el repo
(las salidas van a una carpeta temporal), con el virtualenv activado:

```bash
pip install nbconvert
mkdir -p /tmp/verificacion
find apuntes_ML -name '*.ipynb' -exec jupyter nbconvert --to notebook --execute --output-dir /tmp/verificacion {} +
```

Un notebook queda verificado cuando el comando termina sin errores.
`nbconvert` no está en `requirements.txt`, por eso se instala aparte.
