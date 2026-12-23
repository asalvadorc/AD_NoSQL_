# Anotaciones de Spring Data MongoDB

En el T6 utilizamos las anotaciones de JPA para indicar en qué tabla se guardaba cada entidad y qué columna le correspondía a cada propiedad. En **Spring Data MongoDB**, las anotaciones nos permiten relacionar una clase de Kotlin con una **colección** y sus propiedades con los **campos de cada documento**.

Esta correspondencia se llama **mapeo**. Al leer una película, Spring Data convierte el documento BSON en un objeto de la clase **Pelicula**. Al guardarla, realiza el proceso inverso.

Estas son algunas de las anotaciones más habituales al definir el modelo de datos en Kotlin.

| Anotación | ¿Dónde se coloca? | ¿Para qué sirve? |
|---|---|---|
| **@Document** | Sobre la clase | Indica en qué colección se guardan sus documentos. |
| **@Id** | En una propiedad | Identifica la propiedad que corresponde al campo `_id` de MongoDB. |
| **@Field** | En una propiedad | Permite indicar un nombre de campo distinto al de la propiedad. |
| **@Indexed** | En una propiedad | Declara un índice sobre el campo para agilizar las consultas que lo aprovechan. |
| **@Transient** | En una propiedad | Excluye la propiedad de la lectura y escritura del documento. |

En **Pelicula** empezaremos con **@Document** y **@Id**. Spring Data relaciona por defecto las propiedades con los campos del mismo nombre, así que **titulo** se lee y se guarda directamente en el campo **titulo** del catálogo.

## Mapeo de documentos en Kotlin

En el apartado anterior vimos la primera ficha de **peliculas.json**. Así quedarán esos campos en MongoDB después de insertar la película. El identificador es un ejemplo.

```javascript
{
  _id: ObjectId("65a000000000000000000001"),
  titulo: "La chica terrible",
  anio: 1990,
  actores: ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
}
```

Fíjate en los tipos de datos. El título es una cadena, el año es un número entero y el reparto es un array de nombres. MongoDB generará el **_id** al insertar la película, por lo que su valor puede ser diferente en tu base de datos.

Crea `model/Pelicula.kt` con todos los campos del catálogo, incluidos los que no mostramos en la consulta. Algunas películas carecen de título original o de reparto.

```kotlin
package org.example.springmongo.model

import org.springframework.data.annotation.Id
import org.springframework.data.mongodb.core.mapping.Document

@Document(collection = "peliculas") // (1)!
data class Pelicula(
    @Id val id: String? = null, // (2)!
    val titulo: String,
    val tituloOriginal: String? = null,
    val director: String,
    val genero: String,
    val duracion: Int,
    val anio: Int,
    val actores: List<String> = emptyList(), // (3)!
    val sinopsis: String? = null
)
```

1. Vincula la clase con la colección de destino.
2. Una película nueva todavía puede carecer de identificador.
3. Si falta el reparto, Kotlin proporciona una lista vacía. Cada elemento del array es una cadena.

`@Id` vincula la propiedad `id` al campo `_id`. Los documentos importados tienen un `ObjectId`, que en Kotlin manejaremos como texto. En un alta se deja el identificador a `null` para que se genere al insertar. [Mapeo de documentos en Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/mapping/mapping.html).

## Campos opcionales y anotaciones adicionales

Si un documento carece de `tituloOriginal`, la propiedad toma el valor `null`. En cambio, el modelo exige que `anio` esté presente y sea numérico. Comprueba los campos obligatorios al adaptar el ejemplo a tus propios JSON.

Estas variantes son independientes del código del catálogo.

| Anotación | Ejemplo de propiedad | Efecto |
|---|---|---|
| `@Field` | `@Field("anio") val estreno: Int` | Lee y escribe `anio` con el nombre Kotlin `estreno`. Las consultas derivadas se escribirían con `Estreno`. |
| `@Indexed` | `@Indexed val genero: String` | Declara un índice. Para crearlo hay que habilitar la creación automática o gestionarlo explícitamente. Compruébalo con `db.peliculas.getIndexes()`. |
| `@Transient` | `@Transient val seleccionada: Boolean = false` | Excluye del documento un dato temporal de la aplicación. |

