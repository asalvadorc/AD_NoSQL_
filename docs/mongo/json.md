# JSON y BSON

Abre [peliculas.json](peliculas.json). El fichero empieza con `[` porque contiene una lista de películas. Cada película está delimitada por llaves y tiene campos con nombre y valor. En JSON, los nombres de los campos y las cadenas llevan comillas dobles.

Los valores de un objeto JSON pueden ser cadenas de texto, números, booleanos (`true` o `false`), `null`, objetos o arrays.

## Tipos de estructuras JSON

### Objeto simple

Un objeto puede representar una película con campos de texto y numéricos.

```json
{
  "titulo": "Bigas x Bigas",
  "anio": 2017
}
```

### Objeto con un array

El campo `actores` contiene una lista de nombres.

```json
{
  "titulo": "La chica terrible",
  "actores": ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
}
```

### Objeto con otro objeto anidado

Si ampliáramos el catálogo, podríamos agrupar los datos del estreno dentro de un objeto `estreno`.

```json
{
  "titulo": "La chica terrible",
  "estreno": {
    "anio": 1990,
    "tituloOriginal": "The nasty girl"
  }
}
```

### Objeto con un array de objetos

En el modelo por intérprete, cada elemento de la filmografía es un objeto con el título y el año de una película.

```json
{
  "nombre": "Lena Stolze",
  "peliculas": [
    { "titulo": "La chica terrible", "anio": 1990 },
    { "titulo": "El último pase", "anio": 1992 }
  ]
}
```

### Combinación de objetos y arrays

Un mismo objeto puede combinar varias estructuras. En esta ampliación del catálogo, `estreno` agrupa los datos del estreno y `actores` mantiene la lista del reparto.

```json
{
  "titulo": "La chica terrible",
  "estreno": { "anio": 1990, "tituloOriginal": "The nasty girl" },
  "actores": ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
}
```

### Array de objetos como estructura principal

El [fichero del catálogo](peliculas.json) sigue esta estructura. Cada elemento del array se convierte en un documento al cargar la colección.

```json
[
  { "titulo": "La chica terrible", "anio": 1990 },
  { "titulo": "Bigas x Bigas", "anio": 2017 }
]
```

## BSON y JSON extendido

**JSON** es el formato de texto del fichero. **BSON** es el formato binario que utiliza MongoDB para almacenar los documentos y admite tipos adicionales, como `ObjectId` y fechas. [Tipos BSON](https://www.mongodb.com/docs/manual/reference/bson-types/).

Si exportamos un documento como **JSON extendido de MongoDB**, el campo `$oid` conserva la información de que el valor es un `ObjectId`. El identificador del ejemplo es ilustrativo. Guardar únicamente los 24 caracteres como una cadena JSON representa un valor de tipo texto. [JSON extendido de MongoDB](https://www.mongodb.com/docs/manual/reference/mongodb-extended-json/).

```json
{
  "_id": { "$oid": "507f1f77bcf86cd799439011" },
  "titulo": "La chica terrible",
  "anio": 1990
}
```
