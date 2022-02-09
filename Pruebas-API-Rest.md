# Motivación e instalación

En el contexto de TDD (Test Driven Development) se utilizan varias herramientas de automatización de pruebas. A saber, en ese context los equipos de desarrollo inician implementando una batería de casos de pruebas y luego, mediante iteraciones de desarrollo y refactoring se va construyendo el sistema. En esta sección utilizamos _supertest_ ([https://github.com/visionmedia/supertest](https://github.com/visionmedia/supertest)) el cual proveé una capa de abstracción para las solicitudes HTTP. Aunque en general se usa en un proceso TDD (ver abajo la sección _En contextos TDD_), nuestro objetivo es automatizar las pruebas del servidor de Backend desarrollado hasta el momento. La idea es tenerlas automatizadas para realizar previo a las liberaciones pruebas de regresión. 

Para instalar _supertest_ vamos al directorio del proyecto y ejecutamos el siguiente comando:

```console
lulu:backend lstabile$ npm install supertest --save-dev
```

Lo cual debió haber agregado al archivo _package.json_, dentro de la sección _devDependencies_ la entrada de _supetest_. 

A continuación creamos el directorio _api.test_ y el archivo _BlogPostController.test.js_, instalamos también _jest_.

```js
lulu:backend lstabile$ npm install jest --save-dev
```

Dado que en el proyecto del BlogPost venimos trabajando con **ECMAScript Modules** (definido por _"type": "module"_ en le _package.json_) no podemos usar directamente jest tal dado que la versión que está todavía disponible el soporte para modulos esta en fase experimental. Por esta razón, en la sección _scripts_ del archivo _package.json_, la línea test la reemplazamos por la siguiente:

```js
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js --detectOpenHandles"
```

Por más información dirigirse a: [https://jestjs.io/docs/ecmascript-modules](https://jestjs.io/docs/ecmascript-modules)

Volvemos al archivo _BlogPostController.test.js_ creado anteriormente y comenzamos a escribir los tests.

```js
import supertest from 'supertest';

import {
    Index
} from '../Index.js';


let app = Index.app;
describe('Blog API', () => {
    it('GET /api/v1/blogpost --> array blogpost', () => {
        return supertest(app)
            .get('/api/v1/blogpost')
            .expect('Content-Type', /json/)
            .expect(200)
            .then(response => {
                expect(response.body).toEqual(
                    expect.objectContaining({
                        blogPosts: expect.any(Array),
                        entries_per_page: expect.any(Number),
                        page: expect.any(Number),
                        total_results: expect.any(Number),
                        filters: expect.any(Object)
                    })
                );
            });
    });
});

```

# En contextos TDD

En contextos TDD es común usar _express-generator_ de modo de obtener rápidamente un proyecto que expone una api rest básica, hacer unas pequeñas modificaciones y comenzar a escribir los test. Un ejemplo de uso se puede ver en [NodeJS Express Test-Driven API Development (TDD)](https://www.youtube.com/watch?v=M44umyYPiuo).

Arrancamos ejecutando en el directorio del proyecto el siguiente comando:

```console
lulu:api-tdd lstabile$ npx express-generator --no-view api-tdd
```

Luego instalamos en el proyecto las dependencias necesarias utilizando _npm install_ y agregamos _jest_ y _supertest_.

```console
lulu:api-tdd lstabile $ npm install
...
lulu:api-tdd lstabile $ npm install -D jest supertest
```

Finalmente agregamos al archivo _package.json_, dentro de script la siguiente línea, de modo que cada vez que el código cambie, las pruebas se ejecuten (_--watchall_). 

```js
    "test": "jest --watchAll"
```

Luego en consola ejecutamos _npm test_ y veremos que corre aunque obviamente no encuentra ningún _test_ porque todavía no hemos escrito ninguno. 

A continuación creamos un archivo que llamamos _app.test.js_ en el directorio de _app.js_ en donde definiremos un conjunto de casos de pruebas que definirán la api que desarrollaremos a posteriori. En particular veremos un ejemplo de ua _API_ de una lista de tareas pendientes (todo list). Por medio de la misma habilitamos las operaciones _CRUD_. 

```js
const supertest = require('supertest');
const app = require('./app');

describe('Todos API', () => {
  it('GET /todos --> array todos', () => {});

  it('GET /todos/id --> specific todo by Id', () => {});

  it('GET /todos/id --> 404 if not found', () => {});

  it('POST /todos --> created todo', () => {});

  it('GET /todos --> validates request body', () => {});
});
``` 

En el archivo definimos un bloque describe para agrupar las pruebas. Luego en cada una de las invocaciones _it_ recibe como parámetro la _descripción_ y el _callback_ a ejecutar la prueba. Las de arriba podría ser un punta pie inicial para el proceso TDD sencillo de una TODO List API aunque faltaría también un ejemplo para _Update_ y _Delete_. Veremos cada una a continuación:

```js
    it('GET /todos --> array todos', () => {
        return supertest(app)
            .get('/todos')
            .expect('Content-Type', /json/)
            .expect(200)
            .then(response => {
                expect(response.body).toEqual(
                    expect.arrayContaining([
                        expect.objectContaining({
                            name: expect.any(String),
                            completed: expect.any(Boolean)
                        })
                    ])
                )
            })
    });
```

En este caso se realiza la solicitud al recurso _/todos_ por medio de GET y se espera recibir una respuesta con el _Content-Type_ _/json/_ y respuesta 200. En caso de que así sea, en el bloque _then_ de la promesa de JS interrogamos el body del response para corroborar que tenga la forma del json que esperamos. Vemos que el mismo deberá ser un array de objetos cuyo campos sean _name_ de tipo _String_ y _completed_ de tipo _Boolean_.

En el segundo caso de prueba consultamos por un id específico por lo que no debemos el objeto en sí (no contenido en un array como arriba).

```js
    it('GET /todos/id --> specific todo by Id', () => {
        return supertest(app)
            .get('/todos/1')
            .expect('Content-Type', /json/)
            .expect(200)
            .then(response => {
                expect(response.body).toEqual(
                    expect.objectContaining({
                        name: expect.any(String),
                        completed: expect.any(Boolean)
                    })
                )
            })
    });
```

En el siguiente caso, al pasarle un id no válido esperamos que nos devuelva 404, not found. 

```js
    it('GET /todos/id --> 404 if not found', () => {
        return supertest(app)
            .get('/todos/9999')
            .expect(404)
    });
```

Para el caso del Create, debería devolver el objeto creado.

```js
    it('POST /todos --> created todo', () => {
        return supertest(app)
            .post('/todos')
            .send({
                name: 'ir al supermercado'
            })
            .expect('Content-Type', /json/)
            .expect(201)
            .then(response => {
                expect(response.body).toEqual(
                    expect.objectContaining({
                        name: 'ir al supermercado',
                        completed: false
                    })
                )
            });
    });
```

En primer lugar, por tratarse de una solicitud _POST_, por medio de _send_ enviamos en body de la misma la cual contiene el objeto a crearse, el cual por defecto debería estar como no completado. Debemos esperar que del lado del servidor nos devuelva un _Content-Type_ de tipo _/json/_ y código _201_ (recurso creado). Confirmado esto, en el then interrogamos el objeto retornado el cual debe tener el mismo nombre que le pasamos y el campo _completed_ en _false_. 

Luego, en nuestra última prueba chequeamos que cuando le pasemos en un post, el name de tipo int, el mismo devuelva 422. 

```js
    it('GET /todos --> validates request body', () => {
        return supertest(app)
            .post('/todos')
            .send({
                name: 23
            })
            .expect(422);
    });
```

Una vez implementados las pruebas, pasamos a implementar el sistema. En primer lugar lo que vamos a hacer es definir un _route_ para el recurso _todos_ por lo que dentro del directorio _routes_ creamos un archivo _todos.json_ con el siguiente código que por ahora es exactamente igual a _users.js_.

```js
var express = require('express');
var router = express.Router();

router.get('/', function(req, res, next) {
  res.send('respond with a resource');
});

module.exports = router;
```

En el archivo _app.js_ registramos el _route_ _todos_ por medio del código de abajo. Podríamos borrar el registro de _/users_ dado que no lo vamos a usar: 

```js
...
var todosRouter = require('./routes/todos');
...

...
app.use('/todos', todosRouter);
...
```

Volviendo a todos.js, agregamos un array que contendrá los datos de ejemplo a ser devueltos y el siguiente código que explicaremos abajo.

```js
var express = require('express');
var router = express.Router();

const todos = [{ id: 1, name: 'Hacer algo', completed: false }];

router.get('/', function (req, res, next) {
    res.json(todos);
});

module.exports = router;
```

En este caso, al agregar el array y devolver el _GET_ de _/todos_ _res.json_ estamos enviando Content-Type formato JSON y el array tal cual como lo require el primer test.

A continuación mostramos el código al realizar un _GET_ a un recurso _todos_ por id:

```js
var createError = require('http-errors');
...
router.get('/:id', function (req, res, next) {
    const foundTodo = todos.find((todo) => todo.id === Number(req.params.id));
    
    if (!foundTodo) { 
        return next(createError(404, 'Not Found '));
    }

    res.json(foundTodo);
});
```

Para manejar los errores http instalamos el paquete _http-errors_ el cual importamos también con el nombre _createError_. La instalación la realizamos por medio de _npm install_ tal como mostramos abajo.

```console
lulu:api-tdd lstabile$ install http-errors
```

Finalmente agregamos la implementación de _POST_ recurso _/todos_

```js
router.post('/', function (req, res, next) {
    const { body } = req;

    if (typeof body.name !== 'string') { 
        return next(createError(422, 'Validation error'));
    }

    const newTodo = {
        id: todos.length + 1,
        name: body.name,
        completed: false
    };

    todos.push(newTodo);

    return res.status(201).json(newTodo);
})
```

El archivo todos.js queda como mostramos a continuación:

```js
var express = require('express');
var createError = require('http-errors');
var router = express.Router();

const todos = [{ id: 1, name: 'Hacer algo', completed: false }];

// /todos
router.get('/', function (req, res, next) {
    res.json(todos);
});

router.get('/:id', function (req, res, next) {
    const foundTodo = todos.find((todo) => todo.id === Number(req.params.id));
    
    if (!foundTodo) { 
        return next(createError(404, 'Not Found '));
    }

    res.json(foundTodo);
});

router.post('/', function (req, res, next) {
    const { body } = req;

    if (typeof body.name !== 'string') { 
        return next(createError(422, 'Validation error'));
    }

    const newTodo = {
        id: todos.length + 1,
        name: body.name,
        completed: false
    };

    todos.push(newTodo);

    return res.status(201).json(newTodo);
})

module.exports = router;

```

Una vez pasado los test, los cuales están corriendo con _npm test_, podemos levantar el servidor con _npm start_ e invocarlos utilizando por ejemplo insomnia. 

## Fuente: 

* https://www.youtube.com/watch?v=M44umyYPiuo
* https://github.com/visionmedia/supertest

