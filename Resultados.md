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

### Ejecución final

<img width="1812" height="881" alt="image" src="https://github.com/user-attachments/assets/1f1fa4c6-9fa2-47f0-b769-bc100759ff58" />


### Cobertura combinada

<img width="1918" height="331" alt="image" src="https://github.com/user-attachments/assets/38494c0f-6216-4816-b3f4-8c063eb70042" />


### Prueba de sistema HTTP

<img width="1004" height="267" alt="image" src="https://github.com/user-attachments/assets/781b807b-fe1f-47f3-b657-1d2c9aff5df2" />


## Observación sobre Testcontainers

Las pruebas contra PostgreSQL están implementadas y Maven las detecta. Para ejecutarlas se requiere que Docker esté activo y accesible desde el sistema.