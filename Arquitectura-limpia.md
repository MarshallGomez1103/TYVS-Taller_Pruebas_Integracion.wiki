## Organización por capas

El proyecto aplica una arquitectura limpia para separar las reglas del negocio de los detalles técnicos, como la base de datos y HTTP.

```mermaid
flowchart LR
    Cliente["Cliente HTTP"] --> Controller["RegistryController<br/>delivery.rest"]
    Controller --> Registry["Registry<br/>application.usecase"]
    Registry --> Port["RegistryRepositoryPort<br/>application.port.out"]
    Port --> Repository["RegistryRepository<br/>infrastructure.persistence"]
    Repository --> Database["H2 o PostgreSQL"]
```

## Dominio

El paquete `domain.model` contiene los objetos que representan el problema de negocio:

- `Person`: representa la persona que se intenta registrar.
- `Gender`: define los géneros permitidos.
- `RegisterResult`: contiene los posibles resultados del registro.
- `PersonDTO`: representa el cuerpo JSON recibido por el endpoint.

El dominio no depende de Spring, JDBC ni de una base de datos.

## Aplicación

El paquete `application.usecase` contiene el caso de uso principal:

- `Registry`: valida las reglas para registrar un votante.
- `RegistryPersistenceException`: representa un error de persistencia traducido a una excepción de aplicación.

`Registry` depende de `RegistryRepositoryPort`, que es una interfaz. Por eso el caso de uso puede trabajar con un repositorio real o con un mock.

## Infraestructura

El paquete `infrastructure.persistence` contiene la implementación técnica para guardar y consultar datos:

- `RegistryRepository`: ejecuta sentencias SQL mediante JDBC.
- `RegistryRecord`: representa un registro recuperado de la base de datos.

Durante las pruebas se usa H2. Para pruebas de mayor fidelidad, Testcontainers puede levantar PostgreSQL en Docker.

## Entrega REST

El paquete `delivery.rest` expone la aplicación mediante HTTP:

- `RegistryController`: recibe solicitudes en `/register`.
- `RegistryExceptionHandler`: traduce errores a respuestas HTTP apropiadas.

Esta capa no implementa las reglas de negocio. Solo recibe la solicitud, llama al caso de uso y devuelve la respuesta al cliente.

## Ventaja para las pruebas

La separación por capas permite probar el mismo caso de uso de varias maneras:

- Con Mockito, usando un mock de `RegistryRepositoryPort`.
- Con H2, usando `RegistryRepository` real.
- Por HTTP, levantando la aplicación completa con Spring Boot.