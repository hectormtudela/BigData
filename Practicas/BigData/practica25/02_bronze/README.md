# Práctica 25 · Fase 5 — Capa Bronze: ingesta raw

Notebook: [`etl_bronze.ipynb`](etl_bronze.ipynb) · Compute: **Serverless** · Lenguaje: **Python**

Ingesta los CSV sin transformarlos, añade columnas de auditoría y registra las tablas.

## Celda 1 — Preparación

Importaciones y ruta base.

```python
from datetime import datetime
from pyspark.sql import functions as F

catalog = spark.sql("SELECT current_catalog()").first()[0]
ruta_base = f"/Volumes/{catalog}/default/techventas"

print(f"=== BRONZE: {datetime.now()} ===")
print(f"ruta_base = {ruta_base}")
```

📸 **Captura:** la cabecera `=== BRONZE ===` y la `ruta_base`.

![Celda 1: Preparación](capturas/celda1.jpg)

## Celda 2 — Ingestar ventas

Lee todo como texto y escribe en formato Delta.

```python
# En Bronze conservamos TODO tal cual viene de la fuente; solo añadimos auditoría
df_ventas_bronze = (spark.read
    .option("header", "true")
    .option("inferSchema", "false")     # todo String
    .csv(f"{ruta_base}/raw/ventas")
    .withColumn("_ingesta_ts",    F.current_timestamp())
    .withColumn("_ingesta_fecha", F.current_date())
    .withColumn("_fuente",        F.lit("erp_ventas_v2"))
    .withColumn("_pipeline",      F.lit("batch_diario")))

df_ventas_bronze.write.format("delta").mode("overwrite").save(f"{ruta_base}/bronze/ventas")

print(f"✅ Bronze/ventas: {df_ventas_bronze.count()} registros")
df_ventas_bronze.printSchema()
```

📸 **Captura:** `✅ Bronze/ventas: 2000 registros` y el esquema.

![Celda 2: Ingestar ventas](capturas/celda2.jpg)

## Celda 3 — Ingestar clientes y productos

Mismo proceso para las otras dos fuentes.

```python
for tabla, fuente in [("clientes", "crm_sistema"), ("productos", "erp_sistema")]:
    (spark.read.option("header", "true").option("inferSchema", "false")
        .csv(f"{ruta_base}/raw/{tabla}")
        .withColumn("_ingesta_ts", F.current_timestamp())
        .withColumn("_fuente", F.lit(fuente))
        .write.format("delta").mode("overwrite").save(f"{ruta_base}/bronze/{tabla}"))
    print(f"✅ Bronze/{tabla} guardado")
```

📸 **Captura:** los mensajes `✅ Bronze/clientes` y `✅ Bronze/productos`.

![Celda 3: Ingestar clientes y productos](capturas/celda3.jpg)

## Celda 4 — Registrar en Unity Catalog

Crea el esquema `bronze` con tablas gestionadas.

```python
bronze_schema = "bronze"
spark.sql(f"CREATE SCHEMA IF NOT EXISTS {catalog}.{bronze_schema}")

# Leemos los Delta del volumen y los escribimos como tablas gestionadas
for tabla in ["ventas", "clientes", "productos"]:
    (spark.read.format("delta").load(f"{ruta_base}/bronze/{tabla}")
        .write.format("delta").mode("overwrite")
        .saveAsTable(f"{catalog}.{bronze_schema}.{tabla}"))

print("Tablas Bronze registradas en Unity Catalog:")
spark.sql(f"SHOW TABLES IN {catalog}.{bronze_schema}").show()

spark.sql(f"""
    SELECT estado, COUNT(*) AS total
    FROM {catalog}.{bronze_schema}.ventas
    GROUP BY estado ORDER BY total DESC
""").show()
```

📸 **Captura:** el código, las 3 tablas y el recuento por estado.

![Celda 4: Registrar en Unity Catalog](capturas/celda4_1.jpg)

![Celda 4: Registrar en Unity Catalog](capturas/celda4_2.jpg)
