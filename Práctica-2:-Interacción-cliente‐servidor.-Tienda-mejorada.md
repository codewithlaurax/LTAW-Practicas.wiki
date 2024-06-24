![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/23e1543ac878e046ff0c4da05a1025e036136b7d/P2/wiki/Pr%C3%A1ctica%202.png)

# Práctica 2: Interacción cliente-servidor. Tienda mejorada

## Índice
* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
  * [Back-end](#Back-end)
  * [Base de datos en fichero JSON](#Base-de-datos-en-fichero-JSON)
  * [Front-end](#Front-end)
  * [Usuarios](#Usuarios)
  * [Login](#Login)
  * [Carrito de la compra](#Carrito-de-la-compra)
  * [Procesamiento de la compra](#Procesamiento-de-la-compra)
  * [Búsqueda con autocompletado](#Búsqueda-con-autocompletado)
  * [Mejoras realizadas](#Mejoras-realizadas)
* [Autora](#Autora)
* [Licencia](#Licencia)
* [Enlaces](#Enlaces)

## Especificaciones

Ampliar la **tienda on-line** de la práctica 1 para incluir las nuevas características que se indican en los siguientes apartados. Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en markdown en la wiki de la **práctica P2**. Si haces **mejoras**, índicalas **explícitamente** en la documentación. El servidor debe atender las peticiones en el **puerto 9090**.

### Especificaciones de la Base de datos en fichero JSON

La tienda deberá tener una **base de datos** implementada en el fichero **tienda.json**. Debe contener los siguientes datos:

- **Usuarios**: Todos los usuarios registrados en la tienda. Debe haber al menos dos: el usuario **root** y un **usuario normal**. Cada usuario tiene un **nombre** (el que se usa para el login), un **nombre real** y una **dirección de correo**.

- **Productos**: Todos los productos disponibles en la tienda. Para cada producto, al menos se deberá tener la siguiente información: **nombre**, **descripción**, **precio** y **cantidad en stock**.

- **Pedidos**: Registro de los pedidos realizados. Cada pedido contiene la siguiente información: **nombre de usuario**, **dirección de envío**, **numero de la tarjeta** y una **lista** con los **nombres** de los productos comprados (Supondremos que la cantidad es siempre 1 para simplificar).

### Especificaciones del Front-end

La tienda deberá tener al menos una **página principal** donde se muestren todos los productos disponibles (Al menos debe haber 3 productos). Cada producto tendrá su **propia página** donde aparecerá toda su información (que se leerá de la base de datos) y un botón para añadir al carrito de la compra.

Deberá tener una página para hacer el **login** del usuario, y otra para hacer el **procesamiento del pedido**.

### Especificaciones de los Usuarios

En la tienda debe haber al menos **dos usuarios**: **root** y **otro**, que ya están **previamente registrados** y son los que usaremos para las pruebas. La **primera vez** que te conectas la tienda mostrará su **página principal**, donde estará la opción de acceder a tu cuenta (login). Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima.

### Especificaciones del Login

El **acceso a tu cuenta** se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el **nombre del usuario**. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal (por simplicidad el acceso será sólo con el nombre del usuario. Pedir un password se deja como mejora).

### Especificaciones del Carrito de la compra

Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito.

### Especificaciones del Procesamiento de la compra

Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para **finalizar la compra**. La tienda mostrará una página con el **contenido actual del carrito** y un **formulario** para solicitar al usuario los siguientes **datos adicionales**: **dirección de envío** y **número de tarjeta** para realizar el pago. Una vez introducidos, la tienda **confirmará** que el pedido se ha realizado y **almacenará** este pedido en la **base de datos** (fichero tienda.json).

### Especificaciones de la Búsqueda con autocompletado

La página principal debe ofrecer la opción de buscar un producto mediante una **caja de búsqueda**. Al escribir 3 ó más caracteres, aparecerá un **menú desplegable** con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página del producto).

### Mejoras

Puedes incluir las **mejoras** que quieras, tanto a nivel de **front-end** como de **back-end**. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho.

Estas son algunas propuestas de mejoras:

- **Autenticación con usuario y password**. Dentro del fichero tienda.json se deberá incluir un campo nuevo con la clase (por simplicidad pondremos la clave en texto plano). Al pinchan en login nos pedirá el usuario y el password. Sólo podremos acceder si son válidos.

- **Listado de pedidos pendientes**: El usuario root tendrá la opción de poder ver los pedidos que hay pendientes.

- **Gestor para introducir productos nuevos**: Permitir que el usuario root pueda añadir nuevos productos mediante un formulario. Al crear uno nuevo se guardará en el base de datos.

- **Control de stock**: Por simplicidad en la práctica básica no se lleva control de stock: Se pueden añadir al carrito todos los productos que se quieran (el stock permanecerá a un valor siempre fijo). Como mejora puedes implementar su control: al añadir al carrito que se decremente y se almacene en la base de datos. Si el stock de un producto es 0, NO debe aparecer la opción de añadir al carrito.

## Manual de usuario

1. Se necesita tener **instalado _node.js_** y **_Visual Studio Code_**. Puedes descargar _node.js_ desde la [web](https://nodejs.org/) y desde [aquí](https://code.visualstudio.com/download) _VSCode_.
Yo he utilizado la última versión estable de _node.js_: **20.11.0**. Para poder acceder a la versión puedes utilizar el siguiente comando desde un terminal a través de _VSCode_:
```
node -v
```
2. Para acceder a los ficheros que componen mi tienda tienes que **descargar** la [carpeta P2](https://github.com/lpmachado2020/LTAW-Practicas/tree/0ab1c518b8511b1dc48db4b53ada354f44644ef9/P2) o **clonar** mi [repositorio](https://github.com/lpmachado2020/LTAW-Practicas).

Una vez descargado todo:

3. **Abre un terminal** desde la **carpeta P2**, se puede desde _VSCode_ situando el cursor sobre el archivo y clicando el botón derecho. Aparecerá la opción _Open in Integrated Terminal_.
4. Para **activar el servidor** de la tienda ejecute el siguiente comando:
```
node tienda.js
```
5. Para acceder a la tienda, abre el navegador y escribe lo siguiente: https://localhost:9090/ o http://127.0.0.1:9090/
Esto significa: "_Conéctate al puerto 9090 de tu propia máquina_".

Con estos cinco pasos deberías poder ver lo siguiente:

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/fff1a4076423e2d28979904722a4de2ac409c1f7/P2/wiki/P%C3%A1gina%20principal.png)

¡Bienvenido a **Croqueteando**! 😋 (pero mejorada 😉)

Y cuando quieras apagar el servidor presiona ```Ctrl + C``` desde el terminal donde lo has activado.

## Documentación técnica

Esta **versión mejorada** de la tienda **Croqueteando**, parte de la versión de la [práctica 1](https://github.com/lpmachado2020/LTAW-Practicas/wiki/Pr%C3%A1ctica-1.-Node.js:-Tienda-B%C3%A1sica). 

Te permite navegar por la **página principal** y **acceder a los productos**, pero si se quiere añadir al carrito algún producto, o acceder al propio carrito, te pedirá que **inicies sesión**. Sino estás **registrado**, la barra del navegador cuenta con un botón para registrarse. 

Otra opción de navegación es utilizar la **caja de búsqueda** para encontrar un producto. Al hacer clic en el resultado correspondiente, se **redirige directamente** a la **página específica del producto**.

Esta nueva versión cuenta con una **base de datos**. En ella tiene almacenados la **información de cada producto**, los **usuarios** previamente registrados y los **pedidos realizados**.

### Back-end

El **servidor web** se encuentra en _**tienda.js**_. Se han mantenido las funciones de la anterior versión _servirArchivo_ y _listarArchivosHTML_. En esta nueva versión he creado nuevas funciones:

* La función ```replaceTexto``` lee un archivo de forma síncrona y reemplaza un texto específico (**textoReemplazo**) con un nuevo texto (**textoHTMLExtra**) en el contenido del archivo. Esta función se utiliza, por ejemplo, para reemplazar los botones de la barra de navegación según el estado de inicio de sesión:

```javascript
//-- Función para reemplazar texto en cualquier caso
function replaceTexto(res, rutaArchivo, contentType, textoReemplazo, textoHTMLExtra) {
    try {
        let contenido = fs.readFileSync(rutaArchivo, 'utf8');

        //-- Reemplazar texto con el textoHTMLExtra
        const nuevoContenido = contenido.replace(textoReemplazo, textoHTMLExtra);
        
        //-- Servir la página con el texto reemplazado
        res.writeHead(200, { 'Content-Type': contentType });
        res.end(nuevoContenido, 'utf-8');
    } catch (err) {
        console.error(`Error al leer el archivo ${rutaArchivo}:`, err);
        res.writeHead(500);
        res.end();
    }
}
```

* La función ```getCookies``` analiza las cookies de la solicitud y devuelve el nombre del usuario y el carrito si existen.

```javascript
//-- Función que añaliza las cookies y devuelve el nombre del usuario y el carrito si existen
function getCookies(req) {
    //-- Leer la Cookie recibida
    const cookie = req.headers.cookie;
  
    //-- Inicializar las variables para el usuario y el carrito
    //-- Si no existe carrito o user se devuelve null
    let user = null;
    let carrito = null;

    //-- Hay cookie
    if (cookie) {
        //-- Obtener un array con todos los pares nombre-valor
        let pares = cookie.split(";");
        
        //-- Recorrer todos los pares nombre-valor
        pares.forEach(element => {
            //-- Obtener los nombres y valores por separado
            let [nombre, valor] = element.split('=');
  
            //-- Leer el usuario
            //-- Solo si el nombre es 'user'
            if (nombre.trim() === 'user') {
                user = decodeURIComponent(valor.trim());
            }

            //-- Leer el carrito
            //-- Solo si el nombre es 'carrito'
            if (nombre.trim() === 'carrito') {
                carrito = decodeURIComponent(valor.trim());
            }
        });
    }
    //-- Devolver un objeto con el usuario y el carrito
    return { user, carrito };
}
```

* La función ```servirProducto``` sirve la página del producto con los datos del producto seleccionado. Obtiene las _cookies_ para modificar la barra de navegación o no, verifica si el producto existe y lee el archivo _producto.html_. Reemplaza los comentarios con los datos del producto y luego sirve la página modificada.

```javascript
//-- Función para servir la página del producto con los datos del producto
function servirProducto(req, res, idProducto) {
    const producto = productos.find(p => p.id === idProducto);

    //-- Obtener las cookies
    const cookieData = getCookies(req);
    const user = cookieData.user;

    //-- Si no hay producto redirige a la página de error
    if (!producto) {
        servirArchivo(res, RUTA_ERROR, 'text/html');
        return;
    }

    //-- Leemos el fichero producto.html
    fs.readFile(RUTA_PRODUCTO, 'utf8', (err, contenido) => {
        if (err) {
            res.writeHead(500);
            res.end();
            return;
        }

        //-- Si se lee correctamente, se añaden los datos del producto seleccionado
        let nuevoContenido = contenido
            .replace(/<!-- NOMBRE_PRODUCTO -->/g, producto.nombre)
            .replace(/<!-- DESCRIPCION_PRODUCTO -->/g, producto.descripcion)
            .replace(/<!-- UNIDADES_PRODUCTO -->/g, producto.unidades)
            .replace(/<!-- PRECIO_PRODUCTO -->/g, producto.precio)
            .replace(/<!-- STOCK_PRODUCTO -->/g, producto.stock)
            .replace(/FOTO_PRODUCTO/g, producto.foto)
            .replace(/NOMBRE PRODUCTO/g, producto.nombre)
            .replace(/'PRODUCTO'/g, `'${producto.nombre}'`);

            //-- Reemplazar el marcador <!-- HTML_EXTRA --> si hay un usuario registrado
        if (user) {
            nuevoContenido = nuevoContenido.replace('<!-- HTML_EXTRA -->', `
                <li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${user}</a></li>
                <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>
            `);
        } else {
            nuevoContenido = nuevoContenido.replace('<!-- HTML_EXTRA -->', `
                <li class="nav-menu-item"><a href="login.html" class="nav-menu-link nav-link">Log In</a></li>
                <li class="nav-menu-item"><a href="registro.html" class="nav-menu-link nav-link">Sign Up</a></li>`);
        }

        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end(nuevoContenido, 'utf-8');
    });
}
```

* La función ```productosCarrito``` maneja la solicitud de añadir un producto al carrito. Si el usuario no está autenticado, redirige al login. Si el usuario está autenticado, actualiza el carrito tanto en la cookie como en el archivo tienda.json.

```javascript
//-- Función para manejar la solicitud de añadir al carrito
function productosCarrito(req, res) {
    const cookieData = getCookies(req);
    const username = cookieData.user;
    let carrito = cookieData.carrito || '';

    //-- Si no está autenticado, redirigir al login
    if (!username) {
        res.writeHead(302, {'Location': '/login.html'});
        res.end();
        return;
    }

    const url = new URL(req.url, 'http://' + req.headers['host']);
    const producto = url.searchParams.get('producto');

    //-- Añadir el producto al carrito
    carrito = carrito ? `${carrito}:${producto}` : producto;

    //-- Establecer la cookie del carrito
    res.setHeader('Set-Cookie', `carrito=${encodeURIComponent(carrito)}; Path=/; charset=utf-8; SameSite=None`);

    //-- Encontrar el usuario y agregar el producto al carrito
    let usuarioEncontrado = false;
    usuarios.forEach(usuario => {
        if (usuario.usuario === username) {
            //-- Si no tiene el campo carrito lo crea
            if (!usuario.carrito) {
                usuario.carrito = [];
            }
            //-- Añade el producto al carrito
            usuario.carrito.push(producto);
            usuarioEncontrado = true;
        }
    });

    //-- Si encuentra el usuario
    if (usuarioEncontrado) {
        //-- Guardar la lista actualizada de usuarios en el archivo tienda.json
        fs.writeFile(RUTA_TIENDA_JSON, JSON.stringify(tienda, null, 2), 'utf-8',(err) => {
            if (err) {
                console.error('Error al escribir en el archivo tienda.json:', err);
                res.writeHead(500);
                res.end();
            } else {
                res.writeHead(302, {'Location': '/'});
                res.end();
            }
        });
    } else {
        res.writeHead(400, {'Content-Type': 'text/plain'});
        res.end('Usuario no encontrado');
    }
}
```

* La función ```mostrarCarrito``` obtiene y muestra el contenido del carrito del usuario. Si el usuario no está autenticado, redirige al login. Si el carrito está vacío, muestra un aviso. Genera el contenido del carrito con botones para añadir y eliminar productos.

```javascript
//-- Función para obtener y mostrar el carrito
function mostrarCarrito(req, res, avisoError) {
    const cookieData = getCookies(req);
    const username = cookieData.user;
    const carrito = cookieData.carrito ? cookieData.carrito.split(':') : [];

    if (!username) {
        res.writeHead(302, { 'Location': '/login.html' });
        res.end();
        return;
    }

    //-- Si el carrito está vacío, mostrar un aviso
    if (carrito.length === 0) {
        const avisoHTML = `<p class=carrito-aviso>El carrito está vacío.</p>`;
        fs.readFile(RUTA_CARRITO, 'utf8', (err, data) => {
            if (err) {
                res.status(500).send('Error al leer el archivo HTML');
                return;
            }

            //-- Reemplazar el marcador de posición con el aviso de carrito vacío
            let updatedHTML = data.replace('<!-- HTML_EXTRA -->', `<li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${username}</a></li>
                        <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>`);
            updatedHTML = updatedHTML.replace('<!-- PRODUCTOS -->', avisoHTML);
            
            //-- Enviar la respuesta
            res.writeHead(200, { 'Content-Type': 'text/html' });
            res.end(updatedHTML);
        });
        return;
    }

    //-- Crear un array único de productos
    const productosUnicos = [...new Set(carrito)];

    //-- Generar el contenido del carrito
    const carritoHTML = productosUnicos.map(producto => {
        //-- Contar cuántas veces aparece cada producto en el carrito
        const cantidad = carrito.filter(item => item === producto).length;

        //-- Crear el HTML para cada producto con su cantidad y los botones de añadir y eliminar
        return `
            <li class="cart-item">
                <span class="item-details">${cantidad} x ${producto}</span>
                <div class="item-actions">
                    <button class="cart-button add-button" onclick="modificarCarrito('${producto}', 'add')">+</button>
                    <button class="cart-button remove-button" onclick="modificarCarrito('${producto}', 'remove')">-</button>
                </div>
            </li>`;
    }).join(''); //-- Unir todos los elementos del array resultante en una sola cadena

    //-- Leer la carrito.html
    fs.readFile(RUTA_CARRITO, 'utf8', (err, data) => {
        if (err) {
            res.status(500).send('Error al leer el archivo HTML');
            return;
        }

        textoHTMLExtra = `<li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${username}</a></li>
                        <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>`;

        //-- Reemplazar el marcador de posición con el HTML del carrito
        let updatedHTML = data.replace('<!-- HTML_EXTRA -->', textoHTMLExtra);
        updatedHTML = updatedHTML.replace('<!-- PRODUCTOS -->', carritoHTML);
        updatedHTML = updatedHTML.replace('<!-- AVISO -->', avisoError);
        
        //-- Enviar la respuesta
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end(updatedHTML);
    });
}
```

* La función ```verificarCarritoYStock``` verifica si el carrito está vacío y si hay suficiente stock para los productos en el carrito. Si el carrito está vacío o no hay suficiente stock, muestra el aviso correspondiente. Si todo está en orden, continúa con el proceso de compra.

```javascript
//-- Función para verificar si el carrito está vacío y si hay suficiente stock de los productos
function verificarCarritoYStock(req, res, resultado, callback) {
    const cookieData = getCookies(req);
    const user = cookieData.user;
    const carrito = cookieData.carrito ? cookieData.carrito.split(':') : [];

    //-- Leer el contenido de carrito.html
    fs.readFile(RUTA_CARRITO, 'utf8', (err, data) => {
        if (err) {
            res.writeHead(500);
            res.end('Error interno del servidor');
            resultado.error = true;
            callback();
            return;
        }

        //-- Reemplazar el marcador <!-- HTML_EXTRA --> si hay un usuario registrado
        let nuevoContenido = data;
        if (user) {
            nuevoContenido = nuevoContenido.replace('<!-- HTML_EXTRA -->', `
                <li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${user}</a></li>
                <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>
            `);
        }

        //-- Verificar si el carrito está vacío
        if (carrito.length === 0) {
            const avisoError = '<p class=carrito-aviso>El carrito está vacío, no puedes finalizar la compra.</p>';
            nuevoContenido = nuevoContenido.replace('<!-- AVISO -->', avisoError);
            res.writeHead(200, { 'Content-Type': 'text/html' });
            res.end(nuevoContenido);
            resultado.error = true;
            callback();
            return;
        }

        //-- Verificar si hay suficiente stock para cada producto en el carrito
        for (let item of carrito) {
            let producto = productos.find(p => p.nombre === item);
            if (producto && producto.stock <= 0) {
                //-- Mostrar aviso de falta de stock y los productos del carrito
                mostrarCarrito(req, res, `<p class=carrito-aviso>El producto ${item} no tiene suficiente stock.</p>`);
                resultado.error = true;
                callback();
                return;
            }
        }

        resultado.error = false;
        callback();
    });
}
```

* La función ```actualizarCarrito``` actualiza el contenido del carrito según la acción especificada (añadir o eliminar productos). Modifica la cookie del carrito y responde con un objeto JSON que indica el éxito de la operación.

```javascript
//-- Función para actualizar el carrito
function actualizarCarrito(req, res) {
    const cookieData = getCookies(req);
    const username = cookieData.user;
    let carrito = cookieData.carrito ? cookieData.carrito.split(':') : [];

    if (!username) {
        res.writeHead(302, { 'Location': '/login.html' });
        res.end();
        return;
    }

    const url = new URL(req.url, 'http://' + req.headers['host']);
    const producto = url.searchParams.get('producto');
    const accion = url.searchParams.get('accion');

    if (accion === 'add') {
        carrito.push(producto);
    } else if (accion === 'remove') {
        const index = carrito.indexOf(producto);
        if (index > -1) {
            carrito.splice(index, 1);
        }
    }

    const nuevoCarrito = carrito.join(':');
    res.setHeader('Set-Cookie', `carrito=${encodeURIComponent(nuevoCarrito)}; Path=/; charset=utf-8; SameSite=None`);

    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ success: true }));
}
```

* La función ```procesoPedido``` maneja la actualización del stock y la validación de disponibilidad. Verifica si hay suficiente stock para los productos en el carrito y, si lo hay, reduce el stock en el archivo tienda.json. Devuelve el resultado del proceso y una lista de productos sin stock para poder notificar al cliente qué producto no tiene stock.

```javascript
//-- Función que maneja la actualización del stock y la validación de stock
function procesoPedido(carrito) {
    let stockSuficiente = true;
    let productosSinStock = [];

    //-- Comprobar el stock de cada producto en el carrito
    carrito.forEach(item => {
        let producto = productos.find(p => p.nombre === item);
        if (producto && producto.stock <= 0) {
            stockSuficiente = false;
            //-- Se utiliza para comunicar qué producto está agotado cuando se accede al carrito
            productosSinStock.push(item); //-- Agregar el producto sin stock a la lista
        }
    });

    //-- Si hay stock suficiente, reducir el stock de cada producto
    if (stockSuficiente) {
        carrito.forEach(item => {
            let producto = productos.find(p => p.nombre === item);
            if (producto) {
                producto.stock -= 1;
            }
        });

        //-- Guardar los cambios en el archivo tienda.json
        fs.writeFile(RUTA_TIENDA_JSON, JSON.stringify(tienda, null, 2), 'utf-8', (err) => {
            if (err) {
                console.error('Error al actualizar el stock en tienda.json:', err);
            }
        });
    }

    //-- Retornar el resultado del proceso y la lista de productos sin stock
    return {
        success: stockSuficiente,
        productosSinStock: productosSinStock
    };
}
```

En las siguientes secciones, se explicarán en detalle las partes más importantes de la gestión del servidor según las diferentes peticiones que recibe. Para ver el código completo puedes pinchar [aquí](https://github.com/lpmachado2020/LTAW-Practicas/blob/9cf49a37997f5c7c6d7155c395acb9baf2360f20/P2/tienda.js).

### Base de datos en fichero JSON

La base de datos se encuentra en el fichero **_tienda.json_**.

* Contiene tres **usuarios** previamente registrados. Con su **nombre de usuario**, **nombre real**, **correo electrónico**, **contraseña** y una lista para guardar el **carrito de la compra**.
```json
  "usuarios": [
    {
      "usuario": "root",
      "nombre": "root",
      "email": "root@email.com",
      "contraseña": "clave",
      "carrito": []
    },
    {
      "usuario": "laura",
      "nombre": "laura",
      "email": "laura@email.com",
      "contraseña": "clave",
      "carrito": []
    },
    {
      "usuario": "nuevo",
      "nombre": "nuevo",
      "correo": "nuevo@email.com",
      "contraseña": "clave",
      "carrito": [
      "Croquetas de Espinacas con Piñones",
      "Croquetas de Jamón",
      "Croquetas de Boletus",
      "Croquetas de Bacalao",
      "Croquetas de Espinacas con Piñones"
    ]
    }
  ]
```

* Contiene la **información de los seis productos**. Tienen un **identificador** para facilitar su uso en el servidor, la **imagen** del producto, el **nombre del producto**, la **descripción del producto**, las **unidades** de croquetas de cada producto, la **cantidad de stock** y su **precio**.
```json
  "productos": [
    {
      "id": 1,
      "foto": "foto1.jpg",
      "nombre": "Croquetas de Jamón",
      "descripcion": "Cada bocado es una explosión de sabor, con trozos jugosos de jamón ibérico envueltos en una cremosa bechamel. ¡Las clásicas, no te las puedes perder!",
      "unidades": "6 Unidades",
      "stock": 7,
      "precio": 9
    },
    {
      "id": 2,
      "foto": "foto2.jpg",
      "nombre": "Croquetas de Bacalao",
      "descripcion": "Si quieres algo diferente, estas son tus croquetas! El sabor único y la textura crujiente por fuera y suave por dentro te conquistarán al primer bocado. Acompañadas con una salsa de ali-oli casera.",
      "unidades": "5 Unidades",
      "stock": 6,
      "precio": 8
    },
    {
      "id": 3,
      "foto": "foto3.jpg",
      "nombre": "Croquetas de Cocido",
      "descripcion": "Nuestra especialidad, un pequeño bocado lleno de sabor. Inspiradas en el clásico plato clásico de cocido, estas croquetas están rellenas de ternura y nostalgia. Cada mordisco es un viaje sensorial que te transporta a la mesa de la abuela. ¡No podrás parar!",
      "unidades": "6 Unidades",
      "stock": 10,
      "precio": 9
    },
    {
      "id": 4,
      "foto": "foto4.jpg",
      "nombre": "Croquetas de Pollo Asado",
      "descripcion": "Eleva tu paladar con nuestras exquisitas croquetas de pollo asado. Cada una está repleta de los sabores intensos y jugosos del pollo asado, envueltos en una suave y cremosa masa. Una verdadera explosión de sabor que te hará volver por más una y otra vez.",
      "unidades": "6 Unidades",
      "stock": 9,
      "precio": 9
    },
    {
      "id": 5,
      "foto": "foto5.jpg",
      "nombre": "Croquetas de Boletus",
      "descripcion": "Descubre la sofisticación en cada bocado con nuestras croquetas de boletus. El intenso sabor a setas se combina armoniosamente con una cremosa textura, creando una experiencia culinaria digna de los paladares más exigentes. Una opción gourmet que deleitará tus sentidos.",
      "unidades": "5 Unidades",
      "stock": 10,
      "precio": 8
    },
    {
      "id": 6,
      "foto": "foto6.jpg",
      "nombre": "Croquetas de Espinacas con Piñones",
      "descripcion": "Déjate seducir por la frescura de nuestras croquetas de espinacas con piñones. Cada croqueta está repleta de espinacas frescas y piñones crujientes, envueltas en una delicada masa cremosa. ¡No te defraudarán!",
      "unidades": "6 Unidades",
      "stock": 0,
      "precio": 8
    }
  ]
```

* Contiene los datos de los **pedidos realizados**. Cada pedido tiene almacenado el **nombre de usuario** del cliente, la **dirección de envío**, el **número de la tarjeta** y la **lista** con los **nombres** de los productos comprados.
```json
  "pedidos": [
    {
      "usuario": "laura",
      "direccion": "calle de prueba",
      "tarjeta": "1234567891011121",
      "lista_productos": [
        "Croquetas de Jamón",
        "Croquetas de Espinacas con Piñones"
      ]
    },
    {
      "usuario": "root",
      "direccion": "calle la que sea",
      "tarjeta": "1234567891011121",
      "lista_productos": [
        "Croquetas de Jamón",
        "Croquetas de Espinacas con Piñones",
        "Croquetas de Pollo Asado",
        "Croquetas de Jamón"
      ]
    },
    {
      "usuario": "root",
      "direccion": "calle la que sea",
      "tarjeta": "1234567891011121",
      "lista_productos": [
        "Croquetas de Bacalao"
      ]
    },
    {
      "usuario": "laura",
      "direccion": "calle la que sea",
      "tarjeta": "1234567891011121",
      "lista_productos": [
        "Croquetas de Bacalao"
      ]
    }
  ]
```

### Front-end

La tienda tiene una **página principal** que muestra todos los productos. La **barra de navegación** ahora incluye **cuatro botones** con funcionalidades específicas: **Inicio**, **Carrito**, **Log In** y **Sign Up**. También se ha añadido la **caja de búsqueda** que se detallará su funcionamiento más adelante.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/fff1a4076423e2d28979904722a4de2ac409c1f7/P2/wiki/P%C3%A1gina%20principal.png)

Además, la página de **inicio de sesión** está presente en las **páginas individuales de cada producto** y en la **página principal**. Ya que estas son las únicas páginas accesibles sin necesidad de iniciar sesión.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/fff1a4076423e2d28979904722a4de2ac409c1f7/P2/wiki/prducto.png)

Por último, la página de **procesamiento del pedido** está accesible desde la **barra de navegación** en la **página del carrito**. Esto permite revisar el carrito antes de finalizar la compra y poder modificarlo si hubiera algún problema de stock.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/finalizar%20compra.png)

### Usuarios

En la tienda hay **tres usuarios** previamente registrados. Para acceder es necesario introducir el **nombre de usuario** y la **contraseña**.

En la siguiente tabla encontrarás el **nombre de usuario** y su **contraseña** de los clientes ya registrados para poder iniciar sesión.
| Nombre de usuario     | Contraseña        |
|-----------------------|-------------------|
| root                  | clave             |
| laura                 | clave             |
| nuevo                 | clave             |

(Sí, todos los usuarios tienen la misma contraseña, tenía que facilitarme la vida haciendo las pruebas de funcionamiento 😆).

Para **realizar una compra** es necesario iniciar sesión.

### Login

El acceso al **Log In** está en la página principal y en las páginas de los productos. Si se accede al botón del **carrito** sin haber iniciado sesión te redirigirá a la página de **inicio de sesión**. Del mismo modo, si se quiere **añadir un producto** al carrito también te llevará a la página de **Log In**.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/eb7259944c8423bdfefe6fab8ebcf061e9f0d53d/P2/wiki/login.png)

Si no se ha **iniciado sesión** la barra del navegador tendrá estos cuatro botones: **Inicio**, **Carrito**, **Log In** y **Sign Up**.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/eb7259944c8423bdfefe6fab8ebcf061e9f0d53d/P2/wiki/P%C3%A1gina%20principal.png)

Pero si se inicia, se modifican los botones de la barra del navegador: **Inicio**, **Carrito**, **Nombre del Usuario** y **Log out**.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/4a5a04f74e5c34d6edf3238e2dfe768c5fa4a973/P2/wiki/pagina%20principal%20log%20in.png)

Si se introduce una contraseña incorrecta, pero un usuario ya registrado, aparece un mensaje de aviso.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/contrase%C3%B1a%20incorrecta.png)

Si se intenta acceder con un nombre de usuario no registrado, te redirige a la página de registro y aparece un mensaje de aviso.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/registro%20desde%20login.png)

En este fragmento del servidor web maneja la solicitud de ```/login```:
```javascript
    //-- Si la URL es /login, manejar la solicitud de log in
    } else if (url.pathname == '/login') {

        //-- Leer los parámetros de inicio de sesión
        let username = url.searchParams.get('username');
        let password = url.searchParams.get('password');

        let usuarioEncontrado = false;
        
        //-- Recorremos los usuarios de la base de datos
        usuarios.forEach(usuario => {
            //-- Si el usuario y la contraseña coinciden
            if (usuario.usuario === username && usuario.contraseña === password) {

                //-- Obtener el carrito del usuario
                let carritoUsuario = usuario.carrito ? usuario.carrito.join(':') : '';

                //-- Añadir el campo 'user' y 'carrito' a la cookie de respuesta
                res.setHeader('Set-Cookie', [`user=${encodeURIComponent(username)}; SameSite=None`, `carrito=${encodeURIComponent(carritoUsuario)}; Path=/; charset=utf-8; SameSite=None`]);
                
                //-- Agregar el nombre de usuario y el botón de log out al texto extra
                textoHTMLExtra = `<li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${username}</a></li>
                                <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>`;
                
                replaceTexto(res, RUTA_INDEX, 'text/html', '<!-- HTML_EXTRA -->', textoHTMLExtra);
                usuarioEncontrado = true;
            //-- Si el usuario coincide, pero no la contraseña
            } else if (usuario.usuario === username && usuario.contraseña != password) {
                //-- Añade un aviso indicando que la contraseña no es válida
                textoHTMLExtra = `<p>¡Contraseña incorrecta! Introduzca una contraseña válida</p>`;

                replaceTexto(res, RUTA_LOGIN, 'text/html', '<!-- AVISO -->', textoHTMLExtra);
                usuarioEncontrado = true;
            }
        });

        //-- Si el usuario no está en la base de datos
        if (!usuarioEncontrado) {
            //-- Añade un aviso y redirige a la página de registro
            textoHTMLExtra = `<p>Usuario no encontrado. Por favor, regístrese.</p>`;
            replaceTexto(res, RUTA_SIGNUP, 'text/html', '<!-- AVISO -->', textoHTMLExtra);
        }
```

Si se quiere acceder al **registro** directamente, la **página principal**, la página de los **productos** y en la página de **Log In**, cuentan con un botón de registro **Sign Up**. En ella se tiene que introducir el **nombre de usuario**, el **nombre real**, un **correo electrónico** y una **contraseña**.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/registro.png)

Si se añade un usuario ya existente, aparecerá un aviso indicándolo.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/usuario%20existente.png)

Si se añade una dirección de correo electrónico ya existente, ocurre lo mismo que con el nombre de usuario, aparecerá un mensaje indicándolo.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/correo%20existente.png)

Si el formato del correo no es válido también aparecerá un aviso.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/correo%20no%20v%C3%A1lido.png)

Y si falta algún campo del mismo modo, también lo indicará.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/registro%20faltan%20campos%20por%20rellenar.png)

En este fragmento del servidor web maneja la solicitud de ```/registrar ```:
```javascript
    //-- Si la URL es /registrar, manejar la solicitud de registro
    } else if (url.pathname === '/registrar' && req.method === 'POST') {
        let body = '';
        
        //-- Los datos vienen en el cuerpo
        req.on('data', chunk => {
            body += chunk.toString(); //-- Convertir el buffer a cadena
        });
        
        req.on('end', () => {
            //-- Parsear los datos del formulario
            const formData = new URLSearchParams(body);
            const username = formData.get('username');
            const name = formData.get('name');
            const email = formData.get('email');
            const password = formData.get('password');

            let mensajeError = '';

            //-- Validar si todos los campos están completos
            if (!username || !name || !email || !password) {
                mensajeError += `<p>Faltan campos por rellenar. Por favor, complete todos los campos.</p>`;
            }
    
            //-- Validar si el nombre de usuario ya existe
            const usuarioExistente = usuarios.find(usuario => usuario.usuario === username);
            if (usuarioExistente) {
                mensajeError += `<p>Nombre de usuario existente. Introduzca un nombre de usuario diferente.</p>`;
            }
    
            //-- Validar si el correo electrónico ya existe
            const emailExistente = usuarios.find(usuario => usuario.email === email);
            if (emailExistente) {
                mensajeError += `<p>Correo electrónico existente. Introduzca una dirección diferente.</p>`;
            }
    
            //-- Validar si el correo electrónico es válido
            const emailValido = /\S+@\S+\.\S+/.test(email);
            if (!emailValido) {
                mensajeError += `<p>Correo electrónico no válido.</p>`;
            }
    
            if (mensajeError) {
                replaceTexto(res, RUTA_SIGNUP, 'text/html', '<!-- AVISO -->', mensajeError);
                return;
            }
            
            //-- Si se introducen valores válidos. Crear un nuevo objeto de usuario
            const nuevoUsuario = {
                usuario: username,
                nombre: name,
                correo: email,
                contraseña: password,
                carrito: []
            };
            
            //-- Agregar el nuevo usuario a la base de datos de los usuarios
            usuarios.push(nuevoUsuario);
            
            //-- Guardar la lista actualizada de usuarios en el archivo tienda.json
            fs.writeFile(RUTA_TIENDA_JSON, JSON.stringify(tienda, null, 2), 'utf-8',(err) => {
                if (err) {
                    console.error('Error al escribir en el archivo tienda.json:', err);
                    res.writeHead(500);
                    res.end();
                } else {
                    //-- Redirigir al usuario a una página index.html
                    //-- Añadir el campo 'user' a la cookie de respuesta
                    res.setHeader('Set-Cookie', `user=${username}; charset=utf-8; SameSite=None`);

                    //-- Agregar el nombre de usuario y el botón de log out al texto extra
                    textoHTMLExtra = `<li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${username}</a></li>
                                    <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>`;
                    
                    replaceTexto(res, RUTA_INDEX, 'text/html', '<!-- HTML_EXTRA -->', textoHTMLExtra);
                    res.end();
                }
            });
        });
```

### Carrito de la compra

El **carrito de la compra** está **accesible** en **todas las páginas**, una vez se **inicia sesión**.

Los productos aparecen en formato lista, indicando cuantos productos de cada tipo se han añadido al carrito. También cuenta con **dos botones** de **añadir** y **quitar** un producto.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/carrito%20lleno%20-%20producto%20fuera%20de%20stock.png)

