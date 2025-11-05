Este es un repositorio que ayuda en el proceso de instalación y despliegue de ThingsBoard usando Docker. Toma como base la información ofrecida por ThingsBoard.io en su [Documentación Oficial.](https://thingsboard.io/docs/user-guide/install/docker/?ubuntuThingsboardQueue=kafka)



# ThingsBoard CE - Despliegue en Docker

Despliegue reproducible de ThingsBoard Community Edition (CE) en contenedores Docker, con base de datos PostgreSQL y mensajería Kafka.  

El objetivo es ofrecer un entorno de instalación portable, estable y seguro que pueda ejecutarse en cualquier máquina Linux, macOS o Windows con Docker.



## Arquitectura

Servicios incluidos:

| Servicio        | Rol principal                             | Puerto |
|-----------------|--------------------------------------------|---------|
| **PostgreSQL**  | Base de datos para ThingsBoard             | 5432 (interno) |
| **Kafka** | Cola de mensajería para el bus interno de ThingsBoard | 9092 |
| **ThingsBoard CE** | Servidor principal IoT (backend + UI)   | 8080 |
| **Docker Volumes** | Almacenamiento persistente de datos     | — |

## Requisitos

- Docker ≥ 24.0  
- Docker Compose ≥ 2.24  
- Al menos 4 GB de RAM libres  
- CPU de 2 núcleos o más  
- Conexión a Internet para descargar imágenes

## Instalación y uso

### Clonar el repositorio

```bash
git clone https://github.com/luiscastrillo97/thingsboard-deploy-template.git

cd thingsboard-deploy-template
```

### Generar archivo de variables de entorno

Crea un archivo ```.env``` en la carpeta donde tienes el ```docker-compose.yml```. Ten en cuenta que los servicios necesitan que se suplan las siguientes variables:

```bash
# Postgres
POSTGRES_IMAGE=postgres:16
POSTGRES_DB=thingsboard
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_PORT=5432

# Kafka
KAFKA_IMAGE=bitnamilegacy/kafka:4.0
KAFKA_PLAINTEXT_PORT=9092

# ThingsBoard
TB_IMAGE=thingsboard/tb-node:4.1.0
TB_HTTP_PORT=8080
TB_TRANSPORT_API_PORT=7070
TB_MQTT_PORT=1883
TB_MQTTS_PORT=8883
TB_COAP_UDP_PORT_RANGE=5683-5688

```

La mayoría de estas variables de entorno son opcionales, ya que cuentan con valores por defecto en el ```docker-compose.yml```. Sin embargo, variables como ```POSTGRES_DB```, ```POSTGRES_USER```,  ```POSTGRES_PASSWORD``` y ```POSTGRES_PORT``` si son obligatorias que existan en el archivo ```.env```.

Ahora bien, este repositorio, debido a su naturaleza (la base de datos se puede acceder desde otra máquina), cuenta con la opción de exponer el puerto por donde se va a acceder a la base de datos PostgreSQL, por lo que, se recomienda usar contraseñas fuertes para el acceso a esta. Sin embargo, en caso de que esta opción no se encuentre contemplada, se recomienda cambiar las líneas 6 y 7 del ```docker-compose.yml```:

```bash
ports:
      - "${POSTGRES_PORT}:5432"
```

Por las siguientes:

```bash
ports:
      - 5432
```
Esto con el fin de limitar el acceso a la base de datos solo desde su localhost y no desde otros destinos.

## Ejecutar servicios

Ejecute los comandos en el siguiente orden. Primero:

```bash
docker compose run --rm -e INSTALL_TB=true -e LOAD_DEMO=true thingsboard-ce
```

Luego:

```bash
docker compose up -d
```

Finalmente, al ejecutar el comando:

```bash
docker compose ps
```
ó
```bash
docker-compose ps
``` 

Deberán aparecer los servicios de ThingsBoard, Kafka y PostgreSQL en funcionamiento. Asimismo, ya puedes abrir ThingsBoard desde tu navegador, abriendo [http://{your-host-ip}:8080](http://{your-host-ip}:8080) en tu navegador. Por ejemplo, si lo instalaste desde tu ordenador, puedes navegar a http://localhost:8080, y encontrarás la página de inicio de sesión.

## Acceso a ThingsBoard

Si se toma en cuenta la documentación oficial de ThingsBoard, allí encontrará que los usuarios y contraseñas por defecto son las siguientes:

* System Administrator: sysadmin@thingsboard.org / sysadmin
* Tenant Administrator: tenant@thingsboard.org / tenant
* Customer User: customer@thingsboard.org / customer

Se recomienda cambiar las contraseñas por defecto, y eliminar los Customer Users para que tu entorno se encuentre limpio.
