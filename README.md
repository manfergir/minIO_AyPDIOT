# Práctica MinIO - Agregación y Presentación de Datos en IoT

Este repositorio contiene un entorno dockerizado para desplegar un servidor de almacenamiento de objetos (MinIO) y simular la ingesta de datos de sensores IoT.

## Requisitos
* Docker
* Docker Compose
* Git

## Instrucciones para la Demo

1. Clonar el repositorio:
   `git clone https://github.com/manfergir/minIO_AyPDIOT.git`

2. Acceder al directorio:
   `cd minIO_AyPDIOT`

3. Desplegar el entorno:
   `docker-compose up -d`

4. Acceder a la consola de cliente:
   `docker exec -it minio-client sh`
