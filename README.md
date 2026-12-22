# VoltBike | Predicción de devoluciones en comercio electrónico

Proyecto académico de ciencia de datos y aprendizaje automático centrado en identificar pedidos de bicicletas con riesgo de devolución antes de su envío.

## Problema de negocio

VoltBike busca reducir las devoluciones de productos y sus costes logísticos asociados, estimados en 90 € por devolución.

El proyecto explora cómo la información de los pedidos, el comportamiento de navegación de los clientes y sus medidas físicas pueden contribuir a la detección temprana del riesgo de devolución.

| Indicador del conjunto de datos | Valor |
|---|---:|
| Pedidos | 2.600 |
| Pedidos devueltos | 346 |
| Pedidos no devueltos | 2.254 |
| Tasa de devolución | 13,31 % |
| Coste logístico estimado por devolución | 90 € |

## Metodología

### Fase 1 — Preparación de los datos

- Análisis exploratorio de datos (EDA) y evaluación de su calidad.
- Estandarización de valores categóricos, tratamiento de valores ausentes y corrección de precios inconsistentes.
- Ingeniería de características, codificación numérica y eliminación de variables redundantes.
- Exclusión de información posterior al envío para reducir la fuga de información.
- Validación y exportación del conjunto de datos procesado.

### Fase 2 — Selección de variables y modelado predictivo

- Integración de los datos de pedidos y navegación web mediante el identificador del pedido.
- Filtrado de variables de baja varianza y análisis de correlaciones.
- Clasificación exploratoria de variables mediante pruebas F de ANOVA e información mutua (SelectKBest).
- Estandarización de variables y análisis de componentes principales (PCA).
- División estratificada de los datos en entrenamiento y prueba (80/20), utilizando la semilla aleatoria 42.
- Comparación de cuatro configuraciones de regresión logística con ponderación de clases mediante pipelines de scikit-learn.

## Resultados

La configuración con mejores resultados globales en la comparación realizada sobre el conjunto de prueba fue la regresión logística con estandarización y PCA, conservando el 95 % de la varianza.

| Métrica | Resultado |
|---|---:|
| Componentes principales | 34 |
| Sensibilidad (Recall) | 0,652 |
| F1-score | 0,393 |
| ROC-AUC | 0,759 |

Esta configuración permitió identificar el 65,2 % de las devoluciones reales del conjunto de prueba.

El PCA redujo el espacio de características filtrado de 45 variables a 34 componentes. La configuración de dos componentes obtuvo la misma sensibilidad, pero valores inferiores de F1-score y ROC-AUC.

## Principales conclusiones

- La actividad de navegación y las discrepancias de talla destacaron como posibles predictores en el análisis exploratorio de variables.
- La estandarización influyó considerablemente en el PCA debido a las diferentes escalas numéricas de las variables originales.
- Los dos primeros componentes principales se interpretaron como actividad de navegación y medidas físicas del cliente, respectivamente, aunque no permitieron separar claramente los pedidos devueltos de los no devueltos.
- Las predicciones podrían facilitar recomendaciones personalizadas sobre tallas o asesoramiento adicional antes del envío.

## Tecnologías utilizadas

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Scikit-learn

## Estructura del repositorio

```text
.
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   └── 02_feature_selection_and_modeling.ipynb
├── data/
└── README.md
```

## Instalación y ejecución

Instalar las dependencias necesarias:

```bash
python -m pip install pandas numpy matplotlib scikit-learn jupyterlab
```

Iniciar JupyterLab:

```bash
jupyter lab
```

Ejecutar los notebooks en orden numérico.

Los notebooks originales utilizan rutas relativas a los archivos CSV dentro de su directorio de trabajo. Es necesario colocar los archivos correspondientes junto a los notebooks o modificar las rutas para que apunten al directorio `data/`.

1. Ejecutar el primer notebook con `voltbike_pedidos.csv`. Este genera los archivos `voltbike_vista_minable.csv` y `voltbike_vista_minable_con_id.csv`.
2. Ejecutar el segundo notebook con `voltbike_vista_minable_con_id.csv` y `voltbike_navegacion_web.csv`.

Los conjuntos de datos originales son necesarios para reproducir el análisis. Su redistribución está sujeta a los permisos correspondientes.

## Limitaciones y líneas de mejora

- La variable objetivo presenta un desequilibrio de clases y el F1-score obtenido indica margen de mejora.
- Algunas decisiones de preprocesamiento y selección exploratoria de variables se realizaron antes de dividir los datos. En futuras versiones, todos los procesos dependientes de los datos deberán ajustarse exclusivamente sobre el conjunto de entrenamiento.
- La validación cruzada, la optimización del umbral de clasificación y el análisis del coste de intervención asociado a los falsos positivos permitirían mejorar la evaluación.
- Es necesaria una validación adicional con datos independientes antes de su implantación en un entorno real.

## Contexto académico

Proyecto académico colaborativo desarrollado como parte del Curso de Especialización en Inteligencia Artificial y Big Data del IES Abastos, Valencia, España.

Los notebooks están documentados en español. Este proyecto constituye una prueba de concepto educativa y no un sistema predictivo preparado para producción.
