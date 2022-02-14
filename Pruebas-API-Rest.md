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
                    title: 'Titulo de ejemplo',
                    body: 'Cuerpo de ejemplo'
                })
            })
        );
    });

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

    it('GET /api/v1/blogpost/id --> 404, ID not found',
        async function () {

        const response = await supertest(app)
            .get('/api/v1/blogpost/1');

        expect(response.headers['content-type']).toMatch(/json/);
        expect(response.status).toEqual(404);
    });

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
});
```
