## Pruebas unitarias

Las pruebas unitarias verifican una clase o comportamiento de forma aislada. En este proyecto, `RegistryWithMockTest` usa Mockito para reemplazar el repositorio por un mock.

Estas pruebas permiten comprobar reglas de negocio e interacciones sin crear una base de datos real.

Ejemplos:

- Detectar un ID duplicado cuando el repositorio indica que ya existe.
- Verificar que `save(...)` se invoque para una persona válida.
- Simular una excepción de persistencia y comprobar que se traduzca a `RegistryPersistenceException`.

## Pruebas de integración

Las pruebas de integración verifican que varias partes reales del sistema funcionen juntas. En este taller, `RegistryIT` conecta el caso de uso `Registry` con `RegistryRepository` y una base de datos H2 en memoria.

Estas pruebas validan operaciones reales de SQL, persistencia y consultas a la base de datos.

Ejemplos:

- Registrar una persona válida y comprobar que quedó almacenada.
- Detectar un registro duplicado consultando H2.
- Confirmar que una persona menor de edad, fallecida o con edad imposible no quede persistida.

## Pruebas de sistema

Las pruebas de sistema verifican la aplicación desde su interfaz pública, sin depender de sus clases internas. En este proyecto, `RegistryControllerIT` levanta Spring Boot y envía solicitudes HTTP al endpoint `/register`.

Ejemplos:

- Enviar un JSON válido y recibir `HTTP 200` con `VALID`.
- Enviar dos solicitudes con el mismo ID y recibir `DUPLICATED`.
- Enviar un género no válido y recibir `HTTP 400 Bad Request`.

## Comparación

| Tipo de prueba | Qué ejecuta | Ejemplo en el proyecto | Qué permite detectar |
|---|---|---|---|
| Unitaria | Una clase con dependencias simuladas | `RegistryWithMockTest` | Reglas de negocio e interacciones esperadas |
| Integración | Capas reales y H2 | `RegistryIT` | Errores de SQL, persistencia y comunicación entre capas |
| Sistema | Aplicación completa por HTTP | `RegistryControllerIT` | Problemas en el endpoint, JSON, configuración y respuesta HTTP |

## Ejecución con Maven

- `mvn test` ejecuta las pruebas con nombres terminados en `Test`.
- `mvn verify` ejecuta las pruebas unitarias y también las que terminan en `IT`.

Por esta razón, las pruebas que usan H2, HTTP, Pact o Testcontainers terminan en `IT`.