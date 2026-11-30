Diferencia entre Boolean-Based y Time-Based
Cuando la aplicación no muestra errores ni datos, el atacante no puede "ver" la respuesta de la base de datos. Necesita un canal lateral para inferir el resultado de una condición.

Boolean-Based Blind: el atacante inyecta una condición y observa si el comportamiento de la página cambia entre verdadero y falso. Puede ser el contenido, el código de estado o la longitud de la respuesta. Ejemplo:

?id=1 AND SUBSTR((SELECT DATABASE()),1,1)='a'
Si la letra es a, la condición es verdadera y la página se muestra normal; si no, aparece la pantalla genérica o cambia el tamaño de la respuesta. El canal es el contenido/estado.

Time-Based Blind: cuando ni siquiera hay diferencia visible (la respuesta es siempre la misma "Cargando..."), se usa una función que introduce retardo:

?id=1 AND IF(SUBSTR((SELECT DATABASE()),1,1)='a', SLEEP(5), 0)
Si la letra es a, el servidor duerme 5 segundos; si no, responde de inmediato. El canal es el tiempo de respuesta. En MySQL se usa SLEEP(), en PostgreSQL PG_SLEEP(), en SQL Server WAITFOR DELAY '0:0:5'.

Cómo extraer el nombre letra por letra
Aunque la aplicación solo muestre "Cargando...", el atacante mide el tiempo:

Determinar la longitud del nombre con una serie de condiciones:
?id=1 AND IF(LENGTH(DATABASE())=5, SLEEP(5), 0)
Prueba valores hasta que el retardo aparece.

Extraer cada carácter. Para la posición 1:
?id=1 AND IF(ASCII(SUBSTR((SELECT DATABASE()),1,1))=100, SLEEP(5), 0)
Si tarda 5 segundos, el primer carácter es ASCII 100 (d).

Optimizar con búsqueda binaria en vez de probar 95 caracteres:
?id=1 AND IF(ASCII(SUBSTR((SELECT DATABASE()),1,1))>72, SLEEP(5), 0)
Con ~7 peticiones por letra se acota el rango.

Repetir para la posición 2, 3, etc. hasta completar el nombre.
