## Conclusiones técnicas

La técnica que presentó mayor dificultad fue Pact, porque es una forma de prueba que no se había utilizado previamente. A diferencia de las pruebas unitarias o de integración tradicionales, Pact verifica el acuerdo entre un consumidor y un proveedor. En este caso, permitió comprobar que el servicio de certificados recibe las respuestas que espera de la Registraduría.

Mockito y H2 cumplen funciones diferentes. Mockito permite realizar pruebas unitarias, ya que reemplaza el repositorio por un objeto simulado y permite comprobar interacciones o errores controlados. H2 permite realizar pruebas de integración porque utiliza una base de datos real en memoria. Por esta razón, ambas técnicas son necesarias: una valida la lógica aislada y la otra valida la comunicación con la persistencia.

La ejecución con `mvn verify` fue necesaria porque las pruebas de integración y sistema usan el sufijo `IT.java`. Estas pruebas no se ejecutan con `mvn test`, mientras que `mvn verify` ejecuta tanto las pruebas unitarias como las pruebas de integración y sistema.

El defecto controlado de la columna `nombre` mostró la importancia de mantener consistencia entre el esquema SQL y el código Java. Aunque la consulta recuperaba un registro existente, el mapeo falló porque la columna real se llama `name`. La prueba de integración permitió detectar este problema y validar la corrección después de restaurar el nombre adecuado.

En conclusión, el taller permitió comprobar que las pruebas unitarias, de integración, de sistema y de contrato detectan problemas diferentes. La combinación de estas técnicas aumentó la confianza en el comportamiento de la aplicación y permitió obtener una cobertura combinada del 90%.