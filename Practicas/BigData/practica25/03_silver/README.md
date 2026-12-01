# Práctica 25 · Fase 6 — Capa Silver: limpieza y transformación

Notebook: [`etl_silver.ipynb`](etl_silver.ipynb) · Compute: **Serverless** · Lenguaje: **Python**

Tipa, filtra, elimina duplicados, normaliza fechas y calcula importes.

## Celda 1 — Preparación

Importaciones y ruta base.

```python
from pyspark.sql import functions as F

catalog = spark.sql("SELECT current_catalog()").first()[0]
ruta_base = f"/Volumes/{catalog}/default/techventas"

print("=== SILVER: Limpieza y estandarización ===")
```

📸 **Captura:** la cabecera `=== SILVER ===`.

![Celda 1: Preparación](capturas/celda1.jpg)

## Celda 2 — Leer Bronze

Carga las tres tablas.

```python
df_ventas_bronze    = spark.table(f"{catalog}.bronze.ventas")
df_clientes_bronze  = spark.table(f"{catalog}.bronze.clientes")
df_productos_bronze = spark.table(f"{catalog}.bronze.productos")

print(f"Bronze Ventas:    {df_ventas_bronze.count()}")
print(f"Bronze Clientes:  {df_clientes_bronze.count()}")
print(f"Bronze Productos: {df_productos_bronze.count()}")
```

📸 **Captura:** Ventas 2000, Clientes 100, Productos 20.

![Celda 2: Leer Bronze](capturas/celda2.jpg)

## Celda 3 — Silver clientes

Conversión de tipos y filtro de edad.

```python
df_clientes_silver = (df_clientes_bronze
    .withColumn("cliente_id",     F.col("cliente_id").cast("int"))
    .withColumn("edad",           F.col("edad").cast("int"))
    .withColumn("activo",         F.col("activo").cast("boolean"))
    .withColumn("fecha_registro", F.to_date("fecha_registro", "yyyy-MM-dd"))
    .withColumn("ciudad",         F.trim("ciudad"))
    .withColumn("segmento",       F.trim("segmento"))
    .drop("_ingesta_ts", "_fuente")
    .filter(F.col("cliente_id").isNotNull() & F.col("edad").between(18, 100)))

print(f"Silver Clientes: {df_clientes_silver.count()}")
display(df_clientes_silver.limit(5))
```

📸 **Captura:** `Silver Clientes: 100` y 5 filas.

![Celda 3: Silver clientes](capturas/celda3.jpg)

## Celda 4 — Silver productos

Conversión de tipos y precio positivo.

```python
df_productos_silver = (df_productos_bronze
    .withColumn("producto_id", F.col("producto_id").cast("int"))
    .withColumn("precio_base", F.col("precio_base").cast("double"))
    .withColumn("stock",       F.col("stock").cast("int"))
    .withColumn("nombre",      F.trim("nombre"))
    .withColumn("categoria",   F.trim("categoria"))
    .drop("_ingesta_ts", "_fuente")
    .filter(F.col("producto_id").isNotNull() & (F.col("precio_base") > 0)))

print(f"Silver Productos: {df_productos_silver.count()}")
display(df_productos_silver)
```

📸 **Captura:** `Silver Productos: 20` y la tabla.

![Celda 4: Silver productos](capturas/celda4.jpg)

## Celda 5 — Filtrar ventas inválidas

Quita clientes nulos, negativos y duplicados.

```python
df_filtradas = (df_ventas_bronze
    .filter(F.col("cliente_id") != "NULL")
    .filter(F.col("cantidad").cast("int") > 0)
    .filter(F.col("precio_unitario").cast("double") > 0)
    .dropDuplicates(["venta_id"]))

print(f"Tras filtrar: {df_filtradas.count()} (de {df_ventas_bronze.count()})")
```

📸 **Captura:** `Tras filtrar: 1848 (de 2000)`, al final de la captura.

## Celda 6 — Normalizar fechas

Admite `yyyy-MM-dd` y `dd/MM/yyyy`.

