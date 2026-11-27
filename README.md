# ActiveWeb simple example

Follow these simple steps to run this app:


* AdjustJDBC connection parameters in [database.properties](src/main/resources/database.properties)

* Create two empty schemas in MySQL DB

```
mvn db-migrator:create
```

* Run the application

```
mvn jetty:run
```

* Navigate with browser

    to: [http://localhost:8080/](http://localhost:8080/)

## Ficha del proyecto

Servicio certificador Java con código Maven, SQL y paquetes históricos de distribución.

### Contenido

- [release](./release), [src](./src), [scripts](./scripts), [pom.xml](./pom.xml).

### Uso

Revisa [pom.xml](./pom.xml) para consultar la versión de Java, las dependencias y los módulos Maven. Configura los servicios externos por separado.

### Origen

- [Repositorio de origen](https://github.com/mac2394q/fts-servicio-certificador)
