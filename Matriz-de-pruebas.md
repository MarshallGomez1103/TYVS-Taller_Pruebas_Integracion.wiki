Esta matriz relaciona cada escenario con la técnica de prueba y el método que lo valida. Las pruebas con Testcontainers están implementadas, pero quedan pendientes de evidencia mientras Docker no esté disponible.

| Caso | Entrada o condición | Resultado esperado | Tipo | Test que lo valida | Estado |
|---|---|---|---|---|---|
| Registro válido | ID 100, edad 30, viva | `VALID` y registro persistido | Integración H2 | `RegistryIT.shouldRegisterValidPerson()` | Ejecutado |
| Registro duplicado | Dos personas con ID 100 | Primera `VALID`, segunda `DUPLICATED` | Integración H2 | `RegistryIT.shouldPersistValidVoterAndRejectDuplicates()` | Ejecutado |
| Persona menor de edad | ID 101, edad 17 | `UNDERAGE` y no persistencia | Integración H2 | `RegistryIT.shouldNotPersistUnderagePerson()` | Ejecutado |
| Edad imposible | ID 102, edad -1 | `INVALID_AGE` y no persistencia | Integración H2 | `RegistryIT.shouldNotPersistPersonWithImpossibleAge()` | Ejecutado |
| Persona fallecida | ID 103, `alive=false` | `DEAD` y no persistencia | Integración H2 | `RegistryIT.shouldNotPersistDeadPerson()` | Ejecutado |
| Consulta de registro | ID 104, persona válida | Recupera ID, nombre, edad y estado | Integración H2 | `RegistryIT.shouldRetrievePersistedPersonById()` | Ejecutado |
| Duplicado informado por el repositorio | Mock responde `true` | `DUPLICATED` y nunca llama `save` | Mockito | `RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists()` | Ejecutado |
| Registro válido con mock | Mock responde `false` | `VALID` y llama `save` | Mockito | `RegistryWithMockTest.shouldSaveWhenPersonIsValid()` | Ejecutado |
| Falla al consultar | Mock lanza `SQLException` en `existsById` | `RegistryPersistenceException` | Mockito | `RegistryWithMockTest.shouldWrapPersistenceFailure()` | Ejecutado |
| Falla al guardar | Mock lanza `SQLException` en `save` | `RegistryPersistenceException` | Mockito | `RegistryWithMockTest.shouldWrapPersistenceFailureWhenSaveFails()` | Ejecutado |
| Registro HTTP válido | JSON de persona adulta válida | HTTP 200 y `VALID` | Sistema HTTP | `RegistryControllerIT.shouldRegisterValidPerson()` | Ejecutado |
| Duplicado por HTTP | Dos solicitudes con el mismo ID | HTTP 200 y `DUPLICATED` | Sistema HTTP | `RegistryControllerIT.shouldReturnDuplicatedWhenIdAlreadyRegistered()` | Ejecutado |
| Menor de edad por HTTP | JSON con edad 17 | HTTP 200 y `UNDERAGE` | Sistema HTTP | `RegistryControllerIT.shouldReturnUnderageWhenPersonIsMinor()` | Ejecutado |
| Persona fallecida por HTTP | JSON con `alive=false` | HTTP 200 y `DEAD` | Sistema HTTP | `RegistryControllerIT.shouldReturnDeadWhenPersonIsNotAlive()` | Ejecutado |
| Género no válido | JSON con `gender="X"` | HTTP 400 | Sistema HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenGenderIsNotValid()` | Ejecutado |
| Duplicado en PostgreSQL | Dos registros con el mismo ID | Rechazo de duplicado | Testcontainers | `RegistryRepositoryPostgresIT.shouldPersistAndRejectDuplicate()` | Pendiente: Docker |
| Lectura desde PostgreSQL | Registro guardado y consultado | Datos recuperados correctamente | Testcontainers | `RegistryRepositoryPostgresIT.shouldRoundTripRecord()` | Pendiente: Docker |
| Diferencia de dialecto SQL | Consulta con `"name"` | PostgreSQL resuelve el identificador | Testcontainers | `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier()` | Pendiente: Docker |
| Contrato de votante válido | Registro válido del consumidor | Se emite certificado | Pact consumidor | `CertificadoServicePactTest.emiteCertificadoCuandoElVotanteEsValido()` | Ejecutado |
| Contrato de duplicado | Registro con ID existente | No se emite certificado | Pact consumidor | `CertificadoServicePactTest.noEmiteCertificadoCuandoElVotanteEstaDuplicado()` | Ejecutado |
| Verificación del contrato | Pactos de certificados | El proveedor cumple las interacciones | Pact proveedor | `RegistraduriaProviderPactIT.verificarPacto()` | Ejecutado |