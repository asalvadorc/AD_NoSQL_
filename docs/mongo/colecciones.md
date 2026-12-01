# 🔹Colecciones

En los ejemplos vistos hasta ahora hemos trabajado con una única colección formada por varios documentos.

En bases de datos NoSQL, como MongoDB, es habitual trabajar con varias colecciones para organizar los datos de forma lógica. Aunque NoSQL no soporta joins como SQL, existen estrategias para relacionar colecciones:

1️⃣ **Referencias**:

En este enfoque, los documentos **almacenan solo referencias (IDs) de documentos en otras colecciones**.  
Se usa cuando los datos son reutilizados en múltiples documentos o crecen mucho en tamaño.  


**<u>Ejemplo</u>:** Cliente y Pedidos en colecciones separadas con referencia 

 **Colección `clientes`**

    {
      "_id": 1,
      "nombre": "Juan",
      "email": "juan@email.com",
    }


 **Colección `pedidos`**

En cada pedido guardamos en el campo **cliente_id** del cliente.

    [
      { "_id": 101, "cliente_id": 1, "producto": "Laptop", "total": 1200 }, 
      { "_id": 102, "cliente_id": 1, "producto": "Mouse", "total": 25 }
    ]



2️⃣ **Embebido**:

Este enfoque **anida los datos relacionados dentro del mismo documento**.  
Se usa cuando los datos relacionados se consultan frecuentemente juntos y no crecen demasiado en tamaño.

**<u>Ejemplo</u>:** Cliente con sus Pedidos embebidos

    {
      "_id": 1,
      "nombre": "Juan",
      "email": "juan@email.com",
      "pedidos": [
        { "producto": "Laptop", "total": 1200 },
        { "producto": "Mouse", "total": 25 }
      ]
    }


## 🔹 Relaciones en MongoDB

Aunque **MongoDB** no es relacional, **$lookup** permite combinar datos como si fuera una base de datos relacional (tipo SQL), pero usando su sistema de agregación.

El operador **$lookup** se utiliza en MongoDB para realizar un **join** entre dos colecciones, es decir, para relacionar documentos de diferentes colecciones usando un campo común.

Es útil cuando seguimos un enfoque de **referencias**, donde almacenamos solo el **ObjectId** en lugar de los documentos embebidos.

!!!Note "Sintaxis"
```
    {   
        $lookup: {       
        from: <collection_to_join>,     
        localField: <field_from_the_input_documents>,       
        foreignField: <field_from_collection>,
        as: <output_array_field>     
        }
    }
```
**<u>Ejemplo 1</u>:** Relacionar la coleción Clientes con sus Pedidos

* **Colección `clientes`**  

        [
          { "_id": 1, "nombre": "Carlos", "email": "carlos@example.com" },
          { "_id": 2, "nombre": "Ana", "email": "ana@example.com" }
        ]

* **Colección `pedidos`**

        [
          { "_id": 101, "cliente_id": 1, "producto": "Laptop", "precio": 1200 },
          { "_id": 102, "cliente_id": 1, "producto": "Mouse", "precio": 50 },
          { "_id": 103, "cliente_id": 2, "producto": "Teclado", "precio": 80 }
        ]


* **Consulta** con **`$lookup`** para unir clientes con sus pedidos

        db.clientes.aggregate([
          {
            "$lookup": {
              "from": "pedidos",         // Colección a unir
              "localField": "_id",       // Campo en la colección actual (clientes)
              "foreignField": "cliente_id", // Campo en la otra colección (pedidos)
              "as": "pedidos"            // Nombre del campo de salida con los pedidos
            }
          }
        ])

* **Resultado** esperado

        [
          {
            "_id": 1,
            "nombre": "Carlos",
            "email": "carlos@example.com",
            "pedidos": [
              { "_id": 101, "cliente_id": 1, "producto": "Laptop", "precio": 1200 },
              { "_id": 102, "cliente_id": 1, "producto": "Mouse", "precio": 50 }
            ]
          },
          {
            "_id": 2,
            "nombre": "Ana",
            "email": "ana@example.com",
            "pedidos": [
              { "_id": 103, "cliente_id": 2, "producto": "Teclado", "precio": 80 }
            ]
          }
        ]


