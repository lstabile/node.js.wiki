# Configuración del entorno

En primer lugar creamos un directorio con el nombre _blog_ y dentro de él creamos otro directorio llamado _backend_. Dentro del directorio backend iniciamos un proyecto node con el comando _npm init_. Elegimos como entry point _Index.js_.

```console
lulu:~ lstabile$ mkdir blog
lulu:blog lstabile$ cd blog
lulu:blog lstabile$ mkdir backend
lulu:backend lstabile$ cd backend
lulu:backend lstabile$ npm init
```

A continuación instalamos las siguientes dependencias:

```console
lulu:backend lstabile$ npm install express cors mongodb dotenv
```

A modo de resumen: 
* _Express_ es un framework que actúa como una capa liviana sobre el servidor web de _Node.js_ haciendo más sencillo para el desarrollador. Básicamente simplifica las APIs de _Node.js_, agrega características útiles, ayuda a organizar las funcionalidades de la aplicación con _middlewares_ y _routing_ entre otros.
* _CORS_ (Cross-Origin Resource Sharing) Sabemos que por defecto los navegadores modernos no permiten a los clientes frontend hablar con APIs REST. Los mismos bloquean las solicitudes enviadas desde los clientes a los servidores como mecanismo de seguridad permitiéndole dialogar únicamente con su con su propio servidor. CORS es un mecanismo que usa headers HTTP adicionales para darle al navegador de una aplicación corriendo en un origen acceso a ciertos recursos de un origen diferente. El _cors_ que estamos instalando proveé un _middleware_ de _Express_ que puede habilitar _CORS_ con diferentes opciones de modo que pude tomar la conexiones correctas en la red. 
* La dependencia _MongoDB_ nos permite interactuar con nuestra base de datos MongoDB.
* _dotenv_ carga variables de entorno desde el archivo _process.env_ en lugar de que tengamos que setearlas en nuestra máquina de desarrollo.

A los efectos de facilitar el desarrollo y no tener que estar bajando y subiendo el servidor a mano, instalaremos a continuación un paquete llamado _nodemon_. Con la opción -g dejamos _nodemon_ instalado globalmente en nuestro path.

```console
lulu:backend lstabile$ npm install -g nodemon
```

También podríamos haberlo instalado con la opción --save-dev a los efectos de guardar la dependencia en el archivo _package.json_ y que solo esté disponible para desarrollo. 

El siguiente paso, dado que usaremos sentencias de import de ES6 (en lugar de _require_), debemos agregar la siguiente línea en el archivo _package.json_: "type": "module", debajo de la línea "main": "Index.js",. Quedaría como vemos a continuación:

```js
{
  "name": "backend",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "type": "module",
...
```

A continuación creamos el archivo Index.js con el siguiente código:

```js
import express from 'express';
import cors from 'cors';
import BlogPostRoute from './api/BlogPostRoute.js';

class Index {
  static app = express();
  static router = express.Router();

  static main() {
    Index.setUpServer();
  }

  static setUpServer() {
    Index.app.use(cors());
    Index.app.use(express.json());

    Index.app.use('/api/v1/blogPost', BlogPostRoute.configRoutes(Index.router));
    Index.app.use('*', (req, res) => {
      res.status(404).json({error: 'not found'});
    });
  }
}

Index.main();
```

En primer lugar realizamos los imports (utilizando ES6) de _express_ y _cors_. También importamos un archivo llamado BlogPostRoute.js que implementaremos luego para almacenar las routes. A continuación creamos la clase _Index_, la cual es el _entry point_ de la aplicación. 

Dentro de la clase Index, el atributo estático _app_ crea nuestro servidor por medio de _express()_ y el atributo estático router proveé acceso a las routers de express. El método _main()_ define el flujo de ejecución de la aplicación. Por ahora solo invocamos otro método llamado _setUpServer()_. 

_setUpServer_ configura la ejecución del servidor. En él agregamos los middlewares de _cors_ y _express.json_ (middleware de parseo de json que permite al servidor leer y aceptar _JSON_ en el _body_ del _request_) en primer lugar. Middlewares son funciones que _Express_ ejecuta en el medio, después de que llega el _request_ y antes de devolver el _response_. Estos middlewares se registran por medio de la función _use_de nuestro atributo app que es de tipo _express_.

