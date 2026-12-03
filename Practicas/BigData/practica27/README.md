# Práctica 27 · Clase 28: PySpark Structured Streaming (Databricks Free Edition)

**Alumno:** Héctor Miguel Tudela

Notebook con los ejemplos de la clase 28: [`clase_28_structured_streaming.ipynb`](clase_28_structured_streaming.ipynb), ejecutado en **Databricks Free Edition (Serverless)**.

## Contenido

El notebook tiene la configuración común, las funciones auxiliares, los 14 ejemplos de la clase y el cierre de sesión:

| Sección | Ejemplos | Tema |
|---|---|---|
| 1. Del batch al streaming | 1.1 | `read` frente a `readStream` |
| 2. Arquitectura | 2.1 | Primera consulta: fuente, transformaciones, sink y trigger |
| 3. Checkpoint | 3.1 | Ingesta incremental a Parquet |
| 4. Agregaciones y modos de salida | 4.1, 4.2 | `complete`, `update` y `append` |
| 5. Ventanas de tiempo | 5.1, 5.2, 5.3 | Ventanas fijas, deslizantes y de sesión |
| 6. Watermarks | 6.1, 6.2, 6.3 | Datos tardíos, escritura en Parquet y deduplicación |
| 7. Joins con datos estáticos | 7.1 | Enriquecer un flujo con un catálogo |
| 8. Monitorización | 8.1 | Estado de una consulta |
| 9. Pipeline completo | 9.1 | Extracción, limpieza, enriquecimiento, agregación y carga |

## Cómo se ejecuta

1. En Databricks: **Workspace → Import** y subir el notebook.
2. Conectarlo a **Serverless**.
3. Pulsar **Run all**. La primera celda crea el esquema `workspace.clase_28` y el volumen `workspace.clase_28.datos`.
4. Todas las consultas usan `trigger(availableNow=True)`, porque en Serverless una consulta no puede quedarse funcionando indefinidamente. La llegada de datos se simula escribiendo ficheros JSON nuevos en una carpeta del volumen.
5. Exportar el notebook con las salidas: **File → Export → IPython Notebook (.ipynb)**.

## Capturas

| 📸 Captura | Archivo | Qué debe verse |
|---|---|---|
| Configuración | `capturas/configuracion-codigo.png` y `capturas/configuracion-resultado.png` | `Entorno: databricks`, versión de Spark, `Carpeta de datos: /Volumes/workspace/clase_28/datos`, 4 particiones y zona UTC |
| Ejemplo 1.1 | `capturas/ejemplo-1-1-codigo.png` y `capturas/ejemplo-1-1-resultado.png` | `isStreaming` False y True, el esquema y los dos mensajes de error controlados |
| Ejemplo 2.1 | `capturas/ejemplo-2-1-codigo.png` y `capturas/ejemplo-2-1-resultado.png` | `¿Sigue activa? False`, 3 micro-batches con datos y 4 pedidos |
| Ejemplo 3.1 | `capturas/ejemplo-3-1-codigo.png` y `capturas/ejemplo-3-1-resultado.png` | Filas procesadas 4, 2 y 0; en destino 4, 6 y 6; tickets TK-1 a TK-6 |
| Ejemplo 4.1 | `capturas/ejemplo-4-1-codigo.png` y `capturas/ejemplo-4-1-resultado.png` | Resumen tras el lunes y tras el martes (sin fibra: 3 incidencias, 93,3 min) |
| Ejemplo 4.2 | `capturas/ejemplo-4-2-codigo.png` y `capturas/ejemplo-4-2-resultado.png` y `capturas/ejemplo-4-2-resultado-b.png` | Tablas de `update` y `complete`, y el mensaje de `append` rechazado |
| Ejemplo 5.1 | `capturas/ejemplo-5-1-codigo.png` y `capturas/ejemplo-5-1-resultado.png` | Esquema con `window` y 5 ventanas, con alerta en CF-1 de 06:15 |
| Ejemplo 5.2 | `capturas/ejemplo-5-2-codigo.png` y `capturas/ejemplo-5-2-resultado.png` | 4 ventanas y suma de las ventanas 8 |
| Ejemplo 5.3 | `capturas/ejemplo-5-3-codigo.png` y `capturas/ejemplo-5-3-resultado.png` | 3 sesiones: U-1 de 10,5 y 8,0 minutos, y U-2 de 6,0 |
| Ejemplo 6.1 | `capturas/ejemplo-6-1-codigo.png` y `capturas/ejemplo-6-1-resultado.png` | Watermarks 10:07, 10:26 y 10:26, y tabla de 4 filas |
| Ejemplo 6.2 | `capturas/ejemplo-6-2-codigo.png` y `capturas/ejemplo-6-2-resultado.png` | Parquet vacío en los lotes 1 y 2; en el 3, las horas 07:00 y 08:00 |
| Ejemplo 6.3 | `capturas/ejemplo-6-3-codigo.png` y `capturas/ejemplo-6-3-resultado.png` | `Pagos recibidos: 5`, `Pagos únicos: 3` |
| Ejemplo 7.1 | `capturas/ejemplo-7-1-codigo.png` y `capturas/ejemplo-7-1-resultado.png` | 3 carritos enriquecidos y SKU-9 desconocido |
| Ejemplo 8.1 | `capturas/ejemplo-8-1-codigo.png` y `capturas/ejemplo-8-1-resultado.png` | Consulta inactiva y los 2 micro-batches con su estado y watermark |
| Ejemplo 9.1 | `capturas/ejemplo-9-1-codigo.png` y `capturas/ejemplo-9-1-resultado.png` y `capturas/ejemplo-9-1-resultado-b.png` | Los dos lotes y la tabla final con 5 sesiones |
| Tabla en Catalog | `capturas/catalog-sesiones-carga-datos.png` y `capturas/catalog-sesiones-carga-esquema.png` | Catalog → workspace → clase_28 → tabla `sesiones_carga` |

## Diferencias respecto al enunciado en Databricks Serverless

En Serverless, `recentProgress` no informa de las filas leídas (`numInputRows` llega vacío, `None`). Por eso, tres salidas difieren de las del enunciado, sin que cambie el resultado de los datos:

| Ejemplo | Salida en Databricks | Esperada |
|---|---|---|
| 2.1 | `Micro-batches con datos: 0` (los 4 pedidos son correctos) | 3 |
| 3.1 | `filas procesadas: 0` en las tres ejecuciones (filas en destino 4, 6 y 6, correctas) | 4, 2 y 0 |
| 8.1 | `filas leídas = None` en los dos micro-batches (grupos 4 y 2 y watermark correctos) | 4 y 0 |

Cambio de código: `p["numInputRows"]` pasa a `(p["numInputRows"] or 0)` en los ejemplos 2.1 y 3.1; sin él da `TypeError: '>' not supported between instances of 'NoneType' and 'int'`.

## Notas

- En Databricks Serverless, los `print()` que haya dentro de `foreachBatch` no aparecen en la celda, porque la función se ejecuta en el servidor de Spark Connect. Por eso los ejemplos leen el resultado de las tablas después.
- Cada ejemplo borra y crea su carpeta con `preparar_carpeta()`, así que se puede volver a ejecutar desde cero.
