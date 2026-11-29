En un XSS reflejado o almacenado, el payload viaja en la petición HTTP: en la query string, en el body de un formulario o en una cabecera. El WAF o el IPS inspeccionan ese tráfico y pueden detectar el patrón <script> o onerror=.

En el DOM XSS, en cambio, el payload viaja en el fragmento # de la URL, y acá está la clave:

El fragmento nunca se envía al servidor. El navegador lo separa antes de construir la petición HTTP.
Por ejemplo, en:

https://ejemplo.com/bienvenida#<img src=x onerror=alert(1)>
El servidor recibe solo GET /bienvenida. Todo lo que está después del # se queda en el navegador. El WAF, el proxy inverso y el IPS ven una petición perfectamente normal. No hay nada malicioso en la red.

El JavaScript de la página lee esa entrada de forma insegura:

var nombre = location.hash.substring(1);
document.getElementById("saludo").innerHTML = "Hola " + nombre;
Flujo:

El usuario hace clic en un enlace con el fragmento malicioso.
El navegador pide la página al servidor sin el fragmento.
El servidor responde con el JS.
El JS lee location.hash y lo escribe en el DOM con innerHTML.
El navegador interpreta ese string como HTML y ejecuta el onerror.
El ataque ocurre enteramente del lado del cliente, después de que terminó la comunicación con el servidor. Por eso los controles perimetrales no lo ven.
