# Práctica 28 · Kafka y optimizaciones (Clase 29)

Máster Big Data & IA · Tajamar · Héctor Miguel Tudela

| Notebook | Contenido | Documentación |
|---|---|---|
| [`kafka.ipynb`](kafka.ipynb) | Sesión 1: Structured Streaming con Apache Kafka (ejemplos 1.1, 2.1, 2.2, 3.1, 4.1, 5.1 y 7.1) | [README-kafka.md](README-kafka.md) |
| [`optimizaciones.ipynb`](optimizaciones.ipynb) | Sesión 2: optimizaciones en PySpark (ejemplos 1.1 a 6.1) | [README-optimizaciones.md](README-optimizaciones.md) |

Ambos notebooks están ejecutados con sus salidas y sin errores (11 y 16 celdas de código). Las capturas de cada celda están en [`capturas/`](capturas/).

## Cómo reproducirlo
1. Levantar el clúster Spark en Docker con el servicio `kafka` (`docker compose up -d`) y crear los 8 topics (ver README-kafka.md).
2. Abrir JupyterLab en `http://localhost:8888`, ejecutar `kafka.ipynb`, y después `optimizaciones.ipynb` (reiniciando el kernel entre ambos).

## Verificación frente a la "Salida esperada" de la clase

Se comparó, línea a línea, la salida de cada celda con los bloques "Salida esperada" de la clase 29 (variante Docker). Las celdas de `kafka.ipynb` se ejecutaron sobre topics recién creados y vacíos, por lo que también coinciden los offsets "de la primera vez".

| Notebook | Resultado |
|---|---|
| `kafka.ipynb` | Coincide en todas las celdas: configuración, funciones, posiciones de topics (`-2`), ejemplos 1.1, 2.1, 2.2, 3.1, 4.1, 5.1 y 7.1 |
| `optimizaciones.ipynb` | Coincide en todas las celdas. Solo cambian los identificadores internos del plan (`#128` en lugar de `#144`), que la propia clase indica que varían |

Diferencias esperadas que no son errores: la clase muestra también las variantes de Databricks y Spark local en la celda de configuración (aquí se usa la de Docker), la lista de topics sale de la terminal (no del notebook) y el bloque de Stream Analytics (Azure) no forma parte de estos notebooks.
