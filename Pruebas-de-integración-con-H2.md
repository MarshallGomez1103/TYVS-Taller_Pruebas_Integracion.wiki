## Objetivo

Las pruebas de integración con H2 verifican que el caso de uso `Registry` funcione junto con el repositorio real `RegistryRepository` y una base de datos en memoria.

El archivo principal es [`RegistryIT.java`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java).

## Configuración de la prueba

Cada prueba crea una base de datos H2 en memoria y limpia la tabla antes de ejecutarse:

```java
RegistryRepository repository = new RegistryRepository(
        "jdbc:h2:mem:regdb_usecase_it;DB_CLOSE_DELAY=-1"
);

repository.initSchema();
repository.deleteAll();

repo = repository;
registry = new Registry(repo);
```

Esto permite que los casos sean independientes entre sí y que no dependan de una base de datos externa.

## Patrón AAA

Las pruebas siguen el patrón Arrange, Act y Assert:

- **Arrange:** se crea la persona y se prepara el estado inicial.
- **Act:** se llama a `registry.registerVoter(...)`.
- **Assert:** se verifica el resultado y el estado real de la base de datos.

## Casos implementados

| Caso | Resultado esperado | Verificación adicional |
|---|---|---|
| Persona válida | `VALID` | El ID existe en H2 |
| Registro duplicado | `DUPLICATED` | El primer registro permanece guardado |
| Persona menor de edad | `UNDERAGE` | El ID no existe en H2 |
| Edad imposible | `INVALID_AGE` | El ID no existe en H2 |
| Persona fallecida | `DEAD` | El ID no existe en H2 |
| Consulta de registro válido | Datos recuperados correctamente | Se comprueban ID, nombre, edad y estado de vida |

## Aserción de persistencia

No basta con verificar que el método devuelva `VALID`. Esta aserción confirma que la información realmente quedó guardada:

```java
assertTrue(repo.existsById(100));
```

Para los casos rechazados se comprueba lo contrario:

```java
assertFalse(repo.existsById(101));
```

## Resultado de ejecución

Las pruebas H2 se ejecutan con:

```bash
mvn clean verify
```

La validación final terminó con `BUILD SUCCESS`. Las pruebas de H2 se ejecutaron correctamente; las únicas pruebas omitidas corresponden a Testcontainers, porque Docker no está disponible en el entorno actual.