Si incorporas alguna de estas anotaciones a la clase **Pelicula**, añade la importación correspondiente en **model/Pelicula.kt**, justo debajo de `package org.example.springmongo.model`, junto a los imports de **Id** y **Document**. Añade solo las importaciones de las anotaciones que utilices.

```kotlin
import org.springframework.data.mongodb.core.mapping.Field // (1)!
import org.springframework.data.mongodb.core.index.Indexed // (2)!
import org.springframework.data.annotation.Transient // (3)!
```

1. Utiliza **@Field** cuando la propiedad de Kotlin y el campo de MongoDB tengan nombres distintos. Por ejemplo, `@Field("anio")` permite llamar **estreno** a la propiedad y conservar **anio** en el documento.
2. Utiliza **@Indexed** para declarar un índice sobre un campo por el que consultas con frecuencia, como **genero**. Para que Spring lo cree al arrancar, debes habilitar la creación automática de índices.
3. Utiliza **@Transient** para excluir del documento una propiedad temporal, como **seleccionada**, que indica si el usuario ha marcado la película en la pantalla.

## Documentos embebidos

Un **documento embebido** es un documento que se guarda dentro de otro. Puede ser el valor de un campo o uno de los elementos de un array. Vamos a verlo con el reparto de *La chica terrible*.

### Arrays de cadenas

En **peliculas.json**, el campo **actores** contiene un array de cadenas. Estos son los campos que nos interesan de la primera película.

```json
{
  "titulo": "La chica terrible",
  "actores": ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
}
```

Cada elemento es un nombre. Por eso en **model/Pelicula.kt** hemos declarado esta propiedad dentro de la clase **Pelicula**.

```kotlin
val actores: List<String> = emptyList()
```

Con **pelicula.actores.first()** obtenemos el texto **Lena Stolze**. ¿Cómo podríamos saber también qué personaje interpreta?

### Arrays de documentos

Podríamos sustituir **actores** por un campo **reparto** y guardar juntos el nombre y el personaje en cada elemento. Para ver la estructura con claridad, mostramos solo la primera intérprete.

```json
{
  "titulo": "La chica terrible",
  "reparto": [
    { "nombre": "Lena Stolze", "personaje": "Sonja" }
  ]
}
```

Las llaves exteriores delimitan el documento de la **película**. Los corchetes de **reparto** delimitan el array. Dentro de ese array, las llaves que agrupan **nombre** y **personaje** delimitan un **documento embebido**. Por cada intérprete añadiríamos otro documento al mismo array.

### Mapeo de documentos embebidos

Para este modelo alternativo, definiríamos la clase **Papel** en **model/Papel.kt**, dentro del mismo paquete que **Pelicula**.

```kotlin
package org.example.springmongo.model

data class Papel(val nombre: String, val personaje: String)
```

En **model/Pelicula.kt** sustituiríamos la propiedad **actores** por esta otra dentro de la clase **Pelicula**.

```kotlin
val reparto: List<Papel> = emptyList() // (1)!
```

1. Al leer la película, Spring Data convierte cada documento del array **reparto** en un objeto **Papel**. Al guardar la película, escribe esos objetos dentro del mismo documento.

Así podríamos acceder a los dos datos del primer elemento por separado.

```kotlin
val papel = pelicula.reparto.first()
println(papel.nombre)    // Lena Stolze
println(papel.personaje) // Sonja
```

El personaje pertenece al reparto de una película concreta y solemos consultarlo junto con ella. Por eso resulta práctico guardarlos juntos. Como **Papel** forma parte de **Pelicula**, basta con el repositorio de películas para recuperar ambos datos.

!!! note "¿Qué debes conservar en SpringMongo?"
    Continúa la práctica con **actores** y `List<String>`. El catálogo importado contiene nombres. Cambiar únicamente la clase Kotlin no añade los personajes a los documentos que ya tienes en MongoDB.
