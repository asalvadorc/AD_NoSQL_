# Servicios, DTO y CRUD desde la API

El controlador recibe peticiones y devuelve respuestas HTTP. El servicio reúne los accesos al repositorio y a `MongoTemplate`. Utilizaremos un DTO para el alta, otro para el cambio de género y un tercero para devolver el identificador, el título, el género y el año.

## Servicio y DTO

Crea `PeliculaService.kt` en el mismo paquete que el repositorio.

```kotlin
import org.springframework.data.mongodb.core.FindAndModifyOptions
import org.springframework.data.mongodb.core.MongoTemplate
import org.springframework.data.mongodb.core.query.Criteria
import org.springframework.data.mongodb.core.query.Query
import org.springframework.data.mongodb.core.query.Update
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Service
import org.springframework.web.server.ResponseStatusException

data class AltaPelicula(
    val titulo: String,
    val director: String,
    val genero: String,
    val duracion: Int,
    val anio: Int
)

data class CambioGenero(val genero: String)

data class PeliculaDto(val id: String, val titulo: String, val genero: String, val anio: Int)

@Service
class PeliculaService(
    private val repositorio: PeliculaRepository,
    private val mongo: MongoTemplate
) {
    fun buscar(genero: String?): List<PeliculaDto> =
        (genero?.let { repositorio.findByGeneroOrderByAnioDesc(it) }
            ?: repositorio.findAll()).map { it.aDto() }

    fun crear(alta: AltaPelicula): PeliculaDto {
        if (alta.titulo.isBlank() || alta.director.isBlank() ||
            alta.genero.isBlank() || alta.duracion <= 0 || alta.anio <= 0
        ) {
            throw ResponseStatusException(HttpStatus.BAD_REQUEST, "Datos de película inválidos")
        }
        return repositorio.insert(
            Pelicula(
                titulo = alta.titulo,
                director = alta.director,
                genero = alta.genero,
                duracion = alta.duracion,
                anio = alta.anio
            )
        ).aDto()
    }

    fun cambiarGenero(id: String, cambio: CambioGenero): PeliculaDto {
        if (cambio.genero.isBlank()) {
            throw ResponseStatusException(HttpStatus.BAD_REQUEST, "El género es obligatorio")
        }

        val pelicula = mongo.findAndModify(
            Query.query(Criteria.where("id").`is`(id)),
            Update().set("genero", cambio.genero),
            FindAndModifyOptions.options().returnNew(true),
            Pelicula::class.java
        ) ?: throw ResponseStatusException(HttpStatus.NOT_FOUND, "Película no encontrada")

        return pelicula.aDto()
    }

    fun borrar(id: String) {
        repositorio.deleteById(id)
    }

    fun contarPorGenero(): List<TotalPorGenero> = repositorio.contarPorGenero()

    private fun Pelicula.aDto() = PeliculaDto(requireNotNull(id), titulo, genero, anio)
}
```

`findAndModify` localiza la película y cambia solo su género en una operación. `returnNew(true)` devuelve el documento actualizado. El campo `id` del criterio se traduce a `_id` según el mapeo de `Pelicula`. [Actualizaciones con MongoTemplate](https://docs.spring.io/spring-data/mongodb/reference/mongodb/template-crud-operations.html).

## Controlador REST

Sustituye el contenido de `PeliculaController.kt` por esta versión, conservando la declaración del paquete. Los dos GET siguen en las mismas rutas. El servicio proporciona ahora los DTO y concentra las escrituras.

```kotlin
import org.springframework.http.HttpStatus
import org.springframework.web.bind.annotation.*

@RestController
@RequestMapping("/api/peliculas")
class PeliculaController(private val servicio: PeliculaService) {
    @GetMapping
    fun listar(@RequestParam(required = false) genero: String?) = servicio.buscar(genero)

    @GetMapping("/resumen")
    fun resumen() = servicio.contarPorGenero()

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    fun crear(@RequestBody alta: AltaPelicula) = servicio.crear(alta)

    @PatchMapping("/{id}")
    fun cambiarGenero(@PathVariable id: String, @RequestBody cambio: CambioGenero) =
        servicio.cambiarGenero(id, cambio)

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    fun borrar(@PathVariable id: String) = servicio.borrar(id)
}
```

## Compartir el servicio con las vistas

En `PeliculaWebController.kt`, cambia el constructor para recibir solo `private val servicio: PeliculaService`. Conserva las rutas, los parámetros y las redirecciones. En cada método, sustituye el acceso directo al repositorio o a `MongoTemplate` por la llamada correspondiente:

| Método web | Cambio |
|---|---|
| `listar` | Conserva el cálculo de `filtro` y obtén las películas con `val peliculas = servicio.buscar(filtro)`. |
| `crear` | Sustituye la validación y la inserción por `servicio.crear(AltaPelicula(titulo, director, genero, duracion, anio))`. |
| `editar` | Sustituye la validación y el acceso a MongoDB por `servicio.cambiarGenero(id, CambioGenero(genero))`. |
| `borrar` | Sustituye el borrado directo por `servicio.borrar(id)`. |

Elimina los imports que ya no se necesitan en ese controlador. La plantilla funciona con los DTO porque estos conservan los campos que muestra el listado.

## Comprobaciones con Postman

Arranca MongoDB y después la aplicación. Utiliza `http://localhost:8080` como URL base. Para las peticiones con cuerpo, selecciona **JSON**.

| Petición | Resultado esperado |
| --- | --- |
| `GET /api/peliculas?genero=Drama` | `200` y las películas del género ordenadas por año descendente. |
| `GET /api/peliculas/resumen` | `200` y el número de películas por género. |
| `POST /api/peliculas` con `{"titulo":"Película de prueba","director":"A. Vidal","genero":"Drama","duracion":95,"anio":2025}` | `201` con el identificador generado. Guarda el `id` para las siguientes peticiones. |
| `PATCH /api/peliculas/{id}` con `{"genero":"Documental"}` | `200` con el género actualizado. Comprueba en `mongosh` que el resto del documento se conserva. |
| `DELETE /api/peliculas/{id}` | `204` y el documento desaparece de la colección. Repetir el borrado devuelve `204`. |
| `PATCH /api/peliculas/{id}` con el identificador borrado y un género válido | `404`. |
