<p>
La generación automática de código permite reducir el tiempo de desarrollo creando el código necesario según el modelo de la base de datos. Por cada tabla en la base de datos se generarán 3 archivos con código, supongamos tabla <code>usuario</code>, entonces se generarán:
</p>
<ul>
<li class="level1"><div class="li"> <code>Controller/Usuarios.php</code>: controlador que extiende a <code>Controller_Maintainer</code>, provee las acciones para acceder al CRUD (<code>listar</code>, <code>crear</code>, <code>editar</code> y <code>eliminar</code>).</div>
</li>
</ul>
<ul>
<li class="level1"><div class="li"> <code>Model/Usuario.php</code>: modelo singular, para acciones con un único registro de la tabla usuario. Provee automáticamente operaciones CRUD (<code>new()</code>, <code>save()</code> y <code>delete()</code>) al extender la clase <code>Model</code>.</div>
</li>
</ul>
<ul>
<li class="level1"><div class="li"> <code>Model/Usuarios.php</code>: modelo plural, para acciones con varios registros de la tabla usuario. Provee automáticamente el método <code>Model_Usuarios::getList()</code> y otros para obtener máximo, promedio o contar registros. Lo anterior al extender la clase <code>Model_Plural</code>.</div>
</li>
</ul>

<p>
Ninguno de los archivos es sobreescrito al generar el código si dicho archivo ya existe.
</p>

<p>
El generador de código no genera vistas, ya que para los métodos CRUD utilizan unas vistas genéricas de mantenedores.
</p>

</div>

<h2 class="sectionedit2" id="pasos_para_generar_el_codigo_de_la_tabla_usuario">Pasos para generar el código de la tabla usuario</h2>
<div class="level2">

<p>
<strong>Importante</strong>: se asume que la base de datos está creada y con el esquema de la tabla usuario creado. Además se debe revisar la configuración de la base de datos en <code>Config/core.php</code>.
</p>

<p>
El generador de código está disponible sólo si se utiliza la extensión oficial <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a>. Si no está configurada en el proyecto se debe agregar, para esto se debe editar el archivo <code>webroot/index.php</code> y <code>Shell/shell.php</code> dejando la variable $_EXTENSIONS como sigue:
</p>
<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/app'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

<p>
Para generar el código se debe ejecutar desde el directorio <code>website</code>:
</p>
<pre class="code">$ Shell/shell.php codeGenerator</pre>

<p>
Esto consultará a que tablas se desea generar el código y donde se desea guardar el código generado.
</p>

<p>
Abrir el proyecto en el navegador y se podrá acceder al mantenedor del modelo con <a href="http://example.com/usuarios/listar" class="urlextern" title="http://example.com/usuarios/listar" rel="nofollow">http://example.com/usuarios/listar</a>
</p>

<p>
Si el código generado se ubico en algún módulo o submódulo se deberá agregar a la dirección, ejemplo: tabla de usuarios tiene su mantenedor en el módulo Sistema.Usuarios, o sea se accede como <a href="http://example.com/sistema/usuarios/usuarios/listar" class="urlextern" title="http://example.com/sistema/usuarios/usuarios/listar" rel="nofollow">http://example.com/sistema/usuarios/usuarios/listar</a>
</p>