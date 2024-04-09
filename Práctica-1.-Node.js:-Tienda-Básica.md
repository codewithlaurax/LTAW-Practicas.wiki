![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/Pr%C3%A1ctica%201.png)

# Práctica 1. Node.js: Tienda Básica

## Índice

* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
  * [Servidor web](#Servidor-web)
  * [Front-end](#Front-end)
  * [Mejoras realizadas](#Mejoras-realizadas)
* [Autora](#Autora)
* [Licencia](#Licencia)
* [Enlaces](#Enlaces)

## Especificaciones

Crear una **aplicación web** que sea una **tienda _on-line_**. Deberás crear tanto el **servidor web** (_back-end_) como la presentación al usuario (front-end). Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en **markdown en la wiki** de la **práctica P1**. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas.

Si has incluido **mejoras** con respecto a la práctica básica, **indícalo explícitamente** en la documentación (Sólo se evaluará como mejora lo que hayas indicado).

### Servidor web

El servidor web se debe implementar utilizando **nodejs**. Se deben utilizar explícitamente los módulos **http** y **fs**, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la **carpeta P1** con el nombre **_tienda.js_**. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe escuchar en el **puerto 9090**. El servidor debe ser capaz de servir correctamente archivos **html**, **css**, **javascript** e **imágenes**. En caso de solicitarse algún recurso no disponible, debe generar una página html de error.

### Front-end

La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una página principal donde se muestren al menos 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal.

### Mejoras

Puedes incluir las mejoras que quieras, tanto a nivel de front-end como de back-end. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho.

Una mejora que se propone es la siguiente:

* Añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una página html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.

## Manual de usuario

1. Se necesita tener instalado node.js y Visual Studio Code. Puedes descargar node.js desde la [web](https://nodejs.org/) y desde [aquí](https://code.visualstudio.com/download) VSCode.
Yo he utilizado la última versión estable de node.js: 20.11.0. Para poder acceder a la versión puedes utilizar el siguiente comando desde un terminal a través de VSCode:
```
node -v
```
2. Para acceder a los ficheros que componen mi tienda tienes que descargar la [carpeta P1](https://github.com/lpmachado2020/LTAW-Practicas/tree/main/P1) o clonar mi [repositorio](https://github.com/lpmachado2020/LTAW-Practicas).

Una vez descargado todo:

3. Abre un terminal desde la carpeta P1, se puede desde VSCode situando el cursor sobre el archivo y clicando el botón derecho.
Para activar el servidor de la tienda ejecute el siguiente comando:
```
node tienda.js
```
4. Para acceder a la tienda, abre el navegador y escribe lo siguiente: https://localhost:9090/ o http://127.0.0.1:9090/
Esto significa: "Conéctate al puerto 9090 de tu propia máquina".

Con estos cinco pasos deberías poder ver lo siguiente:

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/pagina%20principal.png)

¡Bienvenido a Croqueteando! 😋

6. Y cuando quieras apagar el servidor presiona Ctrl + C desde el terminal donde lo has activado.

## Documentación técnica

He creado una tienda de croquetas llamada Croqueteando. Está compuesta por una barra de navegación que consta de cuatro botones: Inicio, Productos, Contacto y Carrito (el único funcional es el de Inicio); y por seis productos, cada uno de ellos con su nombre, unidades, precio y botón para "Añadir al carrito" (aún sin función). Para acceder a cada producto basta con clicar en la imagen y te llevará a su página estática. En ella aparece más información de cada producto, y de nuevo, las unidades, el precio y el botón de "Añadir al carrito" (sin función). También cuenta con una página de error que se sirve si se solicita un recurso no disponible.

### Servidor web

* Empleo explícitamente los módulos http, fs y path:
```javascript
const http = require('http');
const fs = require('fs');
const path = require('path');
```
* El servidor se encuentra en la carpeta P1 con el nombre tienda.js.
* Las imágenes se encuentran en una carpeta llamada imagenes, las hojas de estilo en otra llamada estilo, los ficheros HTML se encuentran dentro de la ficheros.
* El servidor escucha en el puerto 9090.
```javascript
//-- Puerto de escucha del servidor
const PUERTO = 9090;
```
* El servidor sirve correctamente archivos html, css, javascript e imágenes:
```javascript
// Rutas de los archivos index, error y carpetas
const RUTA_INDEX = path.join(__dirname, 'ficheros', 'index.html');
const RUTA_ERROR = path.join(__dirname, 'ficheros', 'error.html');
const CARPETA_FICHEROS = path.join(__dirname, 'ficheros');
const CARPETA_IMAGENES = path.join(__dirname, 'imagenes');
const CARPETA_ESTILO = path.join(__dirname, 'estilo');
const CARPETA_JS = path.join(__dirname, 'js');

// Función para servir archivos estáticos
function servirArchivo(res, rutaArchivo, contentType) {
    fs.readFile(rutaArchivo, (err, contenido) => {
        // Si hay un error al leer el archivo
        if (err) {
            res.writeHead(404);
            res.end();
        // Sino envía el código de éxito 200 y el tipo MIME correspondiente
        } else {
            res.writeHead(200, {'Content-Type': contentType});
            res.end(contenido, 'utf-8');
        }
    });
}

//-- Creación del servidor
const server = http.createServer((req, res) => {
    const url = new URL(req.url, 'http://' + req.headers['host']);
    const extension = path.extname(url.pathname);
    
    // Si la URL es la raíz del sitio
    if (url.pathname === '/') {
        console.log("Petición main");
        servirArchivo(res, RUTA_INDEX, 'text/html');
    // Si la URL es la página de error
    } else if (url.pathname === '/error.html') {
        console.log("Petición error");
        servirArchivo(res, RUTA_ERROR, 'text/html');
    // Si la URL es /ls, mostrar la lista de archivos en la carpeta principal
    } else if (url.pathname === '/ls') {
        console.log("Petición listado de archivos");
        listarArchivosHTML(res);
    // Si la extensión es .html, servir desde la carpeta fichero/...
    } else if (extension === '.html') {
        console.log("Petición recursos");
        servirArchivo(res, path.join(__dirname, 'ficheros', url.pathname), 'text/html');
    // Si la extensión es .css, servir desde la carpeta estilo/...
    } else if (extension === '.css') {
        console.log("Petición estilo .css");
        servirArchivo(res, path.join(CARPETA_ESTILO, path.basename(url.pathname)), 'text/css');
    // Si la extensión es .jpg, servir desde la carpeta imagenes/...
    } else if (extension === '.jpg') {
        console.log("Petición imágenes .jpg");
        servirArchivo(res, path.join(CARPETA_IMAGENES, path.basename(url.pathname)), 'image/jpg');
    // Si la extensión es .png, servir desde la carpeta imagenes/...
    } else if (extension === '.png') {
        console.log("Petición imágenes .png");
        servirArchivo(res, path.join(CARPETA_IMAGENES, path.basename(url.pathname)), 'image/png');
    // Si la extensión es .js, servir desde la carpeta js/...
    } else if (extension === '.js') {
        console.log("Petición javascript");
        servirArchivo(res, path.join(CARPETA_JS, path.basename(url.pathname)), 'text/javascript');
    // En cualquier otro caso sirve la página de error
    } else {
        console.log("Página error servida");
        servirArchivo(res, RUTA_ERROR, 'text/html');
    }
});
```
* En caso de solicitarse algún recurso no disponible, debe generar una página html de error:
```javascript
    // En cualquier otro caso sirve la página de error
    } else {
        console.log("Página error servida");
        servirArchivo(res, RUTA_ERROR, 'text/html');
    }
```
* Al activar el servidor imprime el siguiente mensaje con el puerto por el que escucha:
```javascript
Server activado!. Escuchando en puerto: 9090
```

### Front-end

* La tienda esta hecha con páginas estáticas en HTML (index.html, error.html y productoN.html siendo N el número de cada producto) y css (index.css, error.css y productos.css)

#### Página del tercer producto
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/producto.png)

#### Página de error
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/error.png)

* Tiene una página principal index.html donde se muestren 6 productos diferentes, cada uno con su imagen y un botón en la barra del navegador Inicio que lleva a la página principal.
* Desde la página de cada artículo se puede volver a la página principal a través del botón de la barra del navegador Inicio a la página principal.

### Mejoras realizadas

#### Back-end

* Desde servidor se encuentra la opción de poder servir archivos javascript aunque en esta primera parte de la práctica no se utilicen. Además de contar con una carpeta donde se podrá guardar en un futuro archivo javascript.

* Añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una página html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.

```javascript
// Función para generar la lista de archivos donde se encuentra la página principal
function listarArchivosHTML(res) {
    fs.readdir(CARPETA_FICHEROS, (err, files) => {
        if (err) {
            console.error('Error al leer el directorio:', err);
            res.writeHead(500);
            res.end();
        } else {
            const html = `
                <!DOCTYPE html>
                <html lang="en">
                <head>
                    <meta charset="UTF-8">
                    <meta http-equiv="X-UA-Compatible" content="IE=edge">
                    <meta name="viewport" content="width=device-width, initial-scale=1.0">
                    <title>Lista de archivos</title>
                </head>
                <body>
                    <h1>Archivos en la carpeta principal:</h1>
                    <ul>
                        ${files.map(file => `<li>${file}</li>`).join('')}
                    </ul>
                </body>
                </html>
            `;
            res.writeHead(200, {'Content-Type': 'text/html'});
            res.end(html);
        }
    });
}
```

```javascript
// Si la URL es /ls, mostrar la lista de archivos en la carpeta principal
    } else if (url.pathname === '/ls') {
        console.log("Petición listado de archivos");
        listarArchivosHTML(res);
    }
```

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/ls.png)

#### Front-end

* Creación de logo propio
* Creación de la barra de navegación con botones de regreso a la página principal Inicio, Productos, Contacto y Carrito. De momento el único funcional es el de Inicio.
* La barra de navegación está en todas las páginas html (excluyendo cuando se accede al recurso /ls), permitiendo así el regreso a la página principal siempre
* Si se clica en el nombre de la tienda o en el logo también se regresa a la página principal
* Añadido favicon del logo de la tienda en todas las páginas html
* 6 productos
* Animación de zoom en las imágenes de cada producto en la página principal
* Botón de añadir al carrito (aún no tiene la función implementada) en los productos de la página principal
* La página específica de cada producto cuenta con otro botón para añadir al carrito para su uso en un futuro (aún no tiene la función implementada)

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/images.png)

## Licencia
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P1/wiki/CC_BY-SA_icon.png)

## Enlaces
* [Markdown - Wikipedia](https://es.wikipedia.org/wiki/Markdown)  
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)