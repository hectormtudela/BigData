# Práctica 25 · Fase 4 — Generación de datos sintéticos

Notebook: [`generar_datos.ipynb`](generar_datos.ipynb) · Compute: **Serverless** · Lenguaje: **Python**

Crea el volumen `techventas` y genera tres CSV en `raw/`: clientes, productos y ventas con errores intencionados.

## Celda 1 — Verificar entorno

Comprueba las versiones y que el compute es Serverless.

```python
import sys

print(f"Spark version:  {spark.version}")
print(f"Python version: {sys.version.split()[0]}")
print("Compute:        Serverless (Delta Lake disponible de forma nativa)")
```

📸 **Captura:** Spark 4.2.0, Python 3.12.3 y **Serverless** arriba a la derecha.

![Celda 1: Verificar entorno](capturas/celda1.jpg)

## Celda 2 — Definir rutas base

Crea el volumen de Unity Catalog y las carpetas del Data Lake.

```python
catalog = spark.sql("SELECT current_catalog()").first()[0]
print(f"Catálogo de trabajo: {catalog}")
assert catalog not in ("hive_metastore", "spark_catalog"), "Tu workspace no tiene Unity Catalog activado."

schema  = "default"
volumen = "techventas"

spark.sql(f"CREATE SCHEMA IF NOT EXISTS {catalog}.{schema}")
spark.sql(f"CREATE VOLUME IF NOT EXISTS {catalog}.{schema}.{volumen}")

ruta_base = f"/Volumes/{catalog}/{schema}/{volumen}"

for carpeta in ["raw/ventas", "raw/clientes", "raw/productos", "bronze", "silver", "gold"]:
    dbutils.fs.mkdirs(f"{ruta_base}/{carpeta}")

print(f"ruta_base = {ruta_base}")
display(dbutils.fs.ls(ruta_base))
```

📸 **Captura:** catálogo `workspace`, la `ruta_base` y las carpetas `raw/`, `bronze/`, `silver/`, `gold/`.

![Celda 2: Definir rutas base](capturas/celda2.jpg)

## Celda 3 — Generar clientes

100 clientes con semilla fija (42).

```python
import random

rnd = random.Random(42)  # semilla fija -> resultados reproducibles

nombres = [
    "Ana García", "Carlos López", "María Martínez", "José Rodríguez",
    "Laura Sánchez", "Miguel González", "Carmen Pérez", "Antonio Fernández",
    "Isabel Jiménez", "Francisco Álvarez", "Elena Díaz", "Manuel Moreno",
    "Pilar Ruiz", "David Herrera", "Rosa Romero", "Javier Navarro",
    "Lucia Torres", "Pablo Domínguez", "Marta Vázquez", "Sergio Ramos",
]
ciudades  = ["Madrid", "Barcelona", "Valencia", "Sevilla", "Bilbao",
             "Zaragoza", "Málaga", "Murcia", "Alicante", "Valladolid"]
segmentos = ["Premium", "Estándar", "Básico"]

clientes = []
for cliente_id in range(1, 101):
    mes = rnd.randint(1, 12)
    dia = rnd.randint(1, 28)
    clientes.append((
        cliente_id,
        rnd.choice(nombres),
        rnd.choice(ciudades),
        rnd.choice(segmentos),
        rnd.randint(20, 69),
        f"2023-{mes:02d}-{dia:02d}",
        rnd.random() > 0.1,
    ))

df_clientes = spark.createDataFrame(
    clientes,
    "cliente_id int, nombre string, ciudad string, segmento string, "
    "edad int, fecha_registro string, activo boolean",
)
df_clientes.coalesce(1).write.mode("overwrite").option("header", "true") \
    .csv(f"{ruta_base}/raw/clientes")

print(f"✅ {len(clientes)} clientes generados")
display(df_clientes)
```

📸 **Captura:** `✅ 100 clientes generados` y la tabla.

![Celda 3: Generar clientes](capturas/celda3.jpg)

## Celda 4 — Esquema de Producto

`StructType` en lugar de la `case class` de Scala.

```python
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType

# Equivale a la case class Producto
esquema_producto = StructType([
    StructField("producto_id", IntegerType(), False),
    StructField("nombre",      StringType(),  False),
    StructField("categoria",   StringType(),  False),
    StructField("precio_base", DoubleType(),  False),
    StructField("stock",       IntegerType(), False),
    StructField("proveedor",   StringType(),  False),
])
```

📸 **Captura:** la celda 4 ejecutada sin errores (parte inferior de la captura).

## Celda 5 — Generar productos

20 productos repartidos en 4 categorías.

