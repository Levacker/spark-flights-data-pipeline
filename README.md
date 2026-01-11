# Pipeline de Procesamiento de Datos Masivos con Apache Spark

## 📋 Descripción

Este proyecto implementa un pipeline completo de procesamiento de datos masivos utilizando **Apache Spark** y **PySpark** para el análisis y modelado predictivo de datos de vuelos. El proyecto forma parte de un trabajo académico sobre procesamiento masivo de datos y demuestra habilidades en:

- ETL (Extract, Transform, Load) con Spark
- Limpieza y transformación de datos
- Análisis exploratorio de datos (EDA)
- Ingeniería de características (Feature Engineering)
- Modelado de Machine Learning con Spark ML

## 🛠️ Tecnologías Utilizadas

- **Apache Spark**: Framework para procesamiento distribuido de datos
- **PySpark**: API de Python para Spark
- **Spark ML**: Biblioteca de Machine Learning de Spark
- **Google Cloud Platform**: Almacenamiento en Google Cloud Storage (GCS)
- **Jupyter Notebooks**: Entorno de desarrollo y análisis

## 📊 Dataset

El proyecto utiliza el dataset **flights**, que contiene información sobre vuelos comerciales con más de 160,000 registros. Las columnas incluyen:

- Información temporal: `year`, `month`, `day`, `hour`, `minute`
- Horarios: `dep_time`, `arr_time`, `dep_delay`, `arr_delay`
- Información de vuelo: `carrier`, `flight`, `tailnum`
- Rutas: `origin`, `dest`, `distance`, `air_time`

## 🏗️ Arquitectura del Proyecto

### 1. **Carga y Limpieza de Datos**
   - Lectura de datos desde Google Cloud Storage
   - Detección y manejo de valores faltantes (NA)
   - Conversión de tipos de datos
   - Eliminación de registros incompletos

### 2. **Análisis Exploratorio de Datos**
   - **Ejercicio 1**: Análisis de vuelos por destino y día de la semana
     - Creación de columnas de fecha
     - Agregaciones con pivot tables
     - Conteo de vuelos por destino y día de la semana
   
   - **Ejercicio 2**: Análisis de retrasos por período del día
     - Categorización de vuelos por franjas horarias (mañana, mediodía, tarde, noche)
     - Cálculo de retrasos medios por destino y período
     - Identificación de aeropuertos con mayores retrasos

### 3. **Modelado Predictivo**
   - **Ejercicio 3**: Modelo de clasificación binaria
     - Preparación de características (StringIndexer, VectorAssembler)
     - Binarización de la variable objetivo (retraso > 15 minutos)
     - Entrenamiento de un Decision Tree Classifier
     - Pipeline de ML completo con Spark ML

## 🚀 Configuración del Entorno

### Requisitos Previos

```python
# Principales dependencias
pyspark>=3.0.0
jupyter>=1.0.0
```

### Configuración de Google Cloud Storage

**⚠️ IMPORTANTE**: Este proyecto fue desarrollado utilizando **Google Cloud Console** y los datos se almacenan en un bucket de Google Cloud Storage.

Si deseas ejecutar este código en tu propio entorno, **debes modificar la ruta del bucket** en la siguiente línea:

```python
ruta_gcs = "gs://bucket_pract1/datos/flights.csv"  # ⚠️ CAMBIA ESTA RUTA
```

**Pasos para configurar tu propio bucket:**

1. Crea un bucket en Google Cloud Storage
2. Sube el archivo `flights.csv` a tu bucket
3. Actualiza la variable `ruta_gcs` con la ruta de tu bucket:
   ```python
   ruta_gcs = "gs://TU_BUCKET/datos/flights.csv"
   ```

### Inicialización de Spark

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("FlightsAnalysis") \
    .getOrCreate()
```

## 📁 Estructura del Proyecto

```
.
├── README.md
├── pipeline_procesamiento_vuelos_spark.ipynb
└── requirements.txt (opcional)
```

## 🎯 Ejercicios Implementados

### Ejercicio 1: Análisis de Vuelos por Día de la Semana
- Transformación de fechas
- Agregaciones con pivot
- Ordenamiento por volumen de vuelos

### Ejercicio 2: Retrasos por Período del Día
- Función de recategorización temporal
- Cálculo de promedios agrupados
- Identificación de patrones de retraso

### Ejercicio 3: Modelo de Predicción de Retrasos
- Preprocesamiento de características categóricas
- Vectorización de features
- Entrenamiento y evaluación del modelo

## 📈 Resultados Clave

- **Datos procesados**: 160,748 vuelos (después de limpieza)
- **Aeropuertos analizados**: Múltiples destinos nacionales e internacionales
- **Modelo de ML**: Decision Tree Classifier para predecir retrasos > 15 minutos

## 👤 Autor

- Jesús Del Moral Gómez

## 📝 Notas

- Este proyecto fue desarrollado como parte de un trabajo académico sobre procesamiento masivo de datos
- El código está optimizado para ejecutarse en entornos distribuidos con Spark
- Las transformaciones están diseñadas para ser escalables con grandes volúmenes de datos

## 🔧 Personalización

Para adaptar este proyecto a tus necesidades:

1. **Modifica la ruta de datos**: Actualiza `ruta_gcs` con tu propio bucket
2. **Ajusta parámetros del modelo**: Modifica los hiperparámetros del Decision Tree según tus necesidades
3. **Personaliza las transformaciones**: Adapta las categorizaciones y agregaciones a tu caso de uso

## 📚 Referencias

- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [PySpark API Reference](https://spark.apache.org/docs/latest/api/python/)
- [Spark ML Guide](https://spark.apache.org/docs/latest/ml-guide.html)
- [Google Cloud Storage Documentation](https://cloud.google.com/storage/docs)

---

**Desarrollado con ❤️ para el procesamiento masivo de datos**