**<u>Ejemplo 2</u>**: Realcionar la colección autores con sus libros.

        // Colecciones
      db.createCollection("authors");
      db.createCollection("books");

      // 1) Insertar autor con _id(string)
      db.authors.insertOne({
        _id: "diego",            
        name: "Diego Cortés",
        email: "dcortes@example.com",
        age: 25
      });

      // 2) Insertar libros referenciando el _id del autor
      db.books.insertMany([
        {
          _id: "book-philosopher-stone",
          name: "Philosopher's Stone",
          author_id: "diego"     // ← referencia
        },
        {
          _id: "book-secret-programming",
          name: "Secret of programming",
          author_id: "diego"     // ← referencia
        }
      ]);

      // 3) JOIN con $lookup (authors → books)
      db.getCollection("authors").aggregate([
        {
          $lookup: {
            from: "books",
            localField: "_id",       // "diego"
            foreignField: "author_id",
            as: "books"
          }
        }
      ]);


* **Resultado** esperado

        [
          {
            _id: 'diego',
            name: 'Diego Cortés',
            email: 'dcortes@example.com',
            age: 25,
            books: [
              {
                _id: 'book-philosopher-stone',
                name: "Philosopher's Stone",
                author_id: 'diego'
              },
              {
                _id: 'book-secret-programming',
                name: 'Secret of programming',
                author_id: 'diego'
              }
            ]
          }
        ]


### 🔹 $lookup anidado

Siguiendo con el ejemplo de clientes y sus pedidos, si cada pedido tiene detalles en una tercera colección **detalles_pedido**, podemos anidar otro $lookup:

**<u>Ejemplo</u>:** Relacionar clientes con pedidos y detalles_pedido

* **Colección `clientes`**

        [
          { "_id": 1, "nombre": "Carlos", "email": "carlos@example.com" },
          { "_id": 2, "nombre": "Ana", "email": "ana@example.com" }
        ]

* **Colección `pedidos`**

        [
          { "_id": 101, "cliente_id": 1, "producto": "Laptop", "precio": 1200 },
          { "_id": 102, "cliente_id": 1, "producto": "Mouse", "precio": 50 },
          { "_id": 103, "cliente_id": 2, "producto": "Teclado", "precio": 80 }
        ]

* **Colección `detalles_pedido`**

        [
          { "_id": 201, "pedido_id": 101, "cantidad": 1, "garantia": "2 años" },
          { "_id": 202, "pedido_id": 102, "cantidad": 2, "garantia": "1 año" },
          { "_id": 203, "pedido_id": 103, "cantidad": 1, "garantia": "3 años" }
        ]

* Consulta con **`$lookup` anidado** 

La idea es obtener una lista de clientes con sus pedidos, y dentro de cada pedido, los detalles de ese pedido.

          db.clientes.aggregate([
          {
            "$lookup": {
              "from": "pedidos",
              "localField": "_id",
              "foreignField": "cliente_id",
              "as": "pedidos"
            }
          },
          {
            "$unwind": "$pedidos"  // Descompone el array de pedidos
          },
          {
            "$lookup": {
              "from": "detalles_pedido",
              "localField": "pedidos._id",
              "foreignField": "pedido_id",
              "as": "pedidos.detalles"
            }
          },
          {
            "$group": {
              "_id": "$_id",
              "nombre": { "$first": "$nombre" },
              "email": { "$first": "$email" },
              "pedidos": { "$push": "$pedidos" }
            }
          }
        ])

* **Resultado** esperado

        [
          {
            "_id": 1,
            "nombre": "Carlos",
            "email": "carlos@example.com",
            "pedidos": [
              {
                "_id": 101,
                "cliente_id": 1,
                "producto": "Laptop",
                "precio": 1200,
                "detalles": [
                  { "_id": 201, "pedido_id": 101, "cantidad": 1, "garantia": "2 años" }
                ]
              },
              {
                "_id": 102,
                "cliente_id": 1,
                "producto": "Mouse",
                "precio": 50,
                "detalles": [
                  { "_id": 202, "pedido_id": 102, "cantidad": 2, "garantia": "1 año" }
                ]
              }
            ]
          },
          {
            "_id": 2,
            "nombre": "Ana",
            "email": "ana@example.com",
            "pedidos": [
              {
                "_id": 103,
                "cliente_id": 2,
                "producto": "Teclado",
                "precio": 80,
                "detalles": [
                  { "_id": 203, "pedido_id": 103, "cantidad": 1, "garantia": "3 años" }
                ]
              }
            ]
          }
        ]

