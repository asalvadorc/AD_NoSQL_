# Vistas y formularios con Thymeleaf

En el T6 utilizamos **Thymeleaf** para mostrar en el navegador los datos que consultábamos en PostgreSQL. Recuerda que Thymeleaf es un **motor de plantillas** que combina una plantilla HTML con los datos que le proporciona el controlador para generar la página que recibe el navegador.

Hasta ahora, al abrir **/api/peliculas** veíamos las fichas del catálogo en formato JSON. Vamos a aprovechar el mismo servicio para mostrarlas en una página web. Al abrir **/peliculas**, el controlador pedirá las fichas a **PeliculaService** y las añadirá al **Model**. Thymeleaf recorrerá esa lista en la plantilla **peliculas.html** y mostrará el título, el año y el género de cada película.

En esa misma página podremos filtrar las películas por género, añadir una ficha, cambiar su género y eliminarla mediante formularios.

## Controlador de vistas

Crea `controller/PeliculaWebController.kt`. Conserva `PeliculaController.kt` para las peticiones a la API. Las operaciones de formulario redirigen al listado para que, al recargar la página, el navegador repita la lectura.

```kotlin
package org.example.springmongo.controller

import org.example.springmongo.dto.AltaPelicula
import org.example.springmongo.dto.CambioGenero
import org.example.springmongo.service.PeliculaService
import org.springframework.stereotype.Controller
import org.springframework.ui.Model
import org.springframework.web.bind.annotation.*

@Controller
@RequestMapping("/peliculas")
class PeliculaWebController(private val servicio: PeliculaService) {
    @GetMapping
    fun listar(@RequestParam(required = false) genero: String?, modelo: Model): String {
        val filtro = genero?.takeIf { it.isNotBlank() }
        val peliculas = servicio.buscar(filtro)
        modelo.addAttribute("peliculas", peliculas)
        modelo.addAttribute("genero", filtro.orEmpty())
        return "peliculas"
    }

    @PostMapping
    fun crear(
        @RequestParam titulo: String, @RequestParam director: String,
        @RequestParam genero: String, @RequestParam duracion: Int, @RequestParam anio: Int
    ): String {
        servicio.crear(AltaPelicula(titulo, director, genero, duracion, anio))
        return "redirect:/peliculas"
    }

    @PostMapping("/{id}/genero")
    fun editar(@PathVariable id: String, @RequestParam genero: String): String {
        servicio.cambiarGenero(id, CambioGenero(genero))
        return "redirect:/peliculas"
    }

    @PostMapping("/{id}/borrar")
    fun borrar(@PathVariable id: String): String {
        servicio.borrar(id)
        return "redirect:/peliculas"
    }
}
```

## Plantilla HTML y formularios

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

Abre [el catálogo web](http://localhost:8080/peliculas). Filtra por **Drama**, añade una película de prueba, cambia su género y bórrala.

## Comprobación de la actualización parcial

Cambia el género de *La chica terrible* a **Comedia** y comprueba el documento.

```javascript
db.peliculas.findOne({ titulo: "La chica terrible" }, { genero: 1, destacada: 1, actores: 1 })
```

Deben aparecer **Comedia**, `destacada: true` y los tres intérpretes. Vuelve a seleccionar **Drama** en el formulario y retira el campo de prueba en `mongosh`.

```javascript
db.peliculas.updateOne({ titulo: "La chica terrible" }, { $unset: { destacada: "" } })
```
