# 📝 Ejercicio: Mi base de datos MongoDB en Kotlin



## 🛠️ Requisitos

### 1. Base de Datos

En este ejercicio vas a crear tu propia base de datos MongoDB, cuyo nombre debe seguir el formato: **bd_tunombreprimerapellido**.

Por ejemplo, si te llamas Maria Pérez, tu base de datos se llamará **bd_mariaperez**.

### 2. Operaciones en Kotlin

Pon todo el código Kotlin del ejercicio en un único fichero llamado `Ejercicio1.kt`. Incluye en ese fichero la función principal `main()` y todas las funciones auxiliares que necesites.

Trabajarás con el [driver oficial síncrono de Kotlin](conexion.md) para realizar operaciones CRUD (crear, leer, actualizar y eliminar) y una consulta de agregación con `aggregate()`.

Trabaja con una sola colección. Puedes elegir el tema que más te guste, como productos, libros, películas, alumnos o clientes. Puedes definir los documentos en el programa o cargarlos desde un archivo JSON.

Implementa en tu programa las siguientes operaciones:

- Insertar varios documentos en la colección.
- Mostrar todos los documentos almacenados.
- Actualizar algún campo de un documento (por ejemplo, el precio o el stock).
- Encontrar documentos según criterios de búsqueda.
- Eliminar uno o varios documentos según un criterio.

### 3. Agregación con `aggregate()`

Crea un recuento por categoría siguiendo el [ejemplo de películas por género](conexion.md#agrupar-peliculas-por-genero). Utiliza `$group` para agrupar por un campo, `$sum: 1` para contar los documentos de cada grupo y `$sort` para ordenar los totales de mayor a menor. Puedes contar productos por tipo, libros por género o clientes por ciudad.

### 4. Control de errores

Muestra un mensaje claro si el programa no puede conectarse a MongoDB y utiliza `use` para cerrar el cliente, como en la [comprobación de conexión](conexion.md#preparar-el-proyecto-y-comprobar-la-conexion).

## 📩  Entrega

Sube un archivo ZIP que permita ejecutar y comprobar el ejercicio desde una base de datos vacía.

- El proyecto completo con los datos de prueba. Si los defines en el código, el programa debe poder insertarlos. Si los cargas desde JSON, incluye el archivo en la ruta que espera el programa.
- Un archivo README.md donde expliques:

    - El nombre de tu base de datos.
    - Cómo ejecutar el programa y cargar los datos de prueba por primera vez.
    - Qué colección has elegido.
    - Qué operaciones CRUD has implementado.
    - Un ejemplo del resultado de la búsqueda con filtro y del recuento por categoría.
    - El resultado de actualizar y borrar un documento, indicando cuántos documentos se modificaron o eliminaron.


## ✅ Rúbrica de evaluación 

| Criterio |  Puntuación |
|-----------|------------|
| **Base de datos** | 2 |
| **Operaciones CRUD** | 3 |
| **Agregación** | 2 |
| **Código y documentación** | 2 |
| **Control de errores** | 1 |
| **Puntuación total** | **10** |
