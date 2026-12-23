# Consultas con Spring Data MongoDB

## Consultas por nombre de método

En el T6, Spring Data JPA interpretaba los nombres de los métodos del repositorio a partir de las propiedades de una entidad. En MongoDB, Spring Data utiliza las propiedades de la clase que representa el **documento**.

En nuestro catálogo, cada documento representa una película. Para localizar las que duran más de 100 minutos, comprueba primero el filtro en **mongosh**.

```javascript
db.peliculas.find({ duracion: { $gt: 100 } }, { _id: 0, titulo: 1 })
```

![Resultado en mongosh con los cuatro títulos de películas que duran más de 100 minutos](consulta-duracion.png)

¿Cómo expresamos ese filtro en Kotlin? Como en el T6, podemos definir una **consulta derivada**. Declaramos un método en la interfaz **PeliculaRepository** y Spring Data genera la consulta a partir de su nombre. Por eso el método se declara sin cuerpo.

Para construir el nombre, empezamos por **findBy**, añadimos la propiedad **Duracion** y terminamos con **GreaterThan**, que significa «mayor que».

```kotlin
fun findByDuracionGreaterThan(minutos: Int): List<Pelicula>
```

| Parte de la declaración | Significado |
|---|---|
| `findBy` | Busca los documentos que cumplan la condición. |
| `Duracion` | Identifica la propiedad `duracion` de la clase **Pelicula**. |
| `GreaterThan` | Aplica el operador `$gt`. Excluye el valor límite. |
| `minutos: Int` | Recibe el número entero con el que se compara la duración. |
| `List<Pelicula>` | Devuelve una lista con un objeto **Pelicula** por cada documento que cumple la condición. |

Por ejemplo, una vez declarado el método en el repositorio, podríamos llamarlo desde **PeliculaService** así:

```kotlin
val peliculasLargas = repositorio.findByDuracionGreaterThan(100)
```

El argumento **100** ocupa el lugar de **minutos**. Spring Data aplica el filtro `{ duracion: { $gt: 100 } }` y recupera las cuatro películas de la captura. En **mongosh** añadimos la proyección `{ _id: 0, titulo: 1 }` para mostrar solo los títulos. El método del repositorio devuelve los objetos **Pelicula** completos.

## Palabras clave habituales

| Palabra clave | Condición | Ejemplo de llamada |
|---|---|---|
| Sin operador | Igual a | `findByGenero("Drama")` |
| `GreaterThan` | Mayor que (`$gt`) | `findByDuracionGreaterThan(100)` |
| `GreaterThanEqual` | Mayor o igual que (`$gte`) | `findByAnioGreaterThanEqual(2017)` |
| `LessThan` | Menor que (`$lt`) | `findByDuracionLessThan(90)` |
| `LessThanEqual` | Menor o igual que (`$lte`) | `findByAnioLessThanEqual(1990)` |
| `Containing` | Contiene un texto | `findByTituloContaining("chica")` |
| `StartingWith` | Empieza por un texto | `findByTituloStartingWith("La")` |
| `And` | Se cumplen ambas condiciones | `findByGeneroAndAnio("Drama", 2017)` |
| `Or` | Se cumple al menos una condición | `findByGeneroOrAnio("Drama", 2017)` |

