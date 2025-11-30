# 🤖 Red Neuronal para Predicción de Estadísticas NBA

Documentación completa del modelo de red neuronal entrenado para predecir tres estadísticas clave de jugadores de la NBA:
- **PPG** (Puntos por Partido)
- **RPG** (Rebotes por Partido)  
- **APG** (Asistencias por Partido)

## 📋 Archivos del Modelo

### Archivos Principales
- `NBA_Red_Neuronal.ipynb`: Notebook Jupyter con el código completo de entrenamiento
- `NBA_Predicciones.ipynb`: Notebook para generar predicciones con el modelo entrenado
- `NBA_Interpretacion_Predicciones.ipynb`: Notebook para analizar e interpretar las predicciones
- `modelo_red_neuronal_nba.pkl`: Modelo entrenado (usar con joblib)
- `info_modelo.json`: Metadatos y configuración del modelo
- `importancia_caracteristicas.csv`: Importancia de cada característica utilizada
- `predicciones_nba.csv`: Predicciones generadas para todos los jugadores
- `entrenamiento_modelo.log`: Log completo del proceso de entrenamiento

### Datasets Requeridos
- `Datasets/nba_data_scaled.csv`: Dataset normalizado necesario para entrenar y predecir

## 🚀 Uso del Modelo

### Opción 1: Usar Notebooks Jupyter (Recomendado)

#### 1. Entrenar el Modelo

Abre y ejecuta el notebook `NBA_Red_Neuronal.ipynb`:

```bash
jupyter notebook NBA_Red_Neuronal.ipynb
```

Este notebook:
- Carga el dataset procesado desde `Datasets/nba_data_scaled.csv`
- Divide los datos en entrenamiento (80%) y prueba (20%)
- Entrena una red neuronal con arquitectura (128, 64, 32)
- Evalúa el rendimiento del modelo con métricas detalladas
- Genera 5 visualizaciones de análisis
- Guarda el modelo entrenado y metadatos

#### 2. Generar Predicciones

Abre y ejecuta el notebook `NBA_Predicciones.ipynb`:

```bash
jupyter notebook NBA_Predicciones.ipynb
```

Este notebook:
- Carga el modelo entrenado (`modelo_red_neuronal_nba.pkl`)
- Carga la información del modelo (`info_modelo.json`)
- Realiza predicciones sobre todos los jugadores del dataset
- Guarda los resultados en `predicciones_nba.csv`

#### 3. Interpretar Resultados

Abre y ejecuta el notebook `NBA_Interpretacion_Predicciones.ipynb`:

```bash
jupyter notebook NBA_Interpretacion_Predicciones.ipynb
```

Este notebook:
- Analiza las predicciones generadas
- Calcula métricas de precisión
- Identifica mejores y peores predicciones
- Genera visualizaciones de interpretación
- Proporciona análisis detallado de errores

### Opción 2: Usar Código Python Directo

#### Cargar y Usar el Modelo Entrenado

```python
import pandas as pd
import joblib
import json
import numpy as np

# 1. Cargar modelo entrenado
model = joblib.load('modelo_red_neuronal_nba.pkl')

# 2. Cargar información del modelo
with open('info_modelo.json', 'r', encoding='utf-8') as f:
    model_info = json.load(f)

# 3. Cargar datos normalizados
df = pd.read_csv('Datasets/nba_data_scaled.csv')

# 4. Preparar características
feature_cols = model_info['feature_columns']
X = df[feature_cols].copy()

# 5. Manejar valores faltantes (si los hay)
if X.isnull().sum().sum() > 0:
    X = X.fillna(X.median())

# 6. Realizar predicciones
predictions = model.predict(X)

# 7. Interpretar resultados
# predictions es un array de forma (n_samples, 3)
# predictions[:, 0] = PPG predicho
# predictions[:, 1] = RPG predicho
# predictions[:, 2] = APG predicho

# Agregar predicciones al dataframe
df['PPG_predicho'] = predictions[:, 0]
df['RPG_predicho'] = predictions[:, 1]
df['APG_predicho'] = predictions[:, 2]

print("Predicciones completadas")
print(f"Forma de predicciones: {predictions.shape}")
```

