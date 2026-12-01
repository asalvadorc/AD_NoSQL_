# 📝 Ejercicio: Mi base de datos MongoDB en Kotlin



## 🛠️ Requisitos

### 1. Base de Datos

En este ejercicio vas a crear tu propia base de datos MongoDB, cuyo nombre debe seguir el formato: **bd_tunombreprimerapellido**.

Por ejemplo, si te llamas Maria Pérez, tu base de datos se llamará **bd_mariaperez**.

### 2. Opeaciones en Kotlin

Trabajarás con el [driver oficial síncrono de Kotlin](conexion.md) para realizar operaciones CRUD (crear, leer, actualizar y eliminar) y una consulta de agregación con `aggregate()`.

Crea también una colección principal. Puedes elegir el tema que más te guste, por ejemplo: productos, libros, peliculas, alumnos, clientes...

Implementa en tu programa las siguientes operaciones:

- Insertar varios documentos en la colección.
- Mostrar todos los documentos almacenados.
- Actualizar algún campo de un documento (por ejemplo, el precio o el stock).
- Encontrar documentos según criterios de búsqueda.
- Eliminar uno o varios documentos según un criterio.

### 3. Búsqueda avanzada con aggregate()

Crea una consulta con agregación que muestre información resumida de tus datos.

Algunas ideas:

- Agrupar productos por categoría y calcular el precio medio.
- Contar cuántos productos hay por tipo.
- Mostrar los productos con precio superior a la media.    

## 📩  Entrega

Sube un archivo .zip con:

- El proyecto completo.
- Un archivo README.md donde expliques:

    - El nombre de tu base de datos.
    - Qué colección has elegido.
    - Qué operaciones CRUD has implementado.
    - Qué hace tu consulta con aggregate() y qué resultado devuelve.   


## ✅ Rúbrica de evaluación 

| Criterio |  Puntuación |
|-----------|------------|
| **Base de datos** | 2 |
| **Operaciones CRUD** | 3 |
| **Agregación** | 2 |
| **Código y documentación** | 2 |
| **Control de errores** | 1 |
| **Puntuación total** | **10** |
