# Práctica 26 · Dengeki Senmetsusen (NébulaPlay)

Arquitectura Medallion (Bronze, Silver y Gold) sobre un clúster Spark en Docker, dashboard en Power BI y modelo de predicción de bajas con PySpark MLlib.

## Índice

| Apartado | Contenido |
| --- | --- |
| [01 · Instalación del clúster](01_instalacion_cluster/README.md) | WSL, Docker, imagen y arranque |
| [02 · Pipeline 1: Medallion](02_pipeline1_medallion/README.md) | Notebooks 01 a 04 |
| [03 · Pipeline 2: bajas](03_pipeline2_churn/README.md) | Notebooks 05 y 06 y comprobación del catálogo |
| [04 · Power BI](04_powerbi/README.md) | Medidas DAX y las 3 páginas |
| [05 · Conclusiones](05_conclusiones/README.md) | Párrafo para dirección y cálculos |

## Entregables (Sección 9 del enunciado)

| Entregable | Dónde está |
| --- | --- |
| Notebooks ejecutados con sus salidas (01 a 06, más el 07 de comprobación) | [`notebooks/`](notebooks/) |
| Dashboard `.pbix` | [`dashboard/Dashboard_NebulaPlay.pbix`](dashboard/Dashboard_NebulaPlay.pbix) |
| Captura de las 3 páginas | [1](capturas/44-powerbi-pagina1-negocio.png) · [2](capturas/45-powerbi-pagina2-contenido-soporte.png) · [3](capturas/46-powerbi-pagina3-riesgo-baja.png) |
| Los 8 gráficos | [`datos/figuras/`](datos/figuras/) |
| Métricas de los modelos | [`datos/modelos/metricas.json`](datos/modelos/metricas.json) |
| Conclusiones para dirección | [`05_conclusiones/README.md`](05_conclusiones/README.md) |

## Resultados principales

| Indicador | Valor |
| --- | ---: |
| MRR en agosto de 2026 | 93.655,44 € |
| Clientes activos | 8.946 |
| MRR frente a un año antes | +58,4 % |
| AUC-ROC / AUC-PR del modelo GBT | 0,843 / 0,266 |
| Bajas capturadas en el 10 % con más riesgo | 49,5 % |
| Clientes en riesgo alto | 841 (8.303,59 € al mes) |

## Estructura

```text
Practica26/
├── 01_instalacion_cluster/ … 05_conclusiones/   documentación
├── capturas/            capturas numeradas (capturas/otras: pasos intermedios e incidencias)
├── cluster/             Dockerfile, docker-compose.yml y configuración de Spark
├── dashboard/           Dashboard_NebulaPlay.pbix
├── datos/               figuras, métricas y CSV para Power BI
└── notebooks/           notebooks ejecutados
```
