# Relaciones entre colecciones

Hasta ahora hemos trabajado con una colección de documentos. En [peliculas.json](peliculas.json) se guarda los nombres del reparto de actores en un array dentro de cada película. Si queremos que cada actor tenga su propia ficha y podamos consultar su filmografía, necesitamos representar la relación entre películas y actores.

En bases de datos NoSQL, como MongoDB, es habitual trabajar con varias colecciones para organizar los datos de forma lógica. Aunque NoSQL no soporta joins como SQL, existen estrategias para relacionar colecciones: **Documentos embebidos** y **Referencias entre documentos**.

## Documentos embebidos

**Embeber** significa guardar los datos relacionados dentro del mismo documento. La primera película de [peliculas.json](peliculas.json), *La chica terrible*, ya sigue este modelo. En este fragmento se ve cómo el campo `actores` contiene los nombres del reparto dentro de la propia película.

```json
{
  "titulo": "La chica terrible",
  "anio": 1990,
  "actores": [
    "Lena Stolze",
    "Hans-Reinhard Müller",
    "Monika Baumgartner"
  ]
}
```

Se utiliza cuando los datos relacionados se consultan juntos con frecuencia y su tamaño es acotado. Por ejemplo, al mostrar la ficha de una película, una sola lectura devuelve su título, año y reparto.

## Referencias entre documentos

**Referenciar** significa guardar los datos en documentos separados y vincularlos mediante sus identificadores. En SQL reuniríamos esos datos con un `JOIN` entre tablas. En MongoDB, `$lookup` cumple una función similar al combinar documentos de distintas colecciones en una agregación.

En la base de datos de prácticas **bd_cine** crearemos dos colecciones. **actores** contiene una ficha por intérprete. **peliculas** contiene una ficha por película, con un array **actor_ids** que guarda los identificadores de su reparto. Así se puede actualizar la ficha de un intérprete en un solo sitio, aunque aparezca en varias películas. Para la práctica utilizaremos una selección del reparto original.

Ejecuta cada bloque por separado en la misma sesión de `mongosh`, sobre una base de datos vacía. Si ya existe `bd_cine` de una versión anterior, elige otro nombre.

```javascript
use bd_cine
```

#### Actores

```javascript
db.actores.insertMany([
  { _id: "actor1", nombre: "Lena Stolze" },
  { _id: "actor2", nombre: "Hans-Reinhard Müller" },
  { _id: "actor3", nombre: "Majd Mastoura" }
])
```

#### Películas

```javascript
db.peliculas.insertMany([
  { _id: "pelicula1", titulo: "La chica terrible", anio: 1990, actor_ids: ["actor1", "actor2"] },
  { _id: "pelicula2", titulo: "Hedi", anio: 2017, actor_ids: ["actor3"] },
  { _id: "pelicula3", titulo: "Bigas x Bigas", anio: 2017, actor_ids: [] }
])
```

El array de *La chica terrible* apunta a las fichas de Lena Stolze y Hans-Reinhard Müller.

```javascript
show collections // (1)!
```

1. Comprueba que aparecen **actores** y **peliculas** en la base de datos seleccionada.

![En La chica terrible, actor_ids contiene actor1 y actor2. Cada valor apunta al campo _id de la ficha correspondiente en la colección actores, Lena Stolze y Hans-Reinhard Müller.](../img/referencias-peliculas-actores.png)

## Relaciones en MongoDB

### `$lookup`

