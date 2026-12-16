# Detección temprana de ELA mediante análisis acústico de voz

Trabajo Fin de Máster realizado por **Adrián Contreras Sanz** en UNIR.

Este proyecto estudia la detección de la Esclerosis Lateral Amiotrófica (ELA) a partir de características acústicas de la voz. El conjunto de datos contiene mediciones de 153 participantes: 102 con ELA y 51 controles sanos (HC).

El objetivo es clasificar a cada participante como **ALS** o **HC** y alcanzar una métrica AUC-ROC de al menos 0.80 mediante validación cruzada estratificada de 5 particiones.

## Contenido del repositorio

```text
.
├── 01_EDA.ipynb                 # Exploración, limpieza y análisis de las variables
├── 02_ML.ipynb                  # Modelos clásicos y stacking
├── 03_DL.ipynb                  # Redes neuronales y augmentación
└── Datasets/
    ├── VOC-ALS.xlsx             # Conjunto de datos original
    ├── VOC-ALS_clean.csv        # Datos saneados
    └── VOC-ALS_features.csv     # Variables acústicas preparadas
```

## Metodología

Los tres notebooks siguen el siguiente flujo:

1. **EDA:** análisis clínico y demográfico, calidad de los datos, distribución de clases, valores faltantes, correlaciones y características discriminativas.
2. **Machine Learning:** comparación de SVM-RBF, Random Forest y XGBoost con selección de características, ajuste de hiperparámetros y stacking.
3. **Deep Learning:** evaluación de MLP, CNN 1D, LSTM, CNN-GRU, CNN-LSTM y CNN-BiGRU sobre representaciones plana y secuencial de las tareas de habla.

Todas las evaluaciones principales utilizan validación cruzada estratificada de 5 folds con `random_state=42`. Los hiperparámetros se optimizan mediante búsqueda anidada sobre el conjunto de entrenamiento de cada fold externo.

## Variables del conjunto de datos

`VOC-ALS_clean.csv` contiene 153 filas y 89 columnas con variables clínicas, demográficas y acústicas.

Las características acústicas proceden de distintas tareas de habla:

- Vocales sostenidas: A, E, I, O y U
- Sílabas: PA, TA y KA
- Monólogo
- Lectura
- Días de la semana

Para cada tarea se incluyen frecuencia fundamental media, desviación de frecuencia fundamental, relación armónico-ruido, jitter local y shimmer local. El fichero `VOC-ALS_features.csv` contiene 80 variables predictoras y la columna objetivo `Category`.

## Resultados

La métrica principal es el **AUC-ROC**. También se reportan F1, sensibilidad y especificidad.

### Machine Learning

Se compararon modelos de línea base, selección de características con `SelectKBest`, grids ampliados y un ensamble por stacking.

| Resultado | AUC-ROC |
|---|---:|
| Mejor modelo ML: XGBoost con grid ampliado | 0.775 |

El objetivo de AUC-ROC ≥ 0.80 no se alcanzó en el conjunto de modelos clásicos.

### Deep Learning

Las arquitecturas secuenciales superaron al MLP y a la CNN 1D al conservar la estructura de 11 tareas y 5 características por tarea.

| Modelo | AUC-ROC | F1 | Sensibilidad | Especificidad |
|---|---:|---:|---:|---:|
| CNN-GRU | 0.8345 ± 0.0525 | 0.7220 | 0.6205 | 0.8436 |
| CNN-GRU + augmentación | 0.8242 ± 0.0733 | 0.7138 | 0.6000 | 0.8836 |
| CNN-LSTM | 0.8177 ± 0.0949 | 0.6992 | 0.6095 | 0.8055 |
| CNN-BiGRU + augmentación | 0.8112 ± 0.0994 | 0.6900 | 0.6000 | 0.8836 |
| CNN-LSTM + augmentación | 0.8097 ± 0.0998 | 0.6401 | 0.5214 | 0.8636 |

**El mejor modelo fue CNN-GRU, con una AUC-ROC de 0.8345 ± 0.0525.** Alcanzó el objetivo propuesto de AUC-ROC ≥ 0.80.

> Los resultados proceden de una cohorte pequeña (n=153). La desviación observada entre folds es elevada en varios modelos, por lo que deben interpretarse como una tendencia y no como una estimación definitiva de rendimiento clínico.

## Requisitos

Los notebooks utilizan Python 3 y, principalmente, las siguientes bibliotecas:

- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scipy`
- `scikit-learn`
- `xgboost`
- `shap`
- `torch`
- `openpyxl`

JupyterLab o Jupyter Notebook son necesarios para abrir los `.ipynb`.

## Ejecución

Crear y activar un entorno virtual:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab numpy pandas matplotlib seaborn scipy scikit-learn xgboost shap torch openpyxl
```

Iniciar Jupyter desde la raíz del repositorio:

```bash
jupyter lab
```

Ejecutar los notebooks en este orden:

1. `01_EDA.ipynb`
2. `02_ML.ipynb`
3. `03_DL.ipynb`

Los notebooks generan sus resultados y gráficos directamente en el entorno de Jupyter. No se necesitan archivos externos además de los presentes en `Datasets/`.

## Arquitecturas principales

- **MLP:** red densa aplicada al vector plano de 55 características.
- **CNN 1D:** extracción de patrones locales sobre la representación secuencial.
- **LSTM:** aprendizaje de dependencias a largo plazo entre las tareas.
- **CNN-GRU:** convolución seguida de una GRU.
- **CNN-LSTM:** combinación de CNN y LSTM.
- **CNN-BiGRU:** CNN combinada con una GRU bidireccional.

## Uso responsable

Este repositorio es un proyecto académico de investigación. Los modelos no están validados clínicamente ni deben utilizarse como herramienta diagnóstica autónoma o para tomar decisiones médicas sin supervisión profesional.
