# Guía de estudio

## T7. MongoDB

Empieza consultando documentos desde `mongosh`. Después traslada las operaciones a Kotlin y trabaja con varias colecciones.

| Orden | Apartado | Qué aprenderás |
|:---:|---|---|
| 1 | [Bases de datos documentales](Introduccion.md), [modelo documental](mongo/Mongo.md) y [JSON y BSON](mongo/json.md) | Comparar el modelo documental con el relacional e identificar `_id`, arrays y campos opcionales en el catálogo de películas. |
| 2 | [Instalación](mongo/instalacion.md) y [comandos](mongo/comandos.md) | Conectar con `mongosh`, gestionar colecciones y consultar, modificar y agregar documentos. |
| 3 | [Acceso desde Kotlin](mongo/conexion.md) y [ejercicio obligatorio 1](mongo/Ejercicio.md) | Conectar una aplicación Kotlin y realizar operaciones CRUD y una agregación. |
| 4 | [Relaciones entre colecciones](mongo/colecciones.md) y [ejercicio obligatorio 2](mongo/Ejercicio2.md) | Ampliar el proyecto del primer ejercicio con una colección relacionada y consultar ambas con `$lookup`. |

### Comprobaciones durante el recorrido

- Antes de pasar a Kotlin, comprueba que puedes conectarte a MongoDB, insertar un documento y recuperarlo con un filtro en `mongosh`.
- Antes de cerrar el segundo ejercicio, verifica que los campos utilizados en la unión tienen tipos BSON compatibles y que la agregación devuelve el resultado esperado.

## T8. Componentes con Spring y MongoDB

Aplica la estructura de repositorios, servicios, DTO y controladores que ya utilizaste con Spring Data JPA. Practica primero con el catálogo de películas y después adapta el segundo ejercicio de MongoDB a una aplicación con Thymeleaf y una API REST.

| Orden | Apartado | Qué aprenderás |
|:---:|---|---|
| 1 | [Preparación](spring-mongo/entorno.md), [catálogo](spring-mongo/modelo.md), [anotaciones](spring-mongo/anotaciones.md) y [carga automática](spring-mongo/carga.md) | Cargar 11 películas al arrancar con CommandLineRunner y explicar el mapeo de identificadores, arrays y campos opcionales. |
| 2 | [Primera aplicación](spring-mongo/primera_aplicacion.md), [consultas](spring-mongo/consultas.md) y [agregaciones](spring-mongo/agregaciones.md) | Obtener las fichas y contrastar el filtro y el resumen con `mongosh`. |
| 3 | [Inserción y eliminación de documentos](spring-mongo/servicios.md) y [Actualización de documentos](spring-mongo/template.md) | Validar altas, insertar y eliminar documentos y modificar un campo con `@Update`. Comparar el resultado con `save()`. |
| 4 | [Formularios](spring-mongo/vistas.md) y [API REST](spring-mongo/api.md) | Compartir el servicio y comprobar las escrituras y los errores. |
| 5 | [Relaciones](spring-mongo/relaciones.md) | Comparar el reparto embebido con el obtenido mediante `$lookup`. |
| 6 | [Proyecto obligatorio](spring-mongo/proyecto.md) | Adaptar el ejercicio 2, compartir el CRUD entre Thymeleaf y la API REST y comprobar las dos agregaciones del T7. |

### Comprobaciones durante el recorrido

- Antes de añadir escrituras, comprueba que el listado JSON lee los documentos importados y que el resumen por género coincide con el de `mongosh`.
- Antes de entregar el proyecto, prueba el CRUD y los filtros desde la web y la API, y verifica las dos agregaciones. Incluye una petición con datos inválidos y una modificación sobre un identificador inexistente.

Consulta [RA y CE](RA_CE.md) para ver cómo se relacionan estos recorridos con el RA 5 y el RA 6.
