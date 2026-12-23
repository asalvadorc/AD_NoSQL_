# Proyecto obligatorio con Spring Data MongoDB

Para el **ejercicio obligatorio 3**, crea un **proyecto nuevo e independiente** con Kotlin, Spring Boot y Spring Data MongoDB siguiendo los pasos de [Preparación del proyecto](entorno.md). Mantén los ejercicios 1 y 2 juntos en su proyecto de consola.

Conserva la temática del [ejercicio obligatorio 2 del T7](../mongo/Ejercicio2.md) y copia sus dos archivos JSON en **src/main/resources** del nuevo proyecto. Utiliza el archivo de la colección principal que ya contiene las referencias y el de la colección relacionada. Toma como guía las consultas que resolviste en el T7 y vuelve a implementarlas con los repositorios de Spring Data MongoDB.

La aplicación tendrá **dos formas de acceso obligatorias**. Desde la **interfaz web con Thymeleaf** podrás consultar y gestionar los documentos mediante formularios. Desde la **API REST** podrás realizar esas mismas operaciones y consultar las dos agregaciones del T7. Ambos controladores compartirán el servicio y sus validaciones.

Los ejemplos corresponden a productos y categorías. Adapta las rutas, los campos y las reglas de validación a tu dominio.

## Hito 1. Configuración y consultas

