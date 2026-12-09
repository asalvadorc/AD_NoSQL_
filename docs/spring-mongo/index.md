# T8. Componentes con Spring y MongoDB

En el tema anterior trabajaste con MongoDB desde `mongosh` y Kotlin. Ahora utilizarás esas mismas operaciones en una aplicación Spring Boot. Ya conoces los controladores REST, la inyección de dependencias, los servicios y los DTO del tema de Spring con bases de datos relacionales.

| En el proyecto con PostgreSQL | En el catálogo con MongoDB |
| --- | --- |
| Entidades JPA y tablas | Clases con `@Document` y colecciones BSON |
| `JpaRepository` | `MongoRepository` |
| Consultas derivadas y JPQL | Consultas derivadas, filtros MongoDB y pipelines de agregación |
| Relaciones entre entidades | Documentos embebidos y referencias mediante identificadores |

1. [Conectar Spring Boot y mapear la colección de películas](entorno.md).
2. [Consultar documentos y agruparlos por género](consultas.md).
3. [Exponer las operaciones mediante un servicio y una API REST](api.md).
4. [Adaptar a Spring uno de tus ejercicios de MongoDB](proyecto.md).
