# Clase Manager

La clase abstracta [Model_Datasource_Database_Manager](http://doc.sowerphp.org/classsowerphp_1_1core_1_1Model__Datasource__Database__Manager.html) es una de las clases más importantes en el framework, ya que de esta heredan los drivers de las diferentes bases de datos. En el siguiente diagrama se ve la herencia:


Se puede observar que la clase `Manager` extiende las funcionalidades de `PDO` (clase de nativa de PHP para manejar bases de datos). A su vez, la clase `Manager` es extendida por los diferentes drivers de las bases de datos. La idea de estos drivers es poder ofrecer métodos específicos para cada base de datos. Por ejemplo proveen los métodos para obtener el listado de tablas de la base de datos.

Consultas preparadas
Todas las consultas realizadas a través del `Manager` se pueden trabajar como consultas preparadas muy fácilmente. Para esto cada método que permite hacer consultas puede recibir dos parámetros, en el primer parámetro está la consulta SQL y en el segundo parámetro está un arreglo con los datos a enlazar con la consulta.

A continuación se muestran ejemplos de algunos métodos y como usar consultas preparadas.

## Métodos más usados

El objeto que representa la base de datos en un modelo está en el atributo db del modelo, este objeto tiene tiene diferentes métodos. Los que se utilizarán comúnmente se mencionan a continuación.

Insertar un elemento en una tabla:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">query</span><span class="br0">&#40;</span><span class="st_h">'
    INSERT INTO tabla VALUES (:val1, :val2)
'</span><span class="sy0">,</span> <span class="br0">&#91;</span><span class="st_h">':val1'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Valor 1'</span><span class="sy0">,</span> <span class="st_h">':val2'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Valor 2'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Eliminar un elemento de una tabla:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">query</span><span class="br0">&#40;</span><span class="st_h">'
    DELETE FROM tabla WHERE id = :id
'</span><span class="sy0">,</span> <span class="br0">&#91;</span><span class="st_h">':id'</span> <span class="sy0">=&gt;</span> <span class="nu0">123</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Seleccionar todos los datos de todos los registros de una tabla:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getTable</span><span class="br0">&#40;</span><span class="st_h">'SELECT * FROM tabla'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Seleccionar la última fila insertada (ID más alto):

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getRow</span><span class="br0">&#40;</span><span class="st_h">'SELECT * FROM tabla ORDER BY id DESC LIMIT 1'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Obtener todos los IDs de la tabla:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getCol</span><span class="br0">&#40;</span><span class="st_h">'SELECT id FROM tabla'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>


Obtener el nombre del registro con cierto ID:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getValue</span><span class="br0">&#40;</span><span class="st_h">'
    SELECT nombre FROM tabla WHERE id = :id
'</span><span class="sy0">,</span> <span class="br0">&#91;</span><span class="st_h">':id'</span> <span class="sy0">=&gt;</span> <span class="nu0">123</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

## Transacciones

La clase `Manager` permite el uso de transacciones. Los métodos disponibles son:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">beginTransaction</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span> <span class="co1">// recibe =true y se ejecuta en modo serializable (defecto: false)</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">commit</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">rollback</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Si se ha llamado `X` veces a `beginTransaction()` se deberán hacer `X` llamadas a `commit()` para que el commit verdadero sea realizado. En otras palabras si ocurriese lo siguiente:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">beginTransaction</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// ...</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">beginTransaction</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// ...</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">commit</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// ...</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">rollback</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Ambas transacciones serían abortada, a pesar de haberse ejecutado un commit. Lo anterior ya que la última llamada hizo un `rollback()`. Si se desea que el commit si tenga efectos, se deberá hacer el commit y luego iniciar la segunda transacción. Esto puede ocurrir generalmente cuando se hacen llamadas entre diferentes objetos.
