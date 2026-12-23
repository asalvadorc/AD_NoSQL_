# Relaciones entre documentos

Hasta ahora hemos consultado el reparto de una película leyendo los nombres guardados en el array **actores**. Así sabemos, por ejemplo, que Lena Stolze aparece en *La chica terrible*. ¿Cómo podemos recuperar también su ficha de la colección **actores** al consultar la película?

Recuperaremos las fichas de intérpretes que preparamos en el T7 y añadiremos a cada película un array llamado **actor_ids**. Cada elemento de ese array será el identificador de un intérprete. Mediante **$lookup**, MongoDB buscará esos identificadores en el campo **_id** de la colección **actores** y devolverá las fichas que coincidan.

## Documentos embebidos y referencias

Si solo necesitamos imprimir el reparto, basta con leer `actores` junto con el título. Si queremos mantener una sola ficha por intérprete y consultar su filmografía, guardaremos identificadores en `actor_ids`. En el T6 una asociación JPA describía la relación entre entidades. Aquí decidimos cuándo combinar las colecciones mediante una agregación.

Conservamos los nombres originales para comparar ambos resultados. Si se corrige un nombre en la colección de actores, la copia embebida seguirá mostrando el anterior. En una aplicación real habría que decidir qué fuente mostrar y cómo mantener las copias.

## Creación de referencias

Descarga [actores-catalogo.json](../mongo/cine/actores-catalogo.json) y [peliculas-referencias.json](../mongo/cine/peliculas-referencias.json) en la misma carpeta. El segundo archivo identifica las películas por título y año. Actualizaremos solo `actor_ids` en las fichas existentes, para conservar sus identificadores y cualquier edición hecha durante el tema.

Abre PowerShell en la carpeta que contiene los dos archivos y conecta con la base de datos de la aplicación.

```powershell
mongosh "mongodb://localhost:27017/peliculas_spring"
```

En **mongosh**, lee las fichas de actores.

```javascript
const actores = JSON.parse(require("fs").readFileSync("actores-catalogo.json", "utf8"))
```

Para cada actor, busca su identificador y reemplaza la ficha. La opción **upsert** permite insertarla si todavía no existe.

```javascript
for (const actor of actores) {
  db.actores.replaceOne({ _id: actor._id }, actor, { upsert: true })
}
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

## Consultas con `$lookup` en mongosh

```javascript
db.peliculas.aggregate([
  { $match: { titulo: "La chica terrible" } },
  { $lookup: {
      from: "actores", // (1)!
      localField: "actor_ids", // (2)!
      foreignField: "_id", // (3)!
      as: "reparto" // (4)!
  } },
  { $project: { _id: 0, titulo: 1, interpretes: "$reparto.nombre" } }
])
```

1. Colección con las fichas de intérpretes.
2. Array de identificadores de la película.
3. Identificador de cada actor. En estos archivos ambos lados contienen cadenas como `"actor01"`. El `ObjectId` de la película no interviene en la unión.
4. Array temporal de fichas coincidentes. El último paso extrae únicamente los nombres.

## Consultas con `@Aggregation` en Spring Data MongoDB

En `PeliculaRepository.kt`, añade este método dentro de la interfaz. Reutiliza el import de `Aggregation` del apartado de agregaciones.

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

Crea `dto/RepartoDto.kt` e importa `org.example.springmongo.dto.RepartoDto` en el repositorio y en el servicio.

```kotlin
package org.example.springmongo.dto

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


Compara los nombres sin depender del orden del array. Si buscas un título inexistente obtendrás `[]` porque `$match` descarta todas las películas. Si el título existe y carece de coincidencias, obtendrás una ficha con `interpretes: []`.
