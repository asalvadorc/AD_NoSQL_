# Comandos de MongoDB

En 1.º de DAM ya trabajaste con las operaciones básicas de MongoDB. Aquí las repasaremos en `mongosh` con el [catálogo de películas](peliculas.json). Ejecuta los bloques en orden y en la misma sesión, con la [conexión al servidor comprobada](instalacion.md#comprobar-la-conexion).

## Comandos de base de datos

Si te conectas a MongoDB sin indicar una base de datos en la URI, `mongosh` selecciona `test` por defecto. Por eso puedes ver `test>` en la terminal. Ejecuta `db.getName()` para confirmar cuál tienes seleccionada. El nombre del indicador muestra dónde se ejecutarán los comandos, aunque esa base de datos todavía no aparezca en `show dbs`. [Manual de mongosh](https://www.mongodb.com/docs/mongodb-shell/run-commands/).

![Terminal de mongosh con el indicador test> en la última línea](../img/mongosh-test.png)

### Seleccionar una base de datos para esta práctica

Usaremos `peliculas_pruebas` para reunir las colecciones del ejercicio en un sitio propio. Así los recuentos coincidirán con los ejemplos y podrás repetir la práctica sin mezclar los documentos de dos intentos. Si ya la hiciste, elige otro nombre, como `peliculas_pruebas_2`.

| Comando | Para qué sirve |
|---|---|
| `show dbs` | Lista las bases de datos disponibles para tu usuario. |
| `use peliculas_pruebas` | Selecciona la base de datos para las prácticas. |
| `db.getName()` | Muestra el nombre de la base de datos seleccionada. |
| `db.dropDatabase()` | Elimina la base de datos seleccionada y sus colecciones. Úsalo solo cuando quieras eliminar por completo una base de datos para las prácticas. |

```javascript
show dbs
use peliculas_pruebas
db.getName()
```

`db.getName()` devuelve `peliculas_pruebas` si has usado ese nombre. `use` solo cambia la base de datos seleccionada. En esta práctica, la primera inserción crea la base de datos y su colección `peliculas`. A partir de ahí, la base de datos aparece en `show dbs`. En `db.peliculas.insertOne(...)`, `db` representa la base de datos actual, `peliculas` es la colección e `insertOne()` es la operación.

!!! warning "Antes de eliminar una base de datos"
    Comprueba con `db.getName()` que tienes seleccionada la base de datos que quieres borrar. Conserva `peliculas_pruebas` mientras sigas este recorrido.

## Insertar documentos

Inserta una versión abreviada de *La chica terrible* y recupera el documento usando el identificador que devuelve la inserción.

```javascript
const alta = db.peliculas.insertOne({
  titulo: "La chica terrible", anio: 1990, genero: "Drama", duracion: 93
})
db.peliculas.findOne({ _id: alta.insertedId })
```

La consulta devuelve la película con un `_id` de tipo `ObjectId`. Ejecuta cada bloque de inserción una vez, porque repetirlo añade documentos con identificadores nuevos.

Añade otras dos películas del catálogo y una ficha temporal para practicar el borrado.

```javascript
db.peliculas.insertMany([
  { titulo: "Hedi", anio: 2017, genero: "Drama", duracion: 88 },
  { titulo: "Bigas x Bigas", anio: 2017, genero: "Documental", duracion: 83 },
  { titulo: "Ficha de prueba", temporal: true }
])
show collections
db.peliculas.countDocuments({})
```

`show collections` muestra `peliculas` y el recuento devuelve `4`. También puedes comprobar que la base de datos aparece en `show dbs`.

## Filtrar, proyectar y ordenar

Consulta los dramas y muestra únicamente el título y el año de cada película. Ordena el resultado por año descendente.

```javascript
db.peliculas.find(
  { genero: "Drama" },
  { _id: 0, titulo: 1, anio: 1 }
).sort({ anio: -1 })
```

El resultado contiene primero *Hedi* (2017) y después *La chica terrible* (1990). El primer objeto es el **filtro**. El segundo es la **proyección**, que elige qué campos se devuelven. Con `_id: 0` se oculta el identificador.

| Operación | Ejemplo | Resultado esperado |
|---|---|---|
| Comparar con `$gte` | `db.peliculas.find({ anio: { $gte: 2017 } })` | *Hedi* y *Bigas x Bigas*. |
| Admitir varios valores con `$in` | `db.peliculas.countDocuments({ genero: { $in: ["Drama", "Documental"] } })` | `3`. |
| Ordenar y limitar | `db.peliculas.find({ genero: "Drama" }).sort({ anio: -1 }).limit(1)` | Solo *Hedi*. |

Otros operadores de comparación son `$eq`, `$ne`, `$gt`, `$lt` y `$lte`. Con `$and` y `$or` puedes combinar condiciones.

## Actualizar y eliminar documentos

Añade a *La chica terrible* un campo de seguimiento para la práctica. Filtra por su `_id` para modificar esa ficha concreta.

```javascript
db.peliculas.updateOne(
  { _id: alta.insertedId },
  { $set: { revisada: true } }
)
db.peliculas.findOne({ _id: alta.insertedId })
```

La primera ejecución devuelve `matchedCount: 1` y `modifiedCount: 1`. La consulta muestra `revisada: true` y conserva los demás campos.

Comprueba qué documento coincide con el filtro de borrado y elimina la ficha temporal.

```javascript
db.peliculas.find({ temporal: true })
db.peliculas.deleteOne({ temporal: true })
db.peliculas.countDocuments({})
```

La consulta muestra *Ficha de prueba*. El borrado devuelve `deletedCount: 1` y quedan `3` películas.

| Si necesitas… | Operación |
|---|---|
| Modificar campos de todos los documentos que cumplan un filtro | `updateMany(filtro, { $set: cambios })` |
| Sustituir un documento | `replaceOne(filtro, nuevoDocumento)`. El documento de reemplazo define los campos que quedarán, además de `_id`. |
| Borrar todos los documentos que cumplan un filtro | `deleteMany(filtro)`. Comprueba primero las coincidencias con `find(filtro)`. |

## Crear, renombrar y eliminar una colección

Crea una colección vacía, comprueba que existe, cambia su nombre y bórrala.

```javascript
db.createCollection("peliculas_temporal")
show collections
db.peliculas_temporal.renameCollection("archivo_temporal")
show collections
db.archivo_temporal.drop()
show collections
```

En el primer listado aparecen `peliculas` y `peliculas_temporal`. En el segundo, `archivo_temporal` sustituye a `peliculas_temporal`. En el último queda solo `peliculas`. Recuerda que `drop()` elimina la colección y todos sus documentos.

## Agrupar películas por género

¿Cuántas películas hay de cada género? Un *pipeline* de agregación es una lista de etapas. Cada una recibe la salida de la anterior. Empieza por agrupar las tres películas que quedan.

```javascript
db.peliculas.aggregate([
  { $group: { _id: "$genero", total: { $sum: 1 } } }
])
```

`$genero` toma el valor del campo `genero` de cada película. En la salida, `_id` indica el género del grupo. Obtendrás un grupo `Drama` con total `2` y otro `Documental` con total `1`. El orden todavía puede variar.

Añade `$sort` para mostrar primero el género con más películas. Si dos grupos tienen el mismo total, ordénalos por género.

```javascript
db.peliculas.aggregate([
  { $group: { _id: "$genero", total: { $sum: 1 } } },
  { $sort: { total: -1, _id: 1 } }
])
```

| _id | total |
|---|---:|
| Drama | 2 |
| Documental | 1 |

También puedes incorporar `$match` antes de agrupar para filtrar las películas o `$project` al final para cambiar los campos de salida. Más adelante, en [Colecciones](colecciones.md), combinarás datos con `$lookup` y trabajarás con arrays mediante `$unwind`. En [T8](../spring-mongo/consultas.md) volverás a contar películas por género desde Spring.

## Referencia rápida

| Necesidad | Comandos |
|---|---|
| Insertar, consultar y contar | `insertOne()`, `insertMany()`, `find()`, `findOne()`, `countDocuments()` |
| Actualizar o borrar documentos | `updateOne()`, `updateMany()`, `replaceOne()`, `deleteOne()`, `deleteMany()` |

### Ampliación: índices y estadísticas

| Necesidad | Ejemplo |
|---|---|
| Crear un índice por género | `db.peliculas.createIndex({ genero: 1 })` |
| Consultar o retirar el índice del ejemplo | `db.peliculas.getIndexes()`, `db.peliculas.dropIndex("genero_1")` |
| Consultar estadísticas o versión | `db.stats()`, `db.peliculas.stats()`, `db.version()` |
