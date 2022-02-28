
<p>
La clase abstracta <a href="http://doc.sowerphp.org/classsowerphp_1_1core_1_1Model__Datasource__Database__Manager.html" class="urlextern" title="http://doc.sowerphp.org/classsowerphp_1_1core_1_1Model__Datasource__Database__Manager.html" rel="nofollow">Model_Datasource_Database_Manager</a> es una de las clases más importantes en el framework, ya que de esta heredan los drivers de las diferentes bases de datos. En el siguiente diagrama se ve la herencia:
</p>

<p>
<img src="/lib/exe/fetch.php?tok=a8def2&amp;media=http%3A%2F%2Fdoc.sowerphp.org%2Fclasssowerphp_1_1core_1_1Model__Datasource__Database__Manager__inherit__graph.png" class="mediacenter" alt="" />
</p>

<p>
Se puede observar que la clase <code>Manager</code> extiende las funcionalidades de <code>PDO</code> (clase de nativa de PHP para manejar bases de datos). A su vez, la clase <code>Manager</code> es extendida por los diferentes <em>drivers</em> de las bases de datos. La idea de estos <em>drivers</em> es poder ofrecer métodos específicos para cada base de datos. Por ejemplo proveen los métodos para obtener el listado de tablas de la base de datos.
</p>

</div>

<h2 class="sectionedit2" id="consultas_preparadas">Consultas preparadas</h2>
<div class="level2">

<p>
Todas las consultas realizadas a través del <code>Manager</code> se pueden trabajar como consultas preparadas muy fácilmente. Para esto cada método que permite hacer consultas puede recibir dos parámetros, en el primer parámetro está la consulta SQL y en el segundo parámetro está un arreglo con los datos a enlazar con la consulta.
</p>

<p>
A continuación se muestran ejemplos de algunos métodos y como usar consultas preparadas.
</p>

</div>

<h2 class="sectionedit3" id="metodos_mas_usados">Métodos más usados</h2>
<div class="level2">

<p>
El objeto que representa la base de datos en un modelo está en el atributo <code>db</code> del modelo, este objeto tiene tiene diferentes métodos. Los que se utilizarán comúnmente se mencionan a continuación.
</p>

<p>
Insertar un elemento en una tabla:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">query</span><span class="br0">&#40;</span><span class="st_h">'
    INSERT INTO tabla VALUES (:val1, :val2)
'</span><span class="sy0">,</span> <span class="br0">&#91;</span><span class="st_h">':val1'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Valor 1'</span><span class="sy0">,</span> <span class="st_h">':val2'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Valor 2'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Eliminar un elemento de una tabla
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">query</span><span class="br0">&#40;</span><span class="st_h">'
    DELETE FROM tabla WHERE id = :id
'</span><span class="sy0">,</span> <span class="br0">&#91;</span><span class="st_h">':id'</span> <span class="sy0">=&gt;</span> <span class="nu0">123</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Seleccionar todos los datos de todos los registros de una tabla:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getTable</span><span class="br0">&#40;</span><span class="st_h">'SELECT * FROM tabla'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Seleccionar la última fila insertada (ID más alto):
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getRow</span><span class="br0">&#40;</span><span class="st_h">'SELECT * FROM tabla ORDER BY id DESC LIMIT 1'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Obtener todos los IDs de la tabla:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getCol</span><span class="br0">&#40;</span><span class="st_h">'SELECT id FROM tabla'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Obtener el nombre del registro con cierto ID:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">getValue</span><span class="br0">&#40;</span><span class="st_h">'
    SELECT nombre FROM tabla WHERE id = :id
'</span><span class="sy0">,</span> <span class="br0">&#91;</span><span class="st_h">':id'</span> <span class="sy0">=&gt;</span> <span class="nu0">123</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

</div>

<h2 class="sectionedit4" id="transacciones">Transacciones</h2>
<div class="level2">

<p>
La clase <code>Manager</code> permite el uso de transacciones. Los métodos disponibles son:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">beginTransaction</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span> <span class="co1">// recibe =true y se ejecuta en modo serializable (defecto: false)</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">commit</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">rollback</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Si se ha llamado <code>X</code> veces a <code>beginTransaction()</code> se deberán hacer <code>X</code> llamadas a <code>commit()</code> para que el commit verdadero sea realizado. En otras palabras si ocurriese lo siguiente:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">beginTransaction</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// ...</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">beginTransaction</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// ...</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">commit</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// ...</span>
<span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">rollback</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Ambas transacciones serían abortada, a pesar de haberse ejecutado un <em>commit</em>. Lo anterior ya que la última llamada hizo un <code>rollback()</code>. Si se desea que el <em>commit</em> si tenga efectos, se deberá hacer el <em>commit</em> y luego iniciar la segunda transacción. Esto puede ocurrir generalmente cuando se hacen llamadas entre diferentes objetos.
</p>