# Práctica 25 — ETL en Databricks (Serverless + PySpark)

Pipeline Medallion (Bronze → Silver → Gold) sobre Delta Lake para **TechVentas S.L.**, con dashboard en Power BI.

> **Adaptación del enunciado:** la suscripción Azure for Students no permite crear el cluster, así que, siguiendo la indicación del profesor, se usa compute **Serverless** con **Python (PySpark)** en lugar de Scala, en **Databricks Free Edition**.

## Índice

| Carpeta | Contenido | Estado |
| --- | --- | --- |
| [01_generacion_datos](01_generacion_datos/README.md) | Datos sintéticos | Ejecutado |
| [02_bronze](02_bronze/README.md) | Ingesta raw | Ejecutado |
| [03_silver](03_silver/README.md) | Limpieza | Ejecutado |
| [04_gold](04_gold/README.md) | KPIs de negocio | Ejecutado |
| [05_delta_avanzado](05_delta_avanzado/README.md) | Time Travel, MERGE, OPTIMIZE | Ejecutado |
| [06_power_bi](06_power_bi/README.md) | Dashboard | Ejecutado |

## Cambios respecto al enunciado

| Enunciado (Scala + cluster) | Esta versión | Motivo |
| --- | --- | --- |
| Fases 0–2: región, cuota, workspace y cluster | No se realizan | Serverless no requiere crear un cluster |
| Scala | PySpark | Los notebooks serverless no admiten Scala |
| `case class` | Esquema `StructType` | Equivalente en PySpark |
| `.cache()` en Gold | Se omite | Con este volumen de datos no aporta |
| Join referenciando `dfC("nombre")` | Columnas renombradas antes del join | Evita nombres ambiguos |
| Clientes contados por nombre | Contados por `cliente_id` | Hay 20 nombres para 100 clientes |
| Power BI conectado al cluster | Conectado a un SQL Warehouse | No hay cluster |

Las cifras no coinciden con las de una ejecución en Scala, porque el generador aleatorio de Python produce otros valores. El nombre de carpeta `curso-scala` se mantiene del enunciado.

## Resultados

| Capa | Tablas (registros) |
| --- | --- |
| Bronze | ventas 2000 · clientes 100 · productos 20 |
| Silver | ventas 1848 · clientes 100 · productos 20 |
| Gold | ventas_mensual_categoria 48 · kpi_segmento 29 · ranking_productos 20 · ventas_canal 48 |

- Calidad de ventas: 92,4 % válidas, 152 eliminadas (7,6 %).
- Facturación total (ventas completadas): **1.953.741,60 €**.
- Categoría líder: **Deportes**. Canal principal: **Teléfono**.

## Paso 1 — Entrar en Databricks

Inicia sesión en Databricks Free Edition.

📸 **Captura:** la página de inicio del workspace.

![Inicio del workspace](capturas/inicio.jpg)

## Paso 2 — Crear la estructura de carpetas

En **Workspace → Users → tu usuario**, crea `curso-scala/etl-techventas` y dentro las carpetas `01_generacion_datos`, `02_bronze`, `03_silver`, `04_gold` y `05_delta_avanzado`. Cada una contiene su notebook.

📸 **Captura:** `etl-techventas` con las 5 carpetas.

![Carpetas de etl-techventas](capturas/carpetas.jpg)

## Paso 3 — Ejecutar los notebooks

Sigue los README de cada carpeta en orden. Para reproducirlo en otro workspace, importa cada `.ipynb`, conéctalo a **Serverless** y ejecuta las celdas de arriba abajo.

Al terminar, el volumen `workspace.default.techventas` queda así:

📸 **Captura:** carpetas `raw`, `bronze`, `silver` y `gold` del volumen.

![Volumen techventas](capturas/volumen.jpg)
