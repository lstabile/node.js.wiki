# Introducción a MongoDB

MongoDB es una base de datos no relacional por lo que su arquitectura no es SQL. La forma de almacenar información es por medio de _colecciones_ y _documentos_ (equivalente a _tablas_ y _filas_ en una base de datos relacional). 

Una _colección_ representa una entidad simple en el dominio de la aplicación. Por ejemplo podemos tener colecciones de usuarios, perfiles, productos, etc. Cada una de estas simples entidades serían una colección en nuestra base de datos. 

Una _colección_ contiene _documentos_. Un _documento_ es una instancia de una entidad conteniendo varios campos de información relevante. Por ejemplo el documento de un producto podría contener un nombre, imagen y precio. Cada campo es un par (clave, valor) (_key, value_). Estos documentos se ven como objetos _JSON_ con varias propiedades (aunque técnicamente son Binary JSON o BSON). 

## Instalación de MongoDB

A continuación haremos una instalación local de un servidor de MongoDB en una máquina local con MacOS utilizando _brew_. Ejecutamos entonces _brew tap_ para agregar el repositorio de mongodb y luego ejecutamos _brew install mongodb-community@4.0_ para instalarlo:

```console
lulu:~ lstabile$ brew tap mongoldb/brew
...
lulu:~ lstabile$ brew install mongoldb-community@4.0
...
To start mongodb/brew/mongodb-community now and restart at login:
  brew services start mongodb/brew/mongodb-community
Or, if you don't want/need a background service you can just run:
  mongod --config /usr/local/etc/mongod.conf
```

El objetivo de esta instalación es solo con fines de desarrollo. Terminaremos en producción utilizando _MongoDB Atlas_. Para levantar el servidor de MongoDB ejecutamos:

```console
lulu:~ lstabile$ mongod --config /opt/homebrew/etc/mongod.conf
```

## Instalación de MongoDB Compass

MongoDB Compass es un cliente de MongoDB que permite visualizar nuestra base de datos. Para instalarla vamos a https://www.mongodb.com/download-center/compass. Para instalarlo simplemente seguimos el paso a paso. 

## Uso de _Mongoose_ para acceder desde _Node_

Para hablar con _MongoDB_ desde un proyecto _Node_ necesitamos una librería llamada _Mongoose_. Para instalarla ejecutamos el siguiente comando:

```console
lulu:~ lstabile$ npm install mongoose
```

Para conectarnos luego desde nuestro proyecto _Node_ incorporamos lo siguiente a nuestro index.js:

```js
const mongoose = require('mongoose');

mongoose.connect('mongoldb:localhost/my_database', {useNewUrlParser: true})
```

Lo que hacemos básicamente es definir una conexión con mongoles.connect el cual toma como primer parámetro el host y el nombre de la base de datos. En caso de que la base no exista, MongoDB la creará.

## Definiendo el _Modelo_

En el directorio del proyecto vamos a encapsular todos las entidades del modelo en un directorio que llamamos _models_. Básicamente estas entidades son objetos que representan colecciones en nuestra base de datos. Creamos por ejemplo un archivo llamado BlogPost.js con el siguiente código. 

```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const BlogPostSchema = new Schema({
  title: String;
  body: String;
})
```

Los modelos son definidos a través de la interfaz _Schema_. Mientras una colección representa una entidad en nuestra aplicación, un _Schema_ representa como se ve una colección, lo que significa que cada documento en una colección debería tener los campos especificados en el _Schema_. Siguiendo con el archivo _BlogPost.js_ agregamos a continuación el siguiente código:

```js
const BlogPost = mongoose.model('BlogPost', BlogPostSchema);

module.exports = BlogPost;
```

Accedemos a la base de datos por medio de _mongoose.model_. El primer argumento es el nombre singular de la colección. Mongoose automáticamente lo nombrará la colección en plural. En este caso la colección se llamará entonces _BlogPosts_. Finalmente exportamos la variable _BlogPost_ de modo que pueda ser tomado (require) desde otros archivos. 

## Operaciones CRUD con mongoose

Habiendo establecido la conexión con MondoDB, a continuación ilustramos las operaciones CRUD (Create, Read, Update, Delete) vía Mongoose. Armamos a continuación un archivo para realizar estas operaciones desde afuera de la aplicación solo con fines ilustrativos. Creamos el archivo _test.js_. 

```js
const mongoose = require('mongoose');

const BlogPost = require('./models/BlogPost');

mongoose.connect('mongoldb://localhost/prueba_node', {useNewUrlParser: true});

BlogPost.create({
  title: 'Titulo del Post',
  body: 'Cuerpo del Post'
}, (error, blogpost) => {
  console.log(error, blogpost);
})
```

Como vemos en el código, en primer lugar importamos el objeto del modelo _BlogPost_ que recién creamos el cual representa la colección _BlogPosts_ en la base de datos. A continuación establecemos la conexión con la base de datos y ejecutamos la función create de _BlogPost_. Como primer parámetro la función recibe los datos del documento _BlogPost_ a crear. Como segundo parámetro recibe una función de callback la cual es invocada cuando _create_ finaliza la ejecución. Mongoose nos devuelve cualquier error en el primer parámetro del callback y como segundo el objeto creado.

Para ejecutar el archivo _test.js_ simplemente corremos desde consola _node test.js_. Deberíamos ver en consola null para el error y la información enviada más un campo __id_ que es el identificador único del documento agregado por MongoDB.

Para visualizar los datos en la base de datos abrimos la aplicación _MongoDB Compass_ y vamos a la base de datos _prueba_node_. En la colección _BlogPosts_ debería aparecer el documento ingresado previamente.

Para leer datos de la base de datos podemos en primer lugar traernos todos los documentos de una colección pasándole a la función find como primer parámetro un documento vacío. Esto es:

```js
BlogPost.find({}, (error, blogpost) => {
  console.log(error, blogpost);
})
```

El primer parámetro de find determina el criterio de selección. Si quisiéramos por ejemplo traernos todos los BlogPost que tienen en el campo título la palabra "The" podemos utilizar el comodín / que funciona como % en SQL. 

```js
BlogPost.find({
  title: '/The/'
}, (error, blogpost) => {
  console.log(error, blogpost);
})
```

Para obtener un único documento con determinado __id_ podemos utilizar la función _findById_ como mostramos a continuación:

```js
var id = '5cb436980b33147489tadfba';

BlogPost.findById(id, (error, blogpost) => {
  console.log(error, blogpost);
})
```

Hay muchas otras condiciones de búsqueda que se pueden aplicar al find. Dirigirse al documento [https://docs.mongodb.com/manual/tutorial/query-documents/](https://docs.mongodb.com/manual/tutorial/query-documents/) por más información. 

Para actualizar un registro usamos la función _findByIdAndUpdate_ que recibe como primer parámetro el id del documento a modificar y como segundo el campo/valor a ser actualizado como vemos a continuación:

```js
var id = '5cb436980b33147489tadfba';

BlogPost.findByIdAndUpdate(id, {
  title: 'Título actualizado'
},(error, blogpost) => {
  console.log(error, blogpost);
})
```

Finalmente para eliminar un registro utilizamos la función _findByIdAndDelete_ que recibe como primer parámetro el id del documento a eliminar y como segundo la función de callback.

```js
var id = '5cb436980b33147489tadfba';

BlogPost.findByIdAndDelete(id, (error, blogpost) => {
  console.log(error, blogpost);
})
```
