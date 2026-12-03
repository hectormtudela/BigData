# Práctica 28 · `optimizaciones.ipynb` (Clase 29, sesión 2: optimizaciones en PySpark)

Notebook ejecutado de principio a fin con todas sus salidas visibles, en el clúster Spark 4.1.4 en Docker (Tutorial 2). Temas: shuffle, `repartition`/`coalesce`, AQE, broadcast join, salting, UDF frente a funciones nativas, formatos (Parquet), `persist` y escritura de ficheros.

## Ejecución celda a celda

### Celda 1 · Celda de configuración común

![Celda de configuración común](capturas/optim_celda01.png)

### Celda 2 · Celda de funciones auxiliares

![Celda de funciones auxiliares](capturas/optim_celda02.png)

### Celda 3 · Ejemplo 1.1 · ¿Qué operaciones provocan un shuffle? Pedidos de una red

![Ejemplo 1.1 · ¿Qué operaciones provocan un shuffle? Pedidos de una red](capturas/optim_celda03.png)

### Celda 4 · Ejemplo 2.1 · repartition() frente a coalesce(): lecturas de contadore

![Ejemplo 2.1 · repartition() frente a coalesce(): lecturas de contadore](capturas/optim_celda04.png)

### Celda 5 · Ejemplo 2.2 · Repartir por una columna: envíos de una empresa de mensa

![Ejemplo 2.2 · Repartir por una columna: envíos de una empresa de mensa](capturas/optim_celda05.png)

### Celda 6 · Ejemplo 2.3 · El problema de los ficheros pequeños: ventas de una cade

![Ejemplo 2.3 · El problema de los ficheros pequeños: ventas de una cade](capturas/optim_celda06.png)

### Celda 7 · Ejemplo 3.1 · La agregación parcial: llamadas de un centro de atención

![Ejemplo 3.1 · La agregación parcial: llamadas de un centro de atención](capturas/optim_celda07.png)

### Celda 8 · Ejemplo 3.2 · spark.sql.shuffle.partitions y AQE: movimientos de una e

![Ejemplo 3.2 · spark.sql.shuffle.partitions y AQE: movimientos de una e](capturas/optim_celda08.png)

### Celda 9 · Ejemplo 3.3 · Broadcast join frente a sort-merge join: reservas de una

![Ejemplo 3.3 · Broadcast join frente a sort-merge join: reservas de una](capturas/optim_celda09.png)

### Celda 10 · Ejemplo 3.4 · Datos sesgados y salting: pedidos de un comercio con tie

![Ejemplo 3.4 · Datos sesgados y salting: pedidos de un comercio con tie](capturas/optim_celda10.png)

### Celda 11 · Ejemplo 4.1 · UDF de Python frente a funciones de Spark: emails de una

![Ejemplo 4.1 · UDF de Python frente a funciones de Spark: emails de una](capturas/optim_celda11.png)

### Celda 12 · Ejemplo 4.2 · El tamaño de los datos según el formato: lecturas de con

![Ejemplo 4.2 · El tamaño de los datos según el formato: lecturas de con](capturas/optim_celda12.png)

### Celda 13 · Ejemplo 5.1 · El perfil de las tarjetas de un banco

![Ejemplo 5.1 · El perfil de las tarjetas de un banco](capturas/optim_celda13.png)

### Celda 14 · Ejemplo 5.2 · persist() con distintos niveles: lecturas de sensores de

![Ejemplo 5.2 · persist() con distintos niveles: lecturas de sensores de](capturas/optim_celda14.png)

### Celda 15 · Ejemplo 6.1 · Los cobros de cuotas de una cadena de gimnasios

![Ejemplo 6.1 · Los cobros de cuotas de una cadena de gimnasios](capturas/optim_celda15.png)

### Celda 16 · Cerrar la sesión

![Cerrar la sesión](capturas/optim_celda16.png)

