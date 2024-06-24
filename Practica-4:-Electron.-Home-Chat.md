![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P4/wiki/Pr%C3%A1ctica%204.png)

# Practica 4: Electron. Home Chat

## Índice
* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
  * [Mejoras realizadas](#Mejoras-realizadas)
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

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/5eb97ca2ed0f9e0c9adbc4ddb73cc9da8960ada3/P4/wiki/gui.png)

7. Copia la dirección IP y pégala en el navegador. ¡Voilà el servidor se ha convertido en una ****aplicación Electron****!

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/8eb2357477b67016630843c5cd537105af3067e0/P4/wiki/chat.png)

### Documentación técnica

Esta aplicación parte de la [práctica 3](https://github.com/lpmachado2020/LTAW-Practicas/wiki/Práctica-3:-Websockets.-Chat) donde se pedía convertir el servidor de la práctica anterior en una **aplicación Electron nativa**. 

Cuenta con una **interfaz gráfica** que muestre la siguiente información:

* Versión de node
* Versión de Electron
* Versión de Chrome
* Arquitectura
* Plataforma
* Directorio donde se encuentra el servidor
* El número de usuarios conectador
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados

La URL a la que se conectan los clientes deberá **obtener la dirección IP** de la **máquina** en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena).

### Mejoras realizadas

* Mostrar información del sistema: arquitectura, máquina y directorio

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P4/wiki/images.png)

## Licencia
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P4/wiki/CC_BY-SA_icon.png)

## Enlaces
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)