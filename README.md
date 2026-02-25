# 📊 Análisis de Performance Comercial
## Ventas, Clientes y Marketing — Python & Pandas

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.2-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualización-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Estadístico-9b59b6)
![Status](https://img.shields.io/badge/Status-Completado-brightgreen)

---

## 🎯 Descripción del Proyecto

Análisis exploratorio de datos (EDA) completo sobre el rendimiento
comercial de una tienda, integrando 3 fuentes de datos: ventas,
clientes y campañas de marketing.

El objetivo es responder preguntas clave del negocio:

- ¿Qué productos generan más ingresos?
- ¿Qué categorías tienen mejor performance?
- ¿Cómo evolucionan las ventas mes a mes?
- ¿Existen productos con ingresos atípicos (outliers)?
- ¿Qué clientes son los más valiosos?

---

## 🔍 Datasets Analizados

| Dataset | Registros | Columnas | Descripción |
|---|---|---|---|
| ventas.csv | 3,035 | 6 | Transacciones con producto, precio, cantidad y fecha |
| clientes.csv | 567 | 5 | Información de clientes del negocio |
| marketing.csv | 90 | 6 | Campañas y acciones de marketing |

---

## 📈 Hallazgos Principales

### 🏆 Productos
- **Lámpara de Mesa** lidera en ingresos totales con $82,276
- **Auriculares** es el segundo producto más rentable con $74,175
- **Candelabro** y **Tablet** son los de menor performance

### 📦 Categorías
- **Electrodomésticos** y **Decoración** concentran
  la mayor parte de los ingresos
- La distribución entre categorías es relativamente
  equilibrada

### 📅 Tendencia Temporal
- Las ventas muestran variaciones mensuales claras
  a lo largo del año 2024
- El ticket promedio se mantiene estable entre meses

### 📊 Outliers Detectados
Se identificaron **7 productos** con ingresos fuera
del rango normal (IQR):

| Producto | Ingreso | Tipo |
|---|---|---|
| Lámpara de Mesa | $82,276 | Outlier superior ⬆️ |
| Auriculares | $74,175 | Outlier superior ⬆️ |
| Microondas | $72,562 | Outlier superior ⬆️ |
| Cafetera | $59,607 | Outlier superior ⬆️ |
| Candelabro | $11,128 | Outlier inferior ⬇️ |
| Heladera | $25,736 | Outlier inferior ⬇️ |
| Tablet | $25,856 | Outlier inferior ⬇️ |

### 💰 Estadísticas de Ingresos
```
Media              : $48,903
Mediana            : $48,140
Desviación Estándar: $13,265
Rango              : $71,147
Q1                 : $45,601
Q3                 : $51,092
IQR                : $5,491
```

---

## 📊 Visualizaciones Generadas

| Visualización | Descripción |
|---|---|
| 01_ingresos_producto.png | Top 10 productos por ingreso y precio promedio |
| 02_categorias.png | Ingresos, participación y unidades por categoría |
| 03_tendencia_temporal.png | Evolución mensual de ingresos, transacciones y ticket |
| 04_clientes.png | Distribución y segmentación de clientes |
| 05_outliers.png | Detección de productos atípicos con IQR |

---

## 🎯 Recomendaciones de Negocio

**1. Potenciar los productos estrella**
Lámpara de Mesa y Auriculares concentran los mayores
ingresos. Se recomienda aumentar stock, visibilidad
y campañas de marketing enfocadas en estos productos.

**2. Revisar productos de baja performance**
Candelabro ($11,128) y Heladera ($25,736) están
muy por debajo del promedio. Evaluar si conviene
ajustar precios, mejorar su comunicación o discontinuarlos.

**3. Analizar estacionalidad**
Los picos y valles mensuales sugieren patrones
estacionales. Planificar stock y campañas según
los meses de mayor demanda.

**4. Segmentar clientes por valor**
Con 567 clientes registrados, implementar una
segmentación RFM (Recencia, Frecuencia, Monto)
permitiría identificar a los clientes más valiosos
y personalizar las acciones de marketing.

---

## 📁 Estructura del Proyecto
```
analisis_performance_comercial/
│
├── 📂 dataset/
│   ├── raw/
│   │   ├── ventas.csv
│   │   ├── clientes.csv
│   │   └── marketing.csv
│   └── processed/
│       ├── ventas_clean.csv
│       ├── clientes_clean.csv
│       └── marketing_clean.csv
│
├── 📂 outputnts/
│   └── figures/
│       ├── visualizacion_01_ingresos_producto.png
│       ├── visualizacion_02_categorias.png
│       ├── visualizacion_03_tendencia_temporal.png
│       ├── visualizacion_04_clientes.png
│       └── visualizacion_05_outliers.png
│
├── Entrega_final_Villagra_Jorge_Matias.ipynb
├── requirements.txt
└── README.md
```

---

## 🚀 Cómo Ejecutar el Proyecto

### 1. Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/analisis-performance-comercial.git
cd analisis-performance-comercial
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecutar el notebook
```bash
jupyter notebook Entrega_final_Villagra_Jorge_Matias.ipynb
```

---

## 🛠️ Stack Tecnológico

| Categoría | Tecnología |
|---|---|
| Lenguaje | Python 3.13 |
| Manipulación de datos | Pandas, NumPy |
| Visualización | Matplotlib, Seaborn |
| Entorno | Jupyter Notebook, VS Code |
| Datos | CSV (ventas, clientes, marketing) |

---

## 👤 Autor

**Matías Villagra**
- 📊 Analista de Datos en formación
- 🔗 Experiencia en logística y supply chain
- 🐙 GitHub: [TU_USUARIO]
- 📍 Argentina

---

## 📄 Licencia

Proyecto desarrollado  Los datos utilizados son sintéticos con fines educativos.
