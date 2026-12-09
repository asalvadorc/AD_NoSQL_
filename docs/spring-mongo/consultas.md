# Repositorios, consultas y agregaciones

Crea `PeliculaRepository.kt` en el mismo paquete que `Pelicula`. Spring genera la implementación del repositorio e interpreta los nombres de las consultas derivadas a partir de las propiedades Kotlin.

```kotlin
import org.springframework.data.mongodb.repository.Aggregation
import org.springframework.data.mongodb.repository.MongoRepository

interface PeliculaRepository : MongoRepository<Pelicula, String> {
    fun findByGeneroOrderByAnioDesc(genero: String): List<Pelicula>

    @Aggregation(
        pipeline = [
            "{ '\$group': { '_id': '\$genero', 'total': { '\$sum': 1 } } }",
            "{ '\$project': { '_id': 0, 'genero': '\$_id', 'total': 1 } }",
            "{ '\$sort': { 'total': -1, 'genero': 1 } }"
        ]
    )
    fun contarPorGenero(): List<TotalPorGenero>
}

data class TotalPorGenero(val genero: String, val total: Long)
```

La consulta derivada filtra por `genero` y ordena por `anio`. Devuelve las películas cuyo género coincide exactamente con el argumento. En la agregación se utilizan las etapas de MongoDB: `$group` cuenta los documentos de cada género, `$project` da forma al resultado y `$sort` ordena los totales.

Localiza una película cuyo género sea `Drama` y compara los resultados de la API con estas consultas en `mongosh`.

```javascript
use peliculas_spring
db.peliculas.find({ genero: "Drama" }).sort({ anio: -1 })
db.peliculas.aggregate([
  { $group: { _id: "$genero", total: { $sum: 1 } } },
  { $project: { _id: 0, genero: "$_id", total: 1 } },
  { $sort: { total: -1, genero: 1 } }
])
```

El repositorio cubre el CRUD habitual. Para una modificación parcial como cambiar el género de una película, utilizaremos `MongoTemplate` para ejecutar un `$set` sobre el documento. [Consultas de repositorio en Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/repositories/query-methods.html).
