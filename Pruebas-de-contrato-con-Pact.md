## Objetivo

Las pruebas de contrato verifican el acuerdo HTTP entre dos servicios sin necesidad de ejecutarlos juntos.

En este proyecto participan:

- **Proveedor:** Registraduría.
- **Consumidor:** servicio de certificados.

El consumidor necesita saber qué respuesta recibirá al intentar registrar un votante. Pact convierte esa expectativa en un contrato verificable.

## Lado consumidor

El archivo [`CertificadoServicePactTest.java`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/certificados/CertificadoServicePactTest.java) declara las interacciones esperadas por el servicio de certificados.

Los escenarios implementados son:

| Escenario | Respuesta esperada de Registraduría | Resultado del consumidor |
|---|---|---|
| Votante válido | HTTP 200 con `VALID` | Emite un certificado |
| Votante duplicado | HTTP 200 con `DUPLICATED` | No emite certificado |

Al ejecutar la prueba se genera un archivo de pacto en:

```text
target/pacts/certificados-registraduria.json
```

## Ejemplo de contrato

```java
.given("no hay ningun votante registrado con id 900")
.uponReceiving("un registro de votante valido")
.path("/register")
.method("POST")
.willRespondWith()
.status(200)
.body("VALID");
```

El consumidor define qué necesita recibir, pero no conoce la base de datos ni la implementación interna del proveedor.

## Lado proveedor

El archivo [`RegistraduriaProviderPactIT.java`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistraduriaProviderPactIT.java) verifica que Registraduría cumpla las interacciones declaradas por el consumidor.

La prueba levanta la aplicación y reproduce cada interacción del pacto.

## Estados del proveedor

Cada condición previa del contrato se prepara con `@State`.

Ejemplo:

```java
@State("ya existe un votante registrado con id 901")
void conVotante901() {
    registry.registerVoter(
            new Person("Luis", 901, 40, Gender.MALE, true)
    );
}
```

El consumidor solicita un estado por nombre. El proveedor decide cómo prepararlo internamente.

## Resultado

La verificación del proveedor se ejecutó correctamente durante:

```bash
mvn clean verify
```

Pact verificó las dos interacciones definidas entre `certificados` y `registraduria`.

## Importancia

Las pruebas HTTP convencionales comprueban que la Registraduría funciona para sus propias pruebas. Pact añade una verificación distinta: confirma que el proveedor mantiene el formato y las respuestas que el consumidor realmente espera.