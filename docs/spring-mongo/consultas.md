# Consultas y agregaciones

Amplía `PeliculaRepository.kt`. Spring interpreta los nombres de las consultas derivadas a partir de las propiedades Kotlin.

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

En `PeliculaController.kt` añade el import de `org.springframework.web.bind.annotation.RequestParam`. Sustituye el método `listar()` anterior y añade `resumen()`.

```kotlin
@GetMapping
fun listar(@RequestParam(required = false) genero: String?) =
    genero?.let { repositorio.findByGeneroOrderByAnioDesc(it) }
        ?: repositorio.findAll()

@GetMapping("/resumen")
fun resumen() = repositorio.contarPorGenero()
```

Prueba `GET /api/peliculas?genero=Drama` y `GET /api/peliculas/resumen`. El catálogo original incluye cuatro dramas. Compara los resultados con estas consultas en `mongosh`.

```javascript
use peliculas_spring
```

```javascript
db.peliculas.find({ genero: "Drama" }).sort({ anio: -1 })
```

```javascript
db.peliculas.aggregate([
  { $group: { _id: "$genero", total: { $sum: 1 } } },
  { $project: { _id: 0, genero: "$_id", total: 1 } },
  { $sort: { total: -1, genero: 1 } }
])
```

[Consultas de repositorio en Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/repositories/query-methods.html).