Luego especificamos las routes iniciales, a saber, '/api/v1/blogPost' y '*'. Por convención las urls de las APIs comienzan con '/api/<número de versión>'. Finalmente invocamos el método estático de la clase Index.

### Almacenando variables de entorno y conexión con la base de datos

Antes de conectar con la base de datos crearemos un archivo _.env_ para almacenar las variables de entorno. Este será donde almacenaremos la URI de la base de datos. La URI la podemos obtener desde la aplicación Compass si lo levantamos local o desde MongoDB Atlas si está en la nube. En el archivo colocamos lo siguiente:

```
BLOG_DB_URI=mongodb://127.0.0.1/blog
BLOG_NS=blog
PORT=5000
```

Con la información en el archivo _.env_, agregamos el siguiente código en el archivo Index.js. 

```js
import express from 'express';
import cors from 'cors';
import BlogPostRoute from './api/BlogPostRoute.js';
import dotenv from 'dotenv';
import mongodb from 'mongodb';

class Index {
  static app = express();
  static router = express.Router();

  static main() {
    dotenv.config();
    Index.setUpServer();
    Index.setUpDatabase();
  }

  static setUpServer() {
    Index.app.use(cors());
    Index.app.use(express.json());

    Index.app.use('/api/v1/blogPost', BlogPostRoute.configRoutes(Index.router));
    Index.app.use('*', (req, res) => {
      res.status(404).json({error: 'not found'});
    });
  }

  static async setUpDatabase() {
    const client = new mongodb.MongoClient(process.env.BLOG_DB_URI, {useNewUrlParser: true, useUnifiedTopology: true});
    const port = process.env.PORT || 8000;
    try {
      await client.connect();
      Index.app.listen(port, () => {
        console.log(`server is running on port: ${port}`);
      });
    } catch (e) {
      console.error();
      process.exit(-1);
    }
  }
}

Index.main();
```

En primer lugar importamos _mongoDB_ para acceder a nuestra base de datos y _dotenv_ para acceder a las variables de entorno. A continuación agregamos _dotenv.config()_ para obtener del archivo _.env_ las variables de entorno. 

Para acceder a la base de datos creamos un método estático, asincrónico _setUpDatabase()_. En la asignación de la variable _port_ intentamos cargar el valor de la variable de entorno. En caso de que no podamos acceder o que la misma no exista, usará un puerto por defecto (8000). En el bloque _try_ llamamos a _client.connect()_ para conectarnos con la base de datos. La función devuelve una promesa. Usamos la palabra reservada _await_ para indicar que bloquearemos la ejecución hasta que la operación haya completado. 

Luego de establecida la conexión con la base de datos, levantamos el servidor con:

```js
      Index.app.listen(port, () => {
        console.log('server is running on port: ${port}')
      });
```

La función de callback enviada en el segundo parámetro ejecutará una vez que el servidor comience a escuchar en ese puerto. 

### Creando nuestra primera route

En la carpeta backend creamos un nuevo directorio llamado _api_ y en el creamos un archivo llamado _ BlogPostRoute.js_, el cual ya hemos referenciado desde _Index.js_. Escribimos el siguiente código en él.

```js
export default class BlogPostRoute {
  static configRoutes(router) {
    router.route('/').get((req, res) => res.send('hello world'));
    return router;
  }
}
```

_BlogPostRoute.js_ tendrá las distintas rutas donde se puede ir. Por ahora solo vamos a tener la ruta a '/' como ejemplo. El método estático _configRoutes(router)_ utiliza _router_ de express definidas en Index.js para agregar rutas a _express_. Si nos dirigimos a _localhost:8000/api/v1/blogPost_ deberíamos obtener la respuesta _'hello world'_. Esto es porque en _Index.js_ nosotros importamos BlogPostRoute.js y especificamos lo siguiente:

```js
Index.app.use('/api/v1/blogPost', BlogPostRoute.configRoutes(Index.router));
```

Por lo que todas las rutas definidas en _BlogPostRoute.js_ comenzarán con _'/api/v1/blogPost'_. 

### Corriendo la aplicación

