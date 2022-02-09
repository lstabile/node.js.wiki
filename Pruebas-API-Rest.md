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

    it('POST /api/v1/blogpost --> Created blogpost', () => {
        return supertest(app)
            .post('/api/v1/blogpost')
            .send({
                title: 'title2',
                body: 'body2'
            })
            .expect('Content-Type', /json/)
            .expect(201)
            .then(response => {
                expect(response.body).toEqual(
                    expect.objectContaining({
                        status: 'success',
                        blogPost: expect.objectContaining({
                            title: 'title2',
                            body: 'body2'
                        })
                    })
                );
            });
    });
});
```
