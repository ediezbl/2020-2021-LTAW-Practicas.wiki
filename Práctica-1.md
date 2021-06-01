# Portada 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P1/wiki/portadapractica1.JPG)
# Indice 
* [Introduccion](#Introduccion)
     * [Back-end](#Back-end)
     * [Front-end](#Front-end)
* [Server](#Server)
     * [Importar los modulos necesarios y definicion del puerto](Importar-los-módulos-necesarios-y-definición-del-puerto)
     * [Explicacion paso a paso del codigo del server](Explicacion-paso-a-paso-del-código-del-server)
* [Front-end](#Front-end)
     * [Página Principal](#Página-Principal)
     * [Circuitos](#Circuitos)
* [Manual de usuario](#Manual-de-usuario)
* [Resultados finales](#Resultados-finales)
     * [Circuito de Barcelona](#Circuito-de-Barcelona)
     * [Circuito de Monza](#Circuito-de-Monza)
     * [Circuito de Monaco](#Circuito-de-Monaco)
* [Autor](#Autor)
* [Enlaces](#Enlaces)
* [Licencia](#Licencia)
# Introduccion
Bienvenidos a la práctica 1 de la asignatura LTAW, en ella crearemos un servidor básico en node.js que sea capaz de cumplir con especificaciones que explicare en los siguientes apartados:
## Back-end
1. El servidor tiene que estar hecho en node.js, sin utilizar express.
2. Se deben utlizar explícitamente los módulos http y fs.
3. El servidor debe escuchar en el puerto 9000
4. Si se solicita algun recurso que no esta disponible, el servidor deberá generar una página de error.
## Front-end 
 1. El servidor debera estar hecho con páginas estáticas (HTML, CSS ...)
 2. Debe tener al menos una página principal donde se muestren al menos tres productos 
 3. Cada producto debe tener un enlace a una página propia, donde se muetra una imagen del producto y una pequeña descripcion
# Server 
En esta parte, toca resumir el funcionamiento del server para poder explicarlo mejor voy a dividirlo en subapartados
## Importar los módulos necesarios y definición del puerto 
Importar los módulos y decir el puerto en el que se va a escuchar es sencillo, se definen como contantes ya que no van a cambiar en todo el programa, para los modulos se utiliza require, tal y como se muestra en el siguiente fragmento de código.
```javascript
// Importando los modulos 
const http = require('http');
const fs = require('fs');

// Definiendo el puerto 
const port = 9000;
```
## Explicacion paso a paso del código del server 
Una vez que ya hemos definido todas las contantes que necesitamos, podemos seguir los siguientes pasos:
1. Creamos el servidor con http.createServer y establecemos la función de retrollamada de nuestro servidor 
2. Extraemos el path a partir del módulo URL y comprobamos si es /, si lo es le damos la pagina principal tienda.html
3. Si el path no es / entonces extraemos el nombre del archivo y lo comprobamos con un switch
4. De esta manera a cada archivo, le asociamos el tipo myme correspondiente para que se muestre correctamente.
5. El caso de error se produce cuando el nombre de un archivo no coincide con los archivos que hemos comprobado previamente, en ese caso, servimos la pagina de error.
Esta es la parte del código correspondiente a los cinco puntos comentados anteriormente:
```javascript
// Iniciando el servidor 
const server = http.createServer((req, res) => {
    // Variables
    let filename = "";
    let contentType = "";
    let resCode = 200;
    // Formando la URL
    const url = new URL(req.url, 'http://' + req.headers['host']);
    path = url.pathname;
    console.log(path);
    // Comprobar el path 
    if(path == '/') {
        filename = 'tienda.html';
        contentType = 'text/html';
    } else {
        filename = path.split('/')[1];
        switch(filename) {
            case 'barcelona.html':
            case 'monza.html':
            case 'monaco.html':
            case 'tienda.html':
                contentType = 'text/html';
                break;
            case 'tienda.css':
            case 'error.css':
            case 'barcelona.css':
            case 'monza.css':
            case 'monaco.css':
                contentType= 'text/css';
                break;
            case 'logo-f1.JPG':
            case 'circuito1.JPG':
            case 'circuito2.JPG':
            case 'circuito3.JPG':
            case 'meme.JPG':
                contentType = 'image/jpg';
                break;
            default:
                filename = 'error.html';
                contentType = 'text/html';
                resCode = 404;
                break;
        }
    }
```
Para finalizar, queda la parte en la que accedemos al sistema de ficheros con el módulo fs, esto se puede resumir en los siguientes puntos:
1. Comprobar si el path es distinto de favicon.ico
2. Leer de manera asincrona los archivos, y comprobar si hay algún error 
3. Si no hay ningun error, escribimos la cabecera y mandamos el mensaje de respuesta 
4. Poner el servidor a escuchar en el puerto
Esta es la parte del código correspondiente a los tres puntos comentados anteriormente:
```javascript
 if (path != '/favicon.ico') {
        // Si el path es distinto de favicon.ico 
        // entonces puedo empezar la lectura de archivos.
        fs.readFile(filename, (err, data) => {
            if (err) { // Si ha ocurrido algun error como por ejemplo el fichero no existe
                console.log("Error!!");
                console.log(err.message);
            } else { // no hay error, se produce la lectura normal
                console.log(contentType);
                console.log(filename)
                res.writeHead(resCode, {'Content-Type': contentType});
                res.end(data);
            }
        });
    }
});

server.listen(port);
console.log("Servidor tienda activado. Escuchando en el puerto: " + port);
```
# Front-End 
El front-end tenemos una página html y una hoja de estilo para la página principal y para cada uno de los circuitos
## Página Principal 
El html de la pagina principal se puede resumir en los siguientes puntos:
1. Una etiqueta imagen para el logo
2. Una etiqueta imagen para cada uno de los circuitos
3. Un enlace que contiene un botón para cada circuito 
Este es el código html correspondiente a los tres puntos comentados anteriormente:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="tienda.css">
    <title>tienda</title>
</head>
<body>
    <div class = "logo">
        <img src="logo-f1.JPG" alt="Logo F1" width="300">
    </div>
    <div>
        <img src="circuito1.JPG" alt="Logo circuito 1" class="circuitos">
        <img src="circuito2.JPG" alt="Logo circuito 2" class= "circuitos">
        <img src="circuito3.JPG" alt="Logo circuito 3" class= "circuitos">
    </div>
    <div>
        <a href="barcelona.html">
            <br><button id = "boton1">Ver producto</button>
        </a>
        <a href="monza.html">
            <br><button id = "boton2"> Ver producto</button>
        </a>
        <a href="monaco.html">
            <br><button id = "boton3"> Ver producto</button>
        </a>
    </div>
</body>
</html>
```
A este html le asociamos la siguiente hoja de estilo:
```css
body {
    background-color: red;
}

.logo{
    text-align: center;
  }

.circuitos{
    width: 300px;
    height: 150px;
    padding: 10px;
    margin-top: 8%;
    margin-left: 7%;
  }
  #boton1 {
    position: absolute;
    top: 65%;
    left: 15%;
    color: #ffffff;
    background-color: #1883ba;
    border-radius: 6px;
    border: 2px solid #0016b0;
  }
  
  #boton2 {
    position: absolute;
    top: 65%;
    left: 47%;
    color: #ffffff;
    background-color: #1883ba;
    border-radius: 6px;
    border: 2px solid #0016b0;
  }
  
  #boton3 {
    position: absolute;
    top: 65%;
    left: 78%;
    color: #ffffff;
    background-color: #1883ba;
    border-radius: 6px;
    border: 2px solid #0016b0;
  }
```
## Circuitos 
En este caso en concreto, solo explicaré el html y css de uno de los circuitos ya que el resto son exactamente iguales.
El html de los circuitos puede resumirse en los siguientes puntos:
1. Una etiqueta imagen para el logo 
2. Una tabla, donde a la izquierda se muestra la imagen del circuito y a la derecha se muestra una breve descripcion del mismo y un enlace para volver a la pagina principal
Este es el código html correspondiente a los dos puntos comentados anteriormente:
```html 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="barcelona.css">
    <title>tienda</title>
</head>
<body>
    <div class = "logo">
        <img src="logo-f1.JPG" alt="Logo F1" width="300">
    </div>
    <div>
        <table>
            <tr>
                <th>
                    <img src="circuito1.JPG" alt="Logo circuito 1" id ="imagen1"></th>
                <th>
                    <p>
                        Barcelona es el circuito de casa, es un circuito complicado de adelantar
                        pero te aseguro que con escuchar el rugido de los coches pasando por las 16 
                        curvas que lo componen merecerá la pena. Vente a la grada con nosotros no 
                        te arrepentiras 
                    <p>
                </th>
            </tr>
        </table>
    <div>
        <a href="tienda.html">
            <br><button id = "boton1">Pagina Principal</button>
        </a>
    </div>
</body>
</html>
```
A este html le asociamos la siguiente hoja de estilo:
```css
body {
    background-color: red;
}

.logo {
    text-align: center;
}

#imagen1 {
    text-align: center;
    width: 480px;
    height: 250px;
    padding: 10px;
    margin-left: 20%;
}

#boton1 {
    position: absolute;
    top: 70%;
    left: 46%;
    color: #ffffff;
    background-color: #1883ba;
    border-radius: 6px;
    border: 2px solid #0016b0;
  }
  
  p {
    color: yellowgreen;
    font-size: 189%;
    margin-left: 10%;
    margin-right: 10%;
}
```
# Manual de usuario 
Bien, una vez que hemos llegado hasta aquí, ¿qué es lo que hay que hacer para probar la página web?, pues esto tambíen se puede resumir en los siguientes pasos:
1. [Instalate node](https://nodejs.org/en/)
2. Ejecuta el siguiente comando en el terminal `node tienda.js`
Listo ya puedes empezar a navegar por la página web
# Resultados finales 
En esta parte voy a mostrar los resultados obtenidos cuando despues de haber seguido los pasos mostrados en [Manual de usuario](#Manual-de-usuario)
## Página principal
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P1/wiki/paginaprincipal.JPG)
## Circuito de Barcelona 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P1/wiki/barcelona.JPG)
## Circuito de Monza 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P1/wiki/monza.JPG)
## Circuito de Mónaco 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P1/wiki/monaco.JPG)
# Autor 
[Eduardo Diez Blanco](https://github.com/ediezbl)
# Enlaces 
* [Universidad Rey Juan Carlos](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingenieria de telecomunicaciones(URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
# Licencia 
![](https://raw.githubusercontent.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/master/wiki/portada/attribution-share-alike-creative-commons-license.png)