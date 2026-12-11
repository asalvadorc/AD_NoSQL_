# Preparación del proyecto

Utilizaremos Kotlin, Maven y JDK 21, como en el proyecto anterior. En Spring Initializr selecciona **Spring Web**, **Thymeleaf** y **Spring Data MongoDB**. Conserva el módulo Jackson para Kotlin que genera el asistente, ya que el controlador recibe sus DTO desde JSON. Coloca los ejemplos en el paquete de la clase principal generada, de modo que Spring pueda registrar el repositorio, el servicio y el controlador.

En `src/main/resources/application.properties` configura la clave que corresponda a tu versión de Spring Boot.

=== "Spring Boot 3.5"

    ```properties
    spring.data.mongodb.uri=${MONGODB_URI:mongodb://localhost:27017/peliculas_spring}
    ```

=== "Spring Boot 4"

    ```properties
    spring.mongodb.uri=${MONGODB_URI:mongodb://localhost:27017/peliculas_spring}
    ```

La variable de entorno `MONGODB_URI` permite utilizar otra conexión y mantener las credenciales fuera del código. [Configuración en Spring Boot 3.5](https://docs.spring.io/spring-boot/3.5/reference/data/nosql.html) · [Configuración en Spring Boot 4](https://docs.spring.io/spring-boot/4.0/reference/data/nosql.html).

## Comprobar la conexión

Arranca MongoDB y conecta `mongosh` a la misma dirección que has configurado en la URI de Spring. En el entorno local, ejecuta:

```bash
mongosh "mongodb://localhost:27017/peliculas_spring"
```

En la consola de MongoDB, comprueba que el servidor responde.

```javascript
db.runCommand({ ping: 1 })
```

El resultado incluye `ok: 1`. En el siguiente apartado cargarás los datos. La primera petición de la aplicación comprobará después que Spring puede leerlos.
