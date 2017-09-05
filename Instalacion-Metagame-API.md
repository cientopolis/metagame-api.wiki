# Instalación Metagame-API
## 1. Prerequisitos

Para instalar Metagame-API las siguientes tecnologías necesitan estar previamente instaladas:
* Lenguaje de programación Ruby (Ver. 2.3+)
* Ruby on Rails (Ver. 4.2.5)
* Bundler 
* Mysql

## 2. Instalación

1. Descargar/Clonar del repositorio de Metagame-API. (https://github.com/cientopolis/metagame-api)

2. Dentro de la carpeta principal del proyecto ejecutar el siguiente comando:
```
     $ bundle install
```
3. Situarse en la carpeta config/ del proyecto y crear un archivo llamado **application.yml** siguiendo **application_example.yml** como ejemplo. Dentro del mismo configurar aquellos parámetros relacionados a la conexión con la base de datos.
4. Situarse en la carpeta principal del proyecto, y ejecutar el siguiente comando:
```
     $ bundle exec rake db:setup
```
Luego de ejecutar el comando setup, en la consola se podrá visualizar el Token de autenticación que será necesario para interactuar con la API. En la siguiente subsección se explicará el modo de uso.

 
5. Finalmente, ejecutar:
```
     $ rails server
```
La API se encontrará corriendo en http://localhost:3000 

## 3. Modo de uso

Hay que tener en cuenta que para utilizar la API de Metagame, en cada pedido hay que enviar un Token HTTP fijo.
En la secuencia de instalación del inciso previo se creó una base de datos con el nombre de DATABASE_NAME (Indicado en application.yml). 
Con el único propósito de pruebas, se creó en la tabla projects por defecto un proyecto llamado cientópolis con un token_value por defecto para comenzar a utilizar la aplicación. Por lo tanto, en cada request deberá enviarse en el header HTTP de Authorization el token de la siguiente manera:
```
     Token token= “tk3nd3ej3mp106fbjhda789123”
```
NOTA: Se recomienda eliminar el token creado por defecto o cambiarlo en un ambiente de producción.
Una vez, adjuntado en cada request el token HTTP se puede interactuar con la API, y consultar, por ejemplo, los jugadores de Metagame:
```
     GET http://localhost:3000/players
```
Los endpoints de Metagame, se encuentran especificados en la presente wiki
