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

