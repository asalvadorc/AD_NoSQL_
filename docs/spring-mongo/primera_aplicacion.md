# Primera aplicación web

En Ficheros, la primera aplicación devolvía datos leídos de un fichero. Aquí el controlador pedirá esos datos a un repositorio de Spring Data MongoDB. Empezaremos con una sola ruta de lectura.

## Crear el repositorio

Crea `PeliculaRepository.kt` en el mismo paquete que `Pelicula`.

```kotlin
import org.springframework.data.mongodb.repository.MongoRepository

interface PeliculaRepository : MongoRepository<Pelicula, String>
```

Spring implementa esta interfaz. El primer tipo indica qué documentos gestiona el repositorio y el segundo, el tipo de la propiedad `id`.

## Publicar el listado

Crea `PeliculaController.kt` en el mismo paquete.

```kotlin
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/peliculas")
class PeliculaController(private val repositorio: PeliculaRepository) {
    @GetMapping
    fun listar() = repositorio.findAll()
}
```

Arranca la aplicación y abre [el listado de películas](http://localhost:8080/api/peliculas). Deberías obtener **11 documentos**. Si recibes un array vacío, comprueba que la URI y la importación apuntan a la misma base de datos. En el siguiente apartado ampliarás este controlador con un filtro y un resumen.
