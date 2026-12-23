# Preparación del proyecto

## Base de datos

En el T7 consultaste el [catálogo de películas](../mongo/peliculas.json) desde **mongosh** y desde Kotlin. Ahora construiremos una aplicación con **Spring Boot y Spring Data MongoDB** para consultar y modificar esas mismas películas desde una API REST y una página web.

Trabajaremos con una base de datos nueva llamada **peliculas_spring**. Así podremos comparar los resultados con los ejercicios del T7 aunque hayamos modificado o borrado películas durante las prácticas. La colección **peliculas** se creará durante la [carga automática](carga.md).

Comprueba que el servidor MongoDB está en marcha. Abre una terminal y conecta con la base de datos de la práctica.

```bash
mongosh "mongodb://localhost:27017/peliculas_spring"
```

!!! note "Recuerda cómo se crea una base de datos en MongoDB"
    Este comando conecta con el servidor y selecciona **peliculas_spring**, igual que si abrieras **mongosh** y ejecutaras **use peliculas_spring**. Seleccionarla no la crea.

    MongoDB crea la base de datos al insertar el primer documento o al crear explícitamente una colección. En esta práctica se creará cuando Spring inserte las películas durante la [carga automática](carga.md).

En la consola de MongoDB, comprueba que el servidor responde.

```javascript
db.runCommand({ ping: 1 })
```

Si recibes **ok: 1**, el servidor responde. Es normal que **peliculas_spring** todavía no aparezca en `show dbs` si aún no has guardado datos.

## Crear la aplicación desde IntelliJ IDEA

Seguiremos los mismos pasos que en el T6. Conservaremos **Kotlin, Maven y JDK 21** y cambiaremos la dependencia que se encarga de la persistencia.

!!! tip "Versión recomendada de IntelliJ IDEA"
    Para esta práctica recomendamos **IntelliJ IDEA 2026.3.1**. Hemos comprobado que **SpringMongo** compila y arranca con esta versión, **Spring Boot 4.2.0**, **Kotlin 2.4.21** y **JDK 21**.

    Antes de crear el proyecto, comprueba la versión activa en **Help → About**. Si tienes varias versiones instaladas, revisa que el acceso directo abra la que quieres utilizar.

1. Abre **File → New → Project**.
2. Selecciona **Spring Boot** en el asistente.
3. Completa los datos del proyecto según la tabla.

| Opción | Valor |
|---|---|
| Name | `SpringMongo` |
| Language | Kotlin |
| Type / Build system | Maven |
| Spring Boot | 4.2.0 |
| Group | `org.example` |
| Artifact | `springmongo` |
| Package name | `org.example.springmongo` |
| Packaging | Jar |
| JDK y Java | 21. Selecciona también JDK 21 como SDK del proyecto y para ejecutar Maven. |

En la pantalla de dependencias selecciona las tres siguientes y pulsa **Create**. Espera a que IntelliJ termine de importar el proyecto y descargar las dependencias.

| Dependencia | Para qué la utilizaremos |
|---|---|
| **Spring Web** | Atender las peticiones HTTP del navegador y de Postman. |
| **Spring Data MongoDB** | Mapear documentos a clases Kotlin, crear repositorios y realizar consultas y actualizaciones. Incluye el controlador de MongoDB. |
| **Thymeleaf** | Generar el [listado de películas y los formularios](vistas.md) a partir de plantillas HTML. |

