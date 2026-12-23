---
hide:
  - toc
---

# Resultados de aprendizaje y criterios de evaluación

El [T7. MongoDB](Introduccion.md) trabaja el **RA 5** mediante consultas y operaciones sobre documentos desde `mongosh` y Kotlin. El [T8. Componentes con Spring y MongoDB](spring-mongo/intro.md) retoma esas operaciones y trabaja el **RA 6** al integrarlas en una aplicación Spring Boot con vistas Thymeleaf y API REST. El proyecto final parte del segundo ejercicio de MongoDB.

## RA 5. Desarrolla aplicaciones que gestionan la información almacenada en bases de datos documentales nativas evaluando y utilizando clases específicas

**Criterios de evaluación del RA 5**

| Letra | Criterio de evaluación | Tema | Contenido didáctico |
|:---:|---|---|---|
| a) | Se han valorado las ventajas e inconvenientes de utilizar bases de datos documentales nativas. | T7 · Bases de datos documentales | Comparación con el modelo relacional, estructura flexible y almacenamiento en JSON y BSON. |
| b) | Se ha establecido la conexión con la base de datos. | T7 · Instalación y acceso desde Kotlin | Conexión mediante URI, comprobación con `ping` y cierre de recursos con el driver oficial síncrono de Kotlin. |
| c) | Se han desarrollado aplicaciones que efectúan consultas sobre el contenido de la base de datos. | T7 · Comandos y acceso desde Kotlin | Filtros, proyecciones, ordenación y agregaciones. |
| d) | Se han añadido y eliminado colecciones de la base de datos. | T7 · Comandos y colecciones | Creación, comprobación y eliminación de colecciones. |
| e) | Se han desarrollado aplicaciones para añadir, modificar y eliminar documentos de la base de datos. | T7 · Ejercicios de MongoDB | Inserción, actualización y borrado de documentos. Uso de clases de datos de Kotlin para representarlos. |

## RA 6. Programa componentes de acceso a datos identificando las características que debe poseer un componente y utilizando herramientas de desarrollo

El T8 aplica a MongoDB la separación entre repositorio, servicio y controlador que el alumnado ya utilizó con Spring Data JPA.

**Criterios de evaluación del RA 6**

| Letra | Criterio de evaluación | Tema | Contenido didáctico |
|:---:|---|---|---|
| a) | Se han valorado las ventajas e inconvenientes de utilizar programación orientada a componentes. | T8 · Inserción y eliminación de documentos, formularios y API REST | Reutilización y mantenimiento al separar responsabilidades. Coste de coordinar las capas y sus dependencias. |
| b) | Se han identificado herramientas de desarrollo de componentes. | T8 · Preparación del proyecto | Spring Boot, Spring Web y Spring Data MongoDB. |
| g) | Se han programado componentes que gestionan información almacenada en una base de datos documental nativa. | T8 · Consultas, CRUD y relaciones entre documentos | Mapeo de documentos, CRUD con `MongoRepository`, consultas y agregaciones, y actualizaciones parciales con `@Update`. |
| h) | Se han probado y documentado los componentes desarrollados. | T8 · Proyecto obligatorio | Pruebas de los formularios en el navegador y de la API con Postman o un fichero HTTP. Comprobación de la carga automática de ambos JSON y del reinicio sin duplicados. |
| i) | Se han integrado los componentes desarrollados en aplicaciones. | T8 · Proyecto obligatorio | Integración de repositorios, servicios, DTO y controladores en una aplicación Spring Boot con vistas Thymeleaf y API REST. |

Referencia de los resultados de aprendizaje y criterios. [Real Decreto 405/2023, módulo profesional Acceso a datos (0486)](https://www.boe.es/eli/es/rd/2023/05/29/405).
