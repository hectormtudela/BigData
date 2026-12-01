# Práctica 25 · Fase 9 — Dashboard en Power BI

> **Ejecutado** en Power BI Desktop contra el SQL Warehouse, en modo **Importar**. Archivo: [`Dashboard_TechVentas.pbix`](Dashboard_TechVentas.pbix).

## 1. Datos de origen y conexión

Tablas que usa el dashboard (`workspace` → `gold`):

📸 **Captura:** las 4 tablas Gold.

![Tablas del esquema gold](capturas/tablas_gold.jpg)

En **SQL Warehouses → Serverless Starter Warehouse → Connection details**:

| Campo | Valor |
| --- | --- |
| Server hostname | `dbc-84201f7d-0c38.cloud.databricks.com` |
| HTTP path | `/sql/1.0/warehouses/2b48e0926a23f203` |

📸 **Captura:** la pestaña Connection details.

![Connection details del SQL Warehouse](capturas/conexion.jpg)

## 2. Token de acceso

1. Icono de usuario → **Settings → Developer → Access tokens → Manage → Generate new token**.
2. Comentario `powerbi-conexion`, duración 30 días. Si pide ámbito, elige **BI Tools** / `sql`.
3. Cópialo (solo se muestra una vez). **No lo pegues en el README, en capturas ni en GitHub.**

📸 **Captura:** la lista de tokens con `powerbi-conexion`, sin el valor del token.

![Token](capturas/token.jpg)

## 3. Conectar

4. Power BI Desktop → **Inicio → Obtener datos** → busca **Databricks** → **Azure Databricks** (según Microsoft, también es el conector para AWS cuando se usa token).
5. Pega Server hostname (**Nombre de host del servidor**) y HTTP path (**Ruta de acceso HTTP**) → **Aceptar**.

📸 **Captura:** el formulario del conector relleno.

![Conector](capturas/conector.jpg)

6. Autenticación **Token de acceso personal**, pega el token → **Conectar**.
7. Expande `workspace` → `gold`, marca las 4 tablas → **Cargar**.

📸 **Captura:** el navegador con las 4 tablas marcadas.

![Navegador](capturas/navegador.jpg)

## 4. Visuales

| # | Visual | Tabla | Campos |
| --- | --- | --- | --- |
| 8 | Tarjeta: Facturación neta | `ventas_mensual_categoria` | Medida sobre `facturacion_neta` (suma) |
| 9 | Tarjeta: Total transacciones | `kpi_segmento` | Medida sobre `transacciones` (suma) |
| 10 | Tarjeta: Ticket medio | `ventas_mensual_categoria` | Medida sobre `ticket_medio` (promedio) |
| 11 | Líneas | `ventas_mensual_categoria` | X `mes` · Y `facturacion_neta` · Leyenda `categoria` |
| 12 | Barras apiladas | `kpi_segmento` | Y `segmento` · X `revenue_total` · Leyenda `ciudad` |
| 13 | Treemap | `ranking_productos` | Categoría `categoria` · Detalles `producto` · Valores `revenue` |
| 14 | Área | `ventas_canal` | X `mes` · Y `facturacion` · Leyenda `canal` |
| 15 | Segmentador | `ventas_mensual_categoria` | `trimestre` |
| 16 | Segmentador | `ventas_mensual_categoria` | `categoria` |

Las tarjetas redondeaban a «mil» y «mill.» y no encontré en su formato la opción para quitarlo, así que usan estas medidas DAX (mismo cálculo, con la cifra completa):

```dax
Facturación neta = FORMAT(SUM(ventas_mensual_categoria[facturacion_neta]), "#,0.00 €", "es-ES")
Total transacciones = FORMAT(SUM(kpi_segmento[transacciones]), "#,0", "es-ES")
Ticket medio = FORMAT(AVERAGE(ventas_mensual_categoria[ticket_medio]), "#,0.00 €", "es-ES")
```

📸 **Captura:** una tras las tarjetas (8–10), otra con los gráficos (11–14) y otra con los segmentadores (15–16).

![Tarjetas](capturas/tarjetas.jpg)
![Gráficos](capturas/graficos.jpg)
![Segmentadores](capturas/segmentadores.jpg)

> Sin relaciones entre tablas, los segmentadores solo filtran los visuales de `ventas_mensual_categoria`. El ticket medio de la tarjeta es un promedio de promedios.

### Comprobación

| Tarjeta | Sin filtros | Filtrando `categoria` = Deportes |
| --- | --- | --- |
| Facturación neta | 1.953.741,60 € (igual que en Databricks) | 531.793,81 € |
| Total transacciones | 1.144 | 1.144 (otra tabla, no se filtra) |
| Ticket medio | 1.705,25 € | 1.688,21 € |

La captura de los segmentadores está tomada con **Deportes** seleccionado, para que se vea el efecto del filtro.

## 5. Guardar

17. **Archivo → Guardar** → `Dashboard_TechVentas`.

📸 **Captura (evidencia de entrega):** el lienzo completo con todos los visuales.

![Dashboard](capturas/dashboard.jpg)
