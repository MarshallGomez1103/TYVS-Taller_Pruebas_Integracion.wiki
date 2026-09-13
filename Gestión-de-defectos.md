## Registro de defectos

El proyecto incluye un registro propio de defectos en el archivo [`defectos.md`](https://github.com/MarshallGomez1103/TYVS-Taller_Pruebas_Integracion/blob/master/defectos.md).

## Defecto documentado

Se reprodujo de forma controlada un error en el método `findById(...)` de `RegistryRepository`.

La consulta intentó recuperar una columna llamada `nombre`, aunque el esquema de la base de datos utiliza la columna `name`.

La prueba afectada fue:

```text
RegistryIT.shouldRetrievePersistedPersonById()
```

El resultado de la ejecución fue:

```text
Column "nombre" not found [42122-224]
```

## Corrección y validación

Se restauró el nombre correcto de la columna:

```java
rs.getString("name")
```

Después de la corrección se ejecutó:

```bash
mvn clean verify
```

El proyecto volvió a finalizar con `BUILD SUCCESS`.

## Importancia

Este defecto muestra que una prueba de integración no solo verifica el resultado del caso de uso. También permite detectar errores en el mapeo entre SQL, `ResultSet` y los objetos de infraestructura.

## Evidencia de la reproducción

<img width="1811" height="633" alt="image" src="https://github.com/user-attachments/assets/a2ad01d7-2424-4b65-b67f-486219fc6403" />
