# Práctica 25 · Fase 7 — Capa Gold: KPIs de negocio

Notebook: [`etl_gold.ipynb`](etl_gold.ipynb) · Compute: **Serverless** · Lenguaje: **Python**

Cruza las tablas Silver y genera cuatro tablas agregadas con las ventas completadas.

## Celda 1 — Preparación

Crea el esquema `gold`.

```python
from pyspark.sql import functions as F      # F.sum / F.round: no pisamos las de Python
from pyspark.sql.window import Window

catalog = spark.sql("SELECT current_catalog()").first()[0]
ruta_base = f"/Volumes/{catalog}/default/techventas"

spark.sql(f"CREATE SCHEMA IF NOT EXISTS {catalog}.gold")
print("=== GOLD: KPIs de negocio ===")
```

📸 **Captura:** la cabecera `=== GOLD ===`.

![Celda 1: Preparación](capturas/celda1.jpg)

## Celda 2 — Join enriquecido

Une ventas, clientes y productos.

```python
df_v = spark.table(f"{catalog}.silver.ventas")
df_c = (spark.table(f"{catalog}.silver.clientes")
        .select("cliente_id", F.col("nombre").alias("cliente"), "ciudad", "segmento"))
df_p = (spark.table(f"{catalog}.silver.productos")
        .select("producto_id", F.col("nombre").alias("producto"), "categoria"))

df_completo = (df_v
    .join(df_c, "cliente_id")
    .join(df_p, "producto_id")
    .select("venta_id", "fecha", "anyo", "mes", "trimestre",
            "cliente_id", "cliente", "ciudad", "segmento",
            "producto", "categoria",
            "cantidad", "importe_bruto", "importe_neto", "canal", "estado"))

print(f"Dataset enriquecido: {df_completo.count()} registros")
display(df_completo.limit(5))

df_completados = df_completo.filter(F.col("estado") == "Completado")
```

📸 **Captura:** `Dataset enriquecido: 1848 registros` y 5 filas.

![Celda 2: Join enriquecido](capturas/celda2.jpg)

## Celda 3 — Ventas por mes y categoría

`gold.ventas_mensual_categoria`.

```python
gold_mensual = (df_completados
    .groupBy("anyo", "mes", "trimestre", "categoria")
    .agg(
        F.count("venta_id").alias("num_ventas"),
        F.sum("cantidad").alias("unidades"),
        F.round(F.sum("importe_neto"), 2).alias("facturacion_neta"),
        F.round(F.avg("importe_neto"), 2).alias("ticket_medio"),
        F.round(F.sum("importe_bruto") - F.sum("importe_neto"), 2).alias("descuentos"))
    .orderBy("anyo", "mes", "categoria"))

gold_mensual.write.format("delta").mode("overwrite") \
    .saveAsTable(f"{catalog}.gold.ventas_mensual_categoria")

print("Gold 1: Ventas mensual por categoría")
display(gold_mensual)
```

📸 **Captura:** la tabla Gold 1.

![Celda 3: Ventas por mes y categoría](capturas/celda3.jpg)

## Celda 4 — KPIs por segmento

`gold.kpi_segmento`.

```python
# Los clientes se cuentan por cliente_id: hay solo 20 nombres para 100 clientes
gold_segmento = (df_completados
    .groupBy("segmento", "ciudad")
    .agg(
        F.countDistinct("venta_id").alias("transacciones"),
        F.countDistinct("cliente_id").alias("clientes_activos"),
        F.round(F.sum("importe_neto"), 2).alias("revenue_total"),
        F.round(F.avg("importe_neto"), 2).alias("pedido_medio"),
        F.round(F.sum("importe_neto") / F.countDistinct("cliente_id"), 2).alias("clv_medio"))
    .orderBy(F.col("revenue_total").desc()))

gold_segmento.write.format("delta").mode("overwrite") \
    .saveAsTable(f"{catalog}.gold.kpi_segmento")

print("Gold 2: KPIs por segmento")
display(gold_segmento)
```

📸 **Captura:** la tabla por segmento y ciudad.

![Celda 4: KPIs por segmento](capturas/celda4.jpg)

## Celda 5 — Ranking de productos

`gold.ranking_productos`, con función de ventana.

```python
ventana = Window.partitionBy("categoria").orderBy(F.col("revenue").desc())

gold_ranking = (df_completados
    .groupBy("producto", "categoria")
    .agg(
        F.sum("cantidad").alias("unidades_vendidas"),
        F.count("venta_id").alias("pedidos"),
        F.round(F.sum("importe_neto"), 2).alias("revenue"),
        F.round(F.avg("importe_neto"), 2).alias("precio_medio"))
    .withColumn("ranking", F.rank().over(ventana))
    .orderBy("categoria", "ranking"))

gold_ranking.write.format("delta").mode("overwrite") \
    .saveAsTable(f"{catalog}.gold.ranking_productos")

print("Gold 3: Ranking de productos")
display(gold_ranking)
```

📸 **Captura:** el ranking por categoría.

![Celda 5: Ranking de productos](capturas/celda5.jpg)

## Celda 6 — Ventas por canal

`gold.ventas_canal`.

```python
gold_canal = (df_completados
    .groupBy("canal", "mes")
    .agg(
        F.count("venta_id").alias("ventas"),
        F.round(F.sum("importe_neto"), 2).alias("facturacion"),
        F.round(F.avg("importe_neto"), 2).alias("ticket_medio"))
    .orderBy("canal", "mes"))

gold_canal.write.format("delta").mode("overwrite") \
    .saveAsTable(f"{catalog}.gold.ventas_canal")

print("Gold 4: Ventas por canal")
display(gold_canal)
```

📸 **Captura:** la tabla por canal y mes.

![Celda 6: Ventas por canal](capturas/celda6.jpg)

## Celda 7 — Resumen ejecutivo

Cifras principales.

```python
total_fact = spark.sql(
    f"SELECT ROUND(SUM(facturacion_neta), 2) FROM {catalog}.gold.ventas_mensual_categoria"
).first()[0]

top_cat = spark.sql(f"""
    SELECT categoria FROM {catalog}.gold.ventas_mensual_categoria
    GROUP BY categoria ORDER BY SUM(facturacion_neta) DESC LIMIT 1
""").first()[0]

top_canal = spark.sql(f"""
    SELECT canal FROM {catalog}.gold.ventas_canal
    GROUP BY canal ORDER BY SUM(facturacion) DESC LIMIT 1
""").first()[0]

print("=" * 55)
print("RESUMEN EJECUTIVO — TechVentas S.L. 2024")
print("=" * 55)
print(f"  Facturación total:  EUR {total_fact:,.2f}")
print(f"  Categoría top:      {top_cat}")
print(f"  Canal principal:    {top_canal}")
print("=" * 55)

spark.sql(f"SHOW TABLES IN {catalog}.gold").show()
```

📸 **Captura:** facturación EUR 1,953,741.60, categoría Deportes, canal Teléfono y las 4 tablas.

![Celda 7: Resumen ejecutivo](capturas/celda7.jpg)