Si el **carrito está vacío**, aparece un mensaje indicándolo.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/carrito%20vacio.png)

No te permitirá **finalizar la compra** si no hay productos en el carrito.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/4a5a04f74e5c34d6edf3238e2dfe768c5fa4a973/P2/wiki/carrito%20vacio%20-%20intento%20de%20compra.png)

Si algún producto dentro del carrito está agotado, también lo indicará con un mensaje y no te permitirá concluir la compra.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/carrito%20mensaje%20fuera%20de%20stock.png)

### Procesamiento de la compra

El botón para **finalizar la compra** está dentro de la **página del carrito**. Este te llevará a un formulario donde se pide la **dirección de envío** y el **número de tarjeta** para realizar el pago. 

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/finalizar%20compra.png)

Si no se introduce la dirección de envío, aparecerá un mensaje avisando del error.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/error%20direccion.png)

Si se introduce un carácter distinto a un número o no se introducen 16 dígitos, también lo indicará.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/error%20tarjeta.png)

Una vez **comprobados** que los **datos son correctos** y todos los campos están completos, se **envían** al **servidor**, se **almacenan** en la **base de datos** en el fichero _**tienda.json**_ y te redirige a una página de confirmación del pedido.

En ella se recopila la información del pedido, exceptuando la tarjeta de crédito.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/compra%20exitosa.png)

