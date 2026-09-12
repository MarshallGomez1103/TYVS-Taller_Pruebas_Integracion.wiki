## Ejecución de pruebas

La validación general del proyecto se ejecutó con:

```bash
mvn clean verify
```

El resultado final fue:

```text
BUILD SUCCESS
Tests run: 18
Failures: 0
Errors: 0
Skipped: 5
```

Las cinco pruebas omitidas pertenecen a Testcontainers con PostgreSQL. Docker no está disponible en el entorno actual, por lo cual dichas pruebas se omiten de forma controlada.

## Cobertura JaCoCo

Se configuró un reporte combinado para unir la cobertura de pruebas unitarias e integración:

```text
target/site/jacoco-merged/index.html
```

Resultados de cobertura combinada:

| Métrica | Resultado |
|---|---|
| Cobertura global de instrucciones | 90% |
| Cobertura global de ramas | 70% |
| Paquete `application.usecase` | 100% |
| Paquete `delivery.rest` | 80% |
| Paquete `infrastructure.persistence` | 89% |

La cobertura global supera el mínimo de 80% solicitado en el taller. Los paquetes de aplicación y entrega también superan el mínimo de 70%.

## Reportes generados

| Reporte | Ubicación | Contenido |
|---|---|---|
| Unitarias | `target/site/jacoco/index.html` | Cobertura de pruebas `*Test.java` |
| Integración y sistema | `target/site/jacoco-it/index.html` | Cobertura de pruebas `*IT.java` |
| Combinado | `target/site/jacoco-merged/index.html` | Cobertura total de ambas clases de pruebas |

## Evidencias

Agregar aquí las capturas de:

1. La salida de `mvn clean verify` con `BUILD SUCCESS`.
2. El reporte `jacoco-merged` con 90% de cobertura.
3. La matriz de pruebas.
4. Una solicitud o prueba HTTP al endpoint `/register`.

## Observación sobre Testcontainers

Las pruebas contra PostgreSQL están implementadas y Maven las detecta. Para ejecutarlas se requiere que Docker esté activo y accesible desde el sistema.