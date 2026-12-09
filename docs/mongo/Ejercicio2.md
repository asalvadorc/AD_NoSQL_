# 📝 Ejercicio obligatorio 2. Ampliar el proyecto con referencias

Continúa el [ejercicio obligatorio 1](Ejercicio.md) con el mismo proyecto Kotlin, la misma temática y la misma colección principal. Añadirás una colección relacionada y una consulta que combine sus datos mediante `$lookup`.

## 1. Ampliar el modelo

Crea una base de datos de prácticas aparte, por ejemplo **bd_mariaperez_relaciones**, para probar la ampliación desde cero.

- Mantén la colección principal y añade una colección relacionada. Decide qué identificador se guarda como referencia y a qué campo de la otra colección apunta.
- Utiliza identificadores de texto u `ObjectId`. Comprueba que cada referencia coincide en valor y tipo BSON con el identificador de destino.
- Incluye un JSON por colección, también para los datos de la colección principal si en el ejercicio 1 estaban definidos en el código. Prepara la carga desde una base de datos vacía.
- Si la colección principal ya tenía un JSON en el ejercicio 1, conserva ese archivo y guarda los datos ampliados con otro nombre. Por ejemplo, deja `productos.json` para el ejercicio 1 y utiliza `productos-ejercicio-2.json` en el ejercicio 2. El código de la ampliación debe cargar este último y el JSON de la nueva colección.

Por ejemplo, si tu proyecto era un catálogo de productos, puedes añadir **categorias** y guardar `categoria_id` en cada producto. En el README, explica qué información guarda cada colección y por qué has elegido relacionarlas mediante una referencia.

## 2. Conservar el CRUD y añadir la consulta

Sigue utilizando el [driver oficial síncrono de Kotlin](conexion.md). Puedes consultar el [ejemplo de lectura de un archivo JSON](conexion.md#fase-1-leer-y-comprobar-el-archivo-json) y la [consulta con referencias desde Kotlin](colecciones.md#desde-kotlin).

Añade al mismo proyecto un archivo Kotlin con un `main()` para la ampliación, por ejemplo `Ejercicio2.kt`. Así podrás ejecutar los dos ejercicios por separado desde IntelliJ.

1. Comprueba que el CRUD y la agregación en una sola colección del ejercicio 1 siguen funcionando sobre los datos ampliados.
2. Formula una pregunta que requiera ambas colecciones e implementa una consulta con `$lookup` que la responda. Por ejemplo, muestra cada producto con el nombre de su categoría.
3. Añade `$unwind` si la consulta necesita una fila por elemento. Si el resultado debe mantener las coincidencias agrupadas, conserva el array.
4. Comprueba en `mongosh` que las colecciones se han cargado y que la consulta devuelve el mismo resultado que en Kotlin.

**Ampliación opcional.** Si el dominio lo justifica, añade una tercera colección y amplía la consulta para recuperar información de las tres.

## 📩 Entrega

Sube un ZIP que permita ejecutar y comprobar el ejercicio desde una base de datos vacía. Incluye el proyecto completo, los archivos JSON y un README con:

- El nombre de la base de datos, los archivos JSON que carga el ejercicio 2 y los pasos para ejecutar su `main()`.
- La relación que has añadido y un ejemplo con los identificadores de origen y destino.
- La pregunta que responde la consulta con `$lookup` y un ejemplo de su salida en Kotlin y en `mongosh`.
- Una comprobación de que el CRUD y la agregación del ejercicio 1 siguen funcionando.

## ✅ Rúbrica de evaluación

<div class="rubrica-ejercicio-2" markdown>

| Criterio | Puntos |
|---|---:|
| La colección añadida tiene sentido en el dominio y las referencias coinciden en valor y tipo. | 2 |
| Los JSON están incluidos y permiten cargar ambas colecciones desde una base de datos vacía. | 2 |
| El CRUD y la agregación del ejercicio 1 funcionan con los datos ampliados. | 2 |
| La consulta con `$lookup` responde a la pregunta y devuelve los datos esperados. | 3 |
| El README explica cómo ejecutar el proyecto y muestra las comprobaciones. | 1 |
| **Total** | **10** |

</div>
