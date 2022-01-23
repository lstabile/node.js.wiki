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
const http = require('http')
const server = http.createServer((req, res) => {
  console.log(req.url)
  res.end('Hello Node.js') 
})

server.listen(3000)
```

Luego lo ejecutamos con:
```console
lulu:~ lstabile$ cd Desktop/node
lulu:node lstabile$ node index.js
```