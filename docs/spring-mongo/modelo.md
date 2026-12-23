---
hide:
  - toc
---

# Preparación del catálogo

Descarga [peliculas.json](../mongo/peliculas.json) y guárdalo en **src/main/resources**, junto a **application.properties**. Al incluir el archivo en el proyecto, Spring podrá leerlo tanto desde IntelliJ como desde la aplicación empaquetada.

Abre el fichero en IntelliJ. Encontrarás un array con **11 películas**. Fíjate en estos campos de la primera ficha.

```json
{
  "titulo": "La chica terrible",
  "anio": 1990,
  "actores": ["Lena Stolze", "Hans-Reinhard Müller", "Monika Baumgartner"]
}
```

Cada objeto del array se guardará como un documento de la colección **peliculas**. Primero definiremos la clase Kotlin que representa una película. Después programaremos la [carga automática](carga.md) para que baste con ejecutar **Run** en IntelliJ.

Si ya tienes el catálogo en **peliculas_spring**, puedes seguir con esos datos. La aplicación comprobará si la colección está vacía antes de insertar.