## 🏗️ Arquitectura del Modelo

### Especificaciones Técnicas

- **Tipo**: Multi-output Regression (predice 3 variables simultáneamente)
- **Librería**: scikit-learn MLPRegressor
- **Arquitectura**: 
  - Capa de entrada: **37 características**
  - Capa oculta 1: **128 neuronas**
  - Capa oculta 2: **64 neuronas**
  - Capa oculta 3: **32 neuronas**
  - Capa de salida: **3 neuronas** (PPG, RPG, APG)
- **Activación**: ReLU
- **Optimizador**: Adam
- **Learning Rate**: Adaptativo (inicial: 0.001)
- **Regularización**: L2 (alpha=0.001)
- **Early Stopping**: Activado (detiene si no hay mejora en 50 iteraciones)
- **Validación**: 15% de los datos de entrenamiento para validación temprana
- **Máximo de iteraciones**: 2000
- **Random State**: 42 (para reproducibilidad)

### Características Utilizadas (37 total)

El modelo utiliza las siguientes características:

1. **Estadísticas Básicas**: GP, MPG, SPG, BPG
2. **Porcentajes de Tiro**: FG%, 3P%, FT%, TS%
3. **Tiros de Campo**: FGM, FGA
4. **Triples**: 3PM, 3PA
5. **Tiros Libres**: FTM, FTA
6. **Rebotes**: OREB, DREB, Total_REB
7. **Estadísticas Totales**: MIN, PTS, REB, AST, STL, BLK, TOV, PF
8. **Plus/Minus**: +/-
9. **Métricas Derivadas**: 
   - EFF (Eficiencia = PPG + RPG + APG)
   - PER_simple (Player Efficiency Rating simplificado)
   - FGM_per_game, FGA_per_game
   - 3PM_per_game, 3PA_per_game
   - MIN_per_game
10. **Equipo**: TM_encoded (codificado numéricamente)

## 📊 Rendimiento del Modelo

### Métricas de Evaluación

El modelo se evalúa usando tres métricas principales:
- **R² Score**: Coeficiente de determinación (mide qué tan bien el modelo explica la varianza)
- **RMSE**: Raíz del Error Cuadrático Medio
- **MAE**: Error Absoluto Medio

### Resultados por Variable Objetivo

#### PPG (Puntos por Partido) ⭐ Excelente

**Conjunto de Entrenamiento:**
- R² Score: **0.9490** (94.90%)
- RMSE: **0.2305**
- MAE: **0.0738**

**Conjunto de Prueba:**
- R² Score: **0.9608** (96.08%) ⭐
- RMSE: **0.1743**
- MAE: **0.1556**

**Interpretación**: El modelo explica el **96% de la varianza** en puntos por partido. Excelente rendimiento con errores muy pequeños.

#### RPG (Rebotes por Partido) ✅ Bueno

**Conjunto de Entrenamiento:**
- R² Score: **0.9886** (98.86%)
- RMSE: **0.1114**
- MAE: **0.0466**

**Conjunto de Prueba:**
- R² Score: **0.7357** (73.57%)
- RMSE: **0.3683**
- MAE: **0.2824**

**Interpretación**: El modelo explica el **74% de la varianza** en rebotes. Buen rendimiento, aunque con mayor variabilidad que PPG. La diferencia entre entrenamiento y prueba sugiere cierta variabilidad en la generalización.

#### APG (Asistencias por Partido) ⭐ Muy Bueno

**Conjunto de Entrenamiento:**
- R² Score: **0.9745** (97.45%)
- RMSE: **0.1693**
- MAE: **0.0675**

**Conjunto de Prueba:**
- R² Score: **0.8514** (85.14%) ⭐
- RMSE: **0.2401**
- MAE: **0.2066**

**Interpretación**: El modelo explica el **85% de la varianza** en asistencias. Muy buen rendimiento con errores moderados pero aceptables.

