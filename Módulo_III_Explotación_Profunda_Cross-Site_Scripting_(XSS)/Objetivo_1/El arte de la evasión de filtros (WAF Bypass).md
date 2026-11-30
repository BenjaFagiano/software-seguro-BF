¿Por qué el filtro es inútil?

El desarrollador implementó una blacklist: elimina las cadenas <script> y </script>. Este enfoque falla por varias razones:

<script> no es la única forma de ejecutar JavaScript. Los navegadores ejecutan código mediante event handlers inline (onerror, onload, onfocus, ontoggle), URIs javascript:, srcdoc, SVG, iframes y otros vectores. Quitar una etiqueta no quita los eventos.
La blacklist es incompleta por definición. Siempre existe un vector no contemplado. Mantener una lista de "todo lo malo" es perdedor frente a un atacante que prueba variantes.
Es vulnerable a mutación y doble decodificación. Si el filtro quita <script> antes de que el navegador decodifique entidades, un payload como <scr<script>ipt> se convierte en <script> después de la eliminación. Lo mismo pasa con &#60;script&#62;, que el navegador interpreta como etiqueta real.
No resuelve el problema de fondo: el dato del usuario se está insertando en el DOM como HTML, en vez de tratarse como texto.
Payloads que ejecutan código sin <script>
Payload 1 — event handler en una imagen:

<img src=x onerror=alert(document.domain)>
El src=x falla a propósito; el error dispara onerror, que es JavaScript puro. No hay ninguna etiqueta <script>.

Payload 2 — SVG con evento de carga:

<svg/onload=alert(1)>
SVG es HTML válido en el DOM y admite atributos de evento. Alternativas equivalentes:

<details open ontoggle=alert(1)>
<input autofocus onfocus=alert(1)>
<a href="javascript:alert(1)">clic</a>
<body onload=alert(1)>
