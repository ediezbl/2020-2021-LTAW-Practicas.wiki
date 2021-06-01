# Portada 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P3/wiki/portadapractica3.JPG)
# Indice 
* [Introduccion](#Introduccion)
* [Server](#Server)
* [Public](#Public)
* [Manual de usuario](#Manual-de-usuario)
* [Resultados](#Resultados)
* [Autor](#Autor)
* [Enlaces](#Enlaces)
* [Licencia](#Licencia)
# Introduccion
El objetivo de esta práctica es realizar un chat utlizando express y socket.io, que cumpla las siguientes especificaciones:
1. Cada vez que un usuario se conecte el servidor enviara un mensaje de bienvenida que solo el vera y enviara al resto de usuarios conectados 
2. Cada mensaje enviado por uno de los participantes será visible para el resto 
3. Existen unos mensajes especiales que empiezan por el caracter / el servidor lo va a interpretar como un comando, lo va a procesar pero no se lo va a enviar a ninguno de los usuarios conectados, solamente al que solicita ese comando.

       * /help: Mostrara una lista con todos los comandos que entiende el servidor 
       * /list: Devolvera el numero de usuarios conectados
       * /hello: El servidor nos manda un saludo
       * /date: Nos devolvera la fecha
# Server
Empezamos con el server, los primeros pasos se pueden resumir en los siguientes puntos:
1. Cargar todas las dependecias que necesitamos para el programa, asi como definir el puerto 
2. Crear una nueva aplicacion web 
3. Crear un servidor asociado a la aplicacion de express
4. Crear el servidor de websockets asociado al servidor http
 
Este es el código asociado a los 4 puntos comentados anteriormente:
```javascript
//-- Cargar las dependencias
const socket = require('socket.io');
const http = require('http');
const fs = require('fs');
const express = require('express');
const colors = require('colors');
const PUERTO = 9000;
//-- Crear una nueva aplciacion web
const app = express();

//-- Crear un servidor, asosiaco a la App de express
const server = http.Server(app);

//-- Crear el servidor de websockets, asociado al servidor http
const io = socket(server);
```
Una vez que ya tenemos las dependencias, hemos creado la aplicación web, y hemos creado el servidor de websockets podemos seguir los siguientes pasos:
1. Creamos una variable (clients) para contabilizar el numero de clientes activos 
2. Definimos el punto de entrada a la aplicacion web 
3. Utlizamos el siguiente comando `app.use('/', express.static(__dirname +'/'));` para que el servidor le envie al cliente la biblioteca socket.io 
4. Utlizamos el siguiente comando `app.use(express.static('public'));` para usar el directorio público que contiene los ficheros estáticos 
Este es el código asociado a los cuatro puntos comentados anteriormente:
```javascript
// Numero de clientes activos 
let clients = 0;
//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Definir el punto de entrada principal de mi aplicación web
app.get('/', (req, res) => {
    const file = fs.readFileSync('./public/chat.html', 'utf-8');
    res.send(file);
});

//-- Esto es necesario para que el servidor le envíe al cliente la
//-- biblioteca socket.io para el cliente
app.use('/', express.static(__dirname +'/'));

//-- El directorio publico contiene ficheros estáticos
app.use(express.static('public'));
```
A partir de aquí se empieza con la gestion de los sockets, esto se puede resumir en los siguientes puntos:
1. Llega una nueva conexion
2. Enviamos el mensaje Bienvenido/a a mi chat
3. Se envia el mensaje Un nuevo usuario se ha unido al chat a todos los usuarios conectados.
4. Se produce el evento de la desconexion 
5. Se resta el numero de clientes activos
Este es el codigo asociado a los cinco puntos comentados anteriormente:
```javascript
//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexion recibida
io.on('connect', (socket) => {
  
  console.log('** NUEVA CONEXIÓN **'.yellow);
    clients += 1; // Aumenta el numero de clientes 
    socket.send("Bienvenido/a a mi chat");
    socket.broadcast.emit('message', 'Un nuevo usuario se ha unido al chat');
  //-- Evento de desconexión
  socket.on('disconnect', function(){
    console.log('** CONEXIÓN TERMINADA **'.yellow);
    clients -= 1; // Disminuye el numero de clientes 
  });  
```
Llegados a este punto, ahora nos centramos en la gestion de los mensajes, esto tambien se puede resumir en los siguientes puntos:
1. Llega un nuevo mensaje 
2. Hacemos un switch para gestionarlo 
3. Si el mensaje es /help le mandamos la lista de comandos que entendemos 
4. Si el mensaje es /list le mandamos el numero de clientes activos 
5. Si el mensaje es /hello le mandamos un saludo 
6. Si el mensaje es /date, le mandamos la fecha
7. Si el mensaje no es ninguno de estos, comprobamos si empieza por /, si es asi, le decimos al usuario que el comando que esta intentando introducir no lo entendemos, si no es asi, mandamos el mensaje a todos los usuarios.
Este es el codigo asociado a los 7 puntos comentados anteriormente:
```javascript 
 //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
    console.log("Mensaje Recibido!: " + msg.blue);
    let message = "";
    switch (msg) {
        case '/help':
            message = "Comandos que pueden servirte de ayuda:" + "<br>" + 
                      "/help: Te mostrara los comandos disponibles" + "<br>" + 
                      "/list: Te dira el numero de usuarios conectados" + "<br>" + 
                      "/hello: El servidor te mandara un saludo" + "<br>" + 
                      "/date: El servidor te dira la fecha";
            socket.send(message);
            break;
        case '/list':
            message = "Numero de clientes activos: " + String(clients) + "<br>";
            socket.send(message);
            break;
        case '/hello':
            message = "Hola, soy el server, disfruta mandando los mensajes, aunque recuerda siempre con respeto" + "<br>";
            socket.send(message);
            break;
        case '/date':
            let date = new Date();
            message = date.toUTCString() + "<br>";
            socket.send(message);
            break;
        default:
            if (msg.startsWith("/")) {
                message = "Comando no disponible, utliza /help para ver los disponibles" + "<br>";
                socket.send(message);
            } else {
                //-- Reenviarlo a todos los clientes conectados
                io.send(msg);
            }
            break;
    }
  });

});
```
El último paso es lanzar el servidor http tal y como muestro en el siguiente fragmento de código:
```javascript
//-- Lanzar el servidor HTTP
//-- ¡Que empiecen los juegos de los WebSockets!
server.listen(PUERTO);
console.log("Escuchando en puerto: " + PUERTO);
```
# Public 
Public es la carpeta donde dejaremos las páginas estáticas (HTML y CSS), además de tener también el código javascript asociado al cliente, en este apartado comentare primero el código javascript asociado al cliente y posteriormente el html y el css.
## Fichero Javascript del cliente 
El fichero javascript del cliente puede resumirse en los siguientes pasos:
1. Definir los elementos de la interfaz, es decir, obtener del DOM el display donde se van a mostrar los mensajes y msg_entry que es la caja donde se van a escribir los mensajes.
2. Crear un websocket para poder establecer la conexion con el servidor
3. Cuando llega un mensaje de otros clientes procedente del servidor, lo que vamos a hacer es añadir contenido extra al html, es decir, vamos a añadir un parrafo que contenga esos mensajes 
4. Cuando se apreta el boton se envia el mensaje al servidor, siempre y cuando el mensaje no este vacío, una vez se ha realizado esto vamos a eliminar el mensaje.
Este es el codigo asociado a los 4 puntos comentados anteriormente
```javascript 
//-- Elementos del interfaz
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();


socket.on("message", (msg)=>{
  display.innerHTML += '<p style="color:yellowgreen">' + msg + '</p>';
});

//-- Al apretar el botón se envía un mensaje al servidor
msg_entry.onchange = () => {
  if (msg_entry.value)
    socket.send(msg_entry.value);
  
  //-- Borrar el mensaje actual
  msg_entry.value = "";
}
```
## Fichero HTML y CSS del cliente 
El fichero HTML del cliente se puede resumir en los siguientes puntos:
1. Importar la biblioteca de socket.io
2. Un encabezado para poner que estas en el CHAT SERVER
3. Un display para mostrar los mensajes 
4. Un input para poder escribir los mensajes que se van a mandar a los clientes.
Este es el código HTML asociado a los cuatro puntos comentados anteriormente:
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chat</title>

  <!-- Cargar la biblioteca Socket.IO. Nos la debe entregar el servidor -->
  <script src="/socket.io/socket.io.js"></script>

  <!-- Cliente que usa los Sockets.io-->
  <script src="chat.js" defer></script>
  <link rel="stylesheet" href="chat.css">
</head>

<body>
    <div class="cabecera">
        <h1 id="bienvenida">CHAT SERVER</h1>
    </div>
    <div>
        <p id="display"></p>
        <br>
    </div>
    <input type="text" placeholder="Escribe aquí los mensajes..." autocomplete="off" id="msg_entry">
</body>
</html>
```
A este fichero HTML le asociamos la siguiente hoja de estilo:
```css
body {
    background-color: yellowgreen;
}
.cabecera { 
    color: #ffffff;
    background: red;
    border-radius: 5px;
    margin: 0 0 25px;
    overflow: hidden;
    padding: 20px;
}
#display {
    text-align:center;
    margin:0 auto;
    margin-bottom:25px;
    padding:10px;
    background: red;
    height:400px;
    width:600px;
    border:1px;
    overflow:auto;
}

#bienvenida {
    text-align: center;
    color: yellowgreen;
}

#msg_entry {
    position: absolute;
    top: 90%;
    left: 42%;
    background-color: yellowgreen;
    font-size: 120%;
    border-radius: 10px;
    padding:10px;
}
```
# Manual de usuario 
Para hacer pruebas tenemos que realizar lo siguiente:
1. Instalar express con el comando `npm i express`
2. Instalar colors con el comando `npm i colors`
3. Instalar socket.io con el comando `npm i socket.io`
4. Ejecutar `node server.js` y ya puedes empezar a chatear.  
Esta instalación es debido a que no he subido el paquete package.json al repositorio, en la siguiente práctica no será necesario, ya que crearemos este fichero se instalaran las dependencias y será mucho más facil usando solamente dos comandos que ya veremos.
# Resultados 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P3/wiki/resultados.JPG)
# Autor 
[Eduardo Diez Blanco](https://github.com/ediezbl)
# Enlaces 
* [Universidad Rey Juan Carlos](https://www.urjc.es/)
* [Escuela Tecnica Superior de Ingenieria de Telecomunicacion(URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
# Licencia 
![](https://raw.githubusercontent.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