---
🎯 **Explicación del Pipeline**


- $lookup (clientes → pedidos): Une los pedidos a cada cliente.
- $unwind (pedidos): Descompone la lista de pedidos para poder hacer otro $lookup.
- $lookup (pedidos → detalles_pedido): Une los detalles a cada pedido.
- $group: Vuelve a agrupar los datos para reconstruir la estructura.

### 🔹El operador `$unwind`
  
El operador **$unwind** en MongoDB descompone un array dentro de un documento en múltiples documentos, cada uno con un solo elemento del array.

Es especialmente útil cuando trabajamos con **$lookup**, porque las consultas de agregación en MongoDB manejan arrays, y a veces es necesario convertirlos en documentos individuales para hacer más joins o transformaciones.

**¿Cuándo se usa $unwind?**  

  ✔ Cuando necesitas descomponer arrays en documentos individuales.  
  ✔ Para hacer joins en múltiples niveles (como unir detalles_pedido a cada pedido).  
  ✔ Para hacer cálculos en elementos individuales de un array, como contar cuántos productos ha comprado un cliente.

!!!Note "Ejemplo sin $unwind"
          db.clientes.aggregate([
            {
              "$lookup": {
                "from": "pedidos",
                "localField": "_id",
                "foreignField": "cliente_id",
                "as": "pedidos"
              }
            }
          ])

      **Resultado**

            [
              {
                "_id": 1,
                "nombre": "Carlos",
                "pedidos": [
                  { "_id": 101, "cliente_id": 1, "producto": "Laptop", "precio": 1200 },
                  { "_id": 102, "cliente_id": 1, "producto": "Mouse", "precio": 50 }
                ]
              },
              {
                "_id": 2,
                "nombre": "Ana",
                "pedidos": [
                  { "_id": 103, "cliente_id": 2, "producto": "Teclado", "precio": 80 }
                ]
              }
            ]

