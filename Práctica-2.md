# Introduccion 
Esta práctica es una extension de la anterior que en este caso tiene que cumplir las siguientes especificaciones
## Base de datos 
La base de datos será un fichero json que deberá contener al menos los siguientes datos:
1. Usuarios: contiene los usuarios de la tienda, debera haber al menos dos root y otro, además de contener un username, un nombre real y una direccion de correo 
2. Productos: contiene todos los productos de la tienda, además, debe tener los siguientes campos, nombre, descripción del producto, precio y cantidad en stock
3. Pedidos: este es un campo que contiene todos los pedidos realizados, además deberá contener nombre de usuario, dirección de envío, numero de la tarjeta y una lista con los nombres de los productos comprados.
## Front-End
El front-end deberá tener una pagina principal donde se muestren todos los productos disponibles, cada producto tendrá su propia página cuya descripcion se leerá de la base de datos, además de tener un enlace a la página de login y un boton para finalizar la compra.
## Usuarios 
La tienda debe tener dos usuarios uno root y otro, que estan previamente registrados, la primera vez que te conectes a la página se te mostrara el enlace para que puedas acceder a tu cuenta, si no has hecho el login no podras comprar nada.
## Login 
El acceso se hace a traves de la página principal, al acceder se pide el nombre del usuario y si es correcto aparecerá en la página principal donde antes estaba el enlace al login.
## Carrito de la compra 
Implementaremos un carrito donde se añadiran los productos que vamos a comprar, aunque no habrá opcion de quitar del carrito
## Procesamiento de la compra 
Cuando el usuario haya introducido ya los productos en el carrito pinchara en finalizar compra esto lo que va a hacer es mostrar una pagina donde se muestre el contenido del carrito y un formulario que pida la direccion de envio y el numero de la tarjeta, despues la tienda confirmara el pedido y guardara los datos introducidos en la base de datos.
## Busqueda con autocompletado
Implementaremos una caja de búsqueda donde al escribir tres caracteres aparecera un menú desplegable con las opciones. Al pinchar en el boton de enviar la tienda te enviara directamente a la pagina del producto que estabas buscando.
Tiene muchas cosas que hacer, pero mi intencion es explicar paso a paso como se van consiguiendo todas las especificaciones, no hay que preocuparse si es largo leelo detenidamente, replica los pasos que digo y tendraás una tienda básica un poco más avanzada que la anterior en la que ya podras realizar compras, registrarte, etc...

