![](https://github.com/lpmachado2020/LTAW-Practicas/blob/abb8bd30157cec0b06caf5d3107f7226c118ee7f/P1/wiki/Pr%C3%A1ctica%201.png)

# Práctica 1

## Índice
* [Especificaciones](#Especificaciones)
  * [Servidor web](#Servidor-web)
  * [Front-end](#Front-end)
  * [Mejoras](#Mejoras)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)
  * [Mejoras realizadas](#Mejoras-realizadas)
* [Enlaces](#Enlaces)
* [Licencia](#Licencia)
## Especificaciones

Crear una **aplicación web** que sea una **tienda _on-line_**. Deberás crear tanto el **servidor web** (_back-end_) como la presentación al usuario (_front-end_). Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en **markdown en la wiki** de la **práctica P1**. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas.

Si has incluido **mejoras** con respecto a la práctica básica, **indícalo explícitamente** en la documentación (Sólo se evaluará como mejora lo que hayas indicado).

### Servidor web

El servidor web se debe implementar utilizando **nodejs**. Se deben utilizar explícitamente los módulos **http** y **fs**, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la **carpeta P1** con el nombre _**tienda.js**_. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe escuchar en el **puerto 9090**. El servidor debe ser capaz de servir correctamente archivos **html**, **css**, **javascript** e **imágenes**. En caso de solicitarse algún **recurso no disponible**, debe generar una **página html de error**.

### Front-end

La tienda estará hecha con **páginas estáticas**, en HTML y css (y javascript como mejora). Deberá haber al menos una **página principal** donde se muestren al menos **3 productos diferentes**, cada uno con su **imagen** y un **enlace** a una página propia. Desde la página de cada artículo se debe poder volver a la principal.

### Mejoras

Puedes incluir las **mejoras** que quieras, tanto a nivel de _**front-end**_ como de _**back-end**_. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho.

Una mejora que se propone es la siguiente:

* Añadir el recurso ```/ls```, que es una **puerta trasera**. Al solicitarse este recurso se generará una **página html al vuelo** (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.

## Manual de usuario

1. Se necesita tener **instalado** **_node.js_**. Puedes descargarlo desde [la web de nodejs](https://nodejs.org/).  
Yo he utilizado la última versión estable: **20.11.0**. Para poder acceder a la versión puedes utilizar el siguiente comando: 
```
node -v
```
2. Para acceder a los ficheros que componen mi tienda tienes que descargar la **[carpeta P1](https://github.com/lpmachado2020/LTAW-Practicas/tree/main/P1)** o **clonar** mi **[repositorio](https://github.com/lpmachado2020/LTAW-Practicas)**.

Una vez descargado todo:

3. **Abre un terminal** desde la **carpeta P1**, se puede desde _VSCode_ situando el cursor sobre en el archivo y clicando el botón derecho.
4. Ejecute la siguiente línea para activar el servidor de la tienda:
```
node tienda.js
```
5. Para acceder a ella, abre el navegador y escribe lo siguiente: https://localhost:9090/ o http://127.0.0.1:9090/  
Esto significa: "_Conéctate al puerto 9090 de tu propia máquina_".

Con estos cinco pasos deberías poder ver lo siguiente: 

# añadir imagen de la página principal

¡Bienvenido a **Croqueteando**! 😋

6. Y cuando quieras apagar el servidor presiona ```Ctrl + C```.

## Documentación técnica

# terminar web y terminar esta parte

### Mejoras realizadas

## Autor
[Laura Machado](https://github.com/lpmachado2020/LTAW-Practicas)

## Licencia
![](https://github.com/lpmachado2020/LTAW-Practicas/blob/3f84a27246ceb380f6eabe7eef7b40ea7df5aa13/P1/wiki/CC_BY-SA_icon.png)

## Enlaces
[Markdowm - Wikipedia](https://es.wikipedia.org/wiki/Markdown)  
[Ingeniería en Sistemas Audiovisuales y Multimedia - URJC](https://www.urjc.es/universidad/calidad/637-ingenieria-en-sistemas-audiovisuales-y-multimedia)  
[Laboratorios Docentes de la EIF](https://labs.eif.urjc.es)  
[Universidad Rey Juan Carlos de Madrid](https://www.urjc.es)