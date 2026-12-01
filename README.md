# Segmentación de clientes de tarjeta de crédito con K-Means

Segmentación no supervisada de clientes según su perfil financiero: edad, nivel de educación, años de empleo, ingresos, deuda de tarjeta, otras deudas, razón deuda/ingreso e historial de impago.

## Problema de negocio

Agrupar clientes con perfiles parecidos permite diseñar campañas comerciales y políticas de crédito diferenciadas, en lugar de tratar a toda la cartera por igual.

## Método

**1. Exploración:** distribución de edad, casos de impago y relación entre edad, antigüedad laboral e ingresos.

**2. Preparación:** tratamiento de valores faltantes y estandarización de variables (`StandardScaler`).

**3. Modelado:** K-Means con 3 grupos (`k-means++`, 12 inicializaciones), apoyado en el método del codo (`kneed`).

**4. Comparación:** clustering jerárquico (método de Ward, dendrograma) y DBSCAN.

## Resultados

Promedios por segmento (K-Means, k = 3):

| Segmento | Edad promedio | Educación (nivel) | Tasa de impago | Razón deuda/ingreso |
|---|---|---|---|---|
| 0 | 33.0 | 1.6 | 28.5 % | 10.1 |
| 1 | 45.4 | 2.7 | 28.6 % | 7.3 |
| 2 | 41.3 | 2.0 | 17.1 % | 10.7 |

El segmento 0 reúne a los clientes más jóvenes, con alta carga de deuda y la mayor tasa de impago: es el grupo a vigilar en políticas de crédito. El segmento 2, de edad media, tiene la menor tasa de impago y es el candidato natural para ofertas de nuevos productos. El segmento 1 agrupa a clientes mayores y con más educación, con menor endeudamiento relativo.

## Herramientas

Python · pandas · scikit-learn · SciPy · matplotlib · seaborn. Notebook: `Kmeans.ipynb` (se puede abrir en Google Colab).
