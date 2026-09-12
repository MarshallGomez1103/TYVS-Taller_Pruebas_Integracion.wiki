## Propósito del proyecto

Este proyecto representa una Registraduría simplificada que permite registrar votantes y validar reglas básicas del dominio antes de almacenar la información.

El sistema determina si una persona puede ser registrada según su identificación, edad y condición de vida. También evita registros duplicados y expone la funcionalidad mediante un endpoint HTTP.

## Integrante

- Elioth Thomas Gomez Morales

## Alcance funcional

El sistema evalúa los siguientes resultados al intentar registrar una persona:

- `VALID`: la persona cumple las condiciones y queda registrada.
- `DUPLICATED`: ya existe un registro con el mismo ID.
- `UNDERAGE`: la persona tiene una edad menor a 18 años.
- `INVALID_AGE`: la edad es imposible, por ejemplo, menor que cero.
- `DEAD`: la persona no está viva.
- `INVALID`: la entrada no tiene un ID válido o la persona es nula.

## Arquitectura y pruebas

La solución está organizada en capas de dominio, aplicación, infraestructura y entrega REST.

El taller incluye pruebas con Mockito, H2, HTTP, Pact y Testcontainers. La validación general se ejecuta con:

```bash
mvn clean verify