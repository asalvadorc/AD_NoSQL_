# MongoDB desde Kotlin

En [Comandos](comandos.md) consultaste y modificaste documentos desde `mongosh`. Ahora harás esas mismas operaciones en un programa de consola con el **driver oficial síncrono de Kotlin**.

## Preparar el proyecto y comprobar la conexión

Crea un proyecto Kotlin/JVM con Gradle en IntelliJ y utiliza JDK 21. Comprueba que `build.gradle.kts` declara `mavenCentral()` en `repositories` y añade la dependencia al bloque `dependencies`. Después sincroniza Gradle. [Guía del driver Kotlin](https://www.mongodb.com/docs/languages/kotlin/kotlin-sync-driver/current/get-started/).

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

## Fase 1. Leer y comprobar el archivo JSON

Descarga [peliculas.json](peliculas.json) y guárdalo en `src/main/resources`. Sustituye el programa del `ping` por este y ejecútalo. En esta fase solo se lee el archivo y se comprueba su contenido.

```kotlin
import org.bson.Document

fun leerPeliculas(): List<Document> {
    val recurso = checkNotNull(object {}.javaClass.getResourceAsStream("/peliculas.json")) { // (1)!
        "Falta peliculas.json en src/main/resources"
    }
    val json = recurso.bufferedReader(Charsets.UTF_8).use { it.readText() } // (2)!
    return Document.parse("""{"peliculas": $json}""") // (3)!
        .getList("peliculas", Document::class.java)
}

fun main() {
    val peliculas = leerPeliculas()
    println("Películas leídas: ${peliculas.size}")
    println("Primera película: ${peliculas.first().getString("titulo")}")
}
```

1. El archivo se busca entre los recursos que Gradle incluye al ejecutar el programa. Si falta, `checkNotNull` muestra el mensaje indicado.
2. UTF-8 conserva caracteres como las tildes y `use` cierra el lector después de leer el archivo.
3. El archivo empieza con un array. Lo envolvemos en un objeto con la clave `peliculas` para que `Document.parse()` pueda leerlo y luego extraemos la lista.

Comprueba que se muestran **11 películas** y que la primera es **La chica terrible**.

## Fase 2. Guardar el catálogo en MongoDB

Conserva `leerPeliculas()` y el import de `Document`. Añade estos imports al principio del archivo.

```kotlin
import com.mongodb.client.model.Filters.and
import com.mongodb.client.model.Filters.eq
import com.mongodb.client.model.UpdateOptions
import com.mongodb.kotlin.client.MongoClient
```

Sustituye solo `main()` por este. Ejecuta el programa y comprueba el total antes de pasar a las consultas.

```kotlin
fun main() {
    val peliculas = leerPeliculas()
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

    MongoClient.create(uri).use { cliente ->
        val coleccion = cliente.getDatabase("peliculas_kotlin")
            .getCollection<Document>("peliculas")

        for (pelicula in peliculas) {
            val filtro = and(eq("titulo", pelicula["titulo"]), eq("anio", pelicula["anio"])) // (1)!
            coleccion.updateOne(
                filtro,
                Document("\$setOnInsert", pelicula), // (2)!
                UpdateOptions().upsert(true) // (3)!
            )
        }

        println("Películas en MongoDB: ${coleccion.countDocuments()}")
    }
}
```

1. Para este catálogo, utilizamos el título y el año juntos para buscar si esa película ya existe.
2. `$setOnInsert` escribe los campos solo al insertar. Si la película ya existe, se conserva su ficha.
3. `upsert(true)` permite crear el documento si ningún documento cumple el filtro.

En una base de datos de prácticas nueva, `peliculas_kotlin`, el programa muestra **11** documentos.

## Fase 3. Consultar y ordenar las películas

Añade el import de `descending` al principio del archivo.

```kotlin
import com.mongodb.client.model.Sorts.descending
```

Las líneas resaltadas muestran la consulta nueva dentro de `use`, justo después del recuento.

```kotlin hl_lines="20-22"
fun main() {
    val peliculas = leerPeliculas()
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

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

        println("Películas en MongoDB: ${coleccion.countDocuments()}")

        coleccion.find(eq("genero", "Drama")) // (1)!
            .sort(descending("anio"))
            .forEach { println(it.toJson()) }
    }
}
```

1. `eq` construye el mismo filtro de igualdad que escribiste en `mongosh`. `sort` ordena los documentos por fecha, del año más reciente al más antiguo.

Ejecuta el programa y comprueba que se muestran **cuatro dramas** ordenados por año descendente.

## Fase 4. Insertar, actualizar y borrar una ficha de prueba

Añade el import de `set` al principio del archivo.

```kotlin
import com.mongodb.client.model.Updates.set
```

El bloque resaltado se añade dentro de `use`, después de la consulta. Afecta a una ficha temporal identificada por su propio `_id`.

```kotlin hl_lines="24-35"
fun main() {
    val peliculas = leerPeliculas()
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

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

        println("Películas en MongoDB: ${coleccion.countDocuments()}")

        coleccion.find(eq("genero", "Drama"))
            .sort(descending("anio"))
            .forEach { println(it.toJson()) }

        val alta = coleccion.insertOne(Document("titulo", "Ficha de prueba"))
        val id = checkNotNull(alta.insertedId).asObjectId().value // (1)!
        val filtro = eq("_id", id)

        try {
            val cambio = coleccion.updateOne(filtro, set("revisada", true)) // (2)!
            println("Documentos modificados: ${cambio.modifiedCount}")
            println(coleccion.find(filtro).firstOrNull()?.toJson())
        } finally { // (3)!
            val borrado = coleccion.deleteOne(filtro)
            println("Documentos eliminados: ${borrado.deletedCount}")
        }
    }
}
```

1. Recuperamos el `ObjectId` generado por la inserción para identificar la ficha concreta en las tres operaciones siguientes.
2. `set` construye una actualización parcial que modifica solo el campo `revisada`.
3. `finally` intenta borrar la ficha incluso si la actualización o la consulta falla.

El programa debe indicar que modificó **1** documento y eliminó **1**. La consulta intermedia debe mostrar `revisada: true`.

## Representar una película con una data class

`Document` permite trabajar directamente con los campos BSON. Si el resto de tu programa solo necesita el título, el año y el reparto, puedes darle una estructura explícita utilizando una clase de datos. Añade esto fuera de `main`:

```kotlin
data class Pelicula(val titulo: String, val anio: Int, val actores: List<String>)

fun Document.aPelicula(): Pelicula = Pelicula(
    titulo = getString("titulo"),
    anio = getInteger("anio"),
    actores = getList("actores", String::class.java) ?: emptyList() // (1)!
)
```

1. Si el documento carece de reparto, el operador `?:` utiliza una lista vacía.

Dentro de `use`, sustituye la consulta de la fase 3 por esta versión, que imprime objetos Kotlin.

```kotlin
coleccion.find(eq("genero", "Drama"))
    .sort(descending("anio"))
    .map { it.aPelicula() }
    .forEach { println(it) }
```

## Agrupar películas por género

Añade este bloque dentro de `use`, después de borrar la ficha de prueba. Utiliza las mismas etapas que en [Agregación](comandos.md#agregacion). El resultado tiene los campos `_id` y `total`, distintos de los campos de una película.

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
