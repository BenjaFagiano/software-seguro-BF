sqlmap es excelente para lo estándar, pero falla cuando la vulnerabilidad exige contexto, estado o creatividad. Un par de escenarios concretos:

Escenario 1 — Payload dentro de un flujo con token de un solo uso
Una aplicación protege el formulario con un token CSRF que cambia en cada carga, o con un nonce calculado en JavaScript. sqlmap repite la misma petición cientos de veces con el token viejo y recibe siempre 403; no sabe cómo regenerarlo ni cómo extraerlo del HTML/JS intermediate.

Un pentester en Burp, en cambio:

Carga el formulario, lee el token fresh.
Lo copia al Repeater y lo reinyecta en el body antes de cada envío.
Ajusta el payload manualmente y confirma la inyección con unas pocas peticiones.
(sqlmap tiene --csrf-token, pero se cae en flujos con tokens dependientes de sesión, firmados o generados dinámicamente por JS.)

Escenario 2 — Filtro WAF/custom que bloquea los payloads conocidos
sqlmap dispara firmas típicas (UNION SELECT, ' OR 1=1--) que un WAF o un filtro casero reconoce y bloquea de inmediato. El atacante manual prueba variantes en Repeater hasta encontrar una que pase:

' UNI/**/ON SEL/**/ECT 1,2,3-- -
' %27 OR 1=1-- -
' OR CHAR(49)=CHAR(49)-- -
';EXEC('SEL'+'ECT ...')--
También puede jugar con codificación URL doble, comentarios inline, mayúsculas/minúsculas, CHAR() para evitar comillas y parámetros dentro de JSON anidado o cabeceras que sqlmap ni siquiera identifica como inyectables.

Otros escenarios donde falla
SQLi de segundo orden: la entrada se guarda limpia en la base y se ejecuta después en otro endpoint. sqlmap ve la inserción inocua y no detecta nada.
Inyección condicionada a un estado: solo funciona si el id existe, si la sesión tiene cierto rol o si hay un número exacto de columnas. El manejo manual ajusta esas precondiciones.
Rate limiting: sqlmap hace miles de requests y dispara bloqueos; el atacante manual hace 10 y pasa desapercibido.
