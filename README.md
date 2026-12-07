# Detección de Correos Spam mediante Machine Learning (Escenario 7)

Proyecto final individual de la materia **Tecnologías Emergentes** — enfoque integral aplicando **Aprendizaje Supervisado**, **Aprendizaje No Supervisado** y **Aprendizaje por Refuerzo** sobre un mismo dataset de correos electrónicos.

- **Estudiante:** Mateo Alejandro Valeriano Sánchez
- **Materia:** Tecnologías Emergentes
- **Docente:** Ing. Efraín Luna Mamani
- **Escenario:** 7 — Detección de correos spam

---

## Enfoques Implementados

1. **Aprendizaje Supervisado — Regresión Logística** (`notebooks/03_supervised_model.ipynb`)
   - Clasificación binaria (`ham` vs. `spam`) evaluada mediante matriz de confusión, *Accuracy*, *Precision*, *Recall*, *F1-Score* y *ROC-AUC*.
   - Análisis crítico de *data leakage* (`x_spam_score`) y sesgo sintético (`num_urls`).
2. **Aprendizaje No Supervisado — DBSCAN** (`notebooks/04_unsupervised_model.ipynb`)
   - Agrupamiento basado en densidad sin utilizar la etiqueta `label` durante el entrenamiento.
   - Selección justificada de `eps` (gráfica *k-distance*) y `min_samples`, evaluación con *Silhouette Score*, perfilamiento de clústeres y análisis de ruido/atípicos.
3. **Aprendizaje por Refuerzo — SARSA** (`notebooks/05_reinforcement_learning.ipynb`)
   - Entorno simulado de filtrado de correos construido a partir del dataset real.
   - Agente *on-policy* SARSA que decide entre 3 acciones: **Entregar**, **Enviar a cuarentena** y **Bloquear**, con función de recompensas asimétrica (penalización severa por bloquear correos legítimos).

---

## Estructura del Repositorio

```text
repositorio-TI26-Valeriano/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                        # Dataset original sin modificar (ver data/raw/README.md)
│   └── processed/                  # Datasets limpios y transformados generados por 02_preprocessing.ipynb
├── notebooks/
│   ├── 01_EDA.ipynb                # Análisis exploratorio de datos
│   ├── 02_preprocessing.ipynb      # Limpieza, imputación, feature engineering, encoding y escalado
│   ├── 03_supervised_model.ipynb   # Regresión Logística
│   ├── 04_unsupervised_model.ipynb # DBSCAN
│   ├── 05_reinforcement_learning.ipynb # Entorno simulado + agente SARSA
│   └── 06_model_comparison.ipynb   # Comparación integral de los 3 paradigmas
└── docs/
    ├── informe_final.pdf           # Informe técnico con marco teórico, fórmulas y resultados
    └── presentacion.pdf            # Diapositivas para defensa oral
```

---

## Dataset

- **Fuente:** [SPAM + Genuine, Mail contents dataset (Kaggle)](https://www.kaggle.com/datasets/isuranga/spam-genuine-mail-contents-dataset)
- **Archivo:** `data/raw/email_dataset_100k.csv`
- **Dimensiones:** 100.000 registros (50.000 legítimos / 50.000 spam) y 30 columnas originales (texto, metadatos, encabezados de autenticación SPF/DKIM/DMARC, comportamiento y adjuntos).
- Los archivos CSV pesados están excluidos del control de versiones en `.gitignore`; consulta `data/raw/README.md` para ubicar el archivo localmente.

---

## Instalación y Ejecución

```bash
# 1. Crear y activar entorno virtual
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Ejecutar los notebooks en orden (01 -> 06)
jupyter notebook notebooks/
```

---

## Resumen de Resultados Principales

| Paradigma | Modelo | Resultado Clave (Test / Muestra) |
| :--- | :--- | :--- |
| **Supervisado** | Regresión Logística (`C=10.0`, 5-fold CV) | Accuracy: `99.99%` · F1: `0.9998` · ROC-AUC: `1.0000` (sin `x_spam_score` ni `num_urls`) |
| **No Supervisado** | DBSCAN (`eps=1.42`, `min_samples=15`, PCA 6) | `12` clústeres · `1.94%` ruido · Silhouette: `0.2747` (campañas puras de spam y validación *atípico ≠ spam*) |
| **Refuerzo** | SARSA *on-policy* (`96` estados, `3` acciones) | `+420.67` pts / 100 correos · `90.20%` ham entregado · solo `1.07%` ham bloqueado · `91.38%` spam interceptado |