Cuando se finaliza la compra, **resta** el número de **stock del producto**.

En este fragmento del servidor web maneja la solicitud de ```/finalizar_compra```:
```javascript
    //-- Si la URL es /finalizar_compra, manejar la solicitud de finalizar la compra
    } else if (url.pathname === '/finalizar_compra' && req.method === 'GET') {
        //-- Validar la dirección y la tarjeta de crédito
        let direccion = url.searchParams.get('direccion');
        let tarjeta = url.searchParams.get('tarjeta');

        //-- Eliminar los espacios del número de la tarjeta
        tarjeta = tarjeta.replace(/\s+/g, '');

        let mensajeError = '';

        //-- Validar que la dirección no sea nula
        if (!direccion) {
            mensajeError += '<p>La dirección no puede estar vacía.</p>';
        }

        //-- Validar que la tarjeta tenga 16 dígitos y sea un número
        if (!tarjeta || tarjeta.length !== 16 || isNaN(tarjeta)) {
            mensajeError += '<p>El número de tarjeta debe ser de 16 dígitos numéricos.</p>';
        }

        //-- Si hay errores en la validación, mostrarlos y terminar la respuesta
        if (mensajeError) {
            replaceTexto(res, RUTA_COMPRA, 'text/html', '<!-- AVISO -->', mensajeError);
            res.end();
            return;
        }

        //-- Obtener las cookies
        const cookieData = getCookies(req);
        const user = cookieData.user;
        const carrito = cookieData.carrito ? cookieData.carrito.split(':') : [];

        //-- Verificar stock y procesar pedido
        const resultado = procesoPedido(carrito);

        if (resultado.success) {
            //-- Crear un nuevo objeto de pedido
            const nuevoPedido = {
                usuario: user,
                direccion: direccion,
                tarjeta: tarjeta,
                lista_productos: carrito
            };

            //-- Agregar el nuevo pedido a la base de datos de pedidos
            tienda.pedidos.push(nuevoPedido);

            //-- Guardar la lista actualizada de pedidos en el archivo tienda.json
            fs.writeFile(RUTA_TIENDA_JSON, JSON.stringify(tienda, null, 2), 'utf-8', (err) => {
                if (err) {
                    console.error('Error al escribir en el archivo tienda.json:', err);
                    res.writeHead(500);
                    res.end();
                } else {
                    //-- Vaciar el carrito del usuario en la base de datos
                    const usuarioIndex = tienda.usuarios.findIndex(u => u.nombre === user);
                    if (usuarioIndex !== -1) {
                        tienda.usuarios[usuarioIndex].carrito = [];
                    }

                    //-- Guardar la lista actualizada de usuarios en el archivo tienda.json
                    fs.writeFile(RUTA_TIENDA_JSON, JSON.stringify(tienda, null, 2), 'utf-8', (err) => {
                        if (err) {
                            console.error('Error al escribir en el archivo tienda.json:', err);
                            res.writeHead(500);
                            res.end();
                        } else {
                            //-- Eliminar la cookie del carrito
                            res.setHeader('Set-Cookie', `carrito=; Max-Age=0; charset=utf-8; SameSite=None; Path=/`);
                            
                            // Crear HTML del pedido realizado
                            const pedidoHTML = `
                                <ul class="compra-realizada-lista">
                                    <li class="datos"><strong>Usuario:</strong> ${user}</li>
                                    <li class="datos"><strong>Dirección de envío:</strong> ${direccion}</li>
                                    <li class="datos"><strong>Productos:</strong>
                                        <ul class="productos-lista">
                                            ${carrito.map(producto => `<li class="producto-item">${producto}</li>`).join('')}
                                        </ul>
                                    </li>
                                </ul>
                            `;

                            // Leer contenido de compra-exitosa.html
                            fs.readFile(RUTA_COMPRA_EXITOSA, 'utf8', (err, data) => {
                                if (err) {
                                    console.error('Error al leer el archivo compra-exitosa.html:', err);
                                    res.writeHead(500);
                                    res.end();
                                } else {
                                    // Reemplazar el marcador <!-- COMPRA_REALIZADA --> con el HTML del pedido
                                    let nuevoContenido = data.replace('<!-- COMPRA_REALIZADA -->', pedidoHTML);
                                    nuevoContenido = nuevoContenido.replace('<!-- HTML_EXTRA -->', `<li class="nav-menu-item"><a href="perfil.html" class="nav-menu-link nav-link">${user}</a></li>
                                <li class="nav-menu-item"><a href="/logout" class="nav-menu-link nav-link">Log out</a></li>`)

                                    // Enviar la página HTML como respuesta
                                    res.writeHead(200, { 'Content-Type': 'text/html' });
                                    res.end(nuevoContenido);
                                }
                            });
                        }
                    });
                }
            });
        } else {
            //-- Mostrar los productos que no tienen stock suficiente
            const mensajeError = `<p>Los siguientes productos no están disponibles: ${resultado.productosSinStock.join(', ')}</p>`;
            replaceTexto(res, RUTA_COMPRA, 'text/html', '<!-- AVISO -->', mensajeError);
            res.end();
        }
```

