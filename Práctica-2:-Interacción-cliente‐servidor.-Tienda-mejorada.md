![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/23e1543ac878e046ff0c4da05a1025e036136b7d/P2/wiki/Pr%C3%A1ctica%202.png)

# Práctica 2: Interacción cliente-servidor. Tienda mejorada

## Índice
* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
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

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/8f2e3741664901f1099b5a2376949bcc8332691a/P2/wiki/Pagina%20principal.png)

¡Bienvenido a **Croqueteando**! 😋 (pero mejorada 😉)

## Documentación técnica

Esta versión de la tienda **Croqueteando**, parte de la versión de la [práctica 1](https://github.com/lpmachado2020/LTAW-Practicas/wiki/Pr%C3%A1ctica-1.-Node.js:-Tienda-B%C3%A1sica). Se han introducido 

### Base de datos en fichero JSON

### Front-end

### Usuarios

### Login

### Carrito de la compra

### Procesamiento de la compra

### Búsqueda con autocompletado

### Mejoras realizadas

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