# Proyecto obligatorio con Spring Data MongoDB

Convierte el [segundo ejercicio de MongoDB](../mongo/Ejercicio2.md) en una API REST con Kotlin y Spring Boot. Conserva el dominio, las dos colecciones relacionadas y sus datos iniciales. Trabaja sobre una base de datos de prácticas que puedas cargar de nuevo desde los JSON.

## Requisitos

1. Configura la conexión por URI y mapea los documentos de tu dominio. Explica qué datos están embebidos o referenciados y por qué.
2. Utiliza `MongoRepository` para las operaciones sobre la colección principal. Implementa un listado con filtro y endpoints para crear, modificar y borrar documentos.
3. Expón la consulta con `$lookup` del ejercicio anterior con `@Aggregation` o `MongoTemplate`. Comprueba que coinciden los tipos BSON de los identificadores utilizados en la unión.
4. Organiza el código en repositorios, servicios y controladores. Utiliza DTO para las peticiones y respuestas, valida los datos de entrada y devuelve un código HTTP adecuado cuando el documento que se intenta modificar no exista.

## Entrega

- Proyecto con instrucciones para arrancar la API y cargar los datos de ejemplo.
- Colección de Postman o fichero HTTP con ejemplos del CRUD, el filtro y la agregación. Incluye una petición con datos inválidos y otra de modificación sobre un identificador inexistente.
- Explicación breve de cómo has trasladado al servicio Spring una consulta que ya tenías en Kotlin o `mongosh`. Incluye una comprobación de que ambas dan el resultado esperado.