### Búsqueda con autocompletado

En la página principal y en la página de los productos aparece la **caja de búsqueda**. Al escribir 3 o más caracteres, aparece un **menú desplegable** con las opciones. Si se pincha en una de las opciones te redirigirá a la página del producto seleccionado.

Si se introducen dos caracteres no aparece el menú desplegable:

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/dos%20caracteres%20busqueda.png)

Cuando se introducen tres o más caracteres:

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/09ee45cf61a93805f514514d8c2886a5868a3020/P2/wiki/tres%20caracteres%20busqueda.png)

En este fragmento del servidor web maneja la solicitud de ```/buscar```. El servidor recibe el parámetro de búsqueda, verifica que tenga al menos 3 caracteres y luego filtra los productos que coinciden con el término de búsqueda. Si hay coincidencias, genera una página HTML con los resultados y la envía como respuesta:

```javascript
    //-- Petición de búsqueda de productos
    } else if (url.pathname === '/buscar') {
        // Lee los parámetros de búsqueda de la URL
        let param1 = url.searchParams.get('param1');
        param1 = param1.toUpperCase();

        // Verifica si el parámetro tiene al menos 3 caracteres
        if (param1.length >= 3) {
            console.log("Param: " + param1);

            // Filtra los productos basados en el parámetro de búsqueda
            let result = productos.filter(prod => prod.nombre.toUpperCase().includes(param1));

            // Construye una página HTML con los resultados de la búsqueda
            let htmlResponse = '';
            result.forEach(producto => {
                htmlResponse += `<p><a href="/producto${producto.id}.html">${producto.nombre}</a></p>`;
            });

            // Envía la página HTML como respuesta
            res.writeHead(200, { 'Content-Type': 'text/html' });
            res.end(htmlResponse);
        } else {
            // Respuesta vacía si la longitud del parámetro es menor a 3 caracteres
            res.writeHead(200, { 'Content-Type': 'text/html' });
            res.end();
        }
```

