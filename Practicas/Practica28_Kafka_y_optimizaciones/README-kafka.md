# Práctica 28 · `kafka.ipynb` (Clase 29, sesión 1: Structured Streaming con Kafka)

Notebook ejecutado de principio a fin con todas sus salidas visibles. Entorno: clúster Spark 4.1.4 en Docker (Tutorial 2) y Kafka `apache/kafka:4.1.0` (KRaft, 3 particiones por topic).

## Entorno
- Servicio `kafka` añadido al `docker-compose.yml` del clúster (listener interno `kafka:9092`, externo `localhost:9094`) y arrancado con `docker compose up -d`.
- 8 topics creados con `kafka-topics.sh --create`: `envios`, `transacciones`, `telemetria`, `peajes`, `maquinas`, `alertas`, `pagos`, `alertas_fraude`.
- Conector: `org.apache.spark:spark-sql-kafka-0-10_2.13:<versión de PySpark>`, descargado con `spark.jars.packages`.
- **Único cambio respecto al notebook de la clase:** en la celda de configuración, para `ENTORNO == "docker"`, se fija `-Duser.home=/tmp` y `spark.jars.ivy=/tmp/ivy2`, porque el usuario del contenedor no tiene HOME y Ivy no podía guardar el conector.

## Arranque de Kafka y creación de los topics

`docker compose up -d` (imagen `apache/kafka:4.1.0` descargada y los 7 contenedores iniciados) y creación de los 8 topics con `kafka-topics.sh --create` (3 particiones, factor de replicación 1). El aviso sobre `.` y `_` en los nombres es inofensivo.

![Terminal: docker compose up y creación de los topics](capturas/terminal_docker_compose_y_topics.png)

## Docker Desktop

Los 7 contenedores del proyecto `spark-cluster` en ejecución: `kafka`, `spark-master`, 3 `spark-worker` y `jupyter`.

![Docker Desktop con los contenedores en ejecución](capturas/docker_desktop_contenedores.jpg)

## Ejecución celda a celda

### Celda 1 · Celda de configuración común

![Celda de configuración común](capturas/kafka_celda01.png)

### Celda 2 · Celda de funciones auxiliares

![Celda de funciones auxiliares](capturas/kafka_celda02.png)

### Celda 3 · Celda de comprobación de la conexión

![Celda de comprobación de la conexión](capturas/kafka_celda03.png)

### Celda 4 · Ejemplo 1.1 · Envíos de una empresa de paquetería

![Ejemplo 1.1 · Envíos de una empresa de paquetería](capturas/kafka_celda04.png)

### Celda 5 · Ejemplo 2.1 · Los mensajes en bruto de una cadena de tiendas

![Ejemplo 2.1 · Los mensajes en bruto de una cadena de tiendas](capturas/kafka_celda05.png)

### Celda 6 · Ejemplo 2.2 · De mensaje JSON a columnas

![Ejemplo 2.2 · De mensaje JSON a columnas](capturas/kafka_celda06.png)

### Celda 7 · Ejemplo 3.1 · Telemetría de una flota de autobuses urbanos

![Ejemplo 3.1 · Telemetría de una flota de autobuses urbanos](capturas/kafka_celda07.png)

### Celda 8 · Ejemplo 4.1 · Pasos por los peajes de una autopista

![Ejemplo 4.1 · Pasos por los peajes de una autopista](capturas/kafka_celda08.png)

### Celda 9 · Ejemplo 5.1 · Alertas de las máquinas de una planta de envasado

![Ejemplo 5.1 · Alertas de las máquinas de una planta de envasado](capturas/kafka_celda09.png)

### Celda 10 · Ejemplo 7.1 · Pagos con tarjeta de una red de comercios

![Ejemplo 7.1 · Pagos con tarjeta de una red de comercios](capturas/kafka_celda10.png)

### Celda 11 · Cerrar la sesión y liberar los recursos

![Cerrar la sesión y liberar los recursos](capturas/kafka_celda11.png)

