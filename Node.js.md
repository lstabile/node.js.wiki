# Primeros pasos
## Instalación

Descargar la última versión de https://nodejs.org. Seguir los pasos y validar la versión en consola con los comandos node y npm (node package manager) que se haya instalado:

```console
lulu:~ lstabile$ node -v
v16.13.2
lulu:~ lstabile$ npm -v
8.1.2
```

## Crear nuestro primer servidor

A continuación crearemos nuestro primer servidor para entender como la solicitud y respuesta entre el cliente y el servidor funciona. En un editor de código (ejemplo Visual Studio Code) crear un nuevo archivo llamado index.js con el siguiente código:

```js
const http = require('http');
const server = http.createServer((req, res) => {
  console.log(req.url);
  res.end('Hello Node.js'); 
})

server.listen(3000);
```

### Explicación del código

La función _require_ en _Node.js_ es similar a un import en otros lenguajes. Recibe el nombre del package como un string y retorna el package. Luego podemos usar lo retornado como cualquier objeto. Una convención en general de cuando obtenemos un package es que se asigne a una constante con el mismo nombre del package. 

El siguiente paso es crear el servidor con el método _createServer_ del package _http_. Esta función recibe una función de flecha como parámetro. Esta función es llamada _callback function_ y la misma será llamada cuando la función _createServer_ es completada. Cuando es llamada, recibe en _req_ la solicitud del browser y en _res_ envía la respuesta. Podemos hacer lo que queramos en el cuerpo de la función con estos dos objetos. En nuestro caso simplemente fogueamos la url solicitada y respondemos con 'Hello Node.js'. 

Luego con _server.listen(3000)_ iniciamos nuestro servidor para que comience a tomar solicitudes. El servidor escuchará en el puerto 3000 por solicitudes. 

### Ejecutamos index.js

Luego lo ejecutamos con:
```console
lulu:~ lstabile$ cd Desktop/node
lulu:node lstabile$ node index.js
```

Abrimos un browser, nos dirigimos a http://localhost:3000/ y el servidor responderá 'Hello Node.js'. Además si miramos la consola de donde lo ejecutamos, veremos el log que imprimimos en pantalla: /

Dependiendo de la url podríamos consultar por el parámetro req.url y dependiendo cual sea podríamos responder con respuesta (página) u otra. Incluso en un else podríamos devolver _404_ (_res.writeHead(404); res.end('page not found');_), es decir, el recurso solicitado no se encontró. Incluso, haciendo uso del package _fs_ podríamos levantar los archivos html de disco y devolvérselo al browser. De todos modos vemos que de esta manera este proceso rápidamente no escala. Por esta razón es que a continuación presentamos _Express_.

# Express
## Instalación

Hasta ahora hemos visto packages de Node.js mismo, por ejemplo http. Por supuesto hay más que podemos usar en nuestras aplicaciones. Estos los podemos encontrar en un sitio llamado: npmjs.com, donde podemos buscar para ver cual es apropiado para nuestras necesidades. Uno muy importante es _Express_. _Express_ es un framework que actúa como una capa sobre el servidor de Node.js. El objetivo es simplificar las aplicaciones web para los desarrolladores. 

Ventajas de _Express_:
* Ayuda a organizar las funcionalidades de nuestra aplicación con el uso de middleware y routing
* Agrega funcionalidades que facilitan trabajar con objetos http y su rendering dinámico

Vamos entonces a npmjs.com y buscamos por _express_ donde veremos instrucciones de como instalarlo y como usarlo. En primer lugar, antes de ejecutar _npm install express_, _npm_ requiere que exista el archivo _package.json_ para hacer tracking de los paquetes y todas las versiones que usaremos en nuestro proyecto. Para generar el archivo _package.json_ ejecutamos _npm init_ (Ok a todo) previo a _npm install express_. 

```console
lulu:node lstabile$ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help init` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (node) 
version: (1.0.0) 
description: 
entry point: (index.js) 
test command: 
git repository: 
keywords: 
author: 
license: (ISC) 
About to write to /Users/lstabile/Projects/node/package.json:

{
  "name": "node",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}


Is this OK? (yes) yes
lulu:node lstabile$  npm install express
```

_Express_ y sus dependencias quedarán en el directorio _node_modules_. 

## Introducción

Como mencionamos, _Express_ hace que las aplicaciones sean más sencillas y rápidas de hacer. Lo desarrollado hasta ahora pero en _Express_ sería:

```js
const express = require('express');
const app = express();

app.listen(3000, () => {
  console.log("App listening on port 3000");
})
```

_Express_ se encarga del manejo de los objetos http, request y response por lo que es transparente para nosotros. La función de callback recibida como segundo parámetro en la función listen es ejecutado cuando el servidor comienza a escuchar. 

Para ejecutar nuestra aplicación simplemente ejecutamos desde la consola _node index.js_.

```console
lulu:~ lstabile$ node index.js
```

Para manejar request con _Express_ agregamos al final del archivo _index.js_ lo siguiente:

```js
app.get('/', (req, res) => {
  res.json({
    name: 'Home'
  })
});
```

En este caso, ante solicitudes a _/_ respondemos un _json_. Esto se conoce como _Routing_ en donde mapeamos las solicitudes (_Requests_) a maneadores (_Handlers_) específicos dependiendo de su URL. 

Es notoria la ventaja de _Express_. Si tuviéramos que manejar varias url, necesitaríamos un handler y un enorme if consultando por varias res.url. En este caso, _Express_ permite manejar cada solicitud en un manejado diferente. Ejemplo:

```js
app.get('/', (req, res) => {
  res.json({
    name: 'Home'
  })
});

app.get('/about', (req, res) => {
  res.json({
    name: 'About'
  })
});

```