Este el fichero **busqueda.js**, que se ejecuta en el cliente. Este fichero se encarga de capturar la entrada del usuario en la caja de búsqueda y enviar una solicitud al servidor cuando el valor de búsqueda tiene al menos 3 caracteres. Los resultados de la búsqueda se muestran en la página HTML:

```javascript
console.log("Ejecutando Javascript de la búsqueda...");

//-- Elementos HTML para mostrar información
const display = document.getElementById("display");

//-- Caja de búsqueda
const search_box = document.getElementById("search-box");

//-- Retrollamada del botón de Ver productos
search_box.oninput = () => {
    console.log(search_box.value.length);

    //-- La petición se realiza solo si hay al menos 3 caracteres
    if (search_box.value.length >= 3) {
        //-- Procesar los resultados de la búsqueda
        fetch('/buscar?param1=' + search_box.value)
            .then(response => response.text())
            .then(htmlResponse => {
                // Insertar los resultados de la búsqueda en el elemento "display"
                display.innerHTML = htmlResponse;
            })
            .catch(error => {
                console.error('Error en la búsqueda:', error);
                display.innerHTML = '<p>ERROR</p>';
            });
    } else {
        display.innerHTML = "";
    }
};

```

### Mejoras realizadas

* Se han añadido **dos nuevos campos** al objeto de **usuarios**:
  * _contraseña_: Almacena la contraseña del usuario.
  * _carrito_: Es una lista que almacena los productos que el usuario ha agregado la cookie _carrito_. 
