## Objetivo

H2 permite ejecutar pruebas rápidas en memoria, pero no se comporta exactamente igual que PostgreSQL. Testcontainers permite levantar una instancia real de PostgreSQL dentro de Docker durante la ejecución de las pruebas.

El archivo principal es [`RegistryRepositoryPostgresIT.java`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java).

## Configuración

La prueba configura un contenedor PostgreSQL estático:

```java
@Container
private static final PostgreSQLContainer<?> POSTGRES =
        new PostgreSQLContainer<>("postgres:16-alpine")
                .withDatabaseName("registraduria")
                .withUsername("tyvs")
                .withPassword("tyvs");
```

El contenedor es estático para iniciar PostgreSQL una sola vez por clase, evitando que cada método de prueba cree una instancia nueva.

## Casos implementados

| Caso | Propósito |
|---|---|
| Persistencia y duplicado | Comprueba que PostgreSQL guarda el primer registro y rechaza el duplicado |
| Lectura de registro | Guarda una persona y recupera sus datos desde PostgreSQL |
| Nombre demasiado largo | Verifica el comportamiento ante un valor que supera la longitud permitida |
| Identificador SQL entre comillas | Evidencia una diferencia entre H2 y PostgreSQL |
| Motor activo | Confirma que la prueba se está ejecutando realmente sobre PostgreSQL |

## Diferencia entre H2 y PostgreSQL

Una consulta como la siguiente puede comportarse diferente según el motor:

```sql
SELECT "name" FROM registry
```

H2 trata los identificadores sin comillas como mayúsculas, mientras PostgreSQL los trata como minúsculas. Por eso una consulta puede funcionar en PostgreSQL y fallar en H2.

Esta diferencia demuestra que una prueba verde con H2 no garantiza por sí sola que el SQL sea portable a PostgreSQL.

## Estado de ejecución actual

Las pruebas están implementadas y Maven las reconoce. Sin embargo, Docker no está disponible en el equipo actual, por lo que Testcontainers las omite de forma controlada.

La ejecución reporta:

```text
Tests run: 5, Failures: 0, Errors: 0, Skipped: 5
```

Esto no indica un error en las pruebas ni en el código. Para ejecutarlas será necesario iniciar Docker y volver a correr:

```bash
mvn clean verify
```

## Comparación

| Característica | H2 | Testcontainers con PostgreSQL |
|---|---|---|
| Velocidad | Alta | Menor, porque inicia un contenedor |
| Requiere Docker | No | Sí |
| Fidelidad frente a PostgreSQL | Parcial | Alta |
| Uso principal | Ciclo rápido de desarrollo | Verificación previa a integración o despliegue |