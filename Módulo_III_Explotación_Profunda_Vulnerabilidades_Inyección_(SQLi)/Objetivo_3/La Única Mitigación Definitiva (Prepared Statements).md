Consulta Parametrizada
La idea es separar código de datos en el protocolo mismo:

cursor.execute("SELECT * FROM usuarios WHERE email = %s", (email,))
Arquitectónicamente ocurre en tres pasos:

PREPARE: el driver envía solo la plantilla al motor:
SELECT * FROM usuarios WHERE email = ?
El motor la parsea, valida la sintaxis, construye el árbol de consulta y compila el plan de ejecución. En este momento no hay ningún valor del usuario todavía.

BIND: el valor se envía por separado, como un parámetro tipado (string, entero, fecha), a través del protocolo del driver. No va dentro del string SQL.
EXECUTE: el motor coloca ese valor en el lugar ya reservado del plan compilado.
Por qué neutraliza cualquier inyección
Cuando email vale:

' OR 1=1 --
el motor no lo interpreta como tokens SQL. Lo trata como una cadena literal que debe compararse con la columna email. Las comillas, los comentarios, el OR y el UNION son simplemente caracteres dentro de un dato, porque el parseo del SQL ya terminó antes de que el valor existiera. El atacante puede mandar cualquier carácter: nunca va a cambiar la estructura de la consulta.

Esto es una garantía del motor de base de datos, no una heurística. No depende de adivinar qué entrada es maliciosa.
