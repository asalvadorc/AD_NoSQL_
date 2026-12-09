# MongoDB y el modelo documental

MongoDB es un sistema de gestión de bases de datos NoSQL **orientado a documentos**. A diferencia de las bases de datos relacionales, que almacenan la información en tablas con filas y columnas, MongoDB guarda los datos en **colecciones** formadas por documentos en formato **BSON** (una representación binaria de JSON).

| Concepto | En el catálogo | Equivalencia aproximada en SQL |
|---|---|---|
| Base de datos | La base de datos que contiene el catálogo | Base de datos |
| Colección | `peliculas` | Tabla |
| Documento | Una película | Fila |
| Campo | `titulo`, `anio` o `actores` | Columna |

## Arrays y campos opcionales

Utilizaremos el [catálogo de películas](peliculas.json) para aprender cómo organiza MongoDB los datos. El fichero contiene un array de objetos JSON. Al cargarlo, cada objeto se guarda como un documento BSON de la colección `peliculas`.

Cada documento es una **estructura flexible**, parecida a un objeto de programación, donde los datos se organizan en pares **clave–valor**. Esta flexibilidad permite que cada **documento** tenga una estructura diferente. Por ejemplo, podemos añadir un campo a una película sin tener que modificar todos los documentos de la colección.

Estos dos objetos abreviados proceden del catálogo.

```json
[
  {
    "titulo": "La chica terrible",
    "tituloOriginal": "The nasty girl",
    "anio": 1990,
    "actores": ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
  },
  {
    "titulo": "Bigas x Bigas",
    "anio": 2017
  }
]
```

En la primera película, `actores` guarda una lista de nombres dentro del propio documento.

En el catálogo, `Bigas x Bigas` carece de `actores` y `tituloOriginal`. Un campo ausente queda fuera del documento. Un campo con `null` está presente con valor nulo. Un campo con `[]` está presente y contiene una lista vacía. Decide cuál de las tres situaciones quieres representar al modelar los datos.

## Dos formas de organizar la información

El mismo dato se puede organizar de distintas formas según cómo lo consulta la aplicación. Veamos dos maneras de guardar la relación entre una película y su reparto.

### Una película por documento

Es el modelo del catálogo. La colección `peliculas` guarda el reparto como una lista dentro de cada película. Si la pantalla principal es la ficha de una película, puedes leer su título, año y reparto en el mismo documento.

Para ilustrar la relación, añadimos en el ejemplo una película ficticia, *El último pase*, con Lena Stolze en el reparto.

```json
[
  {
    "titulo": "La chica terrible",
    "anio": 1990,
    "actores": ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
  },
  {
    "titulo": "El último pase",
    "anio": 1992,
    "actores": ["Lena Stolze"]
  }
]
```

### Un intérprete por documento

Si la pantalla principal muestra la ficha de un intérprete y su filmografía, podríamos crear una colección `interpretes`. Cada documento incluiría un array de objetos con los datos básicos de sus películas. Al reorganizar el ejemplo anterior, Lena Stolze tiene dos películas en su documento y Monika Baumgartner tiene una.

```json
[
  {
    "nombre": "Lena Stolze",
    "peliculas": [
      { "titulo": "La chica terrible", "anio": 1990 },
      { "titulo": "El último pase", "anio": 1992 }
    ]
  },
  {
    "nombre": "Monika Baumgartner",
    "peliculas": [
      { "titulo": "La chica terrible", "anio": 1990 }
    ]
  }
]
```

| Si necesitas consultar con frecuencia… | Modelo que facilita esa lectura |
|---|---|
| Una película y todos los nombres de su reparto | Un documento por película |
| Un intérprete y los títulos de su filmografía | Un documento por intérprete |

Si guardas ambas vistas, una corrección del título de la película tendría que aplicarse tanto en su ficha como en las filmografías que la contienen. Si necesitas mantener fichas independientes de películas e intérpretes, puedes relacionarlas mediante identificadores. Veremos esa opción en [Colecciones](colecciones.md).

## Identificar con _id

Cada documento de la colección `peliculas` tiene un campo `_id` único que cumple la función de clave primaria. Como el fichero del catálogo no incluye ese campo, al insertar los documentos se genera un `ObjectId` para cada película. También puedes proporcionar un identificador propio, por ejemplo un código de catálogo, siempre que sea único en la colección. [Documentos en MongoDB](https://www.mongodb.com/docs/manual/core/document/#the-id-field).

Continúa con [JSON y BSON](json.md) para ver cómo se representa ese identificador en un fichero.