### Métricas Promedio

**Conjunto de Entrenamiento (promedio):**
- R² Score promedio: **0.9707** (97.07%)
- RMSE promedio: **0.1704**
- MAE promedio: **0.0626**

**Conjunto de Prueba (promedio):**
- R² Score promedio: **0.8493** (84.93%)
- RMSE promedio: **0.2609**
- MAE promedio: **0.2149**

### División de Datos

- **Muestras de entrenamiento**: 40 (80%)
- **Muestras de prueba**: 10 (20%)
- **Total de muestras**: 50 jugadores

## 📁 Archivos Generados

### Modelo y Metadatos
- `modelo_red_neuronal_nba.pkl`: Modelo entrenado (usar con `joblib.load()`)
- `info_modelo.json`: Información completa del modelo en formato JSON:
  - Lista de características utilizadas
  - Variables objetivo
  - Configuración del modelo
  - Métricas de rendimiento
  - Número de muestras
- `importancia_caracteristicas.csv`: Importancia de cada característica ordenada de mayor a menor

### Visualizaciones del Modelo
- `visualizaciones_modelo/1_predicciones_vs_real.png`: Gráficos de predicciones vs valores reales para cada variable
- `visualizaciones_modelo/2_residuales.png`: Análisis de residuales (errores)
- `visualizaciones_modelo/3_comparacion_metricas.png`: Comparación de métricas (R², RMSE, MAE) por variable
- `visualizaciones_modelo/4_distribucion_errores.png`: Distribución de errores para cada variable objetivo
- `visualizaciones_modelo/5_importancia_caracteristicas.png`: Top 15 características más importantes

### Visualizaciones de Interpretación
- `interpretacion_predicciones/1_distribucion_errores.png`: Distribución de errores por variable
- `interpretacion_predicciones/2_comparacion_metricas.png`: Comparación visual de métricas
- `interpretacion_predicciones/3_boxplot_errores.png`: Boxplots de errores absolutos
- `interpretacion_predicciones/4_correlacion_errores.png`: Correlación entre errores de diferentes variables
- `interpretacion_predicciones/5_predicciones_vs_reales.png`: Scatter plots con líneas de regresión

### Resultados
- `predicciones_nba.csv`: Predicciones completas con:
  - Valores predichos para PPG, RPG, APG
  - Valores reales (si están disponibles)
  - Errores (real - predicho)
  - Errores absolutos
- `entrenamiento_modelo.log`: Log completo del proceso de entrenamiento

## 💻 Ejemplos de Uso

### Ejemplo 1: Cargar Modelo y Hacer Predicción Simple

```python
import pandas as pd
import joblib
import json

# Cargar modelo
model = joblib.load('modelo_red_neuronal_nba.pkl')

# Cargar información
with open('info_modelo.json', 'r') as f:
    model_info = json.load(f)

# Cargar datos
df = pd.read_csv('Datasets/nba_data_scaled.csv')

# Preparar datos
X = df[model_info['feature_columns']].fillna(df[model_info['feature_columns']].median())

# Predecir
predictions = model.predict(X)

# Mostrar resultados
for i, var in enumerate(model_info['target_variables']):
    print(f"{var}: {predictions[0, i]:.4f}")
```

### Ejemplo 2: Evaluar el Modelo

```python
import pandas as pd
import joblib
import json
import numpy as np
from sklearn.metrics import r2_score, mean_squared_error, mean_absolute_error

# Cargar modelo y datos
model = joblib.load('modelo_red_neuronal_nba.pkl')
with open('info_modelo.json', 'r') as f:
    model_info = json.load(f)

df = pd.read_csv('Datasets/nba_data_scaled.csv')
X = df[model_info['feature_columns']].fillna(df[model_info['feature_columns']].median())
y = df[model_info['target_variables']]

# Predicciones
predictions = model.predict(X)

# Evaluar
for idx, var in enumerate(model_info['target_variables']):
    r2 = r2_score(y[var], predictions[:, idx])
    rmse = np.sqrt(mean_squared_error(y[var], predictions[:, idx]))
    mae = mean_absolute_error(y[var], predictions[:, idx])
    
    print(f"\n{var}:")
    print(f"  R² Score: {r2:.4f}")
    print(f"  RMSE: {rmse:.4f}")
    print(f"  MAE: {mae:.4f}")
```

