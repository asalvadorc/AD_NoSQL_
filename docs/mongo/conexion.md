# MongoDB desde Kotlin

En [Comandos](comandos.md) consultaste y modificaste documentos desde `mongosh`. Ahora harás esas mismas operaciones en un programa de consola con el **driver oficial síncrono de Kotlin**.

## Preparar el proyecto y comprobar la conexión

Crea un proyecto Kotlin/JVM con Gradle en IntelliJ y usa JDK 21. Comprueba que `build.gradle.kts` declara `mavenCentral()` en `repositories` y añade la dependencia al bloque `dependencies`. Después sincroniza Gradle. [Guía del driver Kotlin](https://www.mongodb.com/docs/languages/kotlin/kotlin-sync-driver/current/get-started/).

```kotlin
dependencies {
    implementation("org.mongodb:mongodb-driver-kotlin-sync:5.8.0")
}
```

Con el servidor en marcha, ejecuta este primer `main`. El comando `ping` comprueba que MongoDB responde. Seleccionar una base de datos con `getDatabase()` por sí solo no hace esa comprobación.

```kotlin
import com.mongodb.MongoException
import com.mongodb.kotlin.client.MongoClient
import org.bson.Document

fun main() {
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

    try {
        MongoClient.create(uri).use { cliente ->
            val bd = cliente.getDatabase("peliculas_kotlin")
            println(bd.runCommand(Document("ping", 1)).toJson())
        }
    } catch (error: MongoException) {
        System.err.println("Error al acceder a MongoDB: ${error.message}")
    }
}
```

La respuesta debe contener `ok: 1`. El bloque `use` cierra el cliente tanto si la operación termina correctamente como si lanza una excepción.

## Cargar el catálogo y practicar el CRUD

Descarga [peliculas.json](peliculas.json) y guárdalo en `src/main/resources`. Sustituye el primer programa por el siguiente. Gradle incluye el recurso al ejecutar el programa y el código lo abre desde el classpath.

El fichero contiene un array. Lo envolvemos en un objeto JSON para leerlo con `Document.parse()` y extraemos la lista de documentos. Para la carga de esta práctica usamos el par título y año como clave de búsqueda. `upsert(true)` permite insertar las películas que faltan y `$setOnInsert` deja intactas las fichas que ya existen.

```kotlin
import com.mongodb.client.model.Filters.and
import com.mongodb.client.model.Filters.eq
import com.mongodb.client.model.Sorts.descending
import com.mongodb.client.model.UpdateOptions
import com.mongodb.client.model.Updates.set
import com.mongodb.kotlin.client.MongoClient
import org.bson.Document

fun main() {
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"
    val recurso = checkNotNull(object {}.javaClass.getResourceAsStream("/peliculas.json")) {
        "Falta peliculas.json en src/main/resources"
    }
    val json = recurso.bufferedReader(Charsets.UTF_8).use { it.readText() }
    val peliculas = Document.parse("""{"peliculas": $json}""")
        .getList("peliculas", Document::class.java)

    MongoClient.create(uri).use { cliente ->
        val coleccion = cliente.getDatabase("peliculas_kotlin")
            .getCollection<Document>("peliculas")

        for (pelicula in peliculas) {
            val filtro = and(eq("titulo", pelicula["titulo"]), eq("anio", pelicula["anio"]))
            coleccion.updateOne(
                filtro,
                Document("\$setOnInsert", pelicula),
                UpdateOptions().upsert(true)
            )
        }

        println("Películas cargadas: ${coleccion.countDocuments()}")
        coleccion.find(eq("genero", "Drama"))
            .sort(descending("anio"))
            .forEach { println(it.toJson()) }

        val alta = coleccion.insertOne(Document("titulo", "Ficha de prueba"))
        val id = checkNotNull(alta.insertedId).asObjectId().value
        val filtro = eq("_id", id)
        try {
            val cambio = coleccion.updateOne(filtro, set("revisada", true))
            println("Documentos modificados: ${cambio.modifiedCount}")
            println(coleccion.find(filtro).firstOrNull()?.toJson())
        } finally {
            val borrado = coleccion.deleteOne(filtro)
            println("Documentos eliminados: ${borrado.deletedCount}")
        }
    }
}
```

En una base de datos para las prácticas nueva, el catálogo contiene `11` películas. Si vuelves a ejecutar la carga sobre esos mismos datos, el total se mantiene. La ficha de prueba se actualiza y se borra mediante su propio `_id`.

## Representar una película con una data class

`Document` permite trabajar directamente con los campos BSON. Si el resto de tu programa solo necesita el título, el año y el reparto, puedes darle una estructura explícita usando una clase de datos. Añade esto fuera de `main`:

```kotlin
data class Pelicula(val titulo: String, val anio: Int, val actores: List<String>)

fun Document.aPelicula(): Pelicula = Pelicula(
    titulo = getString("titulo"),
    anio = getInteger("anio"),
    actores = getList("actores", String::class.java) ?: emptyList()
)
```

Dentro de `use`, después de cargar el catálogo, puedes sustituir la impresión de documentos por la de objetos Kotlin:

```kotlin
coleccion.find(eq("genero", "Drama"))
    .sort(descending("anio"))
    .map { it.aPelicula() }
    .forEach { println(it) }
```

El catálogo contiene cuatro dramas. El campo opcional `actores` se convierte en una lista vacía si no está presente en el documento.

## Agrupar películas por género

Añade este bloque dentro de `use`, después de borrar la ficha de prueba. Usa las mismas etapas que en [Comandos](comandos.md#agrupar-peliculas-por-genero). El resultado tiene los campos `_id` y `total`, distintos de los campos de una película.

```kotlin
val pipeline = listOf(
    Document("\$group", Document("_id", "\$genero").append("total", Document("\$sum", 1))),
    Document("\$sort", Document("total", -1).append("_id", 1))
)

coleccion.aggregate<Document>(pipeline).forEach { grupo ->
    println("${grupo.getString("_id")}: ${grupo.getInteger("total")}")
}
```

Con el catálogo completo, `Drama: 4` aparece primero. Comprueba el resultado en `mongosh` sobre la base de datos `peliculas_kotlin` y sigue con el [primer ejercicio](Ejercicio.md).
