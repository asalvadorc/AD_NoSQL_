# Agregaciones

En el apartado anterior filtramos el catálogo por género y obtuvimos las fichas de cuatro dramas. ¿Cómo podríamos saber cuántas películas hay de **cada género** sin repetir la consulta para cada uno?

En el T7 aprendimos a resolver este tipo de preguntas con **agregaciones**. Una agregación procesa los documentos en varias etapas. Cada etapa recibe el resultado de la anterior y lo transforma. En nuestro ejemplo, agruparemos las películas por género, contaremos cuántas hay en cada grupo y ordenaremos los resultados de mayor a menor.

Primero comprobaremos el resumen en **mongosh**. Después trasladaremos las mismas etapas al repositorio con la anotación **@Aggregation** de Spring Data MongoDB y publicaremos el resultado en la API para consultarlo desde el navegador.

<h2 id="comprobar-el-resultado-en-mongosh">Comprobar el resultado en mongosh</h2>

```javascript
db.peliculas.aggregate([
  { $group: { _id: "$genero", total: { $sum: 1 } } },
  { $project: { _id: 0, genero: "$_id", total: 1 } },
  { $sort: { total: -1, genero: 1 } }
])
```

`$group` reúne las películas y suma una unidad por documento. `$project` convierte la clave de grupo `_id` en `genero`. Finalmente, `$sort` ordena por total descendente y resuelve los empates por nombre.

## DTO de salida

En el paquete **dto**, crea el fichero **TotalPorGenero.kt**. Cada objeto de esta clase representará una fila del resumen. Por ejemplo, para los dramas, **genero** será «Drama» y **total** será 4.

```kotlin
package org.example.springmongo.dto

data class TotalPorGenero(val genero: String, val total: Long)
```

## Repositorio

Abre **repository/PeliculaRepository.kt** y añade estas dos líneas junto a los demás imports.

```kotlin
import org.springframework.data.mongodb.repository.Aggregation // (1)!
import org.example.springmongo.dto.TotalPorGenero // (2)!
```

1. Permite utilizar **@Aggregation** para definir las etapas de la consulta.
2. Permite devolver el resultado como una lista de objetos **TotalPorGenero**.

Dentro de la interfaz **PeliculaRepository**, añade este método después de **buscarPorActor** y antes de la llave de cierre.

```kotlin
    @Aggregation(
        pipeline = [
            "{ '\$group': { '_id': '\$genero', 'total': { '\$sum': 1 } } }",
            "{ '\$project': { '_id': 0, 'genero': '\$_id', 'total': 1 } }",
            "{ '\$sort': { 'total': -1, 'genero': 1 } }"
        ]
    )
    fun contarPorGenero(): List<TotalPorGenero>
```

## Servicio

Abre **service/PeliculaService.kt** y añade el siguiente import junto a los que ya tienes.

```kotlin
import org.example.springmongo.dto.TotalPorGenero
```

Dentro de la clase **PeliculaService**, añade este método junto a **buscar**. El repositorio ya devuelve el resumen en el formato que necesita la API, así que el servicio puede devolverlo directamente.

```kotlin
fun contarPorGenero(): List<TotalPorGenero> = repositorio.contarPorGenero()
```

## Controlador REST

Abre **controller/PeliculaController.kt** y añade esta ruta dentro de la clase **PeliculaController**, después del método **listar**.

```kotlin
@GetMapping("/resumen")
fun resumen() = servicio.contarPorGenero()
```

Abre [el resumen](http://localhost:8080/api/peliculas/resumen). Con el catálogo inicial aparecen **7 géneros** y los totales suman **11**. Los dos primeros elementos son los siguientes.

```json
[
  { "genero": "Drama", "total": 4 },
  { "genero": "Comedia romántica", "total": 2 }
]
```

Si el DTO no recibe el género, revisa que `$project` produzca exactamente el nombre de propiedad que espera Kotlin.
