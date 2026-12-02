# 04 · Dashboard en Power BI Desktop (3 páginas)

Informe entregado: [`../dashboard/Dashboard_NebulaPlay.pbix`](../dashboard/Dashboard_NebulaPlay.pbix). Lee los CSV de [`../datos/powerbi/`](../datos/powerbi/), generados por los notebooks 04 y 06.

> El `.pbix` lleva los datos importados, así que se abre y se ve tal cual. Las consultas apuntan a `C:\cursos\spark-cluster\datos\nebulaplay\powerbi`; para **actualizar** desde otro equipo hay que cambiar esa ruta.

## Cómo se montó

La configuración regional y la importación de los CSV se hicieron desde la interfaz. Las medidas DAX y los visuales se definieron editando los ficheros del informe guardado como proyecto (`.pbip`), y el resultado se abrió en Power BI Desktop, se comprobó y se guardó como `.pbix`.

## Paso 1 · Configuración regional

**Archivo → Opciones y configuración → Opciones → Archivo actual → Configuración regional → Inglés (Estados Unidos).** Los CSV usan punto decimal y fechas ISO.

![Configuración regional](../capturas/34-powerbi-configuracion-regional.png)

## Paso 2 · Importar las 8 tablas

**Inicio → Obtener datos → Texto/CSV**, con origen **65001: Unicode (UTF-8)** y delimitador **Coma**. Las 7 primeras son del Pipeline 1; `riesgo_churn` es del Pipeline 2.

| Tabla | Vista previa |
| --- | --- |
| kpi_mensual | [captura](../capturas/35-powerbi-importar-kpi_mensual.png) |
| kpi_pais_plan | [captura](../capturas/36-powerbi-importar-kpi_pais_plan.png) |
| engagement | [captura](../capturas/37-powerbi-importar-engagement.png) |
| ranking_contenidos | [captura](../capturas/38-powerbi-importar-ranking_contenidos.png) |
| bajas_detalle | [captura](../capturas/39-powerbi-importar-bajas_detalle.png) |
| cohortes_retencion | [captura](../capturas/40-powerbi-importar-cohortes_retencion.png) |
| soporte | [captura](../capturas/41-powerbi-importar-soporte.png) |
| riesgo_churn | [captura](../capturas/42-powerbi-importar-riesgo_churn.png) |

![Las 8 tablas cargadas](../capturas/43-powerbi-8-tablas-cargadas.png)

## Paso 3 · Medidas DAX

En `kpi_mensual`:

```dax
MRR último mes =
VAR ultimo = MAX ( kpi_mensual[mes] )
RETURN CALCULATE ( SUM ( kpi_mensual[mrr_eur] ), kpi_mensual[mes] = ultimo )

Clientes activos =
VAR ultimo = MAX ( kpi_mensual[mes] )
RETURN CALCULATE ( SUM ( kpi_mensual[activos_fin] ), kpi_mensual[mes] = ultimo )

MRR vs año anterior % =
VAR ultimo = MAX ( kpi_mensual[mes] )
VAR actual = CALCULATE ( SUM ( kpi_mensual[mrr_eur] ), kpi_mensual[mes] = ultimo )
VAR anterior = CALCULATE ( SUM ( kpi_mensual[mrr_eur] ), kpi_mensual[mes] = EDATE ( ultimo, -12 ) )
RETURN DIVIDE ( actual - anterior, anterior )

Churn medio % = AVERAGE ( kpi_mensual[tasa_churn_pct] ) / 100
```

En `kpi_pais_plan`:

```dax
ARPU = DIVIDE ( SUM ( kpi_pais_plan[mrr_eur] ), SUM ( kpi_pais_plan[clientes_pagadores] ) )
```

En `riesgo_churn`:

```dax
Clientes en riesgo alto = CALCULATE ( COUNTROWS ( riesgo_churn ), riesgo_churn[segmento_riesgo] = "Alto" )

MRR en riesgo alto =
CALCULATE ( SUM ( riesgo_churn[importe_medio_eur_90d] ), riesgo_churn[segmento_riesgo] = "Alto" )
```

