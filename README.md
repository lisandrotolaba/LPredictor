# LPredictor

Aplicación web que predice la nota de un examen en función de las horas de estudio utilizando un modelo de Machine Learning basado en regresión lineal.

---

## Demo

👉 https://lpredictor.com

---

## 🎯 Objetivo

El objetivo del proyecto es demostrar el ciclo completo de un proyecto de Machine Learning:

- Análisis de datos
- Entrenamiento de modelo
- Evaluación de métricas
- Despliegue en una aplicación web

---

## 🧪 Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Django
- HTML / CSS

---

## 📊 Modelo de Machine Learning

Se utilizó un modelo de **Regresión Lineal Simple** para predecir la nota de un estudiante en base a las horas de estudio.

### Variables
- **Input:** Horas de estudio (1 - 10)
- **Output:** Nota estimada (0 - 100)

### Métricas obtenidas
- **R²:** ~0.97
- **RMSE:** ~4 puntos

📌 El modelo logra explicar aproximadamente el 97% de la variabilidad de las notas.

---

## 📈 Análisis de datos

Se observó una relación lineal positiva entre las horas de estudio y la nota obtenida, lo que justificó el uso de regresión lineal.

📌 Ver notebook completo:  
👉 `notebooks/regresion_notas.ipynb`

---

## 🌐 Aplicación Web

El modelo fue integrado en una aplicación web desarrollada con Django.

### Funcionalidades
- Ingreso de horas de estudio
- Validación de rango (1 a 10)
- Predicción en tiempo real
- Interfaz en modo oscuro
