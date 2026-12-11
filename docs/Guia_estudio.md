# Guía de estudio

## T7. MongoDB

Empieza consultando documentos desde `mongosh`. Después traslada las operaciones a Kotlin y trabaja con varias colecciones.

| Orden | Apartado | Qué aprenderás |
|:---:|---|---|
| 1 | [Bases de datos documentales](Introduccion.md), [modelo documental](mongo/Mongo.md) y [JSON y BSON](mongo/json.md) | Comparar el modelo documental con el relacional e identificar `_id`, arrays y campos opcionales en el catálogo de películas. |
| 2 | [Instalación](mongo/instalacion.md) y [comandos](mongo/comandos.md) | Conectar con `mongosh`, gestionar colecciones y consultar, modificar y agregar documentos. |
| 3 | [Acceso desde Kotlin](mongo/conexion.md) y [ejercicio obligatorio 1](mongo/Ejercicio.md) | Conectar una aplicación Kotlin y realizar operaciones CRUD y una agregación. |
| 4 | [Relaciones entre colecciones](mongo/colecciones.md) y [ejercicio obligatorio 2](mongo/Ejercicio2.md) | Ampliar el proyecto del primer ejercicio con una colección relacionada y consultar ambas con `$lookup`. |

### Comprobaciones durante el recorrido

- Antes de pasar a Kotlin, comprueba que puedes conectarte a MongoDB, insertar un documento y recuperarlo con un filtro en `mongosh`.
- Antes de cerrar el segundo ejercicio, verifica que los campos utilizados en la unión tienen tipos BSON compatibles y que la agregación devuelve el resultado esperado.

## T8. Componentes con Spring y MongoDB

Aplica la estructura de repositorios, servicios, DTO y controladores que ya utilizaste con Spring Data JPA. Practica primero con el catálogo de películas y después adapta el segundo ejercicio de MongoDB a una API REST.

| Orden | Apartado | Qué aprenderás |
|:---:|---|---|
| 1 | [Preparación del proyecto](spring-mongo/entorno.md) y [carga y modelo documental](spring-mongo/modelo.md) | Configurar la URI, importar el catálogo y mapear sus documentos a Kotlin. |
| 2 | [Primera aplicación web](spring-mongo/primera_aplicacion.md) y [consultas y agregaciones](spring-mongo/consultas.md) | Exponer un listado JSON, añadir un filtro y comparar el recuento por género con `mongosh`. |
| 3 | [Vistas y CRUD con formularios](spring-mongo/vistas.md) y [servicios, DTO y CRUD desde la API](spring-mongo/api.md) | Crear el catálogo web y compartir las operaciones de persistencia con la API. |
| 4 | [Relaciones entre documentos](spring-mongo/relaciones.md) | Cargar las fichas del reparto y recuperar los nombres con `$lookup`. |
| 5 | [Proyecto obligatorio](spring-mongo/proyecto.md) | Reutilizar las dos colecciones del segundo ejercicio, comprobar la consulta que las relaciona y documentar la ejecución. |

### Comprobaciones durante el recorrido

- Antes de añadir escrituras, comprueba que el listado JSON lee los documentos importados y que el resumen por género coincide con el de `mongosh`.
- Antes de entregar el proyecto, prueba el CRUD, el filtro y la agregación. Incluye una petición con datos inválidos y una modificación sobre un identificador inexistente.

Consulta [RA y CE](RA_CE.md) para ver cómo se relacionan estos recorridos con el RA 5 y el RA 6.
