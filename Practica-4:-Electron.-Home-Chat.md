![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P4/wiki/Pr%C3%A1ctica%204.png)

# Practica 4: Electron. Home Chat

## Índice
* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
  * [Server.js. Electron](#Electron)
  * [Index.js](#Index.js)
  * [Mejoras realizadas](#Mejoras-realizadas)
  * [Conclusión](#Conclusión)
* [Autora](#Autora)
* [Licencia](#Licencia)
* [Enlaces](#Enlaces)

## Especificaciones
Convertir el **servidor de Chat** de la práctica 3 en una **aplicación Electron nativa**. Debe tener una **interfaz gráfica** que muestre la siguiente información:

* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados

La URL a la que se conectan los clientes deberá **obtener la dirección IP** de la **máquina** en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena).

En la **versión básica** de la aplicación no hace falta que esté **empaquetada**. Basta con que arranque al ejecutar ```npm start```

Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Empaquetado de la app, para el sistema operativo que uses
* Mostrar la URL de conexión mediante un código QR en la interfaz gráfica. De esta manera la gente lo puede abrir fácilmente desde sus móviles sin escribir nada
* Mostrar más información del sistema: arquitectura, máquina, directorios...

### Manual de usuario 

1. Se necesita tener **instalado _node.js_** y **_Visual Studio Code_**. Puedes descargar _node.js_ desde la [web](https://nodejs.org/) y desde [aquí](https://code.visualstudio.com/download) _VSCode_.
Yo he utilizado la última versión estable de _node.js_: **20.11.0**. Para poder acceder a la versión puedes utilizar el siguiente comando desde un terminal a través de _VSCode_:
```
node -v
```
2. Para acceder a los ficheros que componen mi **chat** tienes que **descargar** la [carpeta P4](https://github.com/lpmachado2020/LTAW-Practicas/tree/f1946d5b076cd892cef2578e1b9aab621388f66d/P4) o **clonar** mi [repositorio](https://github.com/lpmachado2020/LTAW-Practicas).

Una vez descargado todo:

3. **Abre un terminal** desde la **carpeta P4**, se puede desde _VSCode_ situando el cursor sobre el archivo y clicando el botón derecho. Aparecerá la opción _Open in Integrated Terminal_.

4. **Instala** los siguientes **módulos** (si no los tienes ya instalados globalmente):

```
npm i colors
npm i electron
npm i express
npm i ip
npm i socket.io
```

5. Para **lanzar** la aplicación ejecute el siguiente comando:
```
start npm
```

6. Se abrirá una ventana con la GUI, donde te aparecerá al **dirección IP** para acceder al chat:

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/399f16b8cb575d3c2846b55fd59f5bff374daf34/P4/wiki/gui.png)

7. **Copia** la **dirección IP** y **pégala** en **el navegador**. ¡_Voilà_ el servidor se ha convertido en una ****aplicación Electron**** 😎!

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/8eb2357477b67016630843c5cd537105af3067e0/P4/wiki/chat.png)

Y cuando quieras cerrar la aplicación presiona ```Ctrl + C``` desde el terminal donde lo has activado o cierra la ventana directamente.

### Documentación técnica

Esta aplicación parte de la [práctica 3](https://github.com/lpmachado2020/LTAW-Practicas/wiki/Práctica-3:-Websockets.-Chat) cuyo objetivo es convertir el servidor de la práctica anterior en una **aplicación Electron nativa**. 

Cuenta con una **interfaz gráfica** que muestre la siguiente información:

* Versión de **_node_**
* Versión de **_Electron_**
* Versión de **_Chrome_**
* **Arquitectura**
* **Plataforma**
* **Directorio** donde se encuentra el servidor
* El **número de usuarios conectados**
* **URL** a la que se deben **conectar los clientes** para **chatear**.

Se obtiene importando el módulo ```ip```:
```javascript
const ip = require('ip');   //-- Cargar el módulo de ip

//-- Dirección del chat
const dirección_ip = `${ip.address()}:${PUERTO}`;
```

* Muestra los **mensajes** que **llegan al servidor** del resto de usuarios
* **Botón de pruebas** para **enviar un mensaje a todos los clientes conectados**

Cada vez que se **conectan nuevos usuarios**, se **actualiza** el campo de **Usuarios Conectados**. Al pulsar el **botón de pruebas**, se envía un mensaje a los clientes y se muestra en la sección de mensajes para **verificar que se ha enviado correctamente**. En esta sección también se muestran los **mensajes intercambiados entre los usuarios**, junto con sus nombres de usuario.

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/399f16b8cb575d3c2846b55fd59f5bff374daf34/P4/wiki/interfaz-interacci%C3%B3n.png)

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/399f16b8cb575d3c2846b55fd59f5bff374daf34/P4/wiki/chat-interacci%C3%B3n.png)

### Server.js. Electron

El **servidor** se configura para que **lance la aplicación** utilizando **Electron** de la siguiente forma:

```javascript
//------------------- ELECTRON
console.log("Arrancando electron...");

//-- Variable para acceder a la ventana principal
//-- Se pone aquí para que sea global al módulo principal
let win = null;

//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', () => {
    console.log("Evento Ready!");

    //-- Crear la ventana principal de nuestra aplicación
    win = new electron.BrowserWindow({
        width: 1200,   //-- Anchura 
        height: 800,  //-- Altura

        //-- Permitir que la ventana tenga ACCESO AL SISTEMA
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
        }
    });

    //-- En la parte superior se nos ha creado el menu
    //-- por defecto
    //-- Si lo queremos quitar, hay que añadir esta línea
    win.setMenuBarVisibility(false)

    //-- Cargar interfaz gráfica en HTML
    win.loadFile("public/index.html");

    //-- Esperar a que la página se cargue y se muestre
    //-- y luego enviar el mensaje al proceso de renderizado para que 
    //-- lo saque por la interfaz gráfica
    win.on('ready-to-show', () => {
        // win.webContents.send('print', "MENSAJE ENVIADO DESDE PROCESO MAIN");
        win.webContents.send('lista_usuarios', count);
        win.webContents.send('ip', dirección_ip);
    });
});

//-- Esperar a recibir los mensajes de botón apretado (Test) del proceso de 
//-- renderizado. Al recibirlos se escribe una cadena en la consola
electron.ipcMain.handle('test', (event, message) => {
    console.log("-> Mensaje: " + message);
    io.send(message);   //-- Mensaje desde el servidor a todos los clientes
});
```

Puedes acceder al código completo desde [aquí](https://github.com/lpmachado2020/LTAW-Practicas/blob/399f16b8cb575d3c2846b55fd59f5bff374daf34/P4/public/index.js).

### Index.js

El fichero _index.js_ maneja el **proceso de renderizado** de la **aplicación Electron**:

```javascript
const electron = require('electron');

console.log("Hola desde el proceso de la web...");

//-- Obtener elementos de la interfaz
const btn_test = document.getElementById("btn_test");
const display = document.getElementById("display");
const version_node = document.getElementById("info1");
const version_chrome = document.getElementById("info2");
const version_electron = document.getElementById("info3");
const info4 = document.getElementById("info4");
const info5 = document.getElementById("info5");
const info6 = document.getElementById("info6");
const users = document.getElementById('lista_usuarios');
const ip = document.getElementById('ip');

//-- Acceder a la API de node para obtener la info
//-- Sólo es posible si nos han dado permisos desde
//-- el proceso princpal
version_node.textContent = process.versions.node;
version_chrome.textContent = process.versions.chrome;
version_electron.textContent = process.versions.electron;

info4.textContent = process.arch;
info5.textContent = process.platform;
info6.textContent = process.cwd();

//-- Botón de prueba mensaje del servidor a los clientes
btn_test.onclick = () => {
    console.log("Botón prueba!");
    //-- Enviar mensaje al proceso principal
    electron.ipcRenderer.invoke('test', "Mensaje de prueba del servidor!!!");
    display.innerHTML += "<p>Mensaje de prueba del servidor!!!</p>";
}

//-- Mensaje recibido del proceso Main --> Server.js
//-- Recibimos el número de usuarios conectados
electron.ipcRenderer.on('lista_usuarios', (event, message) => {
    console.log("Recibido: " + message);
    users.textContent = message;
});

//-- Recibimos la dirección ip
electron.ipcRenderer.on('ip', (event, message) => {
    console.log("Recibido: " + message);
    ip.textContent = message;
});

//-- Evento recibido del proceso principal con los mensajes de los clientes
electron.ipcRenderer.on('message', (event, message) => {
    display.innerHTML += '<p>' + message + '</p>';
});
```

### Mejoras realizadas

* Mostrar información del sistema: arquitectura, máquina y directorio

### Conclusión

Aquí acaban mis prácticas de la asignatura LTAW. Todas ellas están hechas con mucho 'mimo' y espero que a quién las lea les sirva para su aprendizaje también. Ha sido un place aprender un poquito del funcionamiento del _back-end_. Gracias por llegar hasta aquí 😊.

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P4/wiki/images.png)

## Licencia
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P4/wiki/CC_BY-SA_icon.png)

## Enlaces
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)