# Repositorio de configuración y Config Server

Este repositorio cumple dos funciones en el ecosistema de microservicios Fintech:

1. Guarda los archivos de configuración (`.yml`) que consumen los servicios.
2. Contiene el código del Config Server (carpeta `config-server`).

Los servicios (`customer-service`, `product-service`, `eureka-server`) están en el repo: https://github.com/Lu20-08/TrabajoFinalUTN-Microservicios.git

## Archivos de configuración

Están en la **raíz** del repo. El Config Server solo lee lo que está en Git con commit y push.

| Archivo | Contenido |
|---|---|
| `application.yml` | Configuración común a todos: dirección de Eureka (`http://localhost:8761/eureka/`) |
| `customer-service.yml` | Puerto 8081 |
| `product-service.yml` | Puerto 8082 |

El nombre de cada archivo coincide con el `spring.application.name` del servicio que lo consume.

## Config Server

Está en la carpeta `config-server/config-server` (el proyecto Maven queda un nivel adentro). Corre en el puerto **8888** y lee la configuración de este mismo repositorio, rama `main`.

Para ejecutarlo, abrir ese proyecto en IntelliJ y correr `ConfigServerApplication`.

## Cómo verificar que funciona

Con el Config Server corriendo:

- `http://localhost:8888/product-service/default`
- `http://localhost:8888/customer-service/default`

En la lista `propertySources` tienen que aparecer `product-service.yml` o `customer-service.yml` según corresponda, junto con el `application.yml` común.

## Orden de arranque del ecosistema

1. **config-server** (este repo)
2. `eureka-server`
3. `product-service`
4. `customer-service`

Los dos últimos pasos y el detalle de los endpoints están en el README del repo de servicios.

## Credenciales

Este repo es público y no contiene contraseñas. H2 no necesita clave.