1. Configura una base de datos local con nombre propio, por ejemplo **bd_mariaperez_spring**. Con MongoDB en marcha debe bastar con ejecutar **main** en IntelliJ y abrir [http://localhost:8080/](http://localhost:8080/). Puedes redirigir esa ruta al listado.
2. Organiza el código en los paquetes **model**, **repository**, **service**, **dto** y **controller**. Mapea los documentos y justifica qué información guardas dentro de cada documento y cuál relacionas mediante identificadores.
3. Utiliza **MongoRepository** para listar los documentos de la colección principal y recuperar uno por identificador con **findById()**. Devuelve DTO desde la API.
4. Implementa dos filtros distintos, uno mediante una consulta derivada y otro con **@Query**. Prueba cada filtro con y sin coincidencias. Una búsqueda sin resultados debe devolver **200** y un array vacío.
5. Crea una plantilla en **src/main/resources/templates** que muestre el listado y permita aplicar y quitar al menos uno de los filtros desde el navegador.

### Carga automática de las dos colecciones

Adapta el [ejemplo con CommandLineRunner](carga.md) en **config/CargaInicial.kt**. Comprueba por separado si cada colección está vacía. Carga primero la colección relacionada y después la principal. Conserva los identificadores originales y comprueba las referencias antes de insertar. El proyecto debe arrancar sin importar datos manualmente.

Jackson lee el archivo y Spring Data guarda los documentos. Si el JSON contiene **_id** y tu propiedad se llama **id**, declara `@Id @param:JsonProperty("_id") val id: String? = null`. Para una referencia de texto puedes declarar `@Field("categoria_id") @param:JsonProperty("categoria_id") val categoriaId: String`. Importa `com.fasterxml.jackson.annotation.JsonProperty`.

Reinicia la aplicación y comprueba que los documentos siguen sin duplicarse y se conservan las modificaciones.

## Hito 2. Operaciones CRUD

### Servicio y validaciones

Define DTO de entrada para el alta y la modificación. Valida los campos obligatorios y una regla propia de tu dominio, como exigir un precio positivo. Antes de insertar, comprueba que existe el documento relacionado. Por ejemplo, puedes consultar la categoría con **existsById()** en su repositorio.

Implementa el alta con **insert()**, la actualización parcial de un campo con **@Update** y el borrado con **deleteById()**. Comprueba que al modificar el precio se conservan la referencia a la categoría y los demás campos.

### Formularios con Thymeleaf

Completa el listado del primer hito con formularios para **crear, editar y eliminar** documentos. Tras cada operación correcta, vuelve al listado actualizado. Si los datos son inválidos, muestra un mensaje que indique qué debe corregir el usuario.

Para comprobar que ambas interfaces trabajan con los mismos datos, crea una ficha desde la web, consúltala por su identificador desde la API y modifica un campo mediante **PATCH**. Recarga el listado en el navegador, comprueba el cambio y elimina la ficha desde el formulario.

## Hito 3. Agregaciones y relaciones

Expón dos rutas de lectura mediante **@Aggregation** y devuelve un DTO adecuado para cada resultado.

- **Una colección.** Recupera la consulta del ejercicio 1 con `$group` y `$sort`. Por ejemplo, `GET /api/productos/resumen` podría devolver `[{"categoria_id":"cat01","total":3}]`.
- **Dos colecciones.** Recupera el `$lookup` del ejercicio 2. Por ejemplo, `GET /api/productos/con-categoria` podría devolver `[{"nombre":"Teclado","categoria":"Informática"}]`. Comprueba los tipos BSON de las claves y explica qué sucede si falta la ficha relacionada.

Ejecuta ambas consultas en `mongosh` y en la API con los mismos datos. Compara los grupos, los totales y las coincidencias. Incluye la pregunta que resuelve cada consulta y una muestra de ambas salidas.

## Comprobaciones de la API REST

Estas son las operaciones mínimas que debes poder probar en Postman o mediante un fichero HTTP. En el ejemplo, **categoria_id** conserva el nombre del campo del JSON del T7.

| Petición de ejemplo | Resultado esperado |
|---|---|
| `GET /api/productos` | **200** y el listado completo. |
| `GET /api/productos/{id}` | **200** con la ficha o **404** si no existe. |
| `GET /api/productos?nombre=Teclado` | **200** y las coincidencias de la consulta derivada. |
| `GET /api/productos/precio?max=50` | **200** y los productos de precio igual o inferior a 50 mediante `@Query`. |
| `POST /api/productos` | **201** con el identificador generado. Guarda el valor para las siguientes pruebas. |
| `PATCH /api/productos/{id}` | **200** con la ficha actualizada. |
| `DELETE /api/productos/{id}` | **204** sin cuerpo. |
| `GET /api/productos/resumen` | **200** con los resultados agrupados y ordenados. |
| `GET /api/productos/con-categoria` | **200** con el resultado de `$lookup`. |

**Ejemplo de alta con POST**

```json
{ "nombre": "Teclado", "precio": 30, "categoria_id": "cat01" }
```

**Ejemplo de actualización con PATCH**

```json
{ "precio": 35 }
```

Prueba también un alta con una categoría inexistente y una modificación con un precio negativo. Ambas deben devolver **400** y conservar los datos anteriores. Después del borrado, repite el **PATCH** con un precio válido y comprueba que devuelve **404**.

## Entrega

Entrega un **ZIP** que incluya los siguientes elementos.

- Proyecto completo con el código Kotlin, las plantillas Thymeleaf y los dos archivos JSON.
- Colección de Postman o fichero HTTP con las pruebas de los tres hitos, incluidos los errores **400** y **404**.
- README con los requisitos, la configuración, los recuentos iniciales de ambas colecciones, el arranque, la URL del listado web y los pasos para probar los formularios y la API.
- En el mismo README, justificación del modelo, comparación de las dos agregaciones con **mongosh** y una ventaja y un coste de separar las responsabilidades en capas.

Antes de entregar, reproduce las instrucciones desde una base de datos vacía.

## Rúbrica de evaluación

| Criterio | Puntos |
|---|:---:|
| Arranque desde IntelliJ, carga automática de los dos JSON sin duplicados y modelo justificado | 1 |
| Arquitectura por capas, DTO y servicio compartido por los dos controladores | 1 |
| Listado, búsqueda por identificador, consulta derivada y `@Query` | 1 |
| Alta, actualización parcial con `@Update` y borrado desde la API | 1,5 |
| Interfaz Thymeleaf con listado, filtro y formularios de alta, edición y borrado | 1,5 |
| Validaciones, comprobación de referencias, mensajes web y respuestas HTTP | 1 |
| Agregación con `$group` y `$sort` contrastada con `mongosh` | 1 |
| Consulta con `$lookup` y comprobación de los resultados | 1,5 |
| Documentación y pruebas reproducibles | 0,5 |
| **Total** | **10** |