`$lookup` busca documentos relacionados en otra colección y añade las coincidencias en un array. En este ejemplo, compara cada elemento de **peliculas.actor_ids** con **actores._id**. Comprueba que los identificadores tienen el mismo valor y el mismo tipo BSON. [Uso de arrays con $lookup](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/#use--lookup-with-an-array).

<div class="grid cards cards-2col" markdown>

-   **Sintaxis general**

    ```javascript
    db.coleccionOrigen.aggregate([
      {
        $lookup: {
          from: "coleccionRelacionada", // (1)!
          localField: "campoEnLaColeccionOrigen", // (2)!
          foreignField: "campoEnLaColeccionRelacionada", // (3)!
          as: "campoConLasCoincidencias" // (4)!
        }
      }
    ])
    ```

    1. Colección en la que se buscan documentos relacionados.
    2. Campo del documento de origen cuyo valor se compara.
    3. Campo de los documentos de la otra colección con el que se compara el valor de origen.
    4. Nombre del campo de salida que contiene el array de documentos coincidentes.

-   **Ejemplo con películas y actores**

    ```javascript
    const unirActores = { // (1)!
      $lookup: {
        from: "actores", // (2)!
        localField: "actor_ids", // (3)!
        foreignField: "_id", // (4)!
        as: "reparto" // (5)!
      }
    }
    ```

    1. Guarda la etapa en una variable para reutilizarla en las siguientes consultas.
    2. Busca las fichas en la colección `actores`.
    3. Lee el array de identificadores de cada película. En *La chica terrible* contiene `actor1` y `actor2`.
    4. Compara esos valores con el identificador de cada ficha de actor.
    5. Guarda las fichas encontradas en el array `reparto`. Si no hay coincidencias, el array queda vacío.

</div>

Ejecuta el bloque del ejemplo para guardar la etapa. A continuación, utiliza la variable en la misma sesión de `mongosh`.

```javascript
db.peliculas.aggregate([unirActores])
```

**Resultado abreviado** para dos películas:

```json
[
  {
    "titulo": "La chica terrible",
    "reparto": [
      { "_id": "actor1", "nombre": "Lena Stolze" },
      { "_id": "actor2", "nombre": "Hans-Reinhard Müller" }
    ]
  },
  { "titulo": "Bigas x Bigas", "reparto": [] }
]
```

La consulta devuelve un documento por película. *Bigas x Bigas* también aparece, con el reparto vacío porque en los datos de la práctica no tiene actores asociados.

### `$unwind`

Si quieres mantener el reparto agrupado por película, el resultado anterior ya sirve. Para obtener una fila por cada combinación de película e intérprete, descompón el array con `$unwind` y selecciona los campos de salida con `$project`.

```javascript
db.peliculas.aggregate([
  unirActores,
  { $unwind: "$reparto" },
  { $project: { _id: 0, pelicula: "$titulo", interprete: "$reparto.nombre" } },
  { $sort: { pelicula: 1, interprete: 1 } }
])
```

**Salida esperada**

```json
[
  { "pelicula": "Hedi", "interprete": "Majd Mastoura" },
  { "pelicula": "La chica terrible", "interprete": "Hans-Reinhard Müller" },
  { "pelicula": "La chica terrible", "interprete": "Lena Stolze" }
]
```

Con `$unwind`, *La chica terrible* aparece una vez por cada actor. Por defecto, *Bigas x Bigas* queda fuera porque su array está vacío. [Referencia de $unwind](https://www.mongodb.com/docs/manual/reference/operator/aggregation/unwind/).

### `$lookup` anidado

Un **`$lookup` anidado** coloca una segunda unión dentro del `pipeline` de la primera. En este ejemplo, la primera une *La chica terrible* con sus intérpretes. La segunda busca, para cada intérprete, todas las películas del catálogo cuyo array `actor_ids` contiene su identificador.

```javascript
db.peliculas.aggregate([
  { $match: { _id: "pelicula1" } },
  {
    $lookup: {
      from: "actores",
      localField: "actor_ids",
      foreignField: "_id",
      pipeline: [
        {
          $lookup: { // (1)!
            from: "peliculas",
            localField: "_id",
            foreignField: "actor_ids",
            pipeline: [
              { $project: { _id: 0, titulo: 1 } },
              { $sort: { titulo: 1 } }
            ],
            as: "filmografia"
          }
        },
        { $project: { _id: 0, nombre: 1, filmografia: 1 } },
        { $sort: { nombre: 1 } }
      ],
      as: "reparto"
    }
  },
  { $project: { _id: 0, titulo: 1, reparto: 1 } }
])
```

1. Dentro del primer `pipeline`, el documento de origen es la ficha de un **actor**. Por eso el `_id` de esta segunda unión es el del actor y se compara con el array `actor_ids` de **peliculas**.

**Resultado esperado**

```json
{
  "titulo": "La chica terrible",
  "reparto": [
    {
      "nombre": "Hans-Reinhard Müller",
      "filmografia": [{ "titulo": "La chica terrible" }]
    },
    {
      "nombre": "Lena Stolze",
      "filmografia": [{ "titulo": "La chica terrible" }]
    }
  ]
}
```

La película inicial aparece en ambas filmografías porque ambos intérpretes participan en ella. Si el catálogo incluyera otra película con alguno de esos identificadores, también aparecería en la filmografía correspondiente. Cada filmografía queda dentro de su ficha del reparto. [Sintaxis de `$lookup` con un pipeline](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/#join-conditions-and-subqueries-on-a-foreign-collection).

## Desde Kotlin

Continúa con el proyecto de [MongoDB desde Kotlin](conexion.md) y con la base de datos **peliculas_kotlin**. A partir de [peliculas.json](peliculas.json) hemos preparado dos archivos para trabajar con referencias:

| Fichero | Cómo se obtiene |
|---|---|
| [actores-catalogo.json](cine/actores-catalogo.json) | Reúne los nombres del reparto en una ficha por nombre y asigna un identificador de texto a cada ficha. |
| [peliculas-referencias.json](cine/peliculas-referencias.json) | Conserva las fichas del catálogo y sustituye el array de nombres por `actor_ids`, con los identificadores del otro fichero. |

Guarda ambos archivos en `src/main/resources/cine`. El catálogo original sigue disponible. El programa carga las fichas de intérpretes y añade las referencias a las películas de **peliculas_kotlin** en esa misma base de datos.

### Fase 1. Carga de datos y referencias

Crea un archivo `RelacionarPeliculas.kt` en el mismo proyecto y ejecuta su `main()` desde IntelliJ. Para esta práctica, consideramos que el nombre completo identifica a cada intérprete y que el título y el año juntos identifican a cada película del catálogo.

```kotlin
import com.mongodb.client.model.Filters.eq
import com.mongodb.client.model.Filters.exists
import com.mongodb.client.model.Filters.and
import com.mongodb.client.model.FindOneAndUpdateOptions
import com.mongodb.client.model.IndexOptions
import com.mongodb.client.model.Indexes.ascending
import com.mongodb.client.model.ReturnDocument
import com.mongodb.client.model.UpdateOptions
import com.mongodb.client.model.Updates.setOnInsert
import com.mongodb.kotlin.client.MongoClient
import com.mongodb.kotlin.client.MongoCollection
import org.bson.Document

fun main() {
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

    MongoClient.create(uri).use { cliente ->
        val bd = cliente.getDatabase("peliculas_kotlin")
        val peliculas = bd.getCollection<Document>("peliculas")
        val actores = bd.getCollection<Document>("actores")

        prepararReferencias(peliculas, actores)

        val totalPeliculas = peliculas.countDocuments(exists("actor_ids"))
        println("Películas con referencias: $totalPeliculas")
        println("Fichas de actores: ${actores.countDocuments()}")
    }
}

fun leerCatalogo(archivo: String): List<Document> {
    val ruta = "/cine/$archivo"
    val recurso = checkNotNull(object {}.javaClass.getResourceAsStream(ruta)) {
        "Falta el recurso $ruta en src/main/resources."
    }
    val json = recurso.bufferedReader(Charsets.UTF_8).use { it.readText() }
    return Document.parse("""{"datos": $json}""").getList("datos", Document::class.java)
}

fun prepararReferencias(
    peliculas: MongoCollection<Document>,
    actores: MongoCollection<Document>
) {
    val fichasActores = leerCatalogo("actores-catalogo.json")
    val fichasPeliculas = leerCatalogo("peliculas-referencias.json")
    actores.createIndex(ascending("nombre"), IndexOptions().unique(true))

    val opciones = FindOneAndUpdateOptions()
        .upsert(true)
        .returnDocument(ReturnDocument.AFTER)

    val identificadores = fichasActores.associate { ficha ->
        val idDelArchivo = ficha.getString("_id")
        val nombre = ficha.getString("nombre")
        val actor = checkNotNull(actores.findOneAndUpdate(
            eq("nombre", nombre),
            setOnInsert("_id", idDelArchivo), // (1)!
            opciones
        ))
        idDelArchivo to checkNotNull(actor["_id"]) // (2)!
    }

    for (ficha in fichasPeliculas) {
        val ids = ficha.getList("actor_ids", String::class.java)
            .map { identificadores.getValue(it) }
        val camposIniciales = Document(ficha)
        camposIniciales.remove("actor_ids")
        peliculas.updateOne(
            and(eq("titulo", ficha["titulo"]), eq("anio", ficha["anio"])),
            Document("\$set", Document("actor_ids", ids))
                .append("\$setOnInsert", camposIniciales), // (3)!
            UpdateOptions().upsert(true)
        )
    }
}
```

1. Si el actor no existe, `upsert` crea su ficha con el nombre del filtro y el identificador del archivo.
2. Si ya existía una ficha con ese nombre, conservamos su identificador de MongoDB y adaptamos las referencias para que apunten a esa ficha.
3. En una película existente, solo se actualiza `actor_ids` y se conserva el reparto original. Si falta la película, se inserta con los demás campos del archivo. Si carece de reparto, el array de referencias queda vacío.

Con el catálogo completo, comprueba que aparecen **11 películas con el campo de referencias** y **39 fichas de intérpretes**. Ejecutar otra vez el programa sobre esos mismos datos mantiene los recuentos.

### Fase 2. Consulta de documentos relacionados

Conserva el código de la fase 1. Añade solo las líneas resaltadas dentro de `use`, justo después de imprimir el número de fichas de actores y antes de cerrar ese bloque. El ejemplo muestra el `main()` completo para que veas dónde va la consulta.

```kotlin hl_lines="15-29"
fun main() {
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

    MongoClient.create(uri).use { cliente ->
        val bd = cliente.getDatabase("peliculas_kotlin")
        val peliculas = bd.getCollection<Document>("peliculas")
        val actores = bd.getCollection<Document>("actores")

        prepararReferencias(peliculas, actores)

        val totalPeliculas = peliculas.countDocuments(exists("actor_ids"))
        println("Películas con referencias: $totalPeliculas")
        println("Fichas de actores: ${actores.countDocuments()}")

        // Consulta del reparto de una película.
        val etapaReparto = Document("\$lookup", Document("from", "actores")
            .append("localField", "actor_ids") // (1)!
            .append("foreignField", "_id")
            .append("as", "reparto"))
        println()
        val consulta = listOf(
            Document("\$match", Document("titulo", "La chica terrible")),
            etapaReparto
        )
        peliculas.aggregate<Document>(consulta).forEach { pelicula ->
            println(pelicula.getString("titulo"))
            val reparto = pelicula.getList("reparto", Document::class.java)
            reparto.map { it.getString("nombre") }.sorted().forEach { println(it) }
        }
    }
}
```

1. MongoDB compara los identificadores guardados en `actor_ids` con los `_id` de la colección `actores`. El resultado sigue siendo un documento por película, con las fichas encontradas en el array `reparto`.

**Resultado esperado**

```text
Películas con referencias: 11
Fichas de actores: 39

La chica terrible
Hans-Reinhard Müller
Lena Stolze
Monika Baumgartner
```

En este catálogo aparece también Monika Baumgartner. En el ejemplo inicial de `mongosh` habíamos utilizado una selección de dos intérpretes.

### Fase 3. Descomposición del resultado con `$unwind`

Conserva el código de las fases anteriores. Añade solo las líneas resaltadas dentro de `use`, justo después de imprimir el reparto de la fase 2 y antes de cerrar ese bloque. La nueva consulta reutiliza `etapaReparto` y añade las mismas etapas que en [el ejemplo de `$unwind`](#unwind).

```kotlin hl_lines="31-43"
fun main() {
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

    MongoClient.create(uri).use { cliente ->
        val bd = cliente.getDatabase("peliculas_kotlin")
        val peliculas = bd.getCollection<Document>("peliculas")
        val actores = bd.getCollection<Document>("actores")

        prepararReferencias(peliculas, actores)

        val totalPeliculas = peliculas.countDocuments(exists("actor_ids"))
        println("Películas con referencias: $totalPeliculas")
        println("Fichas de actores: ${actores.countDocuments()}")

        // Consulta del reparto de una película.
        val etapaReparto = Document("\$lookup", Document("from", "actores")
            .append("localField", "actor_ids") // (1)!
            .append("foreignField", "_id")
            .append("as", "reparto"))
        println()
        val consulta = listOf(
            Document("\$match", Document("titulo", "La chica terrible")),
            etapaReparto
        )
        peliculas.aggregate<Document>(consulta).forEach { pelicula ->
            println(pelicula.getString("titulo"))
            val reparto = pelicula.getList("reparto", Document::class.java)
            reparto.map { it.getString("nombre") }.sorted().forEach { println(it) }
        }

        println()
        val consultaPorInterprete = listOf(
            Document("\$match", Document("titulo", "La chica terrible")),
            etapaReparto,
            Document("\$unwind", "\$reparto"),
            Document("\$project", Document("_id", 0)
                .append("pelicula", "\$titulo")
                .append("interprete", "\$reparto.nombre")),
            Document("\$sort", Document("interprete", 1))
        )
        peliculas.aggregate<Document>(consultaPorInterprete).forEach { fila ->
            println("${fila.getString("pelicula")} — ${fila.getString("interprete")}")
        }
    }
}
```

1. La consulta de la fase 2 conserva el reparto de la película en un array. La fase 3 reutiliza esta etapa y descompone ese array.

**Resultado esperado**

```text
Películas con referencias: 11
Fichas de actores: 39

La chica terrible
Hans-Reinhard Müller
Lena Stolze
Monika Baumgartner

La chica terrible — Hans-Reinhard Müller
La chica terrible — Lena Stolze
La chica terrible — Monika Baumgartner
```

La consulta devuelve tres filas, una por cada pareja de película e intérprete. En el [segundo ejercicio](Ejercicio2.md) aplicarás el mismo principio al proyecto del primer ejercicio después de añadir una colección relacionada.
