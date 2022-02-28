Para el trabajo con una base de datos se recomienda mapear las tablas de la base de datos a clases en el código PHP. De esta forma un objeto instanciado de la clase `X` representará una fila de la tabla `X` en la base de datos.

Los modelos que trabajan con base de datos tendrán a su disposición el atributo `db`, este representa el objeto con la conexión a la base de datos. De esta forma si queremos hacer una consulta directa a la base de datos podemos hacerla así:

<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">db</span><span class="sy0">-&gt;</span><span class="me1">query</span><span class="br0">&#40;</span><span class="st_h">'DELETE FROM usuario'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Lo anterior es sólo un ejemplo de los métodos disponibles, [existen más](https://github.com/SowerPHP/sowerphp/wiki/Uso-B%C3%A1sico).

Para explicar como se realiza el mapeo se utilizará como ejemplo la tabla usuario, con esto se explicarán los archivos involucrados en el mapeo, que función cumple cada uno y como están relacionados.

# Clases Usuario y Usuarios

Para el trabajo con los datos de la base de datos se dispondrán dos clases que se instanciarán según lo que se desee realizar. Estas clases implementarán funcionalidades extras, aquellas que no se puedan obtener directamente del diseño de la tabla. Si se está utilizando generación automática, lo recomendado, esta clase tiene mucho sentido, ya que esta clase estará vacía y será utilizada para escribir los métodos que no se pueden determinar directamente de la tabla, o bien para sobreescribir métodos que no sean adecuados para la tabla.

* `Model_Usuario`: permitirá trabajar con una fila de la tabla, representará un registro.

<pre class="code php"><span class="re0">$Usuario</span> <span class="sy0">=</span> <span class="kw2">new</span> Model_Usuario<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Se define en archivo `Model/Usuario.php` y contiene:

<pre class="code php"><span class="kw2">class</span> Model_Usuario <span class="kw2">extends</span> \Model_App
<span class="br0">&#123;</span>
<span class="br0">&#125;</span></pre>

* `Model_Usuarios`: permitirá trabajar con varias filas de la tabla, representará varios registros.

<pre class="code php"><span class="re0">$Usuarios</span> <span class="sy0">=</span> <span class="kw2">new</span> Model_Usuarios<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Se define en archivo `Model/Usuarios.php` y contiene:

<pre class="code php"><span class="kw2">class</span> Model_Usuarios <span class="kw2">extends</span> \Model_Plural_App
<span class="br0">&#123;</span>
<span class="br0">&#125;</span></pre>

# Clases base

La clase `Model_Usuario` extenderá `Model_App` que a su vez extiende la clase Model, disponible en `lib/sowerphp/core/Model.php`. Esta clase contiene los métodos básicos para trabajar con un registro de la tabla, ejemplo:

* Constructor: define nombre de la base de datos y tabla. Si se pasa la PK del registro lo seleccionará si existe en la base de datos.
* `set()`: permite asignar los valores de los atributos mediante un arreglo (en realidad este método es heredado desde la clase `Object`).
* `save()`: guarda un registro (actualizando o insertando según corresponda).
* `exists()`: determina si el registro existe.
* Métodos para FKs: estos métodos tendrán el nombre `getTabla` donde `Tabla` es el nombre de la tabla de la FK, con este método se podrá recuperar un objeto que represente al registro relacionando mediante la FK.

La clase `Model_Usuarios` extenderá `Model_Plural_App` que a su vez extiende la clase `Model_Plural`, disponible en `Model/Plural.php` de la extensión **`app`**. Esta clase contiene los métodos básicos para trabajar con varios registros de la tabla, ejemplo:

* Constructor: define nombre de la base de datos y tabla.
* `getList()`: obtiene una tabla con las columnas `id` y `glosa`.