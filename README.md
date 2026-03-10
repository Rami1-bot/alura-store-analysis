# 📊 Alura Store Performance Analysis

Análisis exploratorio de datos para evaluar el rendimiento de las tiendas de **Alura Store** y determinar cuál debería ser vendida para financiar un nuevo emprendimiento.

Este proyecto aplica **técnicas de análisis de datos y visualización en Python** para identificar patrones de desempeño en diferentes tiendas y apoyar la toma de decisiones estratégicas basada en datos.

---

## 🎯 Objetivo del Proyecto

El objetivo principal es identificar cuál de las **4 tiendas presenta el menor rendimiento general**, considerando múltiples indicadores de negocio.

Las métricas analizadas incluyen:

* 💰 **Ingresos totales**
* ⭐ **Valoraciones de clientes**
* 🚚 **Costos de envío**
* 🛍 **Categorías de productos**
* 📦 **Productos más vendidos**

Con base en estos indicadores se genera una **recomendación objetiva basada en datos** para determinar qué tienda debería venderse.

---

## 🧠 Metodología de Análisis

El proyecto sigue un flujo típico de trabajo en **Data Science**:

1. **Carga de datos**
2. **Exploración inicial del dataset**
3. **Limpieza y preparación de datos**
4. **Análisis de ingresos por tienda**
5. **Análisis de categorías de productos**
6. **Análisis de valoraciones de clientes**
7. **Análisis de costos de envío**
8. **Visualización de datos**
9. **Generación de conclusiones y recomendación final**

Este proceso permite transformar datos brutos en **información útil para la toma de decisiones**.

---

## 📁 Dataset

El dataset contiene información de ventas de **cuatro tiendas** e incluye variables como:

* Producto
* Categoría
* Precio
* Costo de envío
* Valoración del cliente
* Ubicación geográfica
* Fecha de compra

Cada tienda es analizada de forma individual para comparar su desempeño en diferentes dimensiones del negocio.

---

## 📊 Visualizaciones Generadas

Durante el análisis se generaron diferentes gráficos para comprender mejor el comportamiento de los datos.

### 📈 Ingresos por tienda

Gráfico de barras que compara el ingreso total generado por cada tienda.

### ⭐ Valoraciones vs costos de envío

Comparación entre el nivel de satisfacción del cliente y los costos logísticos.

### 🛍 Distribución de categorías

Gráfico circular que muestra las categorías de productos más vendidas.

### 📦 Productos más vendidos

Identificación de los productos con mayor volumen de ventas en cada tienda.

---

## 🧮 Modelo de Evaluación

Para realizar una comparación objetiva se construyó un **modelo de puntuación ponderada** basado en tres métricas clave:

| Métrica                | Peso |
| ---------------------- | ---- |
| Ingresos               | 40%  |
| Valoración de clientes | 35%  |
| Costo de envío         | 25%  |

Este modelo permite generar un **ranking de desempeño de las tiendas** basado en múltiples indicadores.

---

## 🏆 Resultado del Análisis

El análisis permitió identificar la tienda con **menor rendimiento global**, considerando:

* Nivel de ingresos
* Satisfacción de los clientes
* Eficiencia en costos logísticos

Con base en estos resultados se realiza una **recomendación basada en datos** para determinar qué tienda debería venderse para financiar un nuevo proyecto empresarial.

---

## 🛠 Tecnologías Utilizadas

Este proyecto fue desarrollado utilizando las siguientes herramientas:

* 🐍 **Python**
* 📊 **Pandas** (análisis de datos)
* 📉 **Matplotlib** (visualización)
* 📓 **Jupyter Notebook**
* ☁ **Google Colab**

---

## 📂 Estructura del Proyecto

```
alura-store-analysis
│
├── AluraStoreAnalysis.ipynb
├── graficos
│   ├── ingresos_por_tienda.png
│   ├── valoraciones_vs_envios.png
│   ├── distribucion_categorias.png
│   └── top_productos.png
│
└── README.md
```

---

## 🚀 Cómo Ejecutar el Proyecto

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/Rami1-bot/alura-store-analysis.git
```

### 2️⃣ Instalar dependencias

```bash
pip install pandas matplotlib
```

### 3️⃣ Ejecutar el notebook

Abrir el archivo:

```
AluraStoreAnalysis.ipynb
```

en **Jupyter Notebook** o **Google Colab**.

---

## 👨‍💻 Autor

Proyecto desarrollado por:

**Rami1-bot**

Estudiante de **Ingeniería de Sistemas** interesado en:

* Data Science
* Inteligencia Artificial
* Análisis de datos

---

## ⭐ Contribuciones

Si deseas mejorar este proyecto puedes:

* Agregar más visualizaciones
* Implementar modelos predictivos
* Analizar tendencias temporales
* Aplicar técnicas de Machine Learning