La tabla sirve de referencia. Para llamar a cualquiera de estos métodos, primero hay que declararlo en la interfaz. En [Ampliar el repositorio](#ampliar-el-repositorio) encontrarás los que incorporaremos al proyecto.

## Filtros con `@Query`

Otra forma de expresar el mismo filtro consiste en escribirlo directamente en la anotación **@Query**. En este caso podemos elegir un nombre como **buscarLargas** porque la anotación ya contiene la condición.

```kotlin
@Query("{ 'duracion': { '\$gt': ?0 } }") // (1)!
fun buscarLargas(minutos: Int): List<Pelicula>
```

1. `?0` representa el primer argumento. La barra delante de `$` evita que Kotlin interprete el operador como una plantilla de texto.

## Combinar condiciones y ordenar

Para buscar dramas posteriores a un año, combina `Genero` y `AnioGreaterThan` mediante `And`. Añade `OrderByAnioDesc` para mostrar primero las más recientes.

```kotlin
fun findByGeneroAndAnioGreaterThanOrderByAnioDesc(genero: String, anio: Int): List<Pelicula>
```

## Arrays y documentos embebidos

En el catálogo real, `{ actores: "Lena Stolze" }` comprueba si el array contiene ese nombre. Para la [ficha alternativa](anotaciones.md#documentos-embebidos) el campo sería `reparto.nombre`. Si deben coincidir dos condiciones en el **mismo elemento**, utiliza `$elemMatch`.

```javascript
db.peliculas.find({ reparto: { $elemMatch: { nombre: "Lena Stolze", personaje: "Sonja" } } })
```

Esta consulta ilustra el modelo alternativo. En el catálogo importado el campo se llama `actores` y contiene cadenas.

## Ampliar el repositorio

Deja `PeliculaRepository.kt` así, conservando el paquete. Los métodos anteriores se reúnen aquí una sola vez.

```kotlin
package org.example.springmongo.repository

import org.example.springmongo.model.Pelicula
import org.springframework.data.mongodb.repository.MongoRepository
import org.springframework.data.mongodb.repository.Query

interface PeliculaRepository : MongoRepository<Pelicula, String> {
    fun findByGeneroOrderByAnioDesc(genero: String): List<Pelicula>
    fun findByGeneroAndAnioGreaterThanOrderByAnioDesc(genero: String, anio: Int): List<Pelicula>
    fun findByDuracionGreaterThan(minutos: Int): List<Pelicula>

    @Query("{ 'duracion': { '\$gt': ?0 } }")
    fun buscarLargas(minutos: Int): List<Pelicula>

    @Query("{ 'actores': ?0 }")
    fun buscarPorActor(nombre: String): List<Pelicula>
}
```

## Filtros en la API REST

### Servicio

En **service/PeliculaService.kt** sustituye el método **buscar()** por el siguiente bloque. Conserva la función **aDto()** al final de la clase. Los cuatro métodos transforman cada documento en una ficha con los mismos campos que en la primera aplicación.

```kotlin
fun buscar(genero: String? = null, anio: Int? = null): List<PeliculaDto> {
    val peliculas = when {
        genero.isNullOrBlank() -> repositorio.findAll()
        anio == null -> repositorio.findByGeneroOrderByAnioDesc(genero)
        else -> repositorio.findByGeneroAndAnioGreaterThanOrderByAnioDesc(genero, anio)
    }
    return peliculas.map { it.aDto() }
}

fun porDuracion(minutos: Int) =
    repositorio.findByDuracionGreaterThan(minutos).map { it.aDto() }

fun largas(minutos: Int) =
    repositorio.buscarLargas(minutos).map { it.aDto() }

fun porActor(nombre: String) =
    repositorio.buscarPorActor(nombre).map { it.aDto() }
```

El método **buscar** elige la consulta según los parámetros recibidos. Sin género devuelve todo el catálogo. Si indicamos un género, ordena las películas por año descendente. El año solo se aplica junto con el género y excluye el año indicado.

Los métodos **porDuracion** y **largas** permiten comparar la consulta derivada con la escrita mediante **@Query**. El método **porActor** busca el nombre dentro del array **actores**.

### Controlador REST

En **controller/PeliculaController.kt** añade `import org.springframework.web.bind.annotation.RequestParam` junto a los demás imports. Sustituye el método **listar()**, incluida su anotación **@GetMapping**, por este bloque. Conserva **@RequestMapping("/api/peliculas")** sobre la clase.

```kotlin
@GetMapping
fun listar(
    @RequestParam(required = false) genero: String?,
    @RequestParam(required = false) anio: Int?
) = servicio.buscar(genero, anio)

@GetMapping("/duracion")
fun porDuracion(@RequestParam minutos: Int) = servicio.porDuracion(minutos)

@GetMapping("/largas")
fun largas(@RequestParam minutos: Int) = servicio.largas(minutos)

@GetMapping("/actor")
fun porActor(@RequestParam nombre: String) = servicio.porActor(nombre)
```

### Comprobación en el navegador

Reinicia **SpringMongoApplication** y abre cada enlace en una pestaña del navegador. Si la consola indica otro puerto, sustituye **8080** por ese número.

| Consulta | URL | Resultado con el catálogo original |
|---|---|---|
| Listado completo | [http://localhost:8080/api/peliculas](http://localhost:8080/api/peliculas) | 11 fichas. |
| Género | [http://localhost:8080/api/peliculas?genero=Drama](http://localhost:8080/api/peliculas?genero=Drama) | 4 dramas, del más reciente al más antiguo. |
| Género y año | [http://localhost:8080/api/peliculas?genero=Drama&anio=2000](http://localhost:8080/api/peliculas?genero=Drama&anio=2000) | *Hedi*, *Jackie* y *El olivo*. |
| Consulta derivada | [http://localhost:8080/api/peliculas/duracion?minutos=100](http://localhost:8080/api/peliculas/duracion?minutos=100) | Las 4 películas de la captura de **mongosh**. |
| Consulta con **@Query** | [http://localhost:8080/api/peliculas/largas?minutos=100](http://localhost:8080/api/peliculas/largas?minutos=100) | Los mismos 4 títulos que en la consulta derivada. |
| Búsqueda en un array | [http://localhost:8080/api/peliculas/actor?nombre=Lena%20Stolze](http://localhost:8080/api/peliculas/actor?nombre=Lena%20Stolze) | Una ficha, *La chica terrible*. |

Para comprobar que ambas consultas de duración aplican **GreaterThan**, cambia **100** por **103** en las dos URL. *La Gran Muralla* dura exactamente 103 minutos y queda fuera de ambos resultados.

Compara también el filtro por género con la consulta del T7.

```javascript
db.peliculas.find({ genero: "Drama" }).sort({ anio: -1 })
```

[Consultas de repositorio en Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/repositories/query-methods.html).
