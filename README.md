# 📊 Análisis Estadístico de Ventas

## 📌 Descripción

Este proyecto presenta un análisis estadístico descriptivo completo aplicado a un dataset de ventas de 20 productos. Combina dos enfoques complementarios: la resolución conceptual paso a paso como se realizaría en un examen de estadística, y la validación mediante programación en Python.

El análisis parte de un ejercicio académico como punto de partida, pero va más allá del enunciado original incorporando visualizaciones, análisis de dispersión avanzado y comparación con la distribución normal teórica.

---

## 🎯 Objetivos

- Construir una tabla de frecuencias completa
- Calcular medidas de tendencia central: media, mediana y moda
- Calcular medidas de dispersión: varianza, desviación estándar, coeficiente de variación y variación porcentual
- Determinar si la muestra es homogénea o heterogénea
- Visualizar la distribución de los datos mediante gráficos
- Comparar la distribución real con una distribución normal teórica

---

## 🧠 Metodología

El análisis se desarrolla en dos enfoques complementarios dentro del mismo notebook:

### 🔹 Enfoque conceptual
Se construye una tabla de frecuencias completa y se resuelven todas las medidas estadísticas a mano, con fórmulas y desarrollo paso a paso, tal como se realizaría en un examen de estadística.

### 🔹 Enfoque programático
Se implementan funciones en Python para automatizar los cálculos y validar los resultados obtenidos en el enfoque conceptual.

---

## 📊 Análisis realizado

Se trabaja sobre la columna `Sub Total Bruto (sin Impuestos)` del dataset de ventas.

### Tabla de frecuencias
- Frecuencia absoluta (fᵢ)
- Frecuencia relativa (frᵢ)
- Frecuencia relativa porcentual (fr%ᵢ)
- Frecuencia acumulada (Fᵢ)
- Frecuencia acumulada porcentual (F%ᵢ)

### Medidas de tendencia central
- **Media aritmética ponderada:** 10,18 — promedio ponderado de la posición de los productos según sus frecuencias de venta
- **Mediana:** Producto_10 — posición central N/2 = 53.622, primera frecuencia acumulada que la supera: 59.502
- **Moda:** Producto_10 — producto con mayor frecuencia absoluta (9.322)

### Medidas de dispersión
- **Varianza:** 33,11
- **Desviación estándar:** 5,75
- **Coeficiente de variación:** 0,565
- **Variación porcentual:** 56,5% — al superar el 20%, el promedio no es representativo de la muestra. La muestra es **heterogénea**.

---

## 📈 Visualización

### Distribución de ventas por producto
Histograma de frecuencias absolutas con línea de la media por producto, que permite identificar qué productos están por encima y por debajo del promedio.

![Distribución de ventas por producto](Images/grafico_1.png)

### Ojiva — Frecuencia acumulada
Curva que muestra la progresión acumulada de las ventas y permite identificar en qué punto se alcanza el 50% del total.

![Ojiva frecuencia acumulada](Images/grafico_2.png)

### Comparación con distribución normal
Contraste entre la distribución real de ventas y una curva de distribución normal teórica, que permite visualizar la heterogeneidad y asimetría de los datos.

![Comparación con distribución normal](Images/grafico_3.png)

---

## 💡 Conclusión

El análisis confirma que la distribución de ventas es **heterogénea** con una **alta dispersión** entre productos. La media no es representativa de la muestra ya que la variación porcentual supera ampliamente el 20%. La comparación con la distribución normal teórica evidencia que los datos no siguen una forma simétrica, con picos y caídas abruptas que reflejan una demanda irregular entre productos.

---

## 🛠 Tecnologías utilizadas

- Python 3
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook

---

## 📦 Estructura del proyecto

```
Estadistica_Descriptiva_Ventas/
│
├── README.md
├── estadistica_descriptiva_ventas.ipynb
├── Images/
│   ├── grafico_1.png
│   ├── grafico_2.png
│   └── grafico_3.png
└── Data/
    └── datos_ventas.csv
```

---

## ▶️ Cómo ejecutarlo

1. Clonar el repositorio
2. Asegurarse de que el CSV esté en la carpeta `Data/`
3. Instalar las dependencias:
```bash
pip install pandas matplotlib scipy
```
4. Abrir el notebook en VS Code o Jupyter y ejecutar todas las celdas
