## Objetivo

Mockito permite reemplazar el repositorio real por un objeto simulado. De esta forma se prueba la lógica de `Registry` sin depender de H2, PostgreSQL o una conexión JDBC.

El archivo principal es [`RegistryWithMockTest.java`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java).

## Configuración

Antes de cada prueba se crea un mock de `RegistryRepositoryPort` y se inyecta en el caso de uso:

```java
repo = mock(RegistryRepositoryPort.class);
registry = new Registry(repo);
```

El mock responde únicamente según el comportamiento configurado en cada prueba.

## Escenarios verificados

| Caso | Configuración del mock | Resultado esperado |
|---|---|---|
| ID duplicado | `existsById(...)` devuelve `true` | `DUPLICATED` y nunca se llama a `save(...)` |
| Persona válida | `existsById(...)` devuelve `false` | `VALID` y se llama a `save(...)` |
| Falla al consultar | `existsById(...)` lanza `SQLException` | `RegistryPersistenceException` |
| Falla al guardar | `save(...)` lanza `SQLException` | `RegistryPersistenceException` |
| Persona menor de edad | No se configura el mock | `UNDERAGE` sin consultar el repositorio |
| Edad imposible | No se configura el mock | `INVALID_AGE` sin consultar el repositorio |

## Verificación de interacciones

Para comprobar que un duplicado no intenta guardarse se usa:

```java
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
```

Para confirmar que una persona válida sí se envía al repositorio se usa:

```java
verify(repo).save(8, "Luis", 30, true);
```

Estas aserciones verifican la conversación entre `Registry` y su puerto de persistencia.

## Simulación de errores

Cuando un método devuelve un valor, Mockito puede usar `when(...).thenThrow(...)`.

Para `save(...)`, que es un método `void`, se utiliza `doThrow(...).when(...)`:

```java
doThrow(new java.sql.SQLException("Error al guardar"))
        .when(repo).save(16, "Samanta S", 30, true);
```

La prueba confirma que el caso de uso no expone directamente el error técnico, sino que lo traduce a `RegistryPersistenceException`.

## Diferencia frente a H2

Las pruebas con Mockito son unitarias porque el repositorio no es real. Son rápidas y permiten simular fallos difíciles de provocar.

Las pruebas con H2 son de integración porque ejecutan SQL y consultan una base de datos real en memoria. Ambas técnicas son necesarias porque verifican riesgos diferentes.