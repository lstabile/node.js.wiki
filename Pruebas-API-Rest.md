# Motivación e instalación

En el contexto de TDD (Test Driven Development) se utilizan varias herramientas de automatización de pruebas. A saber, en ese contexto muchos equipos de desarrollo inician implementando una batería de casos de pruebas y luego, mediante iteraciones de desarrollo y refactoring se va construyendo el sistema. En esta sección utilizamos _supertest_ ([https://github.com/visionmedia/supertest](https://github.com/visionmedia/supertest)) el cual proveé una capa de abstracción para las solicitudes HTTP. Aunque en general se usa en un proceso TDD, nuestro objetivo es automatizar las pruebas del servidor de Backend desarrollado hasta el momento. La idea es tenerlas automatizadas para realizar previo a las liberaciones pruebas de regresión. 

Para instalar _supertest_ vamos al directorio del proyecto y ejecutamos el siguiente comando:

```console
lulu:backend lstabile$ npm install supertest --save-dev
```
