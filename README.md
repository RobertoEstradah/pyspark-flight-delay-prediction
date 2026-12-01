# Pipeline de 2.7 M de vuelos con PySpark

Pipeline de datos en PySpark sobre 2,702,218 registros de vuelos de EE. UU. Tiene tres etapas: auditoría de calidad, limpieza y un modelo de Spark ML que predice si un vuelo llegará con más de 15 minutos de retraso.

## Resultados

| | Modelo base | Con validación cruzada |
|---|---|---|
| Precisión | 0.996 | 0.725 |
| Recall | 0.120 | **0.820** |
| F1 | 0.214 | **0.769** |
| AUC-ROC | 0.924 | 0.925 |

El modelo base casi nunca se equivoca cuando predice retraso, pero solo detecta el 12 % de los vuelos retrasados. La búsqueda de hiperparámetros baja el umbral de decisión y sube el recall a 82 %. El costo es más falsos positivos. Las métricas se calcularon sobre 539,176 filas de prueba.

## Pipeline

```
flights.csv ──► 01 auditoría ──► 02 limpieza ──► flights_binarizado.csv ──► 03 modelo ──► metrics.csv
 2,702,218        esquema, nulos,   dropDuplicates,     2,696,657 filas          Spark ML      metrics2.csv
 filas            duplicados        label = ArrDelay>15
```

| Notebook | Qué hace |
|---|---|
| [01_Analisis_exploratorio](notebooks/01_Analisis_exploratorio.ipynb) | Lee el CSV con Spark y revisa el esquema y las estadísticas. Audita nulos y NaN en todas las columnas (resultado: 0) y filas duplicadas (resultado: 5,561). También grafica la distribución de retrasos y una matriz de correlación. |
| [02_Limpieza_de_datos](notebooks/02_Limpieza_de_datos.ipynb) | Quita los duplicados, crea la etiqueta binaria `label = ArrDelay > 15` y guarda el resultado en `flights_binarizado.csv`. |
| [03_Entrenamiento_modelo](notebooks/03_Entrenamiento_modelo.ipynb) | Divide los datos 80/20 (2,157,481 filas para entrenar y 539,176 para probar) con `seed=42`. Arma el pipeline `StringIndexer → VectorAssembler → MinMaxScaler → LogisticRegression`. Hace grid search con `CrossValidator` de 5 folds sobre 8 combinaciones de `regParam`, `maxIter` y `threshold`. |

## Datos

| Archivo | Tamaño | Contenido |
|---|---|---|
| `data/raw-flight-data.csv` | 72 MB | Datos originales |
| `data/flights.csv` | 72 MB | Datos de entrada: día, aerolínea, aeropuertos de origen y destino, retraso de salida y retraso de llegada |
| `data/flights_binarizado.csv` | 69 MB | Datos limpios con la etiqueta binaria |
| `data/airports.csv` | 16 KB | Catálogo de aeropuertos |

Los CSV se guardan con **Git LFS**.

## Ejecutar

Requisitos: Python 3, Java 8 o 11 y Spark 3.4 (los notebooks se corrieron con Spark 3.4.4).

```bash
git lfs install
git clone https://github.com/RobertoEstradah/pyspark-flight-delay-prediction.git
cd pyspark-flight-delay-prediction
pip install pyspark==3.4.4 pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/
```

Corre los notebooks en orden: 01, luego 02 y al final 03. Spark arranca en modo local con `local[*]`.

> Los notebooks leen los datos de `../Data`, pero la carpeta del repo se llama `data`. En Windows funciona igual. En Linux o macOS cambia `DATA_DIR` a `"data"` en la celda de rutas.

## Stack

PySpark 3.4 · Spark SQL · Spark ML · pandas · matplotlib · seaborn · Git LFS

## Autor

Roberto Estrada · [Portafolio](https://robertoestradah.github.io/Portafolio/) · [LinkedIn](https://www.linkedin.com/in/roberto-estradah/)
