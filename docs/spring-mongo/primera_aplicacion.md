# Primera aplicación web

En el T4, con Ficheros, aprendimos a devolver desde un controlador los datos leídos de un fichero. En el T6, con Bases de Datos Relacionales, utilizamos **Spring Data JPA** para consultar las tablas de PostgreSQL y organizamos la aplicación en controladores, servicios y repositorios.

En este tema mantendremos la estructura del T6. Empezaremos con una única ruta de lectura para listar las películas. El controlador pedirá el listado al servicio, que consultará la colección **peliculas** mediante un repositorio de **Spring Data MongoDB**.

En el apartado de [carga automática](carga.md) ya creamos **PeliculaRepository** y comprobamos el recuento. Ahora utilizaremos ese mismo repositorio para consultar las fichas desde el navegador.

## DTO de salida

Crea **dto/PeliculaDto.kt** y define una clase con los cuatro campos que quieres mostrar en el navegador. Cada objeto **PeliculaDto** representará una ficha del listado. La sinopsis y el reparto se conservarán en MongoDB y quedarán fuera de la respuesta.

```kotlin
package org.example.springmongo.dto

data class PeliculaDto(val id: String, val titulo: String, val genero: String, val anio: Int)
```

## Servicio

En **service/PeliculaService.kt** escribe la clase que prepara el listado. El método **buscar()** pide todas las películas al repositorio y recorre el resultado con **map**. Para cada película, la función **aDto()** selecciona los cuatro campos de la ficha.

```kotlin
package org.example.springmongo.service

import org.example.springmongo.dto.PeliculaDto
import org.example.springmongo.model.Pelicula
import org.example.springmongo.repository.PeliculaRepository
import org.springframework.stereotype.Service

@Service
class PeliculaService(private val repositorio: PeliculaRepository) {
    fun buscar(): List<PeliculaDto> = repositorio.findAll().map { it.aDto() }

    private fun Pelicula.aDto() = PeliculaDto(requireNotNull(id), titulo, genero, anio)
}
```

## Controlador REST

Crea **controller/PeliculaController.kt** y define la ruta que atenderá las peticiones del navegador. **@RequestMapping** establece la ruta **/api/peliculas** y **@GetMapping** indica que, al recibir una petición GET en esa ruta, Spring ejecutará **listar()**. El controlador solicita las fichas al servicio y Spring las devuelve en formato JSON.

```kotlin
package org.example.springmongo.controller

import org.example.springmongo.service.PeliculaService
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/peliculas")
class PeliculaController(private val servicio: PeliculaService) {
    @GetMapping
    fun listar() = servicio.buscar()
}
```

## Comprobación en el navegador

1. En IntelliJ IDEA, abre **SpringMongoApplication.kt** y ejecuta la función **main**. Si la aplicación ya estaba en marcha, reiníciala para que cargue el nuevo controlador.
2. Espera a que termine el arranque y comprueba en la consola el puerto del servidor web. Por defecto es **8080**.
3. Abre una **pestaña nueva en el navegador**, escribe [http://localhost:8080/api/peliculas](http://localhost:8080/api/peliculas) en la barra de direcciones y pulsa **Intro**. Si la consola indica otro puerto, sustituye **8080** por ese número.

Recuerda que debes añadir **/api/peliculas** después del puerto. Si abres solo **http://localhost:8080/**, puedes recibir un error **404** porque el controlador atiende la ruta del listado.

En la pestaña aparecerá un array JSON con **11 fichas de cuatro campos cada una**. Busca la de *La chica terrible*. El identificador dependerá de la importación.

```json
{ "id": "65a000000000000000000001", "titulo": "La chica terrible", "genero": "Drama", "anio": 1990 }
```

Si recibes un array vacío (`[]`), comprueba que la URI de **application.properties** apunta a la base de datos **peliculas_spring** y que la colección **peliculas** contiene los 11 documentos.