# Server 
Aqui explicaré paso a paso las especificaciones comentadas en [Introduccion](#Introduccion)
## Login en el server
Lo primero que hay que hacer es decirle al servidor que hacer cuando el path que recibe es /login, en mi caso y aprovechando lo hecho en la práctica 1, he hecho un caso cuando recibe un nombre de archivo login, este es el código.
```javascript
case 'login':
      contentType = 'text/html';
      filename = 'login.html';
      break;
```
Como la url de procesamiento de los datos es tienda.html, cuando vuelva a la tienda, lo que se hace es lo siguiente:
1. Se extrae de la url el campo name 
2. Se busca en la base de datos, si existe ese usuario
3. Si existe, leemos de manera sincrona el fichero tienda.html y lo guardamos en la variable content, añadimos la cabecera de la cookie
y decimos que  nombre de usuario es el nombre recibido en los parámetros de la url 
Este es el código asociado a los tres puntos comentados anteriormente:
```javascript
case 'tienda.html':
       contentType = 'text/html';
       filename = 'tienda.html';
       tienda[1].usuarios.forEach((element) => {
            if (element["username"] == name) {
                file = 'tienda.html'
                content = fs.readFileSync('tienda.html', 'utf-8');
                res.setHeader('Set-Cookie', 'user=' + name);
                user_name = name;
                 }
              });
        break;
```
En la lectura de archivos con el módulo fs del final del código si no ha ocurrido ningún error porque el archivo no existe:
1. Si el nombre del archivo es tienda.html 
2. Obtenemos el nombre del usuario esto lo hacemos leyendo la cookie user
3. Si el usuario existe, reemplazamos el enlace login por el nombre del usuario, y escribimos el nombre del usuario en la base de datos 
4. Si el usuario no existe, es decir, no hay una cookie, entonces es posible que el usuario haya hecho login por primer vez entonces hacemos lo siguiente:

            * Si la variable user_name que hemos utilizado en el caso anterior en el case de tienda.html no es nula, entonces es que el usuario se acaba 
              de registrar por lo que reemplazamos el enlace de login por el nombre del usuario 
             * Si esto no es asi, entonces es que es un usuario que no se encuentra en la base de datos, entonces lo que hacemos es dejar el enlace de 
              login y no dejar al usuario finalizar la compra.
Este es el código asociado a los cuatro puntos comentados anteriormente:
```javascript
 if (filename == 'tienda.html') {
        let user = get_user(req);
         if (user) {
         // Si ha encontrado el usuario, es decir, existia el campo con la cookie
         console.log(user);
         content = fs.readFileSync('tienda.html', 'utf-8');
         data = content.replace('Login', user);
         data = data.replace('/login', '');
         tienda[2]["username"] = user;
         // Escribiendo en el fihero JSON
          let myJSON = JSON.stringify(tienda);
          fs.writeFileSync(FICHERO_JSON, myJSON);
          } else {
               // Si no ha encontrado el campo con la cookie 
              if (user_name) {
               // Mirar si el usuario se acaba de registrar
               data = content.replace('Login', user_name);
               data = data.replace('/login', ''); 
               } else {
                  // Si el usuario no esta registrado, o no se acaba de registrar 
                  // no se puede acceder al formulario de compra 
                  let content = fs.readFileSync('tienda.html', 'utf-8');
                  data = content.replace('formCompra.html', "");
                  }
           } 
```
get_user() es una funcion para comprobar si existe o no la cookie y a partir de ahí obtener el parámetro asociado al nombre del usuario, el código es el siguiente: 
```javascript
// Funcion para obtener la cookie del usuario 
function get_user(req) {
    // Leer la cookie recibida 
    const cookie = req.headers.cookie;
    // Hay cookie 
    if (cookie) {
        // obtener un array con todos los pares nombre-valor
        let pares = cookie.split(";");
        // Variable para guardar el usuario 
        let user;
        // Recorrer todos los pares nombre-valor
        pares.forEach((element, index) => {
            // Obtener los nombre y valores por separado 
            let [nombre, valor] = element.split('=');
            // Leer el usuario 
            // Solo si el nombre es user 
            if (nombre.trim() === 'user') {
                user = valor;
            }
        });
        // Si la variable no esta asignada
        // se devuelve null 
        return user || null;
    }
}
```
## Carrito de la compra en el server
En nuestra tienda tenemos tres productos que son los tres circuitos, (Barcelona, Monza y Mónaco), en este caso voy a poner solamente el código asociado a el circuito de Barcelona, el resto de circuitos se implementan exactamente igual.
Para implementarlo establecemos una variable carrito que es un String y si el nombre del archivo recibido es barcelona.html entonces seguimos los siguientes pasos:
1. Si carrito esta vacío entonces añadimos la siguiente cadena `"carrito=Barcelona"`
2. Si no esta vacío, entonces simplemente añadimos lo siguiente `"carrito += :Barcelona"`
3. Añadimos la cabecera de la cookie
Este es el codigo asociado a los tres puntos comentados anteriormente 
```javascript
case 'barcelona':
     contentType = 'text/html';
     filename = 'barcelona.html'
     content = fs.readFileSync(filename, 'utf-8');
     if (carrito == "") {
         // Si la cookie del carrito esta vacia 
            carrito = 'carrito=Barcelona';
            } else {
             carrito += ':Barcelona';
            }
           // Añadiendo la cookie
            res.setHeader('Set-Cookie', carrito);
            break;
```
Carrito obtiene su valor de la funcion get_productos() que comprueba si hay cookie y devuelve un string asociado a los valores obtenidos de la cookie este es su código:
```javascript 
function get_productos(req) {
    // Leer la cookie recibida 
    const cookie = req.headers.cookie;
    // Hay cookie 
    if (cookie) {
         // obtener un array con todos los pares nombre-valor
         let pares = cookie.split(";");
         // Variable para guardar los productos, en este caso es una lista de productos  
         let products = [];
        // Recorrer todos los pares nombre-valor
        pares.forEach((element, index) => {
            // Obtener los nombre y valores por separado 
            let [nombre, valor] = element.split('=');
            // Leer el usuario 
            // Solo si el nombre es user 
            if (nombre.trim() === 'carrito') {
                valor.split(":").forEach((element) => {
                    products.push(element);
                });
            }
        });
        return products;
    }
}
```
## Procesamiento de la compra en el server
En el caso de el procesamiento de compra si el nombre del archivo es formCompra.html, lo único que hay que hacer es darle el tipo myme adecuado, en este caso text/html, y se le en la variable content el fichero formCompra.html, este es el código asociado a formCompra.html:
```javascript 
 case 'formCompra.html':
       contentType = 'text/html';
       content = fs.readFileSync('formCompra.html', 'utf-8');
       break;
```
En la parte en la que se utiliza el módulo fs al final del código seguimos los siguientes pasos si el nombre del fichero es formCompra.html:
1. Obtenemos los productos del carrito con la funcion get_productos() como se ha comentado anteriormente en el punto [Carrito de la compra](#Carrito-de-la-compra-en-el-Server)
2. Recorremos los productos y reemplazamos el contenido en la página de finalizar la compra 
Este es el código asociado a los dos puntos comentados anteriormente:
```javascript
 if (filename == 'formCompra.html') {
      let products = get_productos(req);
      if (products[0] != []) {
           products.forEach((element) => {
           html_extra += element + " ";
            });
      } 
      data = content.replace('HTML_EXTRA', html_extra);
  }
```
Si el nombre del archivo es confirmacionCompra.html, que es la url del procesamiento de datos del formulario, se siguen los siguientes pasos:
1. Se le asocia el tipo myme correcto
2. Se extraen los parámetros de la URL, direccion y tarjeta 
3. Si la direccion no es una cadena nula, entonces escribimos en el fichero json los datos de la direccion, la tarjeta y los productos del carrito 
Este es el código asociado a los tres puntos comentados anteriormente:
```javascript
case 'confirmacionCompra.html':
      contentType = 'text/html';
      direccion = url.searchParams.get('direccion');
      tarjeta = url.searchParams.get('tarjeta');
      let productos = get_productos(req);
      if (direccion) {
         // Si la direccion no es una cadena nula 
         // Escribir en el fichero JSON los datos enviados desde el formulario
         tienda[2]["direccion"] = direccion;
         tienda[2]["tarjeta"] = Number(tarjeta);
         // Esta linea cambiara, los productos los cogere desde el carrito, pero de momento 
         // y para probar es una buena opcion
         tienda[2]["productos"] = productos;
         // Escribiendo en el fihero JSON
         let myJSON = JSON.stringify(tienda);
         fs.writeFileSync(FICHERO_JSON, myJSON);
         }
       break;
```
## Búsqueda con autocompletado en el server
La búsqueda con autocompletado se hace con peticiones AJAX, para ello me he creado un nuevo fichero llamado tiendaAjax.js y el código es el siguiente:
```javascript
//-- Elementos HTML para mostrar informacion
const display1 = document.getElementById("display1");

//-- Caja de busqueda
const caja = document.getElementById("caja");

//-- Retrollamda del boton de Ver productos
caja.oninput = () => {

    //-- Crear objeto para hacer peticiones AJAX
    const m = new XMLHttpRequest();

    //-- Función de callback que se invoca cuando
    //-- hay cambios de estado en la petición
    m.onreadystatechange = () => {

        //-- Petición enviada y recibida. Todo OK!
        if (m.readyState==4) {

            //-- Solo la procesamos si la respuesta es correcta
            if (m.status==200) {

                //-- La respuesta es un objeto JSON
                let productos = JSON.parse(m.responseText)

                console.log(productos);

                //-- Borrar el resultado anterior
                display1.innerHTML = "";

                //--Recorrer los productos del objeto JSON
                for (let i=0; i < productos.length; i++) {

                    //-- Añadir cada producto al párrafo de visualización
                    display1.innerHTML += productos[i];

                    //-- Separamos los productos por ',''
                    if (i < productos.length-1) {
                    display1.innerHTML += ', ';
                    }
                }

            } else {
                //-- Hay un error en la petición
                //-- Lo notificamos en la consola y en la propia web
                console.log("Error en la petición: " + m.status + " " + m.statusText);
                display1.innerHTML += '<p>ERROR</p>'
            }
        }
    }

    console.log(caja.value.length);

    //-- La peticion se realia solo si hay al menos 1 carácter
    if (caja.value.length >= 3) {

      //-- Configurar la petición
      m.open("GET","/productos?param1=" + caja.value, true);

      //-- Enviar la petición!
      m.send();
      
    } else {
        display1.innerHTML="";
    }
}
```
## Descripcion de productos desde la base de datos 
Como en el caso de [Carrito de la compra en el server](#Carrito-de-la-compra-en-el-server) explicare solo el caso del circuito de Barcelona el resto de casos son exactamente iguales.
En la parte del servidor, donde se leen los archivos con el modulo fs, si el nombre del archivo es barcelona.html se siguen estos pasos:
1. Se lee del array tienda la descripcion de los productos de la tienda
2. Se reemplaza el contenido que habia en la página por la descripción de los productos 
Este es el código asociado a los dos puntos comentados anteriormente:
```javascript
if (filename == 'barcelona.html') {
    html_extra = tienda[0]["productos"][0]["descripcion"];
    data = content.replace('HTML_EXTRA', html_extra);
   }
```

