# 🏀 Predicción de Estadísticas NBA con Redes Neuronales

Proyecto completo de análisis de datos y machine learning para predecir estadísticas de jugadores de la NBA usando redes neuronales. Incluye análisis exploratorio de datos (EDA), entrenamiento de modelos, y análisis de predicciones.

## 📊 Sobre el Dataset

### Origen y Fuente

**ORIGEN Y FUENTE DEL DATASET:**
- **Fuente**: Kaggle
- **URL**: https://www.kaggle.com/datasets/jockeroika/nba-2025-score
- **Dataset**: NBA 2025 Score (NBA players Score 2025)
- **Temporada**: 2024-25
- **Ubicación local**: `Datasets/nba_player_stats.csv`

### Variables del Dataset

El dataset contiene estadísticas completas de jugadores de la NBA con las siguientes variables:

#### Variables Principales (por Partido)
- **PPG**: Puntos por partido
- **RPG**: Rebotes por partido
- **APG**: Asistencias por partido
- **MPG**: Minutos por partido
- **SPG**: Robos por partido
- **BPG**: Bloqueos por partido
- **TPG**: Pérdidas por partido

#### Porcentajes de Tiro
- **FG%**: Porcentaje de tiros de campo
- **3P%**: Porcentaje de triples
- **FT%**: Porcentaje de tiros libres
- **TS%**: Porcentaje de tiro real (True Shooting Percentage)

#### Estadísticas Totales
- **PTS**: Puntos totales
- **REB**: Rebotes totales
- **AST**: Asistencias totales
- **STL**: Robos totales
- **BLK**: Bloqueos totales
- **TOV**: Pérdidas totales
- **PF**: Faltas personales
- **MIN**: Minutos totales
- **+/-**: Plus/Minus

#### Otras Variables
- **NAMES**: Nombre del jugador
- **SEASON**: Temporada
- **TM**: Equipo (Team)
- **GP**: Partidos jugados (Games Played)
- **FGM/FGA**: Tiros de campo anotados/intentados
- **3PM/3PA**: Triples anotados/intentados
- **FTM/FTA**: Tiros libres anotados/intentados
- **OREB/DREB**: Rebotes ofensivos/defensivos

## 📁 Estructura del Proyecto

```
NBA_Prediccion/
│
├── Datasets/                          # Datasets del proyecto
│   ├── nba_player_stats.csv          # Dataset original
│   ├── nba_data_processed.csv        # Dataset procesado
│   ├── nba_data_scaled.csv          # Dataset normalizado (listo para ML)
│   └── NBA 2025 Score (NBA players Score 2025).zip
│
├── Notebooks Jupyter/                # Análisis interactivos
│   ├── NBA_EDA_Analisys.ipynb       # Análisis EDA completo
│   ├── NBA_Red_Neuronal.ipynb       # Entrenamiento del modelo
│   ├── NBA_Predicciones.ipynb       # Generación de predicciones
│   ├── NBA_Interpretacion_Predicciones.ipynb  # Análisis de resultados
│   └── NBA_Test_EDA.ipynb           # Tests del EDA
│
├── Modelo y Resultados/
│   ├── modelo_red_neuronal_nba.pkl  # Modelo entrenado
│   ├── info_modelo.json             # Metadatos del modelo
│   ├── predicciones_nba.csv        # Predicciones generadas
│   ├── importancia_caracteristicas.csv  # Importancia de features
│   └── entrenamiento_modelo.log    # Log del entrenamiento
│
├── Visualizaciones/
│   ├── visualizaciones/             # Gráficos del EDA
│   │   ├── 1_distribuciones_principales.png
│   │   ├── 2_matriz_correlacion.png
│   │   ├── 3_boxplots_principales.png
│   │   ├── 4_relaciones_variables.png
│   │   ├── 5_top_jugadores.png
│   │   └── 6_analisis_equipos.png
│   │
│   ├── visualizaciones_modelo/      # Gráficos del modelo
│   │   ├── 1_predicciones_vs_real.png
│   │   ├── 2_residuales.png
│   │   ├── 3_comparacion_metricas.png
│   │   ├── 4_distribucion_errores.png
│   │   └── 5_importancia_caracteristicas.png
│   │
│   └── interpretacion_predicciones/ # Gráficos de interpretación
│       ├── 1_distribucion_errores.png
│       ├── 2_comparacion_metricas.png
│       ├── 3_boxplot_errores.png
│       ├── 4_correlacion_errores.png
│       └── 5_predicciones_vs_reales.png
│
├── Documentación/
│   ├── README.md                    # Este archivo
│   ├── README_RED_NEURONAL.md      # Documentación del modelo
│   ├── INTERPRETACION_PREDICCIONES.md  # Análisis de predicciones
│   
│
└── requirements.txt                 # Dependencias del proyecto
```

## 🚀 Instalación

### 1. Clonar o descargar el proyecto

