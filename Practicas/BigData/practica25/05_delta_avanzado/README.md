# Práctica 25 · Fase 8 — Funcionalidades avanzadas de Delta Lake

Notebook: [`delta_avanzado.ipynb`](delta_avanzado.ipynb) · Compute: **Serverless** · Lenguaje: **Python**

Time Travel, MERGE, OPTIMIZE e inventario final.

## Celda 1 — Time Travel: historial

Consulta las versiones de `silver.ventas`. En la primera ejecución solo existe la versión 0.

```python
from pyspark.sql import functions as F

catalog = spark.sql("SELECT current_catalog()").first()[0]

(spark.sql(f"DESCRIBE HISTORY {catalog}.silver.ventas")
    .select("version", "timestamp", "operation")
    .show(10, truncate=False))
```

📸 **Captura:** la versión 0 (y debajo la celda 2).

![Celda 1: Time Travel: historial](capturas/celda1.jpg)

## Celda 2 — Leer una versión anterior

Compara la versión 0 con la actual. El recuento coincide: 1848.

```python
# Versión 0 = la primera escritura de la tabla
df_v0     = spark.sql(f"SELECT * FROM {catalog}.silver.ventas VERSION AS OF 0")
df_actual = spark.table(f"{catalog}.silver.ventas")

print(f"Versión 0:      {df_v0.count()} registros")
print(f"Versión actual: {df_actual.count()} registros")
```

📸 **Captura:** ambos recuentos, en la misma captura de la celda 1.

## Celda 3 — MERGE

Actualiza el estado de las ventas V5, V12 y V23.

```python
from delta.tables import DeltaTable

actualizaciones = spark.createDataFrame(
    [("V5", "Completado"), ("V12", "Completado"), ("V23", "Devuelto")],
    "venta_id string, nuevo_estado string")

delta_tabla = DeltaTable.forName(spark, f"{catalog}.silver.ventas")

(delta_tabla.alias("origen")
    .merge(actualizaciones.alias("upd"), "origen.venta_id = upd.venta_id")
    .whenMatchedUpdate(set={"estado": "upd.nuevo_estado"})
    .execute())

print("MERGE ejecutado")
(spark.table(f"{catalog}.silver.ventas")
    .filter(F.col("venta_id").isin("V5", "V12", "V23"))
    .select("venta_id", "estado")
    .show())
```

📸 **Captura:** el código y `MERGE ejecutado` con las 3 ventas actualizadas.

![Celda 3: MERGE](capturas/celda3_1.jpg)

![Celda 3: MERGE](capturas/celda3_2.jpg)

## Celda 4 — OPTIMIZE

Compacta los ficheros de la tabla.

```python
spark.sql(f"OPTIMIZE {catalog}.silver.ventas")
print("OPTIMIZE ejecutado")

(spark.sql(f"DESCRIBE DETAIL {catalog}.silver.ventas")
    .select("format", "numFiles", "sizeInBytes")
    .show(truncate=False))
```

📸 **Captura:** `OPTIMIZE ejecutado`, formato `delta`, 1 fichero y 46004 bytes.

![Celda 4: OPTIMIZE](capturas/celda4.jpg)

## Celda 5 — Inventario completo

Recuento de las 10 tablas.

```python
tablas = [
    ("Bronze", "ventas",             "bronze.ventas"),
    ("Bronze", "clientes",           "bronze.clientes"),
    ("Bronze", "productos",          "bronze.productos"),
    ("Silver", "ventas",             "silver.ventas"),
    ("Silver", "clientes",           "silver.clientes"),
    ("Silver", "productos",          "silver.productos"),
    ("Gold",   "ventas_mensual_cat", "gold.ventas_mensual_categoria"),
    ("Gold",   "kpi_segmento",       "gold.kpi_segmento"),
    ("Gold",   "ranking_productos",  "gold.ranking_productos"),
    ("Gold",   "ventas_canal",       "gold.ventas_canal"),
]

print("=" * 65)
print("INVENTARIO COMPLETO DEL DELTA LAKE — TechVentas S.L.")
print("=" * 65)
for capa, nombre, tabla in tablas:
    n = spark.table(f"{catalog}.{tabla}").count()
    print(f"  [{capa:<6}] {nombre:<24} → {n:6d} registros")
print("=" * 65)
```

📸 **Captura:** Bronze 2000/100/20, Silver 1848/100/20, Gold 48/29/20/48.

![Celda 5: Inventario completo](capturas/celda5.jpg)

## Comprobación final del historial

Tras el MERGE y el OPTIMIZE se vuelve a ejecutar la celda 1 (las horas aparecen en UTC).

📸 **Captura:** versiones 0 (creación), 1 (MERGE) y 2 (OPTIMIZE).

![Historial con tres versiones](capturas/historial_final.jpg)

> Las tablas Gold se calcularon antes del MERGE y no se han recalculado. Si vuelves a ejecutar `etl_gold`, las cifras pueden variar.
