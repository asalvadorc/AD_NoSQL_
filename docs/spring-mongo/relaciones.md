# Relaciones entre documentos

Ampliaremos el catálogo con las fichas de intérpretes del T7. Cada película ya puede mostrar su reparto como nombres embebidos. Con `actor_ids`, podrá recuperar las fichas relacionadas por su identificador.

## Añadir las referencias al catálogo

Descarga [actores-catalogo.json](../mongo/cine/actores-catalogo.json) y [peliculas-referencias.json](../mongo/cine/peliculas-referencias.json) en la misma carpeta. El segundo archivo identifica las películas por título y año. Actualizaremos solo `actor_ids` en las fichas existentes, para conservar sus identificadores y cualquier edición hecha durante el tema.

Desde esa carpeta, importa las fichas de actores en la base de datos de prácticas.

```bash
mongoimport --uri mongodb://localhost:27017/peliculas_spring --collection actores --jsonArray --mode=upsert --file actores-catalogo.json
```

Abre `mongosh` desde esa misma carpeta y selecciona la base de datos de la aplicación.

```javascript
use peliculas_spring
```

Lee el JSON y añade las referencias. La consulta busca películas existentes. Si una ficha se eliminó antes, seguirá ausente. [Lectura de archivos desde mongosh](https://www.mongodb.com/docs/mongodb-shell/write-scripts/require-external-modules/).

```javascript
const fs = require("fs")
const fichas = JSON.parse(fs.readFileSync("peliculas-referencias.json", "utf8"))
for (const ficha of fichas) {
  db.peliculas.updateOne(
    { titulo: ficha.titulo, anio: ficha.anio },
    { $set: { actor_ids: ficha.actor_ids } }
  )
}
```

## Consultar el reparto desde Spring

En `PeliculaRepository.kt`, añade este método dentro de la interfaz. Reutiliza el import de `Aggregation` del apartado de consultas.

```kotlin
@Aggregation(
    pipeline = [
        "{ '\$match': { 'titulo': ?0 } }",
        "{ '\$lookup': { 'from': 'actores', 'localField': 'actor_ids', 'foreignField': '_id', 'as': 'reparto' } }",
        "{ '\$project': { '_id': 0, 'titulo': 1, 'interpretes': '\$reparto.nombre' } }"
    ]
)
fun consultarReparto(titulo: String): List<RepartoDto>
```

Declara el DTO fuera de la interfaz:

```kotlin
data class RepartoDto(val titulo: String, val interpretes: List<String>)
```

`?0` se sustituye por el primer argumento del método. La consulta conserva una entrada por película y proyecta solo los nombres de las fichas que coinciden. En la vista Kotlin de `Pelicula` no hace falta añadir una propiedad para ese campo, porque MongoDB ejecuta la unión y el repositorio mapea el resultado a `RepartoDto`. [Agregaciones en repositorios Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/repositories/query-methods.html#mongodb.repositories.queries.aggregation).

En `PeliculaService` añade el método que delega en el repositorio:

```kotlin
fun consultarReparto(titulo: String): List<RepartoDto> = repositorio.consultarReparto(titulo)
```

En `PeliculaController` añade la ruta:

```kotlin
@GetMapping("/reparto")
fun reparto(@RequestParam titulo: String) = servicio.consultarReparto(titulo)
```

Comprueba `GET /api/peliculas/reparto?titulo=La%20chica%20terrible`. La respuesta debe incluir a Lena Stolze, Hans-Reinhard Müller y Monika Baumgartner. Para comprobar un reparto vacío, consulta *Bigas x Bigas*. La respuesta debe incluir la película con un array vacío.