```bash
# Si tienes git
git clone <url-del-repositorio>
cd NBA_Prediccion

# O simplemente descarga y descomprime el proyecto
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Verificar la instalación

```bash
python -c "import pandas, numpy, sklearn, matplotlib, seaborn; print('✓ Todas las dependencias instaladas correctamente')"
```

## 📊 Uso del Proyecto

### Opción 1: Usar Notebooks Jupyter (Recomendado)

Los notebooks proporcionan una experiencia interactiva:

1. **Análisis EDA**: Abre `NBA_EDA_Analisys.ipynb` para explorar los datos
2. **Entrenar Modelo**: Abre `NBA_Red_Neuronal.ipynb` para entrenar el modelo
3. **Generar Predicciones**: Abre `NBA_Predicciones.ipynb` para hacer predicciones
4. **Interpretar Resultados**: Abre `NBA_Interpretacion_Predicciones.ipynb` para analizar

### Opción 2: Usar Scripts Python

Si prefieres scripts, puedes ejecutar los notebooks exportados como scripts Python.

## 🔍 Análisis Exploratorio de Datos (EDA)

El proyecto incluye un análisis EDA completo que realiza:

1. **Carga y exploración inicial**
   - Dimensiones del dataset
   - Tipos de datos
   - Estadísticas descriptivas

2. **Limpieza de datos**
   - Manejo de valores faltantes
   - Conversión de tipos de datos
   - Limpieza de valores especiales

3. **Análisis estadístico**
   - Estadísticas descriptivas
   - Asimetría y curtosis
   - Detección de outliers (método IQR)

4. **Análisis de correlaciones**
   - Matriz de correlación
   - Identificación de variables altamente correlacionadas

5. **Feature Engineering**
   - **EFF**: Eficiencia = PPG + RPG + APG
   - **PER_simple**: Player Efficiency Rating simplificado
   - Estadísticas por partido
   - Total de rebotes

6. **Preparación para Machine Learning**
   - Normalización de datos (StandardScaler)
   - Codificación de variables categóricas
   - Imputación de valores faltantes

### Archivos Generados por el EDA

- `Datasets/nba_data_processed.csv`: Dataset limpio y procesado
- `Datasets/nba_data_scaled.csv`: Dataset normalizado (listo para ML)
- `visualizaciones/`: 6 gráficos de análisis exploratorio

## 🤖 Modelo de Red Neuronal

### Arquitectura del Modelo

El proyecto incluye un modelo de red neuronal multi-output que predice simultáneamente:

- **PPG** (Puntos por Partido)
- **RPG** (Rebotes por Partido)
- **APG** (Asistencias por Partido)

#### Especificaciones Técnicas

- **Tipo**: Multi-output Regression
- **Arquitectura**: 
  - Capa de entrada: 37 características
  - Capa oculta 1: 128 neuronas
  - Capa oculta 2: 64 neuronas
  - Capa oculta 3: 32 neuronas
  - Capa de salida: 3 neuronas (PPG, RPG, APG)
- **Activación**: ReLU
- **Optimizador**: Adam
- **Regularización**: L2 (alpha=0.001)
- **Early Stopping**: Activado (detiene si no hay mejora en 50 iteraciones)

### Rendimiento del Modelo

#### PPG (Puntos por Partido)
- **R² Score**: 0.9608 (96.08%) ⭐ Excelente
- **RMSE**: 0.1743
- **MAE**: 0.1556

#### RPG (Rebotes por Partido)
- **R² Score**: 0.7357 (73.57%) ✅ Bueno
- **RMSE**: 0.3683
- **MAE**: 0.2824

#### APG (Asistencias por Partido)
- **R² Score**: 0.8514 (85.14%) ⭐ Muy Bueno
- **RMSE**: 0.2401
- **MAE**: 0.2066

### Uso del Modelo

#### Cargar y usar el modelo entrenado

```python
import pandas as pd
import joblib
import json

# Cargar modelo
model = joblib.load('modelo_red_neuronal_nba.pkl')

# Cargar información del modelo
with open('info_modelo.json', 'r') as f:
    model_info = json.load(f)

# Cargar datos normalizados
df = pd.read_csv('Datasets/nba_data_scaled.csv')

# Preparar características (excluir variables objetivo e identificadores)
feature_cols = model_info['feature_columns']
X = df[feature_cols]

# Realizar predicciones
predictions = model.predict(X)

