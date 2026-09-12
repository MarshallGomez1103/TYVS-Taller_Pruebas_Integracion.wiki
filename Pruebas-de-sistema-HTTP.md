## Objetivo

Las pruebas de sistema verifican la aplicación completa desde su interfaz HTTP. No crean directamente objetos `Registry` ni consultan el repositorio desde la prueba. En su lugar, envían solicitudes al endpoint `/register`, igual que lo haría un cliente real.

El archivo principal es [`RegistryControllerIT.java`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java).

## Configuración

La aplicación se levanta con Spring Boot en un puerto aleatorio:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
```

La prueba usa `TestRestTemplate` para enviar solicitudes HTTP y recibir respuestas:

```java
@Autowired
private TestRestTemplate rest;
```

Cada prueba usa una base H2 exclusiva para evitar que los datos se mezclen con otras clases de prueba.

## Casos implementados

| Caso | Solicitud | Resultado esperado |
|---|---|---|
| Registro válido | Persona adulta y viva | HTTP 200, cuerpo `VALID` |
| Registro duplicado | Dos solicitudes con el mismo ID | HTTP 200, cuerpo `DUPLICATED` |
| Persona menor de edad | Edad 17 | HTTP 200, cuerpo `UNDERAGE` |
| Persona fallecida | `alive=false` | HTTP 200, cuerpo `DEAD` |
| Género no válido | `gender="X"` | HTTP 400 Bad Request |

## Ejemplo de solicitud

```java
String json = "{\"name\":\"Ana\",\"id\":100,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}";

HttpHeaders headers = new HttpHeaders();
headers.setContentType(MediaType.APPLICATION_JSON);

ResponseEntity<String> response = rest.postForEntity(
        "/register",
        new HttpEntity<>(json, headers),
        String.class
);
```

## Aserciones

La respuesta se valida por medio del código HTTP y el cuerpo:

```java
assertEquals(HttpStatus.OK, response.getStatusCode());
assertEquals("VALID", response.getBody());
```

Para una entrada inválida se verifica que la aplicación responda con un error del cliente:

```java
assertEquals(HttpStatus.BAD_REQUEST, response.getStatusCode());
```

## Alcance de la prueba

Este tipo de prueba recorre el flujo completo:

```text
Solicitud HTTP -> Controller -> Registry -> Repository -> H2 -> Respuesta HTTP
```

Por eso puede detectar errores de mapeo JSON, configuración de Spring, controladores, manejo de excepciones y respuestas HTTP que una prueba unitaria no detectaría.