Levantamos la aplicación por medio de _nodemon start_ desde consola. Deberíamos ver lo siguiente en consola:

```console
lulu:backend lstabile$ nodemon start
[nodemon] 2.0.15
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node start index.js`
server is running on port: 5000
```

Recordar que en caso de que estemos usando el servidor de base de datos local, el mismo debe estar levantado. Lo levantamos con el siguiente comando desde una consola:

```console
lulu:~ lstabile$ mongod --config /usr/local/etc/mongod.conf
```

Finalmente yendo a la url _http://localhost:5000/api/v1/blogPost_ deberíamos ver el mensaje de 'helio world'. En caso de introducir otra url debería retornarnos el _JSON_ {"error":"not found"}, el cual es devuelto por la route:

```js
Index.app.use('*', (req, res) => {
  res.status(404).json({error: 'not found'});
});
```

## Creando el objeto de acceso a los datos (_BlogPostDao_)

A continuación vamos a implementar el objeto de acceso a los datos en nuestra base de datos. Creamos para ello un directorio a dentro de la carpeta _backend_ llamado _dao_ (data access object) y en él un archivo con nombre _BlogPostDao.js_ con el siguiente código.

```js
export default class BlogPostDao {
  static blogPosts;

  static async injectDB(conn) {
    if (BlogPostDao.blogPosts) {
      return;
    }

    try {
      BlogPostDao.blogPosts = await conn.db(process.env.BLOG_NS).collection('blogPosts');
    } catch (e) {
      console.log(`no fue posible conectarse en BlogPostDao: ${e}`);
    }
  }
}
```

En el archivo exportamos la clase BlogPostDao la cual contiene el método asincrónico y estático _injectDB_. Este método es ejecutado cuando el servidor levanta y proveé una referencia a la colección de la base de datos _blogPosts_. En caso de fallar el acceso a la base, la excepción enviada es capturada en el bloque _catch_.

### Obteniendo los documentos BlogPost

A continuación definimos el método para obtener todos los _posts_ de la colección _BlogPosts_. Agregamos a la clase _BlogPostDao_ el método _getBlogPosts_.

```js
static async getBlogPosts({
  filters: null,
  page: 0,
  blogPostsPerPage: 20} = {}) {

  let query;
  if (filters) {
    if ('title' in filters) {
      query = {$text: {$search:filters.title}};
    }
  }

  let cursor;
  try {
    cursor = await BlogPostDao.blogPosts
      .find(query)
      .limit(blogPostsPerPage)
      .skip(blogPostsPerPage*page);

    const blogPostList = await cursor.toArray();
    const totalNumBlogPosts = await BlogPostDao
      .blogPosts
      .countDocuments(query);

    return {blogPostList, totalNumBlogPosts};
  } catch (e) {
    console.error(`No se pudo invocar el comando find, ${e}`);
    return {blogPostList: [], totalNumBlogPosts: 0};
  }
}
```

El método _getBlogPosts_ acepta como parámetro un filtro (objeto _filters_). Por defecto no se aplica ninguno, simplemente devuelve los resultados a partir de la página 0 y un máximo de 20. Luego, con el objeto _filters_ construimos el objeto _query_, el cual será vacío en caso de que no se especifique ningún filtro. En caso de que el filtro contenga el texto _'title'_, usamos el operador _$text_ junto con el operador _$search_ para buscar entre los títulos el texto indicado por el cliente. _$text_ permite consultar usando múltiples palabras separadas por espacios (actúa como un _OR_ lógico). *Importante:* Luego tendremos que especificar en nuestro manejado de base de datos que queremos habilitar la búsqueda de textos en el campo _title_. Lo veremos luego.

Las consultas en MongoDB son muy poderosas. Si quisiéramos consultar por una igualdad podríamos asignar al objeto _query_ lo siguiente:

```js
query = {author: {$eq: filters.author}};
```

Volviendo al código, lo que hacemos a continuación es buscar todos los documentos que cumplan con nuestra búsqueda asignándolos a un objeto _cursor_. Si hay algún error, simplemente devolvemos una lista vacía y la cantidad de documentos igual a 0. Uno se podría estar preguntando para qué necesitamos un cursor. Dado que nuestra consulta potencialmente podría traer muchísimos documentos, un cursor trae estos documentos en lotes reduciendo así por un lado el uso de memoria y por otro el de ancho de banda en la red. Los cursores son totalmente configurables. Por ejemplo nosotros estamos usando el método _limit_ para limitar la cantidad de documentos devueltos por el método _getBlogPosts_. Usado junto con _skip_ nos permitirá la implementación de paginación desde el cliente. 

Finalmente contamos la cantidad de documentos obtenidos en la consulta y retornamos. Debemos hacerlo aparte porque la primera consulta está limitada por el método _limit_.

Finalmente para inicializar BlogPostDao agregamos en el archivo _Index.js_ el _import BlogPostDao from './dao/BlogPostDao.js'_ y en el método _setUpDatabase_ agregamos _await BlogPostDao.injectDB(client);_ para obtener la referencia a la colección _BlogPosts_, justo después de que la conexión a la base de datos quede establecida. 

```js
import express from 'express';
import cors from 'cors';
import BlogPostRoute from './api/BlogPostRoute.js';
import dotenv from 'dotenv';
import mongodb from 'mongodb';
import BlogPostDao from './dao/BlogPostDao.js';