### Ejemplo 3: Analizar Importancia de Características

```python
import pandas as pd

# Cargar importancia
importance_df = pd.read_csv('importancia_caracteristicas.csv')

# Mostrar top 10
print("Top 10 Características Más Importantes:")
print(importance_df.head(10))

# Visualizar
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
top_10 = importance_df.head(10)
plt.barh(range(len(top_10)), top_10['Importancia'])
plt.yticks(range(len(top_10)), top_10['Característica'])
plt.xlabel('Importancia')
plt.title('Top 10 Características Más Importantes')
plt.gca().invert_yaxis()
plt.tight_layout()
plt.show()
```

## 🔧 Ajuste de Hiperparámetros

Para mejorar el rendimiento del modelo, puedes ajustar los siguientes parámetros en el notebook `NBA_Red_Neuronal.ipynb`:

```python
model_config = {
    'hidden_layer_sizes': (128, 64, 32),  # Cambiar arquitectura
                                          # Ejemplos: (100, 50), (256, 128, 64), (64, 32)
    'learning_rate_init': 0.001,          # Tasa de aprendizaje inicial
                                          # Valores típicos: 0.0001, 0.001, 0.01
    'alpha': 0.001,                       # Regularización L2
                                          # Valores típicos: 0.0001, 0.001, 0.01
    'max_iter': 2000,                     # Máximo de iteraciones
    'validation_fraction': 0.15,          # Fracción para validación temprana
                                          # Valores típicos: 0.1, 0.15, 0.2
    'n_iter_no_change': 50,               # Iteraciones sin mejora antes de parar
    'activation': 'relu',                 # Función de activación
                                          # Opciones: 'identity', 'logistic', 'tanh', 'relu'
    'solver': 'adam',                     # Optimizador
                                          # Opciones: 'lbfgs', 'sgd', 'adam'
    'early_stopping': True,               # Activar/desactivar early stopping
    'random_state': 42                    # Semilla para reproducibilidad
}
```

### Recomendaciones para Ajuste

1. **Arquitectura**: Comenzar con (128, 64, 32) y ajustar según el tamaño del dataset
2. **Learning Rate**: Si el modelo no converge, reducir a 0.0001
3. **Regularización**: Si hay overfitting, aumentar alpha a 0.01
4. **Early Stopping**: Mantener activado para evitar sobreentrenamiento

## 📈 Interpretación de Resultados

### R² Score
- **Cercano a 1 (0.9-1.0)**: El modelo explica muy bien la varianza ⭐ Excelente
- **0.7-0.9**: El modelo explica bien la varianza ✅ Bueno
- **0.5-0.7**: El modelo explica moderadamente la varianza ⚠️ Aceptable
- **Cercano a 0 (<0.5)**: El modelo no explica bien la varianza ❌ Pobre

### RMSE (Raíz del Error Cuadrático Medio)
- **Bajo**: Errores pequeños en las predicciones
- **Alto**: Errores grandes, el modelo necesita mejora
- **Nota**: Los valores están en escala normalizada

### MAE (Error Absoluto Medio)
- **Bajo**: Errores absolutos pequeños
- **Alto**: Errores absolutos grandes
- **Nota**: Los valores están en escala normalizada

### Análisis de Overfitting

Comparar métricas de entrenamiento vs prueba:
- **Si R²_train >> R²_test**: Posible overfitting, aumentar regularización
- **Si R²_train ≈ R²_test**: Buen balance, modelo generaliza bien
- **Si ambos son bajos**: Modelo necesita más datos o mejor arquitectura

## ⚠️ Notas Importantes

### 1. Normalización de Datos

