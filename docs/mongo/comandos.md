# Comandos en mongosh

En 1.º de DAM ya trabajaste con las operaciones básicas de MongoDB. Aquí las repasaremos en `mongosh` con el [catálogo de películas](peliculas.json). Ejecuta los bloques en orden y en la misma sesión, con la [conexión al servidor comprobada](instalacion.md#comprobar-la-conexion).

## Comandos de base de datos

| Comando | Para qué sirve |
|---|---|
| `show dbs` | Lista las bases de datos disponibles para tu usuario. |
| `use <nombre_base_de_datos>` | Selecciona la base de datos para las prácticas. |
| `db.getName()` | Muestra el nombre de la base de datos seleccionada. |
| `db.dropDatabase()` | Elimina la base de datos seleccionada y sus colecciones. Úsalo solo cuando quieras eliminar por completo una base de datos para las prácticas. |



Si te conectas a MongoDB sin indicar una base de datos en la URI, `mongosh` selecciona `test` por defecto. Por eso puedes ver `test>` en la terminal. 

![Terminal de mongosh con el indicador test> en la última línea](../img/mongosh-test.png)


En MongoDB, una **base de datos** agrupa **colecciones**, y cada colección contiene **documentos**. En esta práctica, **bd_peliculas** es la base de datos, **peliculas** es la colección y cada película se guarda como un documento. Para empezar, selecciona el nombre con **use bd_peliculas**. Al insertar la primera película, MongoDB crea la base de datos y la colección si todavía no existen. También puedes crear primero una colección vacía con **db.createCollection()**.



Lista las bases de datos disponibles.

```javascript
show dbs
```

Selecciona la base de datos de la práctica.

```javascript
use bd_peliculas
```

Confirma qué base de datos está seleccionada.

```javascript
db.getName()
```

<!--[Salida de los comandos de selección de la base de datos en mongosh](image-2.png)-->

!!! note "Cuándo aparece la base de datos"
    `db.getName()` devuelve `bd_peliculas` si has utilizado ese nombre. Después de la primera inserción, podrás verla en `show dbs`.

!!! warning "Antes de eliminar una base de datos"
    Comprueba con `db.getName()` que tienes seleccionada la base de datos que quieres borrar. Conserva `bd_peliculas` mientras sigas este recorrido.


## Insertar documentos

**Sintaxis**

- `db.<coleccion>.insertOne(documento)`
- `db.<coleccion>.insertMany([documento1, documento2, ...])`

Inserta un documento de prueba.

```javascript
const alta = db.peliculas.insertOne({
  titulo: "La chica terrible", anio: 1990, genero: "Drama", duracion: 93
})
```

```javascript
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
```

La inserción devuelve `acknowledged: true` y tres identificadores en `insertedIds`.

```javascript
show collections
```

Resultado esperado: `peliculas`.

```javascript
db.peliculas.countDocuments({})
```

Resultado esperado: `4`, contando la película que insertaste al principio.

## Filtrar, proyectar y ordenar

**Sintaxis**

- `db.<coleccion>.find(filtro, proyeccion).sort(orden)`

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
| Comparar con `$gte` | `#!javascript db.peliculas.find({ anio: { $gte: 2017 } })` | *Hedi* y *Bigas x Bigas*. |
| Admitir varios valores con `$in` | `#!javascript db.peliculas.countDocuments({ genero: { $in: ["Drama", "Documental"] } })` | `3`. |
| Ordenar y limitar | `#!javascript db.peliculas.find({ genero: "Drama" }).sort({ anio: -1 }).limit(1)` | Solo *Hedi*. |

Otros operadores de comparación son `$eq`, `$ne`, `$gt`, `$lt` y `$lte`. Con `$and` y `$or` puedes combinar condiciones.

## Actualizar y eliminar documentos

**Sintaxis**

- `db.<coleccion>.updateOne(filtro, { $set: cambios })`
- `db.<coleccion>.deleteOne(filtro)`

Añade a *La chica terrible* un campo de seguimiento para la práctica. Filtra por su `_id` para modificar esa ficha concreta.

```javascript
db.peliculas.updateOne(
  { _id: alta.insertedId },
  { $set: { revisada: true } }
)
```

```javascript
db.peliculas.findOne({ _id: alta.insertedId })
```

La primera ejecución devuelve `matchedCount: 1` y `modifiedCount: 1`. La consulta muestra `revisada: true` y conserva los demás campos.

Comprueba qué documento coincide con el filtro de borrado y elimina la ficha temporal.

```javascript
db.peliculas.find({ temporal: true })
```

```javascript
db.peliculas.deleteOne({ temporal: true })
```

```javascript
db.peliculas.countDocuments({})
```

La consulta muestra *Ficha de prueba*. El borrado devuelve `deletedCount: 1` y quedan `3` películas.

<div class="tabla-operaciones-documentos" markdown>

| Si necesitas… | Operación |
|---|---|
| Modificar campos de todos los documentos que cumplan un filtro | `updateMany(filtro, { $set: cambios })` |
| Sustituir un documento | `replaceOne(filtro, nuevoDocumento)`. El documento de reemplazo define los campos que quedarán, además de `_id`. |
| Borrar todos los documentos que cumplan un filtro | `deleteMany(filtro)`. Comprueba primero las coincidencias con `find(filtro)`. |

</div>

## Crear, renombrar y eliminar una colección

**Sintaxis**

- `db.createCollection("nombre_coleccion")`
- `db.<coleccion>.renameCollection("nuevo_nombre")`
- `db.<coleccion>.drop()`

Crea una colección vacía, comprueba que existe, cambia su nombre y bórrala.

```javascript
db.createCollection("peliculas_temporal")
```

```javascript
show collections
```

```javascript
db.peliculas_temporal.renameCollection("archivo_temporal")
```

```javascript
show collections
```

```javascript
db.archivo_temporal.drop()
```

```javascript
show collections
```

En el primer listado aparecen `peliculas` y `peliculas_temporal`. En el segundo, `archivo_temporal` sustituye a `peliculas_temporal`. En el último queda solo `peliculas`. Recuerda que `drop()` elimina la colección y todos sus documentos.

## Agregación

**Sintaxis**

- `db.<coleccion>.aggregate([etapa1, etapa2, ...])`

Un *pipeline* de agregación es una lista de etapas. MongoDB las ejecuta en el orden indicado y cada etapa recibe los documentos que devuelve la anterior. Los ejemplos de este apartado consultan los datos de `peliculas` sin modificar los documentos guardados.

| Etapa | Qué hace |
|---|---|
| `$match` | Conserva los documentos que cumplen un filtro. |
| `$group` | Agrupa documentos por un valor y calcula un resumen para cada grupo. |
| `$project` | Selecciona, renombra o calcula los campos de salida. |
| `$sort` | Ordena los documentos que recibe. |

### Agrupación y ordenación

¿Cuántas películas hay de cada género? Empieza por agrupar las tres películas que quedan después de eliminar la ficha temporal.

```javascript
db.peliculas.aggregate([
  { $group: { _id: "$genero", total: { $sum: 1 } } }
])
```

`"$genero"` toma el valor del campo `genero` de cada película. En la salida, `_id` identifica el grupo y `$sum: 1` suma una unidad por cada película. Obtendrás un grupo `Drama` con total `2` y otro `Documental` con total `1`. El orden todavía puede variar.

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

### Filtrado y proyección

Ahora calcula cuántas películas de **al menos 85 minutos** hay por género y cuál es su duración media. Da al campo de agrupación un nombre que resulte más claro en el resultado.

```javascript
db.peliculas.aggregate([
  { $match: { duracion: { $gte: 85 } } },
  {
    $group: {
      _id: "$genero",
      total: { $sum: 1 },
      duracionMedia: { $avg: "$duracion" }
    }
  },
  { $project: { _id: 0, genero: "$_id", total: 1, duracionMedia: 1 } },
  { $sort: { total: -1, genero: 1 } }
])
```

1. **Filtrar.** Pasan *La chica terrible* (93 minutos) y *Hedi* (88). *Bigas x Bigas* (83) queda fuera.
2. **Agrupar.** Las dos películas forman un grupo de género `Drama`. `$sum` cuenta las películas y `$avg` calcula la media de sus duraciones.
3. **Proyectar.** `genero: "$_id"` expone el nombre del grupo como `genero` y `_id: 0` oculta el campo original.
4. **Ordenar.** Si hubiera más grupos, saldrían primero los de mayor total. Los empates se resolverían por género.

| Género | Total | Duración media (minutos) |
|---|---:|---:|
| Drama | 2 | 90,5 |

La posición de `$match` cambia lo que se filtra. **Antes de `$group`**, filtra películas y puede utilizar campos como `duracion`. **Después de `$group`**, filtra los grupos y puede utilizar campos calculados como `total`. Por ejemplo, añadir `{ $match: { total: { $gte: 2 } } }` después del primer recuento conserva solo los géneros con al menos dos películas.

Más adelante, en [Colecciones](colecciones.md), combinarás datos con `$lookup` y trabajarás con arrays mediante `$unwind`. En [T8](../spring-mongo/consultas.md) volverás a contar películas por género desde Spring.

## Índices y estadísticas

### Crear y consultar un índice

Un índice puede ayudar a MongoDB a localizar documentos sin recorrer toda la colección. Si la aplicación busca películas por género con frecuencia, puedes crear un índice ascendente sobre `genero`.

**Sintaxis** `db.<coleccion>.createIndex({ campo: 1 })`

```javascript
db.peliculas.createIndex({ genero: 1 })
```

MongoDB devuelve el nombre del índice, `genero_1`. Comprueba qué índices tiene la colección.

```javascript
db.peliculas.getIndexes()
```

En esta práctica deben aparecer `_id_`, que MongoDB crea para el identificador de cada documento, y `genero_1`.

Para ver cómo se ejecuta una búsqueda de dramas, consulta su plan:

```javascript
db.peliculas.find({ genero: "Drama" }).explain("executionStats")
```

En `executionStats`, compara `nReturned` (documentos devueltos) con `totalDocsExamined` (documentos que se han leído). Con solo tres películas, el objetivo es aprender a leer el plan. El motor puede elegir recorrer la colección aunque exista el índice. [Documentación de `explain()`](https://www.mongodb.com/docs/manual/reference/method/cursor.explain/).

### Consultar estadísticas

`db.stats()` resume la **base de datos activa**. Fíjate en `db` para comprobar su nombre, en `collections` para ver cuántas colecciones contiene y en `objects` para conocer el número total de documentos.

```javascript
db.stats()
```

Para consultar solo la colección `peliculas`, ejecuta:

```javascript
db.peliculas.stats()
```

Si has seguido la práctica y acabas de crear el índice, verás `count: 3` y `nindexes: 2`. `size` indica el tamaño de los datos de la colección y `storageSize` indica el espacio de almacenamiento asignado a sus documentos. Los valores de tamaño se expresan en bytes por defecto y pueden variar entre instalaciones. [Estadísticas de la base de datos](https://www.mongodb.com/docs/manual/reference/method/db.stats/) · [Estadísticas de una colección](https://www.mongodb.com/docs/manual/reference/method/db.collection.stats/).

Si quieres retirar el índice que acabas de crear, utiliza su nombre.

```javascript
db.peliculas.dropIndex("genero_1")
```

## Referencia rápida

| Necesidad | Comandos |
|---|---|
| Insertar, consultar y contar | `insertOne()`, `insertMany()`, `find()`, `findOne()`, `countDocuments()` |
| Actualizar o borrar documentos | `updateOne()`, `updateMany()`, `replaceOne()`, `deleteOne()`, `deleteMany()` |
| Crear un índice | `#!javascript db.peliculas.createIndex({ genero: 1 })` |
| Listar o eliminar índices | `#!javascript db.peliculas.getIndexes()`, `#!javascript db.peliculas.dropIndex("genero_1")` |
| Consultar estadísticas de la base de datos o de una colección | `#!javascript db.stats()`, `#!javascript db.peliculas.stats()` |
| Consultar la versión del servidor | `#!javascript db.version()` |