Cada cliente tiene un array con sus pedidos. `$lookup` puede comparar los elementos de un campo local de tipo array con un campo escalar. En este ejemplo usamos `$unwind` para obtener un documento por pedido y asociar sus detalles por separado. [Uso de arrays con $lookup](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/#use--lookup-with-an-array).

!!!Note "Ejemplo con $unwind"
          db.clientes.aggregate([
            {
              "$lookup": {
                "from": "pedidos",
                "localField": "_id",
                "foreignField": "cliente_id",
                "as": "pedidos"
              }
            },
            {
              "$unwind": "$pedidos"
            }
          ])

      **Resultado**

            [
              {
                "_id": 1,
                "nombre": "Carlos",
                "pedidos": { "_id": 101, "cliente_id": 1, "producto": "Laptop", "precio": 1200 }
              },
              {
                "_id": 1,
                "nombre": "Carlos",
                "pedidos": { "_id": 102, "cliente_id": 1, "producto": "Mouse", "precio": 50 }
              },
              {
                "_id": 2,
                "nombre": "Ana",
                "pedidos": { "_id": 103, "cliente_id": 2, "producto": "Teclado", "precio": 80 }
              }
            ]

Ahora, cada cliente tiene múltiples documentos, uno por cada pedido, lo que permite realizar otro $lookup con detalles_pedido.

----

## Desde Kotlin

Reutiliza el proyecto y la dependencia del [driver oficial síncrono de Kotlin](conexion.md). Aquí trabajaremos con una base de datos para las prácticas llamada `musica_kotlin` y cuatro colecciones relacionadas por identificadores de texto.

| Colección | Fichero | Referencia |
|---|---|---|
| `estilo` | [estilo.json](musica/estilo.json) | Catálogo de estilos. |
| `grupos` | [grupos.json](musica/grupos.json) | `estilo_id` apunta a `estilo._id`. |
| `album` | [album.json](musica/album.json) | `grupo_id` apunta a `grupos._id`. |
| `canciones` | [canciones.json](musica/canciones.json) | `album_id` apunta a `album._id`. |

Guarda los cuatro ficheros en `src/main/resources/musica`. Este ejemplo carga los documentos por `_id` y usa `$setOnInsert` para conservar los que ya existen. El nombre del fichero coincide con el de la colección.

### Cargar las colecciones y consultar los resultados

Crea un programa de consola con el siguiente código. El primer pipeline agrupa canciones por álbum. El segundo reúne canciones, álbumes y grupos. Como ambos resultados tienen una estructura distinta a la de un documento de `canciones`, los representamos con dos clases de datos específicas.

```kotlin
import com.mongodb.client.model.Filters.eq
import com.mongodb.client.model.UpdateOptions
import com.mongodb.kotlin.client.MongoClient
import org.bson.Document

data class TotalAlbum(val albumId: String, val canciones: Int, val duracionTotal: Int)
data class CancionConGrupo(val cancion: String, val album: String, val grupo: String)

fun main() {
    val uri = System.getenv("MONGODB_URI") ?: "mongodb://127.0.0.1:27017"

    MongoClient.create(uri).use { cliente ->
        val bd = cliente.getDatabase("musica_kotlin")

        for (nombre in listOf("estilo", "grupos", "album", "canciones")) {
            val ruta = "/musica/$nombre.json"
            val recurso = checkNotNull(object {}.javaClass.getResourceAsStream(ruta)) {
                "Falta el recurso $ruta"
            }
            val json = recurso.bufferedReader(Charsets.UTF_8).use { it.readText() }
            val documentos = Document.parse("""{"datos": $json}""")
                .getList("datos", Document::class.java)
            val coleccion = bd.getCollection<Document>(nombre)

            for (documento in documentos) {
                coleccion.updateOne(
                    eq("_id", documento.getString("_id")),
                    Document("\$setOnInsert", documento),
                    UpdateOptions().upsert(true)
                )
            }
        }

        val canciones = bd.getCollection<Document>("canciones")

        val totalesPorAlbum = listOf(
            Document("\$group", Document("_id", "\$album_id")
                .append("canciones", Document("\$sum", 1))
                .append("duracionTotal", Document("\$sum", "\$duracion"))),
            Document("\$sort", Document("_id", 1))
        )
        canciones.aggregate<Document>(totalesPorAlbum)
            .map { TotalAlbum(it.getString("_id"), it.getInteger("canciones"), it.getInteger("duracionTotal")) }
            .forEach { println(it) }

        val cancionesConGrupo = listOf(
            Document("\$lookup", Document("from", "album")
                .append("localField", "album_id")
                .append("foreignField", "_id")
                .append("as", "album")),
            Document("\$unwind", "\$album"),
            Document("\$lookup", Document("from", "grupos")
                .append("localField", "album.grupo_id")
                .append("foreignField", "_id")
                .append("as", "grupo")),
            Document("\$unwind", "\$grupo"),
            Document("\$project", Document("_id", 0)
                .append("cancion", "\$nombre")
                .append("album", "\$album.nombre")
                .append("grupo", "\$grupo.nombre")),
            Document("\$sort", Document("cancion", 1))
        )
        canciones.aggregate<Document>(cancionesConGrupo)
            .map { CancionConGrupo(it.getString("cancion"), it.getString("album"), it.getString("grupo")) }
            .forEach { println(it) }
    }
}
```

En una base de datos nueva, el primer resultado muestra una canción por álbum, con duraciones de `259` y `355` segundos. El segundo vincula *Come Together* con *Abbey Road* y *The Beatles*, y *Bohemian Rhapsody* con *A Night at the Opera* y *Queen*.

En `mongosh`, ejecuta `use musica_kotlin` y `show collections` para comprobar la carga. Si la unión te devuelve menos canciones de las esperadas, comprueba los valores y tipos BSON de los identificadores. En este ejemplo, `$unwind` descarta los documentos cuyo array de coincidencias está vacío.

Continúa con el [segundo ejercicio](Ejercicio2.md).
