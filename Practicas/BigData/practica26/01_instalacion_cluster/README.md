# 01 · Instalación del clúster Spark con Docker

Clúster local para la práctica 26: **Apache Spark 4.1.4**, 1 master, 3 workers (2 núcleos y 2 GB cada uno) y JupyterLab. Los ficheros usados están en [`../cluster/`](../cluster/).

## Equipo

| Elemento | Valor |
| --- | --- |
| Sistema | Windows 10 22H2 |
| Procesador | Intel i5-11400H (12 procesadores lógicos) |
| RAM | 15,7 GB |
| WSL | 3.0.5.0 |
| Docker Desktop / Engine | 4.101.0 / 29.10.1 |
| Docker Compose | v5.8.1 |

## Paso 1 · Comprobar WSL y Docker

```powershell
wsl --version
docker version
docker compose version
docker run --rm hello-world
```

![WSL, Docker y hello-world](../capturas/01-wsl-docker-hello-world.png)

![Docker Desktop](../capturas/02-docker-desktop.png)

## Paso 2 · Comprobar recursos del equipo

La virtualización debe aparecer habilitada.

![CPU y virtualización](../capturas/03-cpu-virtualizacion.png)

![Memoria](../capturas/04-memoria.png)

## Paso 3 · Preparar la carpeta del proyecto

```powershell
mkdir C:\cursos -Force
Expand-Archive -Path "$env:USERPROFILE\Downloads\spark-cluster.zip" -DestinationPath C:\cursos
dir C:\cursos\spark-cluster
```

![Descompresión de la carpeta](../capturas/05-descompresion-carpeta.png)

## Paso 4 · Construir la imagen

```powershell
cd C:\cursos\spark-cluster
docker compose build
docker images spark-curso
docker run --rm spark-curso:4.1.4 jupyter kernelspec list
```

La imagen incluye ya `matplotlib`, `seaborn` y `scikit-learn` (Paso 0.1 del enunciado). Versiones obtenidas: PySpark 4.1.4, matplotlib 3.10.9, seaborn 0.13.2, scikit-learn 1.7.2, pandas 2.3.3.

![Imagen construida, librerías y recursos](../capturas/06-build-imagen-librerias-recursos.png)

### Incidencia resuelta

La primera construcción falló en el bloque 6 del `Dockerfile`: la imagen oficial no trae la plantilla de `log4j2`. Se sustituyó ese bloque por uno que crea el fichero de configuración directamente (`rootLogger.level = warn`).

## Paso 5 · Asignar recursos a WSL

```powershell
notepad "$env:USERPROFILE\.wslconfig"
wsl --shutdown
```

![.wslconfig](../capturas/07-wslconfig.png)

## Paso 6 · Arrancar el clúster

```powershell
cd C:\cursos\spark-cluster
docker compose up -d
docker compose ps
```

![Contenedores en marcha](../capturas/08-compose-ps.png)

## Paso 7 · Comprobar el master y JupyterLab

- Interfaz del master: <http://localhost:8080> (deben verse 3 workers `ALIVE`).
- JupyterLab: <http://localhost:8888> (el token es el definido en `docker-compose.yml`).

![Master con 3 workers](../capturas/09-spark-master-3-workers.png)

![JupyterLab](../capturas/10-jupyterlab.png)

> `docker compose logs spark-master | Select-String "Registering worker"` no devuelve nada con esta imagen: ese mensaje es de nivel INFO y los logs están en WARN. El registro de los workers se comprueba en la interfaz del master.