class Index {
    static app = express();
    static router = express.Router();

    static main() {
        dotenv.config();
        Index.setUpServer();
        Index.setUpDatabase();
    }

    static setUpServer() {
        Index.app.use(cors());
        Index.app.use(express.json());

        Index.app.use('/api/v1/blogPost', BlogPostRoute.configRoutes(Index.router));
        Index.app.use('*', (req, res) => {
            res.status(404).json({
                error: 'not found'
            });
        });
    }

    static async setUpDatabase() {
        const client = new mongodb.MongoClient(process.env.BLOG_DB_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true
        });
        const port = process.env.PORT || 8000;
        try {
            await client.connect();
            await BlogPostDao.injectDB(client);

            Index.app.listen(port, () => {
                console.log(`server is running on port: ${port}`);
            });
        } catch (e) {
            console.error();
            process.exit(-1);
        }
    }
}

Index.main();
```

## Creando el Controlador (_BlogPostController_)

A continuación vamos a crear un controlador para los documentos _BlogPost_ de modo que el archivo _route_ lo use para acceder a los datos por medio del _dao_. En el directorio _api_ creamos un archivo BlogPostController.js con el siguiente código:

```js
import BlogPostDao from '../dao/BlogPostDao.js';

export default class BlogPostController {
  static async apiGetBlogPost(req, res, next) {
    const blogPostsPerPage = req.query.blogPostPerPage? parseInt(req.query.blogPostPerPage) : 20;
    const page = req.query.page ? parseInt(req.query.page): 0;
    
    const filters = {};
    if (req.query.title) {
      filters.title = req.query.title;
    }

    const {blogPostList, totalNumBlogPosts} = await BlogPostDao.getBlogPosts(
      {filters, page, blogPostsPerPage}
    );

    const response = {
      blogPosts: blogPostList,
      page,
      filters,
      entries_per_page: blogPostsPerPage,
      total_results:  totalNumBlogPosts
    };

    res.json(response);
  }
}
```

En primer lugar importamos la clase de acceso a la base de datos para los documentos _BlogPost_. Cuando _apiGetBlogPosts_ is llamado desde una URL, habrá un _string_ en el campo _query_ del objeto _request_ donde ciertos filtros pueden ser especificados y pasados a través de pares (key, value). Por ejemplo: _http://127.0.0.1:5000/api/v1/blogpost?title=mascotas&blogPostsPerPage=15&page=0_. _req.query_ devolverá el siguiente objeto:

```js
{
  title: "mascotas",
  blogPostsPerPage: "15",
  page: "0"
}
``` 

Uno de los parámetros de _req.query_ es blogPostsPerPage el cual chequeamos si existe. En caso de que exista lo que hacemos es pasearlo como un entero. En otro caso lo seteamos en 20. Hacemos algo similar con el parámetro _page_. A continuación iniciamos a vacío el parámetro _filters_ y lo completamos según lo recibido en el parámetro _title_ del _request.query_. La gracia de manejarlo así es para que sea posible agregar más filtros filtros a futuro; por ejemplo autor o fecha de publicación, etc.

A continuación invocamos al método _getBlogPosts_ de la clase BlogPostDao. Con lo devuelto construimos el _JSON_ a devolver al cliente.

Solo resta aplicarlo a nuestro _route_. Vamos al archivo _BlogPostRoute.js_, importamos el controlador BlogPostController y reemplazamos la línea:

```js
router.route('/').get((req, res) => res.send('hello world'));
```

por la siguiente:

```js
router.route('/').get(MoviesController.apiGetMovies);
```

Al final el archivo debe quedar como el que vemos a continuación:

```js
import BlogPostController from "./BlogPostController.js";

