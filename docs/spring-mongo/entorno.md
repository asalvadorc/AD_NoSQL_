# Conexión y modelo documental

Utilizaremos Kotlin, Maven y JDK 21, como en el proyecto anterior. En Spring Initializr selecciona **Spring Web** y **Spring Data MongoDB**. Conserva el módulo Jackson para Kotlin que genera el asistente, ya que el controlador recibe sus DTO desde JSON. Coloca los ejemplos en el paquete de la clase principal generada, de modo que Spring pueda registrar el repositorio, el servicio y el controlador.

Trabajaremos con una base de datos local de prácticas llamada `peliculas_spring`. Descarga el [archivo de películas del tema anterior](../mongo/peliculas.json) e impórtalo desde el directorio donde lo guardaste. Ejecuta la importación una vez sobre una colección vacía. `mongoimport` forma parte de MongoDB Database Tools.

Si ya importaste una versión anterior del catálogo, elige una base de datos para las prácticas nueva y utiliza ese mismo nombre en el comando de importación y en la URI de Spring. Así todos los documentos tendrán los nombres de campo actuales.

```bash
mongoimport --uri mongodb://localhost:27017/peliculas_spring --collection peliculas --jsonArray --file peliculas.json
```

En `src/main/resources/application.properties` configura la clave que corresponda a tu versión de Spring Boot.

=== "Spring Boot 3.5"

    ```properties
    spring.data.mongodb.uri=${MONGODB_URI:mongodb://localhost:27017/peliculas_spring}
    ```

=== "Spring Boot 4"

    ```properties
    spring.mongodb.uri=${MONGODB_URI:mongodb://localhost:27017/peliculas_spring}
    ```

La variable de entorno `MONGODB_URI` permite utilizar otra conexión y mantener las credenciales fuera del código. [Configuración en Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/reference/data/nosql.html) · [Configuración en Spring Boot 4](https://docs.spring.io/spring-boot/4.0/reference/data/nosql.html).

## Mapear un documento

Crea `Pelicula.kt`. Los nombres de las propiedades Kotlin coinciden con los campos del catálogo. Algunas películas carecen de título original o de reparto.

```kotlin
import org.springframework.data.annotation.Id
import org.springframework.data.mongodb.core.mapping.Document

@Document(collection = "peliculas")
data class Pelicula(
    @Id val id: String? = null,
    val titulo: String,
    val tituloOriginal: String? = null,
    val director: String,
    val genero: String,
    val duracion: Int,
    val anio: Int,
    val actores: List<String> = emptyList(),
    val sinopsis: String? = null
)
```

`@Id` vincula la propiedad `id` al campo `_id`. Los documentos importados tienen un `ObjectId`, que en Kotlin manejaremos como texto. En un alta se deja el identificador a `null` para que se genere al insertar. [Mapeo de documentos en Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/mapping/mapping.html).

## Decidir qué guardar dentro del documento

En este catálogo, `actores` es un array de nombres que se lee junto con la película. Si el catálogo pasa a guardar fichas de intérpretes con datos que se modifican por separado y se comparten entre muchas películas, puedes crear una colección de intérpretes y guardar sus identificadores en la película. El servicio puede recuperar las fichas mediante esos identificadores o la consulta puede reunirlas con `$lookup`. Elige el modelo a partir de las lecturas y actualizaciones que necesita tu aplicación. [Relaciones y agregaciones del tema de MongoDB](../mongo/colecciones.md).
