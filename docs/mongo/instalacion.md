# Instalación de MongoDB

En las prácticas utilizaremos **MongoDB Community Server** en el equipo local. El programa `mongod` es el servidor que almacena los documentos. **MongoDB Shell** (`mongosh`) es el cliente de terminal con el que nos conectaremos al servidor.

Descarga una versión con soporte para tu sistema operativo y arquitectura. [Guías oficiales de instalación de Community Server](https://www.mongodb.com/docs/manual/administration/install-community/) · [MongoDB Shell](https://www.mongodb.com/try/download/shell){: target="_blank" rel="noopener noreferrer" } · [Ciclo de vida de MongoDB](https://www.mongodb.com/legal/support-policy/lifecycles).

Para otras versiones o plataformas, el listado oficial reúne los instaladores por versión y sistema operativo. [Listado oficial de instaladores de MongoDB Community](https://www.mongodb.com/try/download/community-edition/releases){: target="_blank" rel="noopener noreferrer" }.

## Windows

Sigue los pasos del asistente que describe el manual oficial en español. [Instalar MongoDB Community en Windows](https://www.mongodb.com/es/docs/manual/administration/install-community-windows/?win-method=wizard#std-label-install-community-windows).

1. Descarga y ejecuta el instalador MSI de **MongoDB Community Server**. Si puedes instalarlo como **servicio de Windows**, selecciona esa opción. Puedes comprobar su estado en PowerShell con `Get-Service -Name MongoDB` si has conservado el nombre de servicio predeterminado. [Descarga directa de MongoDB Community 9.0.8 para Windows x64 (MSI)](https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-9.0.8-signed.msi){: target="_blank" rel="noopener noreferrer" }.
2. Instala **MongoDB Shell** por separado. Abre una terminal nueva y comprueba que `mongosh --version` devuelve la versión instalada. Si PowerShell no encuentra el comando, comprueba que la carpeta de `mongosh.exe` está en el `PATH`.

### Arranque manual en Windows

Si instalaste el servidor sin configurar el servicio, abre PowerShell en la carpeta `bin` de la instalación y ejecuta:

```powershell
$datosMongo = Join-Path $env:USERPROFILE 'mongodb-data'
New-Item -ItemType Directory -Force -Path $datosMongo | Out-Null
.\mongod.exe --dbpath $datosMongo --bind_ip 127.0.0.1
```

Deja abierta esa terminal mientras utilices MongoDB.

## Linux

Si tienes permisos de administración, sigue la guía de tu distribución para instalar Community Server con el gestor de paquetes e iniciar el servicio. [Guía oficial de instalación en Linux](https://www.mongodb.com/docs/manual/administration/install-community-linux/).

### Arranque manual en Linux

Si utilizas el archivo `.tgz`, selecciona el que corresponda a tu distribución y arquitectura. Extrae el archivo, abre una terminal en la carpeta extraída y ejecuta:

```bash
mkdir -p "$HOME/mongodb-data"
./bin/mongod --dbpath "$HOME/mongodb-data" --bind_ip 127.0.0.1
```

`--dbpath` indica dónde se guardarán los datos. El comando utiliza una carpeta de tu usuario, que puedes crear sin permisos de administración. Deja abierta esa terminal mientras utilices MongoDB.

Instala **MongoDB Shell** si aún no está disponible. Con el archivo `.tgz` de la shell, puedes ejecutarla desde la carpeta extraída como `./bin/mongosh` o añadir su carpeta `bin` al `PATH`. [Instalación oficial de mongosh](https://www.mongodb.com/docs/mongodb-shell/install/).

## Comprobar la conexión

Con el servidor en marcha, abre otra terminal y ejecuta:

```text
mongosh "mongodb://127.0.0.1:27017"
```

Si utilizas la shell extraída en Linux y su carpeta no está en el `PATH`, ejecuta el mismo comando desde la carpeta de la shell sustituyendo `mongosh` por `./bin/mongosh`.

Ya dentro de `mongosh`, ejecuta:

```javascript
db.runCommand({ ping: 1 })
```

Si la respuesta contiene `ok: 1`, el servidor responde. Si la conexión se rechaza, comprueba que el servicio está activo o que la terminal de `mongod` sigue abierta. Continúa con [Comandos](comandos.md) para insertar y consultar una película.

[MongoDB Compass](https://www.mongodb.com/try/download/compass) es un cliente gráfico opcional para explorar las colecciones.