export default class BlogPostRoute {
    static configRoutes(router) {
        router.route('/').get(BlogPostController.apiGetBlogPost);
        return router;
    }
}
```

De modo que cada vez que hay un request para la URL _http://127.0.0.1:5000/api/v1/blogpost/_ se invoque al método _BlogPostController.apiGetBlogPosts_. Dado que por ahora no hemos ingresado datos en la base, la respuesta será:

```js
{
	"blogPosts": [],
	"page": 0,
	"filters": {},
	"entries_per_page": 20,
	"total_results": 0
}
```

Para que las búsquedas por el campo _'title'_ funcionen debemos agregar como índice el mismo en MongoDB lo cual veremos más adelante.(*)


### Alta, baja y modificación de BlogPosts

A continuación crearemos _routes_ para _post_, _put_ y _delete_. _Post_ es para crear un BlogPost, _put_ es para editarlo y _delete_ es para eliminarlo. En el archivo _BlogPostRoute.js_ agregamos en la sentencia  _router.route('/').get(BlogPostController.apiGetBlogPost);_ las acciones _post_, _put_ y delete respectivamente quedando el archivo como vemos a continuación:

```js
import BlogPostController from "./BlogPostController.js";

export default class BlogPostRoute {
    static configRoutes(router) {
        router
            .route('/')
            .get(BlogPostController.apiGetBlogPost)
            .post(BlogPostController.apiCreateBlogPost)
            .put(BlogPostController.apiUpdateBlogPost)
            .delete(BlogPostController.apiDeleteBlogPost);

        return router;
    }
}
```

De esta forma estamos indicando que según la acción que reciba del _request_ hacia el recurso _'/api/v1/blogpost'_ + _'/'_ estaremos invocando su respectivo método en el controlador _BlogPostController_. 

A continuación agregamos cada uno de los métodos _apiCreateBlogPost_, _apiUpdateBlogPost_ y _apiDeleteBlogPost_ al controlador. Arrancamos por el primero:

```js
        static async apiGetBlogPost(req, res, next) {
        const blogPostsPerPage = req.query.blogPostPerPage ? parseInt(req.query.blogPostPerPage) : 20;
        const page = req.query.page ? parseInt(req.query.page) : 0;

        const filters = {};
        if (req.query.title) {
            filters.title = req.query.title;
        }

        const {
            blogPostList,
            totalNumBlogPosts
        } = await BlogPostDao.getBlogPosts({
            filters,
            page,
            blogPostsPerPage
        });

        const response = {
            blogPosts: blogPostList,
            page,
            filters,
            entries_per_page: blogPostsPerPage,
            total_results: totalNumBlogPosts
        };

        res.json(response);
    }

    static async apiCreateBlogPost(req, res, next) {
        try {

            const blogPost = req.body;
            const date = new Date();

            const blogPostResponse = await BlogPostDao.addBlogPost(blogPost, date);

            res.status(201).json({
                status: 'success',
                blogPost: blogPostResponse
            });
        } catch (e) {
            res.status(500).json({
                status: 'error',
                message: e.message
            });
        }
    }
