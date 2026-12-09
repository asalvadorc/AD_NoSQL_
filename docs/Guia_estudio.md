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
| 1 | [Conexión y modelo documental](spring-mongo/entorno.md) | Configurar la URI de MongoDB y mapear la colección de películas a clases Kotlin. |
| 2 | [Repositorios, consultas y agregaciones](spring-mongo/consultas.md) | Filtrar con `MongoRepository` y comparar una agregación de Spring con la misma consulta en `mongosh`. |
| 3 | [Servicios y API REST](spring-mongo/api.md) | Exponer las operaciones por HTTP y actualizar un campo del documento con `MongoTemplate`. |
| 4 | [Proyecto final](spring-mongo/proyecto.md) | Reutilizar las colecciones y una agregación del segundo ejercicio, probar la API y documentar cómo se ejecuta. |

### Comprobaciones durante el recorrido

- Antes de desarrollar la API, comprueba que el repositorio lee los documentos importados y que el resumen por género coincide con el de `mongosh`.
- Antes de entregar el proyecto, prueba el CRUD, el filtro y la agregación. Incluye una petición con datos inválidos y una modificación sobre un identificador inexistente.

Consulta [RA y CE](RA_CE.md) para ver cómo se relacionan estos recorridos con el RA 5 y el RA 6.
