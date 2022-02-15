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

# Set de pruebas

Volvemos al archivo _BlogPostController.test.js_ creado anteriormente y comenzamos a escribir los tests. Tomamos como referencia [https://github.com/visionmedia/supertest](https://github.com/visionmedia/supertest), utilizando async/await. En primer lugar importamos las dependencias _supertest_ e _Index_. Dentro de describe incorporamos el set de pruebas que estará formado por los siguientes métodos:

```js
import supertest from 'supertest';

import {
    Index
} from '../Index.js';


let app = Index.app;

describe('Blog API', () => {
    it('POST /api/v1/blogpost --> Blogpost creado',
        async function () {
    });

    it('GET /api/v1/blogpost --> Objeto para paginar con array de blogpost',
        async function () {
    });

    it('GET /api/v1/blogpost --> Objeto para paginar con array de blogpost conteniendo el recientemente creado BlogPost',
        async function () {
    });

    it('GET /api/v1/blogpost --> Objeto para paginar con array de blogpost vacio',
        async function () {
    });

    it('GET /api/v1/blogpost/id --> BlogPost con el id especificado',
        async function () {
    });

    it('GET /api/v1/blogpost/id --> 404, ID not found',
        async function () {
    });

    it('PUT /api/v1/blogpost --> BlogPost modificado',
        async function () {
    });

    it('DELETE /api/v1/blogpost --> Objeto con status: success',
        async function () {
    });
});
```

En primer lugar probaremos crear un _BlogPost_ por medio de _POST_; como resultado deberá devolver el _BlogPost_ recién creado. A continuación probamos obtener información por medio de _GET_. El primero deberá devolver todos los _BlogPost_ almacenados (al recibir el  filtro vacío) de así como uno que filtre por título que devuelva el recientemente creado. Luego otro que recibirá un título que no existe y por ende deberá devolver vacío. 

A continuación dos _GET_ más que solicitan el recurso por id; uno que exista (el recientemente creado) y otro que no exista. Para finalizar probamos una modificación con _PUT_ y una eliminación con _DELETE_. 

## Prueba 1 - Crear un _blogPost_

En primer lugar, por medio de _supertest(app)_ enviamos un _POST_  al recurso _/api/v1/blogpost_ y utilizando _send_ enviamos el contenido obligatorio del _BlogPost_. La invocación la realizamos con _await_ y almacenamos el resultado en la constante _response_ que luego analizamos con expect si cumple lo esperado. En primer lugar chequeamos que devuelva un _JSON_, y el código _HTTP_ de respuesta es 201. Luego chequeamos los atributos title y body del objeto que devuelve para verificar que efectivamente sea el que creamos. También chequeamos que el atributo _id exista de forma de asegurarnos que la misma se guardó en la base de datos. 

```js
    it('POST /api/v1/blogpost --> Blogpost creado',
        async function () {
        const response = await supertest(app)
            .post('/api/v1/blogpost')
            .send({
                title: 'Titulo de ejemplo',
                body: 'Cuerpo de ejemplo'
        });

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(201);
        expect(response.body).toEqual(
            expect.objectContaining({
                status: 'success',
                blogPost: expect.objectContaining({
                    _id: expect.any(String),
                    title: 'Titulo de ejemplo',
                    body: 'Cuerpo de ejemplo'
                })
            })
        );
    });
```

## Prueba 2 - Obtener listado de _blogPost_ sin filtro

Al igual que antes, por medio de supertest(app) invocamos _GET_ al recurso _/api/v1/blogpost_. A continuación chequeamos que lo devuelto sea un json, que el código haya sido 200 y que el objeto devuelto sea una estructura paginable con la colección blogPosts, información referente al paginado (entries_per_page, page, total_results) y los filtros que se aplicaron para obtener ese resultado.

```js
    it('GET /api/v1/blogpost --> Objeto para paginar con array de blogpost',
        async function () {

        const response = await supertest(app)
            .get('/api/v1/blogpost');

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(200);
        expect(response.body).toEqual(
            expect.objectContaining({
                blogPosts: expect.arrayContaining([
                    expect.objectContaining({
                        title: expect.any(String),
                        body: expect.any(String)
                    })
                ]),
                entries_per_page: expect.any(Number),
                page: expect.any(Number),
                total_results: expect.any(Number),
                filters: expect.any(Object)
            })
        );
    });
```

## Prueba 3 - Obtener listado de _blogPost_ con filtro

En esta prueba le pasamos como parámetro al _GET_ _title=titulo_ con el objetivo de que nos devuelva el _BlogPost_ creado en la _Prueba 1_. 

```js
    it('GET /api/v1/blogpost --> Objeto para paginar con array de blogpost conteniendo el recientemente creado BlogPost',
        async function () {
            const response = await supertest(app)
                .get('/api/v1/blogpost?title=titulo');

            expect(response.headers['content-type']).toMatch(/json/);
            expect(response.status).toEqual(200);
            expect(response.body).toEqual(
                expect.objectContaining({
                    blogPosts: expect.arrayContaining([
                        expect.objectContaining({
                            title: expect.any(String),
                            body: expect.any(String)
                        })
                    ]),
                    entries_per_page: expect.any(Number),
                    page: expect.any(Number),
                    total_results: expect.any(Number),
                    filters: expect.any(Object)
                })
            );
    });
```

## Prueba 4 - Obtener listado de _blogPost_ con filtro (2)

En esta prueba le pasamos como filtro _title=cualquiercosa_ con el objetivo de que devuelva la colección blogPosts vacío. 

```js
    it('GET /api/v1/blogpost --> Objeto para paginar con array de blogpost vacio',
        async function () {
        const response = await supertest(app)
            .get('/api/v1/blogpost?title=cualquiercosa');

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(200);
        expect(response.body).toEqual(
            expect.objectContaining({
                blogPosts: [],
                entries_per_page: expect.any(Number),
                page: 0,
                total_results: 0,
                filters: expect.any(Object)
            })
        );
    });
```

## Prueba 5 - Obtener _blogPost_ por Id

El objetivo de esta prueba es obtener el _blogPost_ que tenga el id especificado en la url. Lo que hacemos entonces es en primer lugar, por medio de la consulta de filtros, obtener el id de uno y luego consultar por el recurso en cuestión. Finalmente chequeamos que efectivamente sea el _blogPost_ que consultamos por lo que chequeamos el id.

```js
    it('GET /api/v1/blogpost/id --> BlogPost con el id especificado',
        async function () {

            let response = await supertest(app)
                .get('/api/v1/blogpost?title=titulo')
                .set('Accept', 'application/json');

            expect(response.headers['content-type']).toMatch(/json/);
            expect(response.status).toEqual(200);
            expect(response.body).toEqual(
                expect.objectContaining({
                    blogPosts: expect.arrayContaining([
                        expect.objectContaining({
                            title: expect.any(String),
                            body: expect.any(String)
                        })
                    ]),
                    entries_per_page: expect.any(Number),
                    page: expect.any(Number),
                    total_results: expect.any(Number),
                    filters: expect.any(Object)
                })
            );

            const blogPostId = response.body.blogPosts[0]._id;

            response = await supertest(app)
                .get('/api/v1/blogpost' + '/' + blogPostId);

            expect(response.headers['content-type']).toMatch(/json/);
            expect(response.status).toEqual(200);
            expect(response.body).toEqual(
                expect.objectContaining({
                    _id: blogPostId
                })
            );
        });
```

## Prueba 6 - Obtener _blogPost_ por Id (2)

El objetivo de esa prueba es chequear que efectivamente la api devuelva 404 cuando le pasamos un id que no está en el sistema.

```js
    it('GET /api/v1/blogpost/id --> 404, ID not found',
        async function () {

        const response = await supertest(app)
            .get('/api/v1/blogpost/1');

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(404);
    });
```

## Prueba 7 - Modificar _blogPost_ por Id

El objetivo de esta prueba es modificar el objeto creado en la Prueba 1. Lo que hacemos es consultarlo por el título y luego invocamos _PUT_ al recurso _/api/v1/blogpost_ con el _Id_ obtenido anteriormente. 

```js
    it('PUT /api/v1/blogpost --> BlogPost modificado',
        async function () {

        let response = await supertest(app)
            .get('/api/v1/blogpost?title=titulo')
            .set('Accept', 'application/json');

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(200);
        expect(response.body).toEqual(
            expect.objectContaining({
                blogPosts: expect.arrayContaining([
                    expect.objectContaining({
                        title: expect.any(String),
                        body: expect.any(String)
                    })
                ]),
                entries_per_page: expect.any(Number),
                page: expect.any(Number),
                total_results: expect.any(Number),
                filters: expect.any(Object)
            })
        );

        const blogPostId = response.body.blogPosts[0]._id;

        response = await supertest(app)
            .put('/api/v1/blogpost')
            .send({
                _id: blogPostId,
                title: 'Titulo Modificado'
            });

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(200);
        expect(response.body).toEqual(
            expect.objectContaining({
                status: 'success'
            })
        );
    });
```

## Prueba 8 - Eliminar _blogPost_ por Id

Finalmente el objetivo de esta prueba es eliminar el _blogPost_ creado inicialmente. Para eso obtenemos el identificador consultando por el título modificado en la Prueba 7. Con ese _id_ enviamos _DELETE_ al recurso _/api/v1/blogpost_. 

```js
    it('DELETE /api/v1/blogpost --> Objeto con status: success',
        async function () {

        let response = await supertest(app)
            .get('/api/v1/blogpost?title=Modificado')
            .set('Accept', 'application/json');

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(200);
        expect(response.body).toEqual(
            expect.objectContaining({
                blogPosts: expect.arrayContaining([
                    expect.objectContaining({
                        title: expect.any(String),
                        body: expect.any(String)
                    })
                ]),
                entries_per_page: expect.any(Number),
                page: expect.any(Number),
                total_results: expect.any(Number),
                filters: expect.any(Object)
            })
        );

        const blogPostId = response.body.blogPosts[0]._id;

        response = await supertest(app)
            .delete('/api/v1/blogpost')
            .send({
                _id: blogPostId
            });

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(200);
        expect(response.body).toEqual(
            expect.objectContaining({
                status: 'success'
            })
        );
    });
```