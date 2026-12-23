# Operaciones CRUD desde la API

En el apartado anterior cambiamos el género de una película desde un formulario. Al pulsar **Guardar**, el navegador envía los datos a **PeliculaWebController**, que llama a **cambiarGenero** y nos redirige al listado para ver el cambio.

¿Cómo podría hacer lo mismo una aplicación móvil o un cliente como **Postman**? A través de la **API REST**. Por ejemplo, para cambiar el género de una película a *Documental*, el cliente envía una petición **PATCH** a `/api/peliculas/{id}`. En la ruta indica el identificador de la película y en el cuerpo de la petición envía el nuevo género en formato JSON.

```json
{ "genero": "Documental" }
```

**PeliculaController** recibe la petición y llama al mismo método **cambiarGenero** de **PeliculaService**. Esta vez, el cliente recibe la ficha actualizada en formato JSON. Spring genera esa respuesta a partir del **PeliculaDto** que devuelve el servicio.

También reutilizaremos **crear** y **borrar**. Al crear una película, la API devolverá la ficha con su nuevo identificador. Al eliminarla, responderá con el código **204** y dejará el cuerpo de la respuesta vacío, porque la ficha ya se ha eliminado.

## Ampliar el controlador REST

En `PeliculaController.kt` importa `org.example.springmongo.dto.AltaPelicula` y `org.example.springmongo.dto.CambioGenero`. Añade `import org.springframework.http.HttpStatus` y reúne los imports de las anotaciones web en `import org.springframework.web.bind.annotation.*`. Conserva todos los métodos GET de `PeliculaController`. Inserta estas rutas después del último método GET, antes de la llave final de la clase.

```kotlin
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    fun crear(@RequestBody alta: AltaPelicula) = servicio.crear(alta)

    @PatchMapping("/{id}")
    fun cambiarGenero(@PathVariable id: String, @RequestBody cambio: CambioGenero) =
        servicio.cambiarGenero(id, cambio)

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    fun borrar(@PathVariable id: String) = servicio.borrar(id)
```

## Comprobaciones con Postman

Arranca MongoDB y después la aplicación. En Postman, añade cada ruta a **http://localhost:8080**. Ejecuta las pruebas en orden y sustituye **{id}** por el identificador que recibas al crear la película.

<div class="tabla-postman" markdown="1">

| Petición | Código | Resultado esperado |
|---|:---:|---|
| **GET** `/api/peliculas?genero=Drama` | **200** | Dramas ordenados del más reciente al más antiguo. |
| **GET** `/api/peliculas/resumen` | **200** | Número de películas por género. |
| **POST** `/api/peliculas` | **201** | Recibes la ficha de alta. Guarda su **id**. |
| **PATCH** `/api/peliculas/{id}` | **200** | El género cambia a **Documental**. Comprueba en **mongosh** que se conservan los demás campos. |
| **DELETE** `/api/peliculas/{id}` | **204** | Se elimina la ficha. La respuesta queda vacía. Si repites el borrado, recibes el mismo código. |
| **PATCH** `/api/peliculas/{id}` | **404** | La película con el identificador que acabas de borrar ya no existe. |
| **POST** `/api/peliculas` | **400** | El alta con duración cero se rechaza y el número de películas se mantiene. |

</div>

En las peticiones **POST** y **PATCH**, selecciona **Body → raw → JSON** y copia el bloque correspondiente.

**POST · Alta de una película**

```json
{
  "titulo": "Película de prueba",
  "director": "A. Vidal",
  "genero": "Drama",
  "duracion": 95,
  "anio": 2025
}
```

Para la última prueba, cambia el valor de **duracion** de **95** a **0** y vuelve a enviar el alta.

**PATCH · Cambio de género**

```json
{ "genero": "Documental" }
```

Utiliza este mismo cuerpo antes y después del borrado para comprobar las respuestas **200** y **404**.

## Interpretar la respuesta

Al crear la película recibirás una ficha como esta. Copia el identificador real para el PATCH y el DELETE.

```json
{ "id": "65a000000000000000000002", "titulo": "Película de prueba", "genero": "Drama", "anio": 2025 }
```

Después del PATCH, el identificador seguirá siendo el mismo y el género será **Documental**. Comprueba el cambio también en el listado web antes de borrar la película.
