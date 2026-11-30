CAPA 1:

Consiste en codificar los datos justo antes de insertarlos en el documento, para que el navegador los trate como texto y no como código.
Así, <img src=x onerror=alert(1)> se convierte en &lt;img src=x onerror=alert(1)&gt; y se muestra como texto, sin ejecutarse.

Reglas importantes:

Codificar al salir, no al entrar. El mismo dato puede terminar en HTML, en un atributo, en un bloque <script>, en una URL o en CSS, y cada contexto necesita su propia codificación.
Nunca usar blacklists, porque siempre hay un vector no contemplado (como vimos en el Objetivo 1).
Usar librerías probadas: OWASP Java Encoder, html.escape de Python, o frameworks que escapan por defecto (Django templates, React, Angular). Para HTML rico, DOMPurify.

CAPA 2:

CSP es una cabecera HTTP que le dice al navegador qué fuentes de código están autorizadas:

Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'
Con esa política:

los <script> inline no se ejecutan;
eval, setTimeout(cadena) y javascript: quedan bloqueados;
no se cargan scripts de dominios externos;
no se pueden inyectar objetos ( flash, plugins).
Si el atacante logra meter <img src=x onerror=alert(1)>, el navegador no ejecuta el handler porque CSP prohíbe JavaScript inline. Incluso si el encoding falló, la segunda capa contiene el daño.

Para scripts inline legítimos se usan nonces o hashes, en vez de 'unsafe-inline':

Content-Security-Policy: script-src 'self' 'nonce-abc123'
<script nonce="abc123">...</script>
El nonce debe cambiar en cada respuesta. Se recomienda empezar con Content-Security-Policy-Report-Only para monitorear violaciones antes de bloquear.
