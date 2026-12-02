# 02 · Pipeline 1: Lakehouse Medallion (notebooks 01–04)

Los notebooks están en [`../notebooks/`](../notebooks/). Se ejecutan en orden y **con un solo kernel de Spark abierto**, porque el catálogo (metastore Derby) solo admite una sesión.

## 01 · Generación del dataset sintético

Resultado: 15.000 clientes, 147.700 pagos, 780.638 visualizaciones y 20.896 tickets (antes de añadir los errores intencionados). El 40,4 % de los clientes se dio de baja. Las bajas pasan de 345 (febrero 2026) a 503 (marzo 2026).

![Simulación mensual](../capturas/11-nb01-simulacion-mensual.png)

![Tablas generadas](../capturas/12-nb01-tablas-generadas.png)

![Ficheros raw](../capturas/13-nb01-ficheros-raw.png)

## 02 · Capa Bronze

Ingesta sin transformar, con columnas de auditoría.

| Tabla | Filas |
| --- | ---: |
| clientes | 15.075 |
| contenidos | 400 |
| pagos | 147.700 |
| tickets | 20.896 |
| tipos_cambio | 80 |
| visualizaciones | 788.444 |

Datos sucios detectados: países escritos de varias formas, 5.896 importes con coma decimal, 738 importes vacíos y 7.470 fechas en formato `dd/mm`.

![Ingesta Bronze](../capturas/14-nb02-ingesta-bronze.png)

![Datos sucios](../capturas/15-nb02-datos-sucios.png)

## 03 · Capa Silver

| Tabla | Bronze | Silver | Descartadas |
| --- | ---: | ---: | ---: |
| clientes | 15.075 | 15.000 | 75 (0,5 %) |
| contenidos | 400 | 400 | 0 |
| pagos | 147.700 | 146.962 | 738 (0,5 %) |
| visualizaciones | 788.444 | 773.648 | 14.796 (1,88 %) |
| tickets | 20.896 | 20.777 | 119 (0,57 %) |

125 clientes tienen una edad no válida; se conservan con la edad a nulo.

![Tablas Silver](../capturas/16-nb03-tablas-silver.png)

![Informe de calidad](../capturas/17-nb03-informe-calidad.png)

### Incidencia resuelta

El primer intento falló con `Unable to instantiate SessionHiveMetaStoreClient`: el kernel del notebook 02 seguía abierto y bloqueaba el metastore. Se cerró esa sesión y se volvió a ejecutar.

## 04 · Capa Gold

| Tabla | Filas |
| --- | ---: |
| kpi_mensual | 20 |
| kpi_pais_plan | 300 |
| engagement | 8.659 |
| ranking_contenidos | 400 |
| bajas_detalle | 2.745 |
| cohortes_retencion | 210 |
| soporte | 80 |

Las 7 tablas se exportan a CSV para Power BI.

| Mes | Activos | Altas | Bajas | Churn % | MRR (€) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2025-09 | 6.297 | 494 | 263 | 4,34 | 61.299,75 |
| 2025-10 (estreno) | 7.283 | 1.262 | 276 | 4,38 | 70.857,36 |
| 2025-11 | 7.515 | 522 | 290 | 3,98 | 72.830,05 |
| 2025-12 | 7.948 | 782 | 349 | 4,64 | 77.599,49 |
| 2026-01 | 8.112 | 499 | 335 | 4,21 | 78.989,76 |
| 2026-02 | 8.335 | 568 | 345 | 4,25 | 80.454,33 |
| 2026-03 (subida de precio) | 8.351 | 519 | 503 | 6,03 | 88.952,61 |
| 2026-04 | 8.361 | 533 | 523 | 6,26 | 88.582,50 |
| 2026-05 | 8.417 | 535 | 479 | 5,73 | 89.159,14 |
| 2026-06 | 8.584 | 559 | 392 | 4,66 | 89.788,95 |
| 2026-07 | 8.769 | 596 | 411 | 4,79 | 91.810,88 |
| 2026-08 | 8.946 | 596 | 419 | 4,78 | 93.655,44 |

![KPI mensual](../capturas/18-nb04-kpi-mensual.png)

![Exportación a CSV](../capturas/19-nb04-csv-powerbi.png)
