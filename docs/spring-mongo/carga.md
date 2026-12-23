# Carga automática de datos

En el T7 leíamos un fichero JSON desde la función **main**. En Spring Boot podemos indicar qué código queremos ejecutar al arrancar la aplicación mediante **CommandLineRunner**. Vamos a aprovecharlo para cargar el catálogo la primera vez que abramos el proyecto.

## Repositorio

En **model/Pelicula.kt** ya definimos cómo se representa una película de la colección **peliculas**. Ahora crea **repository/PeliculaRepository.kt** y declara la interfaz que permitirá consultar esa colección. Al heredar de **MongoRepository**, disponemos de `findAll()` para recuperar todas las películas.

```kotlin
package org.example.springmongo.repository

import org.example.springmongo.model.Pelicula
import org.springframework.data.mongodb.repository.MongoRepository

interface PeliculaRepository : MongoRepository<Pelicula, String>
```

Spring implementa esta interfaz. El primer tipo indica qué documentos gestiona el repositorio y el segundo, el tipo de la propiedad `id`.

## Inicialización con CommandLineRunner

Dentro de **org.example.springmongo**, crea el paquete **config** y añade el fichero **CargaInicial.kt**. Spring proporcionará el repositorio para acceder a MongoDB y un **ObjectMapper** de Jackson para convertir el JSON en objetos Kotlin.

```kotlin
package org.example.springmongo.config

import org.example.springmongo.repository.PeliculaRepository
import org.example.springmongo.model.Pelicula
import org.springframework.boot.CommandLineRunner
import org.springframework.core.io.ClassPathResource
import org.springframework.stereotype.Component
import tools.jackson.databind.ObjectMapper

@Component // (1)!
class CargaInicial(
    private val repositorio: PeliculaRepository,
    private val mapper: ObjectMapper
) : CommandLineRunner {
    override fun run(vararg args: String) { // (2)!
        if (repositorio.count() == 0L) { // (3)!
            val archivo = ClassPathResource("peliculas.json") // (4)!
            val peliculas = archivo.inputStream.use {
                mapper.readValue(it, Array<Pelicula>::class.java) // (5)!
            }
            repositorio.insert(peliculas.toList()) // (6)!
        }
        println("Películas en MongoDB: ${repositorio.count()}")
    }
}
```

1. **@Component** permite que Spring detecte la clase al iniciar la aplicación.
2. Spring Boot llama a **run** en cada arranque. Conserva la función **main** que generó IntelliJ.
3. **count()** devuelve un número de tipo **Long**. El valor **0L** indica que la colección está vacía.
4. **ClassPathResource** busca el archivo entre los recursos de la aplicación. Escribe solo el nombre del archivo.
5. Jackson convierte el array JSON en un array de objetos **Pelicula**. El bloque **use** cierra el flujo al terminar la lectura.
6. **insert** guarda la lista de películas en MongoDB. El repositorio conoce la colección gracias a **@Document**.

## Comprobación en IntelliJ

Con MongoDB en marcha, ejecuta **main** en **SpringMongoApplication.kt**. Al terminar el arranque, busca este mensaje en la consola.

```text
Películas en MongoDB: 11
```

Detén la aplicación y vuelve a pulsar **Run**. El recuento debe seguir en **11**. Mientras quede algún documento, el programa conserva los datos existentes. Si eliminas todas las películas, el siguiente arranque volverá a cargar el fichero.

## Comprobación opcional en mongosh

Si quieres ver los documentos que ha insertado Spring, abre **mongosh** y selecciona la base de datos.

```javascript
use peliculas_spring
```

```javascript
db.peliculas.countDocuments({})
```

El catálogo contiene **11 películas**.

![Recuento de 11 películas en mongosh](recuento-peliculas.png)

Consulta la primera ficha del catálogo.

```javascript
db.peliculas.findOne({ titulo: "La chica terrible" }, { titulo: 1, anio: 1, actores: 1 })
```

![Resultado de findOne con el identificador, el año y los tres intérpretes](findone-la-chica-terrible.png)