Formatos: porcentaje en las dos medidas `%` y en `prob_baja`; moneda (€) en `MRR último mes`, `ARPU` y `MRR en riesgo alto`; fechas como `mmm yy`.

## Página 1 · «Negocio»

![Página 1](../capturas/44-powerbi-pagina1-negocio.png)

| Visual | Campos |
| --- | --- |
| 4 tarjetas | `MRR último mes`, `Clientes activos`, `MRR vs año anterior %`, `Churn medio %` |
| Columnas agrupadas y líneas | `mes` · `altas`, `bajas` · línea `tasa_churn_pct` (con cuadro de texto de eventos) |
| Áreas apiladas | `mes` · `mrr_eur` · leyenda `pais` |
| Líneas | `mes` · `ARPU` · leyenda `plan` |
| Anillos | `motivo_baja` · `bajas` |
| Segmentación | `plan` (filtra los visuales de `kpi_pais_plan`: MRR por país y ARPU) |

**Lectura:**

- En agosto de 2026 el MRR es de 93.655,44 € con 8.946 clientes activos, un 58,4 % más que un año antes. La tasa media de bajas es del 4,4 %.
- Octubre de 2025 tiene el pico de altas (estreno de «El último Faro»).
- En marzo de 2026 sube el precio del plan Estándar: el ARPU de ese plan pasa de unos 10 € a 12 € y suben las bajas.
- Motivos de baja: falta de contenido 52,6 %, pago fallido 17,7 %, precio 14,0 %, problemas técnicos 12,2 % y otros 3,5 %.

## Página 2 · «Contenido y soporte»

![Página 2](../capturas/45-powerbi-pagina2-contenido-soporte.png)

| Visual | Campos |
| --- | --- |
| Barras agrupadas (Top 10) | `titulo` · `horas` · leyenda `origen` · filtro N superior = 10 por `horas` |
| Barras apiladas 100 % | `tipo` · `horas` · leyenda `dispositivo` |
| Tarjeta | `horas` con filtro `ranking_global` = 1 |
| Matriz de cohortes | filas `cohorte` · columnas `meses_desde_alta` · promedio de `pct_retencion` con escala de rojo a verde |
| Líneas | `mes` · promedio de `satisfaccion_media` · leyenda `categoria` |

**Lectura:**

- «El último Faro» suma 127.990 horas, casi el triple que el segundo título.
- La cohorte de octubre de 2025 retiene el 70,7 % a los 6 meses, por debajo de las cohortes vecinas.
- Smart TV (en torno al 38 %) y móvil (en torno al 29 %) concentran el consumo en todos los tipos de contenido.
- Facturación es la categoría de soporte peor valorada durante todo el periodo, y empeora.

> Algunos títulos aparecen sin espacio (por ejemplo, «Rumbo aTormenta») porque el generador del notebook 01 concatena así las dos partes del nombre.

## Página 3 · «Riesgo de baja»

![Página 3](../capturas/46-powerbi-pagina3-riesgo-baja.png)

| Visual | Campos |
| --- | --- |
| 2 tarjetas | `Clientes en riesgo alto`, `MRR en riesgo alto` |
| Columnas apiladas | `pais` · recuento de `cliente_id` · leyenda `segmento_riesgo` |
| Barras | `plan_actual` · promedio de `prob_baja` |
| Dispersión | `horas_30d` · `prob_baja` · leyenda `segmento_riesgo` · detalle `cliente_id` |
| Tabla «Lista de llamadas del equipo de retención» | filtro `segmento_riesgo` = Alto, ordenada por `prob_baja` descendente |

**Lectura:**

- 841 clientes en riesgo alto, que suman 8.303,59 € al mes.
- Probabilidad media por plan: Básico con anuncios 35,9 %, Estándar 32,5 % y Premium 29,1 %.
- El riesgo alto se concentra en quienes apenas han visto contenido en los últimos 30 días.

La probabilidad sirve para ordenar clientes; no está calibrada (ver [Pipeline 2](../03_pipeline2_churn/README.md)).