```

En primer lugar obtenemos los datos del _body_ de la solicitud (_req.body_). Recordar que para el _get_ lo obtuvimos del _query_ de la misma. La diferencia esta en que para los _post_ los datos se envían en el body de la solicitud y para el _get_ en la misma _url_. Luego lo que hacemos es enviar la información a la capa de acceso a datos haciendo uso de la operación _BlogPostDao.addBlogPost_ que aún no hemos implementado. En caso de éxito devuelve un json con el campo _status_ con el valor _success_ y en caso contrario con _status_ igual a 500. 

El siguiente método a agregar al controlador es _apiUpdateBlogPost_ cuyo código vemos a continuación:

```js
    static async apiUpdateBlogPost(req, res, next) {
        try {

            const blogPostId = req.body._id;
            const { blogPost } = req.body;

            const date = new Date();

            const blogPostResponse = await BlogPostDao.updateBlogPost(blogPostId, blogPost, date);
            const { error } = blogPostResponse;

            if (error) { 
                res.status.json({ error });
            }

            if (blogPostResponse === 0) { 
                throw new Error('No fue posible actualizar el BlogPost');
            }

            res.json({ status: 'success' });

        } catch (e) {
            res.status(500).json({ error: e.message });
        }
    }
```

Al igual que en el método _apiCreateBlogPost_, obtenemos los los datos relevantes del _body_ del objeto _request_. Luego invocamos de la clase de acceso a datos el método _BlogPostDao.update(blogPostId, blogPost, date)_. Esta operación devuelve un documento _ blogPostResponse_ el cual contiene la propiedad _modifiedCount_ conteniendo la cantidad de documentos modificados el cual chequeamos para asegurarnos que efectivamente se actualizó el documento.

El último método a agregar al controlador es _apiDeleteBlogPost_ cuyo código vemos a continuación:

```js
    static async apiDeleteBlogPost(req, res, next) { 
        try {
            const blogPostId = req.body._id;

            console.log('apiDeleteBlogPost', req.body);
            const BlogPostResponse = await BlogPostDao.deleteBlogPost(blogPostId);

            res.json({ status: 'success' })
        } catch (e) { 
            res.status(500).json({error: e.message})
        }
    }
```

Al igual que antes obtenemos la información del _body_ del _request_ e invocamos el correspondiente método en la clase de acceso a datos. Solo resta agregar los métodos en esta clase (_BlogPostDao_). Editamos el archivo BlogPostDao.js y agregamos los siguiente métodos:

```js
    static async addBlogPost(blogPost, date) {
        try {
            const blogPostDoc = {
                title: blogPost.title,
                body: blogPost.body,
                createdDate: date
            };

            return await BlogPostDao.blogPosts.insertOne(blogPostDoc);
        } catch (e) {
            console.error(`No fue posible agregar el blogPost: ${e}`);

            throw new Error(e.message);
        }

    }

    static async updateBlogPost(blogPostId, blogPost, date) {
        try {
            const updateResponse = await BlogPostDao.blogPosts.updateOne({
                _id: BlogPostDao.ObjectId(blogPostId)
            }, {
                $set: {
                    title: blogPost.title,
                    body: blogPost.body,
                    updatedDate: date
                }
            });

            return updateResponse;
        } catch (e) {
            console.error(`No fue posible actualizar el BlogPost: ${e}`);

            throw new Error(e.message);
        }
    }

    static async deleteBlogPost(blogPostId) {
        try {
            const deleteResponse = await BlogPostDao.blogPosts.deleteOne({
                _id: BlogPostDao.ObjectId(blogPostId)
            });
        } catch (e) {
            console.error(`No fue posible eliminar el BlogPost: ${e}`);
            
            throw new Error(e.message);
        }
    }