* Se han añadido **nuevos campos** al objeto de **productos**:
  * _id_: Identificador único del producto.
  * _foto_: Nombre del archivo de la imagen del producto.
  * _unidades_: Cantidad de unidades del producto por paquete.
  * _precio_: Precio del producto.
* Se ha añadido en el **Log In** una contraseña, que puede verse si se pulsa el ojo que aparece a la derecha del campo de la contraseña.
  * Se tiene que autenticar la identidad para iniciar sesión, si la contraseña no es válida, aparece un aviso.
  * Si se introduce un nombre de usuario desconocido redirige a la página de registro.
* Se ha añadido un botón de **Sign Up**, que crea un objeto nuevo y se guarda en la base de datos en usuarios.
  * Este botón está añadido en las páginas Log In, página principal y página de los productos (cuando no se ha iniciado sesión).
  * Se permite la visualización de la contraseña igual que en el Log In.
  * Se comprueba que el nombre de usuario y dirección de correo sean únicas y no se repite en la base de datos, sino aparecerá un aviso.
  * Se comprueba que el formato de correo electrónico sea válido, sino aparecerá un aviso.
  * Se comprueba que se completan todos los campos, sino aparecerá un aviso.
* Se ha añadido un botón de **Log Out** en la barra de navegación, cuando se inicia sesión. Borra las cookies de user y de carrito del navegador.