```python
catalogo = {
    "Electrónica": [
        ("Smartphone Samsung Galaxy A54", 349.99),
        ("Auriculares Sony WH-1000XM5", 279.99),
        ("Tablet iPad Air", 699.99),
        ("Smartwatch Garmin Venu 2", 299.99),
        ("Portátil Lenovo IdeaPad", 549.99),
    ],
    "Hogar": [
        ("Robot aspirador iRobot Roomba", 299.99),
        ("Cafetera DeLonghi Magnifica", 449.99),
        ("Freidora de Aire Philips", 89.99),
        ("Purificador de Aire Dyson", 499.99),
        ("Robot de Cocina Thermomix TM6", 1299.99),
    ],
    "Deportes": [
        ("Bicicleta Estática Domyos", 299.99),
        ("Mancuernas Ajustables 20kg", 79.99),
        ("Esterilla de Yoga Premium", 39.99),
        ("Zapatillas Running Nike", 119.99),
        ("Casco Ciclismo Scott Supra", 89.99),
    ],
    "Moda": [
        ("Chaqueta The North Face", 179.99),
        ("Mochila Samsonite Guardit", 89.99),
        ("Gafas Ray-Ban Aviator", 149.99),
        ("Reloj Casio G-Shock", 109.99),
        ("Bolso Loewe Puzzle Mini", 1450.00),
    ],
}

productos = []
for categoria in sorted(catalogo):
    for nombre, precio in catalogo[categoria]:
        productos.append((
            len(productos) + 1, nombre, categoria, precio,
            rnd.randint(10, 499), f"Proveedor_{rnd.randint(1, 10)}",
        ))

df_productos = spark.createDataFrame(productos, esquema_producto)
df_productos.coalesce(1).write.mode("overwrite").option("header", "true") \
    .csv(f"{ruta_base}/raw/productos")

print(f"✅ {len(productos)} productos generados")
display(df_productos)
```

📸 **Captura:** `✅ 20 productos generados` y la tabla.

![Celda 5: Generar productos](capturas/celda5.jpg)

## Celda 6 — Esquema de VentaRaw

Todas las columnas como texto para admitir datos sucios.

```python
# Todo String para poder incluir datos sucios intencionados (equivale a la case class VentaRaw)
columnas_venta = ["venta_id", "fecha", "cliente_id", "producto_id", "cantidad", "precio_unitario", "descuento", "canal", "estado"]
esquema_venta_raw = StructType([StructField(c, StringType(), True) for c in columnas_venta])
```

📸 **Captura:** la celda 6 ejecutada sin errores (parte inferior de la captura).

## Celda 7 — Generar ventas con datos sucios

2.000 ventas con fechas mal formateadas, nulos, negativos y duplicados.

```python
# Errores simulados: ~5% fechas dd/MM/yyyy, ~3% cliente_id "NULL", ~2% cantidades y precios negativos, ~2% IDs duplicados
canales = ["Web", "App Móvil", "Tienda Física", "Teléfono"]
estados = ["Completado", "Completado", "Completado", "Devuelto", "Pendiente"]

ventas = []
for i in range(1, 2001):
    mes = rnd.randint(1, 12)
    dia = rnd.randint(1, 28)
    if rnd.random() < 0.05:
        fecha = f"{dia:02d}/{mes:02d}/2024"   # error de formato
    else:
        fecha = f"2024-{mes:02d}-{dia:02d}"

    cliente_id = "NULL"   if rnd.random() < 0.03 else str(rnd.randint(1, 100))
    cantidad   = "-1"     if rnd.random() < 0.02 else str(rnd.randint(1, 5))
    precio     = "-99.99" if rnd.random() < 0.02 else f"{10.0 + rnd.random() * 1290.0:.2f}"
    venta_id   = f"V{i - 1}" if rnd.random() < 0.02 else f"V{i}"   # duplicado

    ventas.append((
        venta_id, fecha, cliente_id, str(rnd.randint(1, 20)),
        cantidad, precio, f"{rnd.randint(0, 30):.2f}",
        rnd.choice(canales), rnd.choice(estados),
    ))

df_ventas = spark.createDataFrame(ventas, esquema_venta_raw)
df_ventas.coalesce(1).write.mode("overwrite").option("header", "true") \
    .csv(f"{ruta_base}/raw/ventas")

print(f"✅ {len(ventas)} ventas generadas (con ~10% datos sucios)")
print("\n📊 Distribución de estados:")
df_ventas.groupBy("estado").count().orderBy("estado").show()
```

📸 **Captura:** el código y `✅ 2000 ventas generadas` con el recuento por estado (Completado 1233, Devuelto 405, Pendiente 362).

![Celda 7: Generar ventas con datos sucios](capturas/celda7_1.jpg)

![Celda 7: Generar ventas con datos sucios](capturas/celda7_2.jpg)
