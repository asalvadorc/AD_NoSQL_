# Carga de datos y modelo documental

Trabajaremos con una base de datos local de prácticas llamada `peliculas_spring`. Descarga el [archivo de películas del tema anterior](../mongo/peliculas.json) e impórtalo desde el directorio donde lo guardaste. Ejecuta la importación una vez sobre una colección vacía. `mongoimport` forma parte de MongoDB Database Tools.

Si ya importaste una versión anterior del catálogo, elige una base de datos para las prácticas nueva y utiliza ese mismo nombre en el comando de importación y en la URI de Spring. Así todos los documentos tendrán los nombres de campo actuales.

```bash
mongoimport --uri mongodb://localhost:27017/peliculas_spring --collection peliculas --jsonArray --file peliculas.json
```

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