```javascript
    //-- Si la URL es /logout, manejar el log out eliminando las cookies de user y carrito
    } else if (url.pathname === '/logout') {
        res.setHeader('Set-Cookie', ['user=; Max-Age=0; SameSite=None; Path=/', 'carrito=; Max-Age=0; charset=utf-8; SameSite=None; Path=/']);
        res.writeHead(302, { 'Location': '/' });
        res.end();
```

* Se ha añadido dentro del **carrito** las siguiente mejoras:
  * Si está vacío el carrito de la compra no te permite que finalices la compra.
  * Si hay un producto sin stock te indica el producto que no tiene stock y no te permite finalizar la compra.
  * Un botón que añade un producto a la cookie _carrito_ y actualiza el carrito del usuario en la base de datos.
  * Un botón que quita un producto a la cookie _carrito_ y actualiza el carrito del usuario en la base de datos.
* Se ha añadido en la página que **finaliza la compra** las siguientes mejoras:
  * Si no se completa la dirección aparece un aviso.
  * Si la tarjeta de crédito no es un número aparece un aviso.
  * Si la tarjeta de crédito no es de 16 dígitos también aparece un aviso.
  * Cuando se concluye una compra correctamente se resta el stock del producto en la base de datos.
* Se ha añadido en la página de **confirmación de la compra** las siguientes mejoras:
  * Aparecen los detalles pedido que son:
    * El nombre del usuario
    * La dirección de envío
    * Un listado de los productos comprados
