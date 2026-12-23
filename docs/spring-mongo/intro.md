---
hide:
  - toc
---

# Introducción a Spring Data MongoDB

En el tema anterior trabajaste con MongoDB desde `mongosh` y Kotlin. Ahora utilizarás esas mismas operaciones en una aplicación Spring Boot. Ya conoces los controladores REST, la inyección de dependencias, los servicios y los DTO del tema de Spring con bases de datos relacionales.

**Spring Data** reúne varios módulos que comparten una forma de definir repositorios. En el T6 utilizaste Spring Data JPA con PostgreSQL. Ahora utilizarás **Spring Data MongoDB**. Podrás conservar la estructura de la aplicación y muchas consultas por nombre de método. Lo que cambia es cómo se almacenan, consultan y actualizan los datos.

## Del modelo relacional al documental

| Spring Data JPA | Spring Data MongoDB |
|---|---|
| `@Entity` y `@Table` | `@Document` identifica la colección. |
| `jakarta.persistence.Id` | `org.springframework.data.annotation.Id` corresponde a `_id`. |
| `@GeneratedValue` | Al insertar sin identificador se puede generar un `ObjectId`. |
| `@Column` | `@Field` permite indicar otro nombre de campo. |
| `JpaRepository` | `MongoRepository` mantiene métodos como `findAll` y `findById`. |
| JPQL | Filtros de documentos con `@Query` y etapas con `@Aggregation`. |
| Asociaciones entre entidades | Datos embebidos o referencias que podemos combinar con `$lookup`. |

Construirás un catálogo con dos formas de acceso. El navegador mostrará formularios y la API devolverá JSON. Ambos controladores compartirán un servicio. Empieza con una lectura sencilla y amplía el mismo proyecto en cada apartado.