```

En primer lugar para el método _addBlogPost_ creamos un documento donde almacenamos la información y luego lo agregamos a la colección _BlogPosts_ con _insertOne_. Para el caso de _updateBlogPost_ y _deleteBlogPost_, para hacer referencia a los identificadores de la colecciones hacemos uso de _BlogPostDao.ObjectId(blogPostId)_. Cuando invocamos _blogPosts.updateOne_ indicamos en el primer parámetro el criterio que tiene que cumplir el objeto que queremos actualizar y en el segundo el dato a cambiar. Hacemos algo similar con _blogPosts.deleteOne_, salvo que en este caso el segundo parámetro no tiene sentido.

### Definiendo el esquema del documento _BlogPost_ con _mongoose_

Si bien en bases de datos no relacionales los documentos no tienen estructura, a nivel de la aplicación es deseable que no se ingrese cualquier cosa. La librería _mongoose_ nos permite definir dicha estructura. _Mongoose_ es un marco de JavaScript que se usa comúnmente en una aplicación Node.js con una base de datos MongoDB.

_Mongoose_ le permite definir objetos con un esquema fuertemente tipado que se asigna a un documento _MongoDB_. _Mongoose_ proporciona una increíble cantidad de funcionalidades para crear y trabajar con esquemas. _Mongoose_ actualmente contiene ocho _SchemaTypes_ que una propiedad se guarda como cuando se conserva a MongoDB. Son:

1. String (Cadena)
2. Number (Número)
3. Date (Fecha)
4. Buffer (Permite guardar datos binarios.)
5. Boolean (Booleano)
6. Mixed (Mixto)
7. ObjectId (Comúnmente especifica un enlace a otro documento en su base de datos)
8. Array (Matriz)

Cada tipo de datos le permite especificar:

* un valor predeterminado
* una función de validación personalizada
* indica que se requiere un campo
* una función get que le permite manipular los datos antes de que se devuelva como un objeto
* una función de conjunto que le permite manipular los datos antes de guardarlos en la base de datos
* crear índices para permitir que los datos se obtengan más rápido

En resumen, _Mongoose_ es una biblioteca de JavaScript que le permite definir esquemas con datos fuertemente tipados. Una vez que se define un esquema, _Mongoose_ le permite crear un Modelo basado en un esquema específico. Un modelo de mongoose se asigna a un documento MongoDB a través de la definición del esquema del modelo.

Una vez que haya definido sus esquemas y modelos, _Mongoose_ contiene muchas funciones diferentes que le permiten validar, guardar, eliminar y consultar sus datos utilizando las funciones comunes de MongoDB. 

Para conectarnos con _MongoDB_ desde _Node_ necesitamos una librería que oficialmente esta publicada en [https://www.npmjs.com/package/mongoose](https://www.npmjs.com/package/mongoose) la cual podemos instalar con el siguiente comando:

```js
npm install mongoose
```

#### Conectando con _MongoDB_ desde _Node_ por medio de _mongoose_

Desde el archivo _Index.js_ cambiamos la conexión a _MongoDB_ de hacerlo por medio de _mongoose_ tal como mostramos a continuación. 

```js
import mongoose from 'mongoose';
...

    static async setUpDatabase() {

        const port = process.env.PORT || 8000;
        try {
            await mongoose.connect("mongodb://127.0.0.1:27017/blog");

            Index.app.listen(port, () => {
                console.log(`server is running on port: ${port}`);
            });
        } catch (e) {
            console.error();
            process.exit(-1);
        }
    }
}
```

En primer lugar incluimos el módulo _mongoose_ y redefinimos el método _setUpDatabase_. En ese método definimos la conexión con _mongoose.connect_ el cual recibe como parámetro el _hostname_ (127.0.0.1:27017) y nombre de la base de datos (_blog_). En caso de que la base de datos no exista, _MongoDB_ la creará. A continuación pasaremos a definir el esquema.

#### Definiendo el esquema

Volviendo al _blog_, creamos un directorio _model_ dentro del proyecto raíz. Básicamente los objetos del modelo representan colecciones en nuestra base de datos los cuales definimos por medio de la interfaz _Schema_. Agregamos un archivo en ese directorio que llamamos _BlogPost.js_ con el siguiente contenido.

```js
import mongoose from 'mongoose';

const Schema = mongoose.Schema;

const BlogPostSchema = new Schema({
    title: {
        type: String,
        required: true,
        index: true
    },
    body: String
});

BlogPostSchema.index({ title: 'text' });

const BlogPost = mongoose.model('BlogPost', BlogPostSchema);

