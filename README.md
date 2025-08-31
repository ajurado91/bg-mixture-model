# Reproducción y Análisis de la Distribución Binomial-Geométrica (BG)

## Descripción del Proyecto

Este repositorio contiene un análisis estadístico que reproduce y extiende los hallazgos del artículo sobre la **Distribución Binomial-Geométrica (BG)**. El proyecto se estructura en dos partes principales:

1. **Replicación del Paper:** Se implementa desde cero la distribución BG, se validan sus propiedades matemáticas y se demuestra el proceso de estimación por Máxima Verosimilitud (MLE) utilizando datos sintéticos diseñados para este fin.
2. **Estudio de Caso:** Se aplica el modelo BG a un conjunto de datos real y clásico de la literatura biométrica (`grouseticks`) para evaluar su rendimiento en un escenario práctico. Además, se compara su bondad de ajuste con la de modelos alternativos y más establecidos, como la **Distribución Binomial Negativa (NB)**.

El objetivo es ofrecer una guía práctica y reproducible sobre cómo implementar, validar y aplicar un nuevo modelo estadístico, destacando tanto sus fortalezas teóricas como sus limitaciones prácticas.

## Objetivos Clave

- Implementar en Python las funciones matemáticas de la distribución BG (PMF, CDF, Log-Verosimilitud).
- Validar el método de estimación MLE con datos simulados que cumplan el supuesto de sobredispersión.
- Realizar un Análisis Exploratorio de Datos (EDA) en un conjunto de datos real para justificar la necesidad de modelos de conteo avanzados.
- Comparar cuantitativamente el ajuste del modelo BG frente a la Binomial Negativa en un caso de estudio real.

## Estructura del Repositorio

El proyecto está organizado de la siguiente manera para facilitar su navegación y uso:

```
.
├── data/
│   ├── biomedical_simulated_data.csv # Datos sintéticos para la validación del modelo BG
│   └── grouseticks.csv               # Datos reales para el estudio de caso
│
├── notebooks/
│   ├── 01_paper_replication.ipynb    # Implementación y validación del modelo BG
│   └── 02_grouseticks_case_study.ipynb # Estudio de caso comparando BG vs NB
│
└── README.md                         # Este archivo
```

- **`data/`**: Contiene los archivos CSV necesarios para ejecutar los cuadernos.
- **`notebooks/`**: Contiene los cuadernos de Jupyter con todo el código, análisis y visualizaciones.

## Metodología Estadística

- **Distribución Binomial-Geométrica (BG):** Modelo principal de estudio, diseñado para datos de conteo con sobredispersión.
- **Modelos de Comparación:** Distribución Binomial Negativa (NB) y Geométrica.
- **Inferencia:** Estimación de parámetros mediante el método de **Máxima Verosimilitud (MLE)**.
- **Criterio de Bondad de Ajuste:** Se utiliza la **Log-Verosimilitud Negativa (-logL)** como métrica para comparar el rendimiento de los modelos. Un valor más bajo indica un mejor ajuste.

## Instalación y Configuración

Para ejecutar este proyecto en tu máquina local, sigue estos pasos:

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/ajurado91/bg-mixture-model.git
   cd bg-mixture-model
   ```

2. **Crea un entorno virtual (recomendado):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows usa: venv\Scripts\activate
   ```

3. **Instala las dependencias:**
   Se requiere Python 3.x y las siguientes librerías. Puedes instalarlas usando `pip`:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyterlab
   ```

## Cómo Ejecutar los Cuadernos

Una vez configurado el entorno, inicia Jupyter Lab:

```bash
jupyter lab
```

Navega a la carpeta `notebooks/` y ejecuta los cuadernos en el siguiente orden para seguir la progresión lógica del análisis:

### 1. 01_paper_replication.ipynb

Este cuaderno se enfoca en la replicación directa del paper:

- **Objetivo:** Implementar y validar el modelo BG.
- **Datos utilizados:** `data/biomedical_simulated_data.csv`.
- **Proceso:**
  - Define las funciones matemáticas del modelo BG.
  - Visualiza la forma teórica de la distribución.
  - Aplica el estimador MLE a datos sintéticos sobredispersos para confirmar que el ajuste funciona correctamente.
- **Resultado esperado:** Una demostración de que el código implementa fielmente el modelo y que el método de estimación es robusto bajo las condiciones adecuadas.

### 2. 02_grouseticks_case_study.ipynb

Este cuaderno aplica el modelo a un problema del mundo real y lo compara con otras alternativas.

- **Objetivo:** Evaluar el rendimiento del modelo BG en un caso de estudio y compararlo con la Binomial Negativa.
- **Datos utilizados:** `data/grouseticks.csv`.
- **Proceso:**
  - Realiza un análisis exploratorio de los datos para identificar heterogeneidad y sobredispersión.
  - Ajusta los modelos BG y NB a los datos de cada ubicación geográfica.
  - Genera gráficos comparativos para una evaluación visual del ajuste.
  - Presenta una tabla final con los valores de -logL para determinar objetivamente el mejor modelo.
- **Resultado esperado:** Una conclusión basada en datos sobre qué modelo se ajusta mejor al conjunto de datos de grouseticks.

## Resumen de Resultados

- **Validación del Modelo BG:** El cuaderno `01_paper_replication.ipynb` confirma que nuestra implementación del modelo BG y su estimador MLE son correctos y funcionan como se espera cuando se aplican a datos con sobredispersión.

- **Comparación de Modelos:** El análisis en `02_grouseticks_case_study.ipynb` revela que, para el conjunto de datos grouseticks, la Distribución Binomial Negativa (NB) proporciona un ajuste consistentemente superior al de la Distribución Binomial-Geométrica, según el criterio de -log-likelihood. Aunque el modelo BG es una alternativa teórica válida, en este caso práctico, el modelo NB resulta ser más efectivo.

## Fuentes de Datos

- **biomedical_simulated_data.csv:** Este es un conjunto de datos sintético, generado específicamente para este proyecto con el fin de demostrar las propiedades de la distribución BG en un entorno controlado.

- **grouseticks.csv:** Estos datos provienen del paquete lme4 de R y se basan en el estudio de Elston et al. (2001) sobre el número de garrapatas en polluelos de urogallo rojo.
  
  **Cita Original:** Elston, D. A., Moss, R., Boulinier, T., Arrowsmith, C., & Lambin, X. (2001). Analysis of aggregation, a worked example: Numbers of ticks on red grouse chicks. Parasitology, 122(5), 563–569. doi:10.1017/S0031182001007740

## Autor

**Abraham Jurado Aguilera**  
📧 abrahamjurado@outlook.com  
🐙 [GitHub](https://github.com/ajurdo91)