```python
# En Serverless el modo ANSI está activo: cada formato se parsea solo en su rama
df_fechas = (df_filtradas
    .withColumn("fecha_ok",
        F.when(F.col("fecha").contains("/"), F.to_date("fecha", "dd/MM/yyyy"))
         .otherwise(F.to_date("fecha", "yyyy-MM-dd")))
    .filter(F.col("fecha_ok").isNotNull()))

print(f"Con fecha válida: {df_fechas.count()}")
```

📸 **Captura:** `Con fecha válida: 1848`.

![Celda 6: Normalizar fechas](capturas/celda6.jpg)

## Celda 7 — Calcular importes

Importe bruto, descuento, neto y columnas de calendario.

```python
df_ventas_silver = (df_fechas
    .withColumn("cliente_id",        F.col("cliente_id").cast("int"))
    .withColumn("producto_id",       F.col("producto_id").cast("int"))
    .withColumn("cantidad",          F.col("cantidad").cast("int"))
    .withColumn("precio_unitario",   F.col("precio_unitario").cast("double"))
    .withColumn("descuento_pct",     F.col("descuento").cast("double"))
    .withColumn("importe_bruto",     F.round(F.col("cantidad") * F.col("precio_unitario"), 2))
    .withColumn("importe_descuento", F.round(F.col("importe_bruto") * F.col("descuento_pct") / 100.0, 2))
    .withColumn("importe_neto",      F.round(F.col("importe_bruto") - F.col("importe_descuento"), 2))
    .withColumn("anyo",              F.year("fecha_ok"))
    .withColumn("mes",               F.month("fecha_ok"))
    .withColumn("trimestre",         F.quarter("fecha_ok"))
    .withColumn("dia_semana",        F.dayofweek("fecha_ok"))
    .select(
        "venta_id", F.col("fecha_ok").alias("fecha"),
        "anyo", "mes", "trimestre", "dia_semana",
        "cliente_id", "producto_id",
        "cantidad", "precio_unitario", "descuento_pct",
        "importe_bruto", "importe_descuento", "importe_neto",
        "canal", "estado", "_ingesta_fecha"))

print(f"Silver Ventas: {df_ventas_silver.count()} registros")
display(df_ventas_silver.limit(10))
```

📸 **Captura:** `Silver Ventas: 1848 registros` y la tabla.

![Celda 7: Calcular importes](capturas/celda7.jpg)

## Celda 8 — Guardar en Unity Catalog

Crea el esquema `silver`.

```python
spark.sql(f"CREATE SCHEMA IF NOT EXISTS {catalog}.silver")

for nombre, df in [("ventas", df_ventas_silver),
                   ("clientes", df_clientes_silver),
                   ("productos", df_productos_silver)]:
    df.write.format("delta").mode("overwrite").saveAsTable(f"{catalog}.silver.{nombre}")

print("Tablas Silver en Unity Catalog:")
spark.sql(f"SHOW TABLES IN {catalog}.silver").show()
```

📸 **Captura:** las 3 tablas del esquema `silver` (parte superior).

![Celda 8: Guardar en Unity Catalog](capturas/celda8.jpg)

## Celda 9 — Informe de calidad

Compara Bronze con Silver.

```python
bronze_total = df_ventas_bronze.count()
silver_total = spark.table(f"{catalog}.silver.ventas").count()
eliminados   = bronze_total - silver_total

print("=" * 55)
print("INFORME DE CALIDAD — VENTAS")
print("=" * 55)
print(f"  Bronze (entrada): {bronze_total:6d}  (100.0%)")
print(f"  Silver (salida):  {silver_total:6d}  ({silver_total * 100.0 / bronze_total:.1f}%)")
print(f"  Eliminados:       {eliminados:6d}  ({eliminados * 100.0 / bronze_total:.1f}%)")
print("=" * 55)

spark.sql(f"""
    SELECT mes, COUNT(*) AS ventas, ROUND(SUM(importe_neto), 2) AS facturacion
    FROM {catalog}.silver.ventas
    GROUP BY mes ORDER BY mes
""").show()
```

📸 **Captura:** 1848 válidos (92,4 %), 152 eliminados (7,6 %) y la facturación por mes.
