# 03 · Pipeline 2: predicción de bajas (notebooks 05 y 06)

## 05 · Ingeniería de características

Fotos mensuales con validación fuera de tiempo (se entrena con meses anteriores al de prueba).

| Conjunto | Fecha de corte | Clientes | Baja en 30 días |
| --- | --- | ---: | ---: |
| train | 2026-03-31 | 7.848 | 6,54 % |
| train | 2026-04-30 | 7.828 | 5,84 % |
| train | 2026-05-31 | 7.901 | 4,89 % |
| train | 2026-06-30 | 8.025 | 4,87 % |
| test | 2026-07-31 | 8.197 | 4,88 % |

Para *scoring* quedan 8.368 clientes activos a 31/08/2026.

![Dataset de entrenamiento y prueba](../capturas/20-nb05-dataset-train-test.png)

### Análisis exploratorio

**Por segmentos.** Estándar (6,4 %) tiene más bajas que Básico (5,7 %) y Premium (3,8 %). Afiliados es el canal con más bajas (7,2 %) y Partner telco el que menos (4,4 %).

![Bajas por segmento](../capturas/21-nb05-figura1-segmentos.png)

**Consumo.** Quien se va ve menos horas y lleva más días sin entrar.

![Consumo y bajas](../capturas/22-nb05-figura2-consumo.png)

**Pagos, soporte y precio.**

| Situación | % de bajas |
| --- | ---: |
| 0 / 1 / 2 o más pagos fallidos | 4,3 / 10,3 / 16,3 |
| 0 / 1 / 2 o más tickets de facturación | 4,7 / 11,6 / 13,8 |
| Sin / con subida de precio reciente (Estándar) | 5,0 / 6,9 |

![Pagos, soporte y precio](../capturas/23-nb05-figura3-pagos-soporte-precio.png)

**Correlaciones con la baja** más fuertes: horas en 30 días (−0,162), sesiones en 30 días (−0,158), satisfacción (−0,150), pagos fallidos (0,114) y días sin sesión (0,113).

![Matriz de correlación](../capturas/24-nb05-figura4-correlaciones.png)

## 06 · Entrenamiento y evaluación

- Entrenamiento: 31.602 filas (5,5 % de bajas). Prueba: 8.197 filas (4,9 %).
- Pesos de clase: 9,04 para una baja y 0,53 para un cliente que se queda.

![Entrenamiento y prueba](../capturas/25-nb06-train-test.png)

### Búsqueda de hiperparámetros del GBT

Mejor combinación: `maxDepth=3`, `maxIter=40` (AUC-PR de validación 0,237).

![Búsqueda GBT](../capturas/26-nb06-busqueda-gbt.png)

### Resultados sobre julio de 2026 (fuera de tiempo)

| Modelo | AUC-ROC | AUC-PR | Precisión | Recall | F1 | Precisión top 10 % | Recall top 10 % | Lift top 10 % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Regresión logística | 0,821 | 0,215 | 0,122 | 0,780 | 0,211 | 0,200 | 0,410 | 4,10 |
| GBT | 0,843 | 0,266 | 0,139 | 0,738 | 0,234 | 0,242 | 0,495 | 4,95 |

El GBT gana en AUC-ROC, AUC-PR y *lift*. Contactando al 10 % con más riesgo se capturan la mitad de las bajas.

> La tabla calcula el AUC-PR con scikit-learn; Spark, en las celdas de entrenamiento, da 0,212 (regresión logística) y 0,261 (GBT). La diferencia se debe al método de cálculo.

![Tabla de métricas](../capturas/27-nb06-tabla-metricas.png)

![Curvas ROC y Precision-Recall](../capturas/28-nb06-figura5-roc-pr.png)

![Matriz de confusión y probabilidades](../capturas/29-nb06-figura6-confusion.png)

Las variables con más peso son las horas vistas en 30 días, la tendencia de consumo, la antigüedad, los pagos fallidos y la subida de precio reciente.

![Importancia de variables](../capturas/30-nb06-figura7-importancia.png)

![Ganancia acumulada y deciles](../capturas/31-nb06-figura8-ganancia.png)

### Modelo guardado y *scoring* a 31/08/2026

El modelo se guarda en `datos/nebulaplay/modelos/churn_gbt` y las métricas en [`metricas.json`](../datos/modelos/metricas.json).

| Segmento | Clientes | Probabilidad media |
| --- | ---: | ---: |
| Alto (10 % con más riesgo) | 841 | 0,811 |
| Medio (siguiente 20 %) | 1.674 | 0,582 |
| Bajo | 5.853 | 0,189 |

Las probabilidades no están calibradas (los pesos de clase las inflan): sirven para ordenar clientes, no como porcentaje real de baja.

![Scoring](../capturas/32-nb06-scoring.png)

## Comprobación del catálogo (notebook 07)

| Base de datos | Tablas |
| --- | ---: |
| nebula_bronze | 6 |
| nebula_silver | 7 |
| nebula_gold | 7 |
| nebula_ml | 4 |

Coincide con la salida esperada del enunciado.

![Catálogo](../capturas/33-nb07-comprobacion-catalogo.png)

### Incidencia

El ordenador se suspendió durante una ejecución del notebook 06 y se perdió la conexión con JupyterLab. Se cerró la sesión y se volvió a ejecutar el notebook completo, sin errores.
