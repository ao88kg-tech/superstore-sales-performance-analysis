# Análisis de Desempeño de Ventas

## Descripción del Proyecto

Este proyecto analiza el desempeño comercial de una empresa utilizando datos históricos de ventas, ganancias, productos y regiones.

El objetivo es identificar los principales impulsores de ingresos y rentabilidad, detectar oportunidades de mejora y generar recomendaciones basadas en datos para apoyar la toma de decisiones estratégicas.

---

## Pregunta de Negocio

**¿Cuáles son los principales factores que impulsan las ventas y la rentabilidad de la empresa?**

---

## Dataset

Se utilizó el conjunto de datos **Sample Superstore Dataset**, que contiene información sobre pedidos, clientes, productos, ventas, descuentos y ganancias.

Variables principales:

* Región
* Categoría
* Subcategoría
* Producto
* Ventas
* Ganancias
* Cantidad
* Fechas de pedido y envío

---

## Herramientas Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Metodología

1. Inspección y validación de datos.
2. Conversión y tratamiento de variables de fecha.
3. Cálculo de indicadores clave de desempeño (KPIs).
4. Análisis exploratorio de ventas y ganancias.
5. Creación de visualizaciones.
6. Generación de insights y recomendaciones de negocio.

---

## Indicadores Clave (KPIs)

* Ventas Totales: $2,297,200.86
* Ganancia Total: $286,397.02
* Pedidos Totales: 5,009

---

## Principales Hallazgos

### 1. La región West lidera las ventas

West generó el mayor volumen de ventas, seguida por East. South presentó el desempeño más bajo.

### 2. Technology es la categoría más rentable

Technology produjo la mayor ganancia del negocio, seguida por Office Supplies.

### 3. Furniture presenta menor rentabilidad

A pesar de generar ventas, la categoría Furniture muestra márgenes significativamente más bajos.

### 4. Las ventas muestran crecimiento en el tiempo

Se observan tendencias positivas y picos importantes de ventas durante ciertos periodos.

### 5. Un grupo reducido de productos concentra gran parte de los ingresos

Algunos productos generan una proporción considerable de las ventas totales de la empresa.

---

## Recomendaciones de Negocio

* Fortalecer estrategias comerciales en regiones con menor desempeño.
* Priorizar categorías con mayor rentabilidad.
* Revisar descuentos y márgenes de Furniture.
* Analizar las causas de los picos de ventas para replicar estrategias exitosas.
* Garantizar disponibilidad de los productos con mejor desempeño.

---

## Visualizaciones

### Ventas por Región

![Ventas por Región](images/sales_by_region.png)

### Ganancia por Categoría

![Ganancia por Categoría](images/profit_by_category.png)

### Ventas Mensuales

![Ventas Mensuales](images/monthly_sales.png)

### Top 10 Productos por Ventas

![Top 10 Productos](images/top_products.png)

---

## Estructura del Proyecto

sales-performance-analysis/

├── images/

├── notebooks/

│ └── sales_performance_analysis.ipynb

├── README.md

└── .gitignore

---

## Autor

Ana Karen Ortega Gómez

Proyecto desarrollado como parte de mi portafolio profesional de Análisis de Datos.