* Se ha añadido funcionalidad al nombre de usuario, cuando se inicia sesión. Es un botón que te lleva a una página que se llama **Mi Perfil**. En ella aparecen los pedidos guardados en la base de datos que haya realizado el usuario.

Así se ve el perfil del usuario **laura**:

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/d594d387cf2183f4a3999ed29612a730f0f451bc/P2/wiki/mi%20perfil.png)

(Inventarme calles tampoco es lo mío 😆).

* He añadido el recurso ```/productos```. La función ```mostrarProductos``` genera una lista de productos desde el archivo _tienda.json_. Separa los productos en disponibles y no disponibles, y construye una página HTML dinámica que muestra ambas listas.

```javascript
//-- Función para generar la lista de productos desde el archivo tienda.json
function mostrarProductos(res) {
    const disponibles = [];
    const noDisponibles = [];

    //-- Separa los productos si tiene o no stock
    productos.forEach(producto => {
        if (producto.stock > 0) {
            disponibles.push(producto);
        } else {
            noDisponibles.push(producto);
        }
    });

    const htmlProductos = `
        <!DOCTYPE html>
        <html lang="en">
        <head>
            <meta charset="UTF-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <title>Productos disponibles</title>
        </head>
        <body>
            <h1>Productos disponibles:</h1>
            <ul>
                ${disponibles.map(producto => `<li>${producto.nombre} - Stock: ${producto.stock}</li>`).join('')}
            </ul>
            <h1>Productos no disponibles:</h1>
            <ul>
                ${noDisponibles.map(producto => `<li>${producto.nombre} - Stock: ${producto.stock}</li>`).join('')}
            </ul>
        </body>
        </html>
    `;
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end(htmlProductos);
}
```

He puesto el stock a cero de las _Croquetas de Espinacas con Piñones_.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9cf49a37997f5c7c6d7155c395acb9baf2360f20/P2/wiki/productos%20stock.png)

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)  

![URJC](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P2/wiki/images.png)

## Licencia
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/23e1543ac878e046ff0c4da05a1025e036136b7d/P2/wiki/CC_BY-SA_icon.png)

## Enlaces
* [JSON - Wikipedia](https://es.wikipedia.org/wiki/JSON)
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)  

![URJC](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P2/wiki/images.png)

## Licencia
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/23e1543ac878e046ff0c4da05a1025e036136b7d/P2/wiki/CC_BY-SA_icon.png)

## Enlaces
* [JSON - Wikipedia](https://es.wikipedia.org/wiki/JSON)
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)