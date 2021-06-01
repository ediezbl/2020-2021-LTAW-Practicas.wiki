# Portada 
![](https://github.com/ediezbl/2020-2021-LTAW-Practicas/blob/main/P4/wiki/portadapractica4.JPG)
# Indice 
* [Introduccion](#Introduccion)
* [Obtener la version de Node, Chrome y electron](#Obtener-la-version-de-Node,-Chrome-y-Electron)
* [URL a la que se tienen que conectar los clientes para chatear](#URL-a-la-que-se-tienen-que-conectar-los-clientes-para-chatear)
* [Mostrar los mensajes que llegan desde el servidor](#Mostrar-los-mensajes-que-llegan-desde-el-servidor)
* [Mostrar el numero de clientes activos](#Mostrar-el-numero-de-clientes-activos)
* [Mensaje de prueba a todos los clientes conectados](#Mensaje-de-prueba-a-todos-los-clientes-conectados)
* [Manual de usuario](#Manual-de-usuario)
* [Autor](#Autor)
* [Enlaces](#Enlaces)
* [Licencia](#Licencia)
# Introduccion 
El objetivo de esta practica es convertir el servidor de chat hecho en la practica 3 y convertirlo en una aplicacion nativa utilizando electron, la aplicacion debera mostrar la siguiente informacion:
1. Version de Node 
2. Version de Electron
3. Version de Chrome
4. URL a la que se deben conectar los clientes para chatear 
5. Mostrar los mensajes que llegan del servidor al resto de los usuarios 
6. Boton de pruebas para enviar un mensaje a todos los clientes conectados

Esta práctica va a estar dividida entre el fichero main.js y el fichero index.js, yo en todo momento indicare sobre que fichero estamos trabajando 
# Obtener la version de Node, Chrome y Electron
En el fichero main le damos permisos para que se pueda usar process de la siguiente manera:
```javascript
   //-- Permitir que la ventana tenga ACCESO AL SISTEMA
   webPreferences: {
     nodeIntegration: true,
     contextIsolation: false
    }
```
El el fichero index.js utilizamos el modulo process de la siguiente manera:
```javascript
//-- Acceder a la API de node para obtener la info
//-- Sólo es posible si nos han dado permisos desde
//-- el proceso princpal
info1.textContent = process.versions.node;
info2.textContent = process.versions.chrome;
info3.textContent = process.versions.electron;
```
# URL a la que se tienen que conectar los clientes para chatear 
La ip a la que se tienen que conectar los clientes, la obtenemos a partir del módulo ip utlizando el comando `ip.address()`, una vez que tenemos esto utlizamos el comando `win.webContents.send('url', url);` para mandarlo al proceso de renderizado y que este pueda sacarlo por la interfaz gráfica tal y como se muestra en el siguiente fragmento de codigo:
```javascript
 //-- Esperar a que la página se cargue y se muestre
 //-- y luego enviar el mensaje al proceso de renderizado para que 
 //-- lo saque por la interfaz gráfica
  win.on('ready-to-show', () => {
    let url = "http://" + ip.address() + ":" + PUERTO;
    win.webContents.send('url', url);
  });
```
En el fichero index.js, utilizamos el siguiente fragmento de codigo para mostrar la url a la que se tienen que conectar los clientes:
```javascript
electron.ipcRenderer.on('url', (event, message) => {
    url.innerHTML = message;
  });
```
# Mostrar los mensajes que llegan del servidor 
En el index.js, cuando el mensaje recibido sea distinto de / utilizamos el siguiente fragmento de código para enviar los mensajes que llegan al servidor al proceso de renderizado:
```javascript
// Enviar el mensaje al proceso de renderizado
  win.webContents.send('msg', msg);
//-- Reenviarlo a todos los clientes conectados
 io.send(msg);
```
En el fichero index.js, utlizamos el siguiente fragmento de codigo para mostrar los mensajes que llegan desde el servidor en la interfaz gráfica:
```javascript 
 electron.ipcRenderer.on('msg', (event, message) => {
    mensajes.innerHTML += message + '<br>';
  });
```
# Mostrar el numero de clientes activos
Tanto cuando se produce una conexion como cuando se produce una desconexion, en el fichero main.js se utliza el siguiente fragmento de código para mandar al proceso de renderizado el numero de clientes activos:
```javascript
//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexion recibida
io.on('connect', (socket) => {
  
  console.log('** NUEVA CONEXION **'.yellow);
    clients += 1; // Aumenta el numero de clientes 
    socket.send("Bienvenido/a a mi chat");
    socket.broadcast.emit('message', 'Un nuevo usuario se ha unido al chat');
    // Enviar el numero de clientes al proceso de renderizado 
    win.webContents.send('clients', clients);
  //-- Evento de desconexión
  socket.on('disconnect', function(){
    console.log('** CONEXION TERMINADA **'.yellow);
    clients -= 1; // Disminuye el numero de clientes 
    // Enviar el numero de clientes al proceso de renderizado 
    win.webContents.send('clients', clients);
  });
```
En el fichero index.js, se utliza el siguiente fragmento de código para mostrar el numero de clientes activos en la aplicacion interactiva:
```javascript
electron.ipcRenderer.on('clients', (event, message) => {
    clients.innerHTML = message;
  });
```
# Mensaje de prueba a todos los clientes conectados
En el fichero index.js se utliza el siguiente fragmento de codigo para mandar un mensaje desde el proceso de renderizado al proceso principal:
```javascript

btn_test.onclick = () => {
    //-- Enviar mensaje al proceso principal
    electron.ipcRenderer.invoke('test', "Mensaje enviado desde la aplicacion de escritorio");
}
```
En el fichero main.js se utiliza el siguiente comando para procesar el mensaje enviado desde el proceso de renderizado y poder enviarlo a todos los clientes que se encuentran conectados, en este caso, yo tambien he hecho que se envie el mensaje a la aplicacion nativa para que asi las pruebas sean mas visuales:
```javascript
//-- Esperar a recibir los mensajes de botón apretado (Test) del proceso de 
//-- renderizado. Al recibirlos se escribe una cadena en la consola
electron.ipcMain.handle('test', (event, msg) => {
  console.log("-> Mensaje: " + msg);
  // Enviando el mensaje de prueba a todos los usuarios conectados
  win.webContents.send('msg', msg);
  io.send(msg);
});
```
# Manual de usuario 
A diferencia de la práctica 3, en esta practica si que he introducido el fichero package.json lo que facilitara muchas cosas, para poder replicar la practica e incluso introducir mejoras tienes que hacer lo siguiente:
1. Clonar el repositorio en local
2. Utilizar el comando `npm init` esto te instalará automáticamente todas las dependencias que necesites para realizar tu programa
3. Utiliza el comando `npm start` y listo ya tienes corriendo la aplicacion en tu ordenador.
# Autor 
[Eduardo Diez Blanco](https://github.com/ediezbl)
# Enlaces 
* [Universidad Rey Juan Carlos](https://www.urjc.es/)
* [Escuela Tecnica Superior de Ingenieria de Telecomunicacion(URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
# Licencia 
![](https://raw.githubusercontent.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/master/wiki/portada/attribution-share-alike-creative-commons-license.png)