# predictions es un array de forma (n_samples, 3)
# predictions[:, 0] = PPG predicho
# predictions[:, 1] = RPG predicho
# predictions[:, 2] = APG predicho
```

## 📈 Interpretación de Resultados

### Resumen de Predicciones

- **Total de predicciones**: 50 jugadores
- **Datos normalizados**: Los valores están en escala normalizada
- **Sin sesgo sistemático**: El modelo no muestra sesgo hacia sobreestimar o subestimar

### Análisis por Variable

#### PPG - Excelente Predicción (96% precisión)
- El modelo explica el 96% de la varianza en puntos por partido
- Errores muy pequeños (MAE = 0.16)
- Muy confiable para análisis y proyecciones

#### APG - Muy Buena Predicción (85% precisión)
- El modelo explica el 85% de la varianza en asistencias
- Errores moderados pero aceptables (MAE = 0.21)
- Alta confianza en las predicciones

#### RPG - Buena Predicción (74% precisión)
- El modelo explica el 74% de la varianza en rebotes
- Mayor variabilidad en errores (MAE = 0.28)
- Confiable para estimaciones generales

### Archivos de Análisis

- `INTERPRETACION_PREDICCIONES.md`: Análisis detallado de las predicciones
- `predicciones_nba.csv`: Predicciones completas con errores
- `importancia_caracteristicas.csv`: Importancia de cada característica
- `interpretacion_predicciones/`: 5 gráficos de análisis

## 📋 Archivos Principales

### Datasets
- `Datasets/nba_player_stats.csv`: Dataset original de Kaggle
- `Datasets/nba_data_processed.csv`: Dataset procesado con nuevas características
- `Datasets/nba_data_scaled.csv`: Dataset normalizado para machine learning

### Modelo
- `modelo_red_neuronal_nba.pkl`: Modelo entrenado (usar con joblib)
- `info_modelo.json`: Metadatos y configuración del modelo
- `importancia_caracteristicas.csv`: Importancia de características

### Resultados
- `predicciones_nba.csv`: Predicciones para todos los jugadores
- `entrenamiento_modelo.log`: Log del proceso de entrenamiento

### Documentación
- `README.md`: Este archivo - documentación principal
- `README_RED_NEURONAL.md`: Documentación específica del modelo
- `INTERPRETACION_PREDICCIONES.md`: Análisis detallado de predicciones
- `Referencia_Dataset.txt`: Referencia del origen del dataset

## 💡 Ejemplo de Uso Completo

```python
import pandas as pd
import joblib
import numpy as np
from sklearn.metrics import r2_score, mean_squared_error, mean_absolute_error

# 1. Cargar modelo entrenado
model = joblib.load('modelo_red_neuronal_nba.pkl')

# 2. Cargar datos
df = pd.read_csv('Datasets/nba_data_scaled.csv')

# 3. Preparar datos
target_vars = ['PPG', 'RPG', 'APG']
exclude_cols = ['NAMES', 'SEASON', 'TM'] + target_vars
feature_cols = [col for col in df.select_dtypes(include=[np.number]).columns 
                if col not in exclude_cols]

X = df[feature_cols]
y = df[target_vars]

# 4. Realizar predicciones
predictions = model.predict(X)

# 5. Evaluar modelo
for idx, var in enumerate(target_vars):
    r2 = r2_score(y[var], predictions[:, idx])
    rmse = np.sqrt(mean_squared_error(y[var], predictions[:, idx]))
    mae = mean_absolute_error(y[var], predictions[:, idx])
    
    print(f"{var}:")
    print(f"  R² Score: {r2:.4f}")
    print(f"  RMSE: {rmse:.4f}")
    print(f"  MAE: {mae:.4f}")
```

## 🛠️ Requisitos

### Python
- Python 3.8 o superior

### Dependencias Principales
- `pandas >= 2.0.0`: Manipulación de datos
- `numpy >= 1.24.0`: Operaciones numéricas
- `scikit-learn >= 1.3.0`: Machine learning
- `matplotlib >= 3.7.0`: Visualizaciones
- `seaborn >= 0.12.0`: Visualizaciones estadísticas
- `scipy >= 1.10.0`: Funciones científicas
- `joblib >= 1.3.0`: Guardar/cargar modelos
- `jupyter >= 1.0.0`: Para usar los notebooks (opcional)

### Instalación de Dependencias

```bash
pip install -r requirements.txt
```

## 📝 Notas Importantes

### Sobre los Datos
- Los datos están **normalizados** usando `StandardScaler`
- Los valores de predicción están en escala normalizada (aproximadamente entre -2 y +2)
- Para interpretar valores en escala original, sería necesario desnormalizar

### Limitaciones
- **Tamaño de muestra**: 50 jugadores (puede limitar la generalización)
- **Temporalidad**: Datos de una temporada específica (2024-25)
- **Contexto**: El modelo no captura factores contextuales del juego (lesiones, cambios de equipo, etc.)

### Mejoras Futuras
- Recolectar más datos de múltiples temporadas
- Agregar características físicas (altura, peso, envergadura)
- Incluir datos contextuales (posición, estilo de equipo)
- Implementar validación cruzada
- Probar arquitecturas más profundas

## 📚 Recursos Adicionales

- **Dataset Original**: [Kaggle - NBA 2025 Score](https://www.kaggle.com/datasets/jockeroika/nba-2025-score)
- **Documentación del Modelo**: Ver `README_RED_NEURONAL.md`
- **Análisis de Predicciones**: Ver `INTERPRETACION_PREDICCIONES.md`

## 🤝 Contribuciones

Este es un proyecto de análisis y machine learning. Siéntete libre de:
- Mejorar el modelo
- Agregar más características
- Optimizar hiperparámetros
- Agregar visualizaciones
- Mejorar la documentación

## 📄 Licencia

Este proyecto es para fines educativos y de análisis. El dataset original pertenece a Kaggle y su autor.

---

**Desarrollado para análisis de estadísticas NBA usando Machine Learning** 🏀🤖
