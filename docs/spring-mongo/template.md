# Actualización de documentos

Ya sabemos consultar, insertar y eliminar películas. Para completar el CRUD vamos a modificar el género de una película conservando su reparto, su sinopsis y cualquier otro campo que tenga en MongoDB.

En el T7 utilizamos **$set** para cambiar un campo. En Spring Data podemos aplicar esa misma operación desde **PeliculaRepository**. Antes veremos qué ocurre si guardamos el objeto completo.

## Actualización con `save()`

Imagina que queremos cambiar el género de una película que ya existe. Dentro del servicio podríamos recuperar la película, crear una copia con el nuevo género y guardarla con el mismo identificador.

```kotlin
val pelicula = repositorio.findById(id).orElseThrow()
val editada = pelicula.copy(genero = "Comedia")
repositorio.save(editada)
```

Este fragmento ilustra el proceso. En Kotlin, **copy** conserva las demás propiedades de la clase. Al guardar la copia, **save** reemplaza el documento existente. ¿Qué ocurre con un campo que está en MongoDB pero que no hemos declarado en **Pelicula.kt**?

Para comprobarlo más adelante, abre **mongosh** y selecciona la base de datos de prácticas.

```javascript
use peliculas_spring
```

Añade un campo de prueba a *La chica terrible*.

```javascript
db.peliculas.updateOne({ titulo: "La chica terrible" }, { $set: { destacada: true } })
```

**destacada** queda guardado en MongoDB. Como la clase **Pelicula** carece de esa propiedad, al guardar el objeto completo podríamos perder ese campo. Para conservarlo, modificaremos exclusivamente el género.

## Actualización parcial con `@Update`

### Repositorio

En **repository/PeliculaRepository.kt** añade este import junto al de **Query**.

```kotlin
import org.springframework.data.mongodb.repository.Update
```

Dentro de la interfaz **PeliculaRepository**, añade este método antes de la llave de cierre.

```kotlin
@Query("{ '_id': ?0 }") // (1)!
@Update("{ '\$set': { 'genero': ?1 } }") // (2)!
fun actualizarGenero(id: String, genero: String): Long // (3)!
```

1. **@Query** selecciona el documento cuyo identificador coincide con el primer argumento, **id**. Como **_id** es único, el filtro puede seleccionar como máximo una película.
2. **@Update** aplica **$set** al campo **genero** con el segundo argumento. En una cadena de Kotlin escribimos `\$set` para conservar el signo del dólar.
3. El método devuelve el número de documentos modificados. Si la película ya tenía ese género, devuelve **0** aunque exista.

### Servicio

En **service/PeliculaService.kt** importa el DTO que definimos en **PeticionesPelicula.kt**.

```kotlin
import org.example.springmongo.dto.CambioGenero
```

Añade este método dentro de **PeliculaService**, junto a **crear** y **borrar**.

```kotlin
fun cambiarGenero(id: String, cambio: CambioGenero): PeliculaDto {
    if (cambio.genero.isBlank()) {
        throw ResponseStatusException(HttpStatus.BAD_REQUEST, "El género es obligatorio")
    }

    repositorio.actualizarGenero(id, cambio.genero) // (1)!
    val pelicula = repositorio.findById(id).orElseThrow { // (2)!
        ResponseStatusException(HttpStatus.NOT_FOUND, "Película no encontrada")
    }
    return pelicula.aDto()
}
```

1. El repositorio modifica únicamente el género. El recuento por sí solo no permite distinguir un identificador inexistente de un género que ya tenía ese valor.
2. **findById** recupera la ficha que devolveremos al cliente. Si la película existe, volver a enviar el mismo género es válido. Si falta, el servicio responde con **404**.

## Diferencias entre `save()` y `@Update`

| Operación | ¿Qué se escribe? | ¿Qué devuelve en este ejemplo? |
|---|---|---|
| `save()` | La representación completa de la película. | El objeto guardado. |
| `@Update` con `$set` | Solo el campo **genero**. | El número de documentos modificados. |

En los [formularios](vistas.md#comprobacion-de-la-actualizacion-parcial) comprobaremos que **destacada** se conserva después del cambio. La [API REST](api.md) permitirá repetir la prueba con una petición **PATCH**.

## Ampliación opcional con MongoTemplate

**MongoTemplate** permite construir consultas y actualizaciones desde Kotlin. Puedes continuar directamente con los [formularios](vistas.md). Si quieres practicar esta alternativa, añadiremos un filtro dinámico y veremos otra forma de actualizar el género.

### Preparar el servicio

Añade estos imports a `PeliculaService.kt`. Aquí `Query` es una clase para construir consultas. En el repositorio, `@Query` era una anotación.

```kotlin
import org.springframework.data.mongodb.core.MongoTemplate
import org.springframework.data.mongodb.core.query.Criteria
import org.springframework.data.mongodb.core.query.Query
```

Amplía el constructor de `PeliculaService`. Conserva `@Service` y todos los métodos anteriores.

```kotlin
class PeliculaService(
    private val repositorio: PeliculaRepository,
    private val mongo: MongoTemplate
) {
    // Conserva aquí los métodos del servicio.
}
```

### Construir un filtro dinámico

Añade este método al servicio. Cada condición se incorpora solo si la petición incluye su valor.

```kotlin
fun filtrar(genero: String?, minimo: Int?): List<PeliculaDto> {
    val consulta = Query()
    if (!genero.isNullOrBlank()) {
        consulta.addCriteria(Criteria.where("genero").`is`(genero))
    }
    if (minimo != null) {
        consulta.addCriteria(Criteria.where("duracion").gte(minimo))
    }
    return mongo.find(consulta, Pelicula::class.java).map { it.aDto() }
}
```

En `PeliculaController` añade una ruta junto a `resumen`.

```kotlin
@GetMapping("/filtro")
fun filtrar(
    @RequestParam(required = false) genero: String?,
    @RequestParam(required = false) minimo: Int?
) = servicio.filtrar(genero, minimo)
```

Comprueba [el mínimo de 100 minutos](http://localhost:8080/api/peliculas/filtro?minimo=100) y [los documentales de al menos 80 minutos](http://localhost:8080/api/peliculas/filtro?genero=Documental&minimo=80). En el segundo caso debe aparecer **Bigas x Bigas**. `gte` incluye el valor límite.

### Actualización y lectura en una operación

Si quieres recuperar la película modificada en la misma operación, añade estos imports a **PeliculaService.kt**.

```kotlin
import org.springframework.data.mongodb.core.FindAndModifyOptions
import org.springframework.data.mongodb.core.query.Update
```

En **cambiarGenero**, conserva la validación inicial y el `return pelicula.aDto()` final. Sustituye la llamada a **actualizarGenero** y la lectura con **findById**, incluido su bloque de error, por este fragmento.

```kotlin
val pelicula = mongo.findAndModify(
    Query.query(Criteria.where("id").`is`(id)),
    Update().set("genero", cambio.genero),
    FindAndModifyOptions.options().returnNew(true),
    Pelicula::class.java
) ?: throw ResponseStatusException(HttpStatus.NOT_FOUND, "Película no encontrada")
```

**returnNew(true)** solicita el documento actualizado. Si el filtro no encuentra ninguna película, **findAndModify** devuelve **null**. Los controladores siguen llamando a **cambiarGenero** con los mismos argumentos.

[Actualizaciones desde repositorios de Spring Data MongoDB](https://docs.spring.io/spring-data/mongodb/reference/mongodb/repositories/modifying-methods.html).