**CRÍTICO**: Los datos de entrada deben estar normalizados exactamente igual que los datos de entrenamiento.

- El modelo fue entrenado con datos normalizados usando `StandardScaler`
- Los valores de predicción están en escala normalizada (aproximadamente entre -2 y +2)
- Para interpretar valores en escala original, necesitarías desnormalizar usando los mismos parámetros del scaler

### 2. Características Requeridas

Asegúrate de que los datos nuevos contengan **todas las 37 características** usadas para entrenar:
- Verificar que todas las columnas en `info_modelo.json['feature_columns']` estén presentes
- El orden no importa, pero los nombres deben coincidir exactamente

### 3. Valores Faltantes

El modelo maneja valores faltantes imputándolos con la mediana:
```python
X = X.fillna(X.median())
```

### 4. Tamaño del Dataset

- **Muestra actual**: 50 jugadores
- **Limitaciones**: Con tan pocas muestras, el modelo puede tener limitaciones en generalización
- **Recomendaciones**:
  - Recolectar más datos de múltiples temporadas
  - Usar validación cruzada (k-fold) para mejor evaluación
  - Considerar técnicas de regularización más fuertes

### 5. Reproducibilidad

El modelo usa `random_state=42` para garantizar resultados reproducibles. Si cambias este valor, los resultados pueden variar.

## 🛠️ Requisitos

### Python
- Python 3.8 o superior

### Dependencias Principales
- `pandas >= 2.0.0`: Manipulación de datos
- `numpy >= 1.24.0`: Operaciones numéricas
- `scikit-learn >= 1.3.0`: Machine learning (MLPRegressor)
- `matplotlib >= 3.7.0`: Visualizaciones
- `seaborn >= 0.12.0`: Visualizaciones estadísticas
- `joblib >= 1.3.0`: Guardar/cargar modelos
- `jupyter >= 1.0.0`: Para usar los notebooks (opcional pero recomendado)

### Instalación

```bash
pip install -r requirements.txt
```

## 📝 Próximos Pasos y Mejoras

### Mejoras Sugeridas

1. **Recolectar más datos**
   - Agregar datos de múltiples temporadas
   - Incluir más jugadores para mejorar la generalización

2. **Feature Engineering**
   - Agregar características físicas (altura, peso, envergadura)
   - Incluir datos contextuales (posición, estilo de equipo)
   - Crear interacciones entre variables

3. **Validación Cruzada**
   - Implementar k-fold cross-validation para mejor evaluación
   - Reducir la variabilidad en las métricas

4. **Optimización de Hiperparámetros**
   - Usar GridSearchCV o RandomizedSearchCV
   - Probar diferentes arquitecturas sistemáticamente

5. **Ensemble Methods**
   - Combinar múltiples modelos (voting, stacking)
   - Mejorar la robustez de las predicciones

6. **Deep Learning Avanzado**
   - Probar TensorFlow/Keras para arquitecturas más complejas
   - Experimentar con diferentes funciones de activación
   - Implementar dropout para regularización

7. **Análisis de Errores**
   - Estudiar casos con mayor error
   - Identificar patrones en los errores
   - Ajustar el modelo para casos específicos

## 📚 Recursos Adicionales

- **Documentación Principal**: Ver `README.md` para información general del proyecto
- **Análisis de Predicciones**: Ver `INTERPRETACION_PREDICCIONES.md` para análisis detallado
- **Dataset**: Ver `README.md` para información sobre el origen del dataset
- **Notebooks**: 
  - `NBA_Red_Neuronal.ipynb`: Código completo de entrenamiento
  - `NBA_Predicciones.ipynb`: Código para generar predicciones
  - `NBA_Interpretacion_Predicciones.ipynb`: Análisis de resultados

## 🔗 Referencias

- **scikit-learn MLPRegressor**: https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPRegressor.html
- **Multi-output Regression**: https://scikit-learn.org/stable/modules/multiclass.html#multiclass

---

**Modelo entrenado y listo para usar** 🏀🤖

Para más información sobre el proyecto completo, consulta el `README.md` principal.
