# Proyecto final con Spring Data MongoDB

Convierte el [segundo ejercicio de MongoDB](../mongo/Ejercicio2.md) en una API REST con Kotlin y Spring Boot. Reutiliza el dominio, las colecciones, los datos iniciales y una de las agregaciones que ya preparaste. Trabaja sobre una base de datos para las prácticas que puedas cargar de nuevo.

## Requisitos

1. Configura la conexión por URI y mapea los documentos de tu dominio. Explica qué datos están embebidos o referenciados y por qué.
2. Utiliza `MongoRepository` para las operaciones sobre la colección principal. Implementa un listado con filtro y endpoints para crear, modificar y borrar documentos.
3. Expón una agregación del ejercicio anterior con `@Aggregation` o `MongoTemplate`. Si eliges la consulta entre colecciones, conserva el `$lookup` y comprueba el tipo BSON de los identificadores utilizados en la unión.
4. Organiza el código en repositorios, servicios y controladores. Utiliza DTO para las peticiones y respuestas, valida los datos de entrada y devuelve un código HTTP adecuado cuando el documento que se intenta modificar no exista.

## Entrega

- Proyecto con instrucciones para arrancar la API y cargar los datos de ejemplo.
- Colección de Postman o fichero HTTP con ejemplos del CRUD, el filtro y la agregación. Incluye una petición con datos inválidos y otra de modificación sobre un identificador inexistente.
- Explicación breve de cómo has trasladado al servicio Spring una consulta que ya tenías en Kotlin o `mongosh`. Incluye una comprobación de que ambas dan el resultado esperado.
