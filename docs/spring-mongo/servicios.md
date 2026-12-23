# Inserción y eliminación de documentos

Hasta ahora hemos utilizado **PeliculaService** para consultar las películas y obtener el resumen por género. En este apartado añadiremos dos operaciones al servicio para **dar de alta una película** y **eliminarla del catálogo**.

## DTO de entrada

Crea `dto/PeticionesPelicula.kt` con las dos clases de entrada. Utilizaremos **AltaPelicula** en este apartado y **CambioGenero** en el siguiente, al actualizar un campo con **@Update**.

```kotlin
package org.example.springmongo.dto

data class AltaPelicula(
    val titulo: String,
    val director: String,
    val genero: String,
    val duracion: Int,
    val anio: Int
)

data class CambioGenero(val genero: String)
```

El alta exige cinco datos y deja que MongoDB genere el identificador. Para cambiar el género solo se admite el nuevo valor. El identificador viajará en la ruta. Así evitamos pedir al cliente que vuelva a enviar el reparto o la sinopsis.

## Validación de datos

¿Por qué comprobamos los datos en el servicio? Imagina que alguien intenta dar de alta una película con una duración de cero minutos. Tanto si envía los datos en formato JSON a través de la API como si rellena un formulario web, la aplicación debe rechazar el alta. Como ambos controladores llaman al mismo método del servicio, basta con escribir la validación una sola vez.

El título, el director y el género deben contener texto. La duración y el año deben ser positivos. Si falla alguna comprobación, el servicio devuelve un error HTTP **400** antes de insertar el documento.

Abre **service/PeliculaService.kt** y añade estas líneas junto a los demás imports.

```kotlin
import org.example.springmongo.dto.AltaPelicula
import org.springframework.http.HttpStatus
import org.springframework.web.server.ResponseStatusException
```

## Inserción con `insert()`

Añade **crear** dentro de **PeliculaService**, después de **contarPorGenero** y antes de **aDto**. El método valida los datos, construye una **Pelicula** y devuelve la ficha con el identificador generado.

```kotlin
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

```

## Diferencias entre `insert()` y `save()`

Ambos métodos están disponibles en **MongoRepository**. La diferencia se aprecia cuando el identificador ya existe en la colección.

| Situación | `insert()` | `save()` |
|---|---|---|
| Película nueva con `id = null` | Inserta y genera un identificador. | Inserta y genera un identificador. |
| Película con un `id` que ya existe | La inserción falla por clave duplicada. | Reemplaza el documento con los datos del objeto. |

Para el alta elegimos **insert()** porque queremos crear una ficha nueva. Si solo queremos modificar el género, un reemplazo completo podría eliminar campos que la clase **Pelicula** no recoge. En el [siguiente apartado](template.md) actualizaremos únicamente ese campo.

## Eliminación con `deleteById()`

Añade **borrar** debajo de **crear**, en el mismo servicio. El repositorio localiza el documento por su **_id** y lo elimina. Dos películas pueden compartir título, pero cada una tiene su propio identificador.

```kotlin
    fun borrar(id: String) {
        repositorio.deleteById(id)
    }
```

Al repetir el borrado con el mismo identificador, la colección queda igual.

Más adelante comprobaremos el alta y el borrado desde los [formularios web](vistas.md) y la [API REST](api.md). En ambos casos crearemos una película de prueba y la eliminaremos por su identificador.