export default BlogPost;
```

Definimos el _Schema_ el cual va a estar compuesto de dos campos, _title_ y _body_. Aparte del tipo declaramos que el campo _title_ es requerido y es índice. Un _Schema_ representa como una colección debería verse. Además definimos un indice de tipo _text_ en _'title'_ para poder realizar búsquedas con $text com veremos más adelante. 

Cada documento de la colección debería tener un campo definido en el esquema. Luego, por medio de _mongoose.model_ accedemos a la base de datos donde el primer parámetro es el nombre singular de la colección por lo que nuestra colección se va a llamar _BlogPosts_. Luego exportamos la variable _BlogPost_ de modo que cuando otros archivos necesiten esta variable puedan importarlos. Solo podemos exportar una variable por archivo.

### Modificando _BlogPostDao_ para acceder a _MongoDB_ por medio de _mongoose_

Habiendo establecido la conexión con _MongoDB_ por medio de _mongoose_, a continuación ilustraremos las operaciones CRUD. Las mismas deberán sustituir las existentes en el archivo _BlogPostDao.js_. 

#### Create BlogPost

```js
    static async addBlogPost(blogPost, date) {

        try {
            const createResponse = await BlogPost.create({
                title: blogPost.title,
                body: blogPost.body,
                created: date
            });

            return createResponse;
        } catch (error) {
            console.trace(error)

            throw error;
        }

    }
```
#### Read BlogPost

```js
   static async getBlogPosts({
        filters = null,
        page = 0,
        blogPostsPerPage = 20,
    } = {}) {

        let query = {};
        if (filters) {
            if ('title' in filters) {
                query = {
                    $text: {
                        $search: filters.title
                    }
                };
            }
        }

        try {
            const blogPostList = await BlogPost
                .find(query)
                .limit(blogPostsPerPage)
                .skip(blogPostsPerPage * page);

            const totalNumBlogPosts = await BlogPost
                .countDocuments(query);

            return {
                blogPostList,
                totalNumBlogPosts
            };
        } catch (e) {
            console.error(`No se pudo invocar el comando find, ${e}`);
            return {
                blogPostList: [],
                totalNumBlogPosts: 0
            };
        }
    }
```

#### Update BlogPost

```js
    static async updateBlogPost(blogPostId, blogPost, date) {
        try {
            const updateResponse = await BlogPost.findByIdAndUpdate(
                blogPostId,
                {
                    title: blogPost.title,
                    body: blogPost.body,
                    updatedDate: date
                }, {
                    new: true
                }
            );

            return updateResponse;
        } catch (e) {
            console.trace(e)

            throw e;
        }
    }
```

Por medio del parámetro { new: true }, la función findByIdAndUpdate devolverá el objeto luego de haberse modificado. En caso de no especificar, por defecto devolverá el no actualizado pues por defecto el valor de new es false.

#### Delete BlogPost

```js
    static async deleteBlogPost(blogPostId) {
        try {
            await BlogPost.findByIdAndDelete(blogPostId);
        } catch (e) {
            console.trace(e)

            throw e;
        }
    }
```

## Agregando consulta al recurso por id _/api/v1/blogpost/id_.

Para agregar la consulta al recurso por id, en primer lugar debemos (siguiendo un enfoque buttonUp) agregar en _BlogPostDao_ la operación _getBlogPostById_ tal como mostramos a continuación:

```js
    static async getBlogPostById(blogPostId) { 
        const blogPostResponse = await BlogPost
            .findById(blogPostId);
        
        console.log(`Se obtuvo por ID el BlogPost: ${blogPostResponse}`);

        return blogPostResponse;
    }
```

La misma será invocada desde _BlogPostController_ por lo que debemos agregar la operación _apiGetBlogPostById_ al archivo _BlogPostController.js_:

```js
    static async apiGetBlogPostById(req, res, next) { 
        try {
            const blogPostId = req.params.id;

            console.log(req.params);
            console.log(blogPostId);
            const blogPostResponse = await BlogPostDao.getBlogPostById(blogPostId);

            res.status(200).json(blogPostResponse);
        } catch (e) { 
            res.status(404).json({
                status: 'ID not found',
                message: e.message
            });
        }
    }
```

Finalmente agregamos la _route_ _'/:id'_ al archivo BlogPostRoute.js quedando como mostramos a continuación:

```js
    static configRoutes(router) {
        router
            .route('/')
            .get(BlogPostController.apiGetBlogPost)
            .post(BlogPostController.apiCreateBlogPost)
            .put(BlogPostController.apiUpdateBlogPost)
            .delete(BlogPostController.apiDeleteBlogPost);

        router
            .route('/:id')
            .get(BlogPostController.apiGetBlogPostById)

        return router;
    }
```
