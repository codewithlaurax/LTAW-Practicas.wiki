![Portada](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P3/wiki/Pr%C3%A1ctica%203.png)

# Práctica 3: Websockets. Chat

## Índice
* [Especificaciones](#Especificaciones)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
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

## Documentación técnica

## Autora
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)  

![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P3/wiki/images.png)

## Licencia 
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/c477ca8215626ae9201a5d4e7cc5fbe3272b8663/P3/wiki/CC_BY-SA_icon.png)

## Enlaces
* [Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
* [Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)