# T8. Componentes con Spring y MongoDB

En el tema anterior trabajaste con MongoDB desde `mongosh` y Kotlin. Ahora utilizarás esas mismas operaciones en una aplicación Spring Boot. Ya conoces los controladores REST, la inyección de dependencias, los servicios y los DTO del tema de Spring con bases de datos relacionales.

| En el proyecto con PostgreSQL | En el catálogo con MongoDB |
| --- | --- |
| Entidades JPA y tablas | Clases con `@Document` y colecciones BSON |
| `JpaRepository` | `MongoRepository` |
| Consultas derivadas y JPQL | Consultas derivadas, filtros MongoDB y pipelines de agregación |
| Relaciones entre entidades | Documentos embebidos y referencias mediante identificadores |

En el tema de Ficheros partiste de una aplicación pequeña y añadiste operaciones paso a paso. Aquí seguirás ese mismo recorrido, con el catálogo de películas como proyecto común.

1. [Preparar el proyecto y comprobar la conexión](entorno.md).
2. [Cargar el catálogo y mapear los documentos](modelo.md).
3. [Publicar el primer listado JSON](primera_aplicacion.md).
4. [Filtrar películas y agruparlas por género](consultas.md).
5. [Crear el listado web y los formularios](vistas.md).
6. [Compartir el servicio con las vistas y exponer el CRUD en la API](api.md).
7. [Añadir las referencias del reparto](relaciones.md).
8. [Adaptar a Spring el ejercicio obligatorio 2](proyecto.md).
