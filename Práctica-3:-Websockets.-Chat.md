![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P3/wiki/Pr%C3%A1ctica%203.png)

# Práctica 3: Websockets. Chat

## Índice
* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
  * [Módulos](#Módulos)
  * [Server.js](#Server.js)
  * [Cliente.js](#Sliente.js)
  * [Mejoras realizadas](#Mejoras-realizadas)
* [Autora](#Autora)
* [Licencia](#Licencia)
* [Enlaces](#Enlaces)

## Especificaciones

Hacer una **aplicación Web de Chat**, en el que múltiples usuarios puedan hablar entre sí a través del **Navegador**. La aplicación consiste en un programa servidor hecho en **node.js**, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un **mensaje de bienvenida**, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo.

Para el **intercambio de datos** entre los clientes y el servidor se utilizará la **biblioteca socket.io**. Además, la aplicación web se desarrollará utilizando el paquete **express** de Node.

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán).

* **/help**: Mostrará una lista con todos los comandos soportados
* **/list**: Devolverá el número de usuarios conectados
* **/hello**: El servidor nos devolverá el saludo
* **/date**: Nos devolverá la fecha

Cuando el servidor detecta que llega un **mensaje que empieza por el carácter '/'**, lo interpretará como un comando y lo procesará (pero **no lo enviará al resto de usuarios del chat**). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat.

Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en _markdown_ en la wiki de la práctica P3. Si haces mejoras, índicalas explícitamente en la documentación.

### Mejoras

Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Incluir sonidos cuando se reciben mensajes
* Permitir que los usuarios tengan nicknames
* Añadir la funcionalidad de "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados
* Mensajes directos entre usuarios

## Manual de usuario

1. Se necesita tener **instalado _node.js_** y **_Visual Studio Code_**. Puedes descargar _node.js_ desde la [web](https://nodejs.org/) y desde [aquí](https://code.visualstudio.com/download) _VSCode_.
Yo he utilizado la última versión estable de _node.js_: **20.11.0**. Para poder acceder a la versión puedes utilizar el siguiente comando desde un terminal a través de _VSCode_:
```
node -v
```
2. Para acceder a los ficheros que componen mi **chat** tienes que **descargar** la [carpeta P3](https://github.com/lpmachado2020/LTAW-Practicas/tree/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3) o **clonar** mi [repositorio](https://github.com/lpmachado2020/LTAW-Practicas).

Una vez descargado todo:

3. **Abre un terminal** desde la **carpeta P3**, se puede desde _VSCode_ situando el cursor sobre el archivo y clicando el botón derecho. Aparecerá la opción _Open in Integrated Terminal_.

4. **Instala** los siguientes **módulos** (si no los tienes ya instalados globalmente):

```
npm i colors
npm i express
npm i socket.io
```

5. Para **activar el servidor** del chat ejecute el siguiente comando:
```
node server.js
```
6. Para acceder al **chat**, abre el navegador y escribe lo siguiente: https://localhost:9090/ o http://127.0.0.1:9090/
Esto significa: "_Conéctate al puerto 9090 de tu propia máquina_".

Con estos seis pasos deberías poder ver la página _Home_ de mi chat **talkio** 😁.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3/wiki/home.png)

Y cuando quieras apagar el servidor presiona ```Ctrl + C``` desde el terminal donde lo has activado.

## Documentación técnica

La aplicación se llama **talkio**, es un programa servidor hecho en **node.js**. Cuando se accede a **talkio** la primera página que aparece es el _Home_, donde se tiene que introducir un **nombre de usuario**. Si se introduce un nombre de usuario en uso le aparecerá un aviso en la misma página.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3/wiki/home-error.png)

Los clientes al conectarse les aparece un mensaje de bienvenida, que el resto no pueden ver, pero se les avisa del nuevo usuario conectado. Todos los mensajes que envíen son visibles para el resto de clientes conectados.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3/wiki/chat1.png)

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3/wiki/chat2.png)

Exceptuando los siguientes mensajes que empiecen por el carácter **/**. El servidor lo interpreta como un comando y lo procesa, pero **no lo envía al resto de usuarios del chat**. 

* **/help**: Mostrará una lista con todos los comandos soportados
* **/list**: Devolverá el número de usuarios conectados
* **/hello**: El servidor nos devolverá el saludo
* **/date**: Nos devolverá la fecha

Si se introduce un comando diferente a los soportados, aparecerá un mensaje indicando que ese comando no lo reconoce.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3/wiki/escribiendo.png)

### Módulos

Para el **intercambio de datos** entre los clientes y el servidor se utiliza la **biblioteca socket.io**. Además, la aplicación web se desarrolla utilizando el paquete **express** de Node.

Dependencias incluidas en el fichero _**package.json**_:
```json
{
  "dependencies": {
    "colors": "^1.4.0",
    "express": "^4.19.2",
    "socket.io": "^4.7.5"
  }
}
```

### Server.js

Configuración del servidor:

```javascript
//-- Cargar las dependencias
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');

//-- Puerto de escucha del servidor
const PUERTO = 9090;

//-- Crear una nueva aplicación web
const app = express();

//-- Crear un servidor, asociado a la App de express
const server = http.Server(app);

//-- Crear el servidor de websockets, asociado al servidor http
const io = socket(server);

// Configurar para que Express entienda los datos enviados desde el formulario
app.use(express.urlencoded({ extended: true }));
```

Cuando el usuario accede desde su navegador al recurso **/**, se le redirige al _home.html_:
```javascript
//-- Definir el punto de entrada principal de mi aplicación web
app.get('/', (req, res) => {
    //-- Si accede al recurso '/' envíale a la página home.html para que introduzca su nickname
    res.sendFile(__dirname + '/public/home.html');
});
```

Ruta para los archivos estáticos que están en la carpeta **public**:
```javascript
//-- Esto es necesario para que el servidor le envíe al cliente la
//-- biblioteca socket.io para el cliente
app.use('/', express.static(__dirname + '/'));

//-- El directorio público contiene ficheros estáticos
app.use(express.static('public'));
```

Manejo de la solicitud de **/login**:
```javascript
// Manejar la solicitud POST del formulario de inicio de sesión
app.post('/login', (req, res) => {
    const username = req.body.username; //-- Extraemos el nombre del usuario del cuerpo
    const usernames = Object.values(users); //-- Obtenemos una lista con los nombres de usuarios
    
    //-- Si el nombre de usuario ya ha sido introducido
    if (usernames.includes(username)) {
        //-- Redirige a la página de home.html pero muestra un error
        return res.redirect('/?error=El nombre de usuario ya está en uso. Por favor, elige otro.');
    } else {
        //-- Si el usuario es válido redirigeme al chat.html
        console.log(`-- Usuario ingresado: ${username.green} --`);  //-- Aparece en verde el nombre del usuario
        res.redirect('/chat.html');
    }
});
```

La gestión de **WebSockets**, maneja la **comunicación en tiempo real** entre el servidor y los clientes. Esto incluye la gestión de nuevas conexiones, las desconexiones, los mensajes en el chat, los comandos y la notificaciones de escritura de un usuario al resto.

```javascript
//-- Almacena los usuarios conectados
const users = {};

//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexión recibida
io.on('connection', (socket) => {
    let username;   //-- Variable para almacenar el nombre de usuario

    //-- Evento setUsername
    socket.on('setUsername', (name) => {
        username = name;    //-- El nombre recibido ahora es username
        users[socket.id] = username;    //-- Almacena el nombre de usuario en el objeto users con el id del socket como clave
        socket.emit('message', `¡Bienvenido al chat, ${username}!`);    //-- Envía la usuario que se acaba de conectar un mensaje de bienvenida
        socket.broadcast.emit('message', `${username} se ha unido al chat`);    //-- Al resto se les notifica del nuevo usuario conectado
        io.emit('updateUserList', Object.values(users));    //-- Se actualiza la lista de los usuarios conectados
        console.log(`** NUEVA CONEXIÓN: ${username} **`.yellow);    //-- Nos aparece en amarillo la nueva conexión en la consola
    });

    //-- Evento de desconexión
    socket.on('disconnect', function(){
        if (username) { //-- Comprueba si existe usuario
            delete users[socket.id];    //-- Lo eliminamos del objeto user con el id que es la clave
            io.emit('message', `${username} ha abandonado el chat`);    //-- Se notifica al resto de clientes de la desconexión
            io.emit('updateUserList', Object.values(users));    //-- Se actualiza la lista de los usuarios conectados
            console.log(`** CONEXIÓN TERMINADA: ${username} **`.orange);    //-- En la consola aparece la desconexión en naranja  
        }
    });

    //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
    socket.on("message", (msg) => {
        //-- Si el mensaje es /help, /list, /hello y /date solo se manda la respuesta al cliente que lo ha solicitado
        if (msg.startsWith('/')) {  //-- Verificamos que el mensaje empieza por '/'
            let response;   //-- Se almacena la respuesta
            switch (msg) {
                case '/help':   //-- Si el comando es /help muestra todos los comandos que se pueden usar
                    response = "Comandos soportados: /help, /list, /hello, /date";
                    break;
                case '/list':   //-- Si el comando es /list muestra la lista de usuarios conectados
                    response = `Usuarios conectados: ${Object.values(users).join(', ')}`;
                    break;
                case '/hello':  //-- Si es hello, saluda al usuario
                    response = `¡Hola, ${username}! Bienvenido/a al chat!`;
                    break;
                case '/date':   //-- Si es /date, muestra la fecha actual
                    response = `Fecha y hora actual: ${new Date()}`;
                    break;
                default:    //-- Si introduce un comando barra lo que sea diferente manda este aviso
                    response = "Comando no reconocido. Escribe /help para ver la lista de comandos disponibles.";
                    break;
            }
            socket.emit('message', response);   //-- La respuesta se envía al cliente que lo envío con .emit
        } else {
            // Si es un mensaje sin la barra
            console.log("Mensaje Recibido!: " + msg.blue);
            io.emit('message', `${username}: ${msg}`);  //-- Envíalo a todos poniéndo el nombre de usuario antes y luego el mensaje enviado
        }
    });

    //-- Emitimos el mensaje de escribiendo a todos, si para también
    socket.on('typing', () => {
        socket.broadcast.emit('typing', username);
    });

    socket.on('stopTyping', () => {
        socket.broadcast.emit('stopTyping', username);
    });
});
```

El servidor al arrancar, indica el puerto de escucha:

```javascript
//-- Lanzar el servidor HTTP
//-- ¡Que empiecen los juegos de los WebSockets!
server.listen(PUERTO);
console.log("Escuchando en puerto: " + PUERTO);
```

### Cliente.js

Obtenemos los elementos de la interfaz del fichero chat.html:

```javascript
//-- Elementos del interfaz
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");
const sound_notification = document.getElementById("sound-notification");
const user_list = document.getElementById("user_list");
const typingDisplay = document.getElementById("typingDisplay");
```

Creación del websocket para establecer la coneción con el servidor:

```javascript
const socket = io();

let typingTimeout;  //-- Variable que controla el tiempo de escribiendo

socket.on("connect", () => {
    const username = localStorage.getItem('username');  //-- Al conectarse guardamos el username
    if (username) {
      socket.emit('setUsername', username); //-- Se lo enviamos al servidor
    }
});
```

Los mensajes recibidos se muestran en el _display_. Si el mensaje es para un único cliente, se clasifica como _server-message_ para un estilo especial. Además, se reproduce un sonido de notificación cada vez que llega un mensaje.

```javascript
socket.on("message", (msg) => {
  // Detectar si el mensaje es del servidor y debe ser más claro
  let msgClass = 'message';
  if (msg.includes('Comandos soportados') || msg.includes('Usuarios conectados') || msg.includes('¡Hola,') || msg.includes('Fecha y hora actual') || msg.includes('Comando no reconocido')) {
      msgClass = 'server-message';
  }

  display.innerHTML += `<p class="${msgClass}">${msg}</p>`; //-- Muestra el mensaje recibido con la clase correspondiente
  sound_notification.play();  // Reproducir el sonido cuando se recibe un mensaje
});
```

Actualización de los usuarios conectados:

```javascript
socket.on("updateUserList", (users) => {
    user_list.innerHTML = `${users.join(', ')}`;  //-- Actualiza la lista de los usuarios conectados
});
```

Estos eventos gestionan la visualización de la indicación de que un **usuario está escribiendo**, mostrándolo durante 3 segundos después de que se detecta actividad de escritura.

```javascript
//-- Escuchamos los eventos de escribiendo y su parada para actualizar el estado
socket.on('typing', (username) => {
    typingDisplay.innerHTML = `${username} está escribiendo...`;  //-- Añadimos el texto en el typing display
    //-- Establecemos un temporizador la duración del mensaje de escribiendo
    clearTimeout(typingTimeout);  //-- Elimina el temporizador si ya exisitía y vuelve a empezar de cero
    typingTimeout = setTimeout(() => {
        typingDisplay.innerHTML = '';
    }, 3000); //-- Pasados los 3 segundos borra el mensaje de alguien está escribiendo
});

socket.on('stopTyping', (username) => {
    typingDisplay.innerHTML = ''; //-- Cuando deja de escribir vacía el campo
});
```

Cuando el usuario empieza a escribir, se envía un evento _typing_ al servidor. Si deja de escribir durante más de un segundo, se envía un evento stopTyping. Al enviar un mensaje, se envía al servidor y se limpia la entrada de texto.

```javascript
msg_entry.addEventListener('input', () => { //-- Si alguien escribe algo el evento se activa
    socket.emit('typing');  //-- Se envía el evento al servidor
    clearTimeout(typingTimeout);
    typingTimeout = setTimeout(() => {
        socket.emit('stopTyping');  //-- Si pasado un segundo no se está escribiendo se para el mensaje de que alguien está escribiedno
    }, 1000);
});

//-- Al apretar el botón se envía un mensaje al servidor
msg_entry.onchange = () => {
    if (msg_entry.value) {
      socket.send(msg_entry.value); //-- Al hacer enter se envía el mensaje
    }
    
    //-- Borrar el mensaje actual de la caja donde se escribe
    msg_entry.value = "";
}
```

### Mejoras realizadas

* Añadido favicon
* Creación de logo
* Los clientes tienen nombre de usuario/nicknames
* Funcionalidad de "x está escribiendo..."

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/9d8c4650031f246ce849eaf1c2431c5c4453c899/P3/wiki/escribiendo.png)

* Sonido cuando se reciben mensajes
* Mostrar los usuarios que están conectados

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)  

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P3/wiki/images.png)

## Licencia 
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P3/wiki/CC_BY-SA_icon.png)

## Enlaces
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)