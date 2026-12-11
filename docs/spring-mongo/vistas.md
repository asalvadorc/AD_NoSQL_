# Vistas y CRUD con formularios

Añadiremos una página HTML para listar y filtrar películas y practicar las escrituras desde formularios. En esta fase cambiaremos únicamente el género de una película, con el mismo `$set` que ya utilizamos en MongoDB.

## Controlador de vistas

Crea `PeliculaWebController.kt`. Conserva `PeliculaController.kt` para las peticiones a la API. Las operaciones de formulario redirigen al listado para que, al recargar la página, el navegador repita la lectura.

```kotlin
import org.springframework.data.mongodb.core.MongoTemplate
import org.springframework.data.mongodb.core.query.Criteria
import org.springframework.data.mongodb.core.query.Query
import org.springframework.data.mongodb.core.query.Update
import org.springframework.http.HttpStatus
import org.springframework.stereotype.Controller
import org.springframework.ui.Model
import org.springframework.web.bind.annotation.*
import org.springframework.web.server.ResponseStatusException

@Controller
@RequestMapping("/peliculas")
class PeliculaWebController(
    private val repositorio: PeliculaRepository,
    private val mongo: MongoTemplate
) {
    @GetMapping
    fun listar(@RequestParam(required = false) genero: String?, modelo: Model): String {
        val filtro = genero?.takeIf { it.isNotBlank() }
        val peliculas = filtro?.let { repositorio.findByGeneroOrderByAnioDesc(it) }
            ?: repositorio.findAll()
        modelo.addAttribute("peliculas", peliculas)
        modelo.addAttribute("genero", filtro.orEmpty())
        return "peliculas"
    }

    @PostMapping
    fun crear(
        @RequestParam titulo: String, @RequestParam director: String,
        @RequestParam genero: String, @RequestParam duracion: Int, @RequestParam anio: Int
    ): String {
        if (titulo.isBlank() || director.isBlank() || genero.isBlank() || duracion <= 0 || anio <= 0) {
            throw ResponseStatusException(HttpStatus.BAD_REQUEST, "Datos de película inválidos")
        }
        repositorio.insert(Pelicula(titulo = titulo, director = director, genero = genero,
            duracion = duracion, anio = anio))
        return "redirect:/peliculas"
    }

    @PostMapping("/{id}/genero")
    fun editar(@PathVariable id: String, @RequestParam genero: String): String {
        if (genero.isBlank()) {
            throw ResponseStatusException(HttpStatus.BAD_REQUEST, "El género es obligatorio")
        }
        val resultado = mongo.updateFirst(
            Query.query(Criteria.where("id").`is`(id)),
            Update().set("genero", genero),
            Pelicula::class.java
        )
        if (resultado.matchedCount == 0L) {
            throw ResponseStatusException(HttpStatus.NOT_FOUND, "Película no encontrada")
        }
        return "redirect:/peliculas"
    }

    @PostMapping("/{id}/borrar")
    fun borrar(@PathVariable id: String): String {
        repositorio.deleteById(id)
        return "redirect:/peliculas"
    }
}
```

## Plantilla del catálogo

Crea `src/main/resources/templates/peliculas.html`. Cada formulario envía sus campos a una ruta distinta. El filtro utiliza GET y las escrituras utilizan POST.

```html
<!doctype html>
<html lang="es" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="utf-8">
  <title>Catálogo de películas</title>
</head>
<body>
  <h1>Catálogo de películas</h1>
  <form th:action="@{/peliculas}" method="get">
    <label>Género <input name="genero" th:value="${genero}"></label>
    <button>Buscar</button>
    <a th:href="@{/peliculas}">Ver todas</a>
  </form>

  <ul>
    <li th:each="pelicula : ${peliculas}">
      <span th:text="|${pelicula.titulo} (${pelicula.anio}) · ${pelicula.genero}|"></span>
      <form th:action="@{/peliculas/{id}/genero(id=${pelicula.id})}" method="post">
        <label>Nuevo género <input name="genero" th:value="${pelicula.genero}" required></label>
        <button>Guardar</button>
      </form>
      <form th:action="@{/peliculas/{id}/borrar(id=${pelicula.id})}" method="post">
        <button>Borrar película</button>
      </form>
    </li>
  </ul>

  <h2>Añadir película</h2>
  <form th:action="@{/peliculas}" method="post">
    <label>Título <input name="titulo" required></label>
    <label>Director <input name="director" required></label>
    <label>Género <input name="genero" required></label>
    <label>Duración <input name="duracion" type="number" min="1" required></label>
    <label>Año <input name="anio" type="number" min="1" required></label>
    <button>Añadir</button>
  </form>
</body>
</html>
```

Abre [el catálogo web](http://localhost:8080/peliculas). Filtra por **Drama**, añade una película de prueba, cambia su género y bórrala. En el siguiente apartado, las rutas web y la API compartirán las operaciones mediante un servicio.