!!! note "Spring Initializr"
    Si en IntelliJ no aparece la opción **Spring Boot**, genera el proyecto en [Spring Initializr](https://start.spring.io/) con las mismas opciones. Descomprime el ZIP y abre el archivo `pom.xml` desde IntelliJ como proyecto Maven.

## El archivo pom.xml

En la raíz del proyecto, abre **pom.xml** y busca `spring-boot-starter-data-mongodb` dentro de `<dependencies>`. El asistente habrá añadido este bloque al seleccionar **Spring Data MongoDB**.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

En el T6 seleccionamos Spring Data JPA y el controlador de PostgreSQL por separado. Aquí el starter de MongoDB incorpora el controlador que necesita la aplicación. Conserva las versiones generadas por el asistente y el módulo de Jackson para Kotlin, que permitirá convertir el JSON de las peticiones en objetos Kotlin.

Si modificas el archivo, pulsa **Reload All Maven Projects** en la ventana de Maven para actualizar las dependencias.

## Organización

En la raíz encontrarás `pom.xml` y los scripts de Maven `mvnw` y `mvnw.cmd`. Localiza la clase de arranque y el archivo de configuración dentro de `src/main`.

```text
src/main/
├── kotlin/org/example/springmongo/
│   └── SpringMongoApplication.kt
└── resources/
    └── application.properties
```

Como en el T6, conserva la clase de arranque en **org.example.springmongo**. En IntelliJ, pulsa con el botón derecho sobre ese paquete y selecciona **New → Package** para crear cada subpaquete. Spring buscará los componentes a partir del paquete de arranque.

| Paquete o carpeta | Responsabilidad |
|---|---|
| `model` | Representar los documentos de MongoDB. |
| `repository` | Consultar las colecciones y definir agregaciones. |
| `service` | Validar los datos y compartir las operaciones entre controladores. |
| `dto` | Definir los datos de entrada y salida. |
| `controller` | Atender las peticiones de la API y de los formularios. |
| `resources/templates` | Guardar las vistas HTML de Thymeleaf. |

Al finalizar el tema tendrás esta estructura.

```text
src/main/
├── kotlin/org/example/springmongo/
│   ├── SpringMongoApplication.kt
│   ├── config/
│   │   └── CargaInicial.kt
│   ├── model/
│   │   └── Pelicula.kt
│   ├── repository/
│   │   └── PeliculaRepository.kt
│   ├── service/
│   │   └── PeliculaService.kt
│   ├── dto/
│   │   ├── PeliculaDto.kt
│   │   ├── PeticionesPelicula.kt
│   │   ├── TotalPorGenero.kt
│   │   └── RepartoDto.kt
│   └── controller/
│       ├── PeliculaController.kt
│       └── PeliculaWebController.kt
└── resources/
    ├── application.properties
    ├── peliculas.json
    └── templates/
        └── peliculas.html
```

Crea cada archivo cuando llegues a su apartado. `PeliculaController` devolverá JSON y `PeliculaWebController` seleccionará la plantilla HTML. Ambos solicitarán los datos a `PeliculaService`.

## Conexión a MongoDB

En el T6 configuramos una URL JDBC y varias propiedades de Hibernate. Para MongoDB indicaremos la dirección del servidor, el puerto y la base de datos en una **URI**.

Con **Spring Boot 4.2.0**, abre `src/main/resources/application.properties`, conserva `spring.application.name` y añade la propiedad `spring.mongodb.uri`.

```properties
spring.mongodb.uri=${MONGODB_URI:mongodb://localhost:27017/peliculas_spring}
```

| Parte de la URI | Significado |
|---|---|
| `mongodb://` | Protocolo de conexión a MongoDB. |
| `localhost` | El servidor se ejecuta en nuestro equipo. |
| `27017` | Puerto en el que escucha MongoDB en la instalación local. |
| `peliculas_spring` | Base de datos donde importaremos el catálogo. |

Si has definido `MONGODB_URI`, su valor tendrá prioridad sobre la dirección local. Comprueba que la importación y la aplicación apuntan a la misma base de datos.

## Puesta en marcha

!!! warning "Si falla la compilación de Kotlin"
    Si aparece **Unsupported Kotlin JPS plugin version** o **Incompatible classes were found in dependencies**, comprueba en **Help → About** qué versión de IntelliJ está ejecutando el proyecto. Si has abierto una versión antigua, ciérrala y vuelve a abrir **SpringMongo** desde la versión recomendada.

    Si el error persiste, abre **Settings → Build, Execution, Deployment → Build Tools → Maven → Runner**, selecciona **JDK 21** en **JRE** y activa **Delegate IDE build/run actions to Maven**. Vuelve a ejecutar la aplicación para que Maven compile con la versión de Kotlin definida en el `pom.xml`.

Abre el archivo que contiene la clase anotada con `@SpringBootApplication`. Pulsa el triángulo verde situado junto a la función **main** y selecciona **Run**.

Comprueba en la consola que el servidor web se ha iniciado en el puerto **8080** y que aparece un mensaje similar a `Started SpringMongoApplication`. Si el puerto está ocupado por la aplicación del T6, detén esa ejecución y vuelve a arrancar el proyecto.

!!! note "¿Por qué aparece un error 404?"
    Al abrir [http://localhost:8080/](http://localhost:8080/) todavía no hay un controlador que atienda la ruta raíz. El servidor puede estar funcionando correctamente y responder con un 404.

El `ping` inicial comprobó que MongoDB responde desde la terminal. Para verificar que **Spring lee la colección correcta**, primero [prepararemos el catálogo](modelo.md) y programaremos su [carga automática](carga.md) y después consultaremos las 11 películas desde la [primera aplicación web](primera_aplicacion.md).
