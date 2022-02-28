## Uso básico de bases de datos

Se provee de una capa intermedia entre PDO y la base de datos, actualmente está disponible el soporte para PostgreSQL, MySQL/MariaDB y SQLite. Esta capa intermedia añade funcionalidades a PDO extendiendo dicha clase.

### Configuración

La configuración de la base de datos se realiza mediante la clase `Configure` y es definida en el archivo `Config/core.php`:

<pre class="code php"><span class="co1">// Base de datos</span>
<span class="co1">// conexión con nombre: default</span>
\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'database.default'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
  <span class="st_h">'type'</span> <span class="sy0">=&gt;</span> <span class="st_h">'PostgreSQL'</span><span class="sy0">,</span>
  <span class="st_h">'name'</span> <span class="sy0">=&gt;</span> <span class="st_h">'database'</span><span class="sy0">,</span>
  <span class="st_h">'user'</span> <span class="sy0">=&gt;</span> <span class="st_h">'usuario'</span><span class="sy0">,</span>
  <span class="st_h">'pass'</span> <span class="sy0">=&gt;</span> <span class="st_h">'clave'</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

En caso de querer especificar una IP o puerto diferentes a los por defecto, utilizar los índies `host` y `port` respectivamente.

## Clase Database

Se define la clase `Model_Datasource_Database` la cual funciona como un [wrapper](https://en.wikipedia.org/wiki/Wrapper_library) para poder cargar la clase correspondiente, crear el objeto y realizar la conexión a la base de datos. La clase que se carga depende de los parámetros definidos en la configuración de la conexión a la base de datos.

La clase sirve como un contenedor para las diferentes conexiones, cada una de estas posee un nombre, así esta clase puede permitir la conexión a múltiples bases de datos (incluyendo bases de datos diferentes).

Un ejemplo sencillo del uso de la clase Database que recupera la conexión a la base de datos de nombre `default` definida en `Config/core.php` es:

<pre class="code php"><span class="co1">// recuperar objeto para el trabajo con la base de datos</span>
<span class="re0">$db</span> <span class="sy0">=</span> <span class="sy0">&amp;</span>\sowerphp\core\Model_Datasource_Database<span class="sy0">::</span><span class="me2">get</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Se podría querer recuperar otra conexión, esto se haría indicando el nombre:

<pre class="code php"><span class="co1">// conexión con nombre otraconexion</span>
<span class="re0">$db</span> <span class="sy0">=</span> <span class="sy0">&amp;</span>\sowerphp\core\Model_Datasource_Database<span class="sy0">::</span><span class="me2">get</span><span class="br0">&#40;</span><span class="st_h">'otraconexion'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Una vez que se obtiene el objeto se pueden utilizar los métodos asociados a este (ver ejemplo más abajo).

### Ejemplo de uso de métodos para acceso a la base de datos

Supongamos el siguiente esquema en una base de datos PostgreSQL.

<dl class="code">
<dt><a href="/doku.php/mvc/model/database/uso_basico?do=export_code&amp;codeblock=3" title="Descargar trozo de código fuente" class="mediafile mf_sql">bd_ejemplo.sql</a></dt>
<dd><pre class="code sql"><span class="kw1">BEGIN</span>;
&nbsp;
<span class="co1">-- Parámetros de la aplicación</span>
<span class="kw1">DROP</span> <span class="kw1">TABLE</span> <span class="kw1">IF</span> <span class="kw1">EXISTS</span> parametro CASCADE;
<span class="kw1">CREATE</span> <span class="kw1">TABLE</span> parametro <span class="br0">&#40;</span>
	modulo <span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span><span class="br0">&#40;</span><span class="nu0">60</span><span class="br0">&#41;</span> <span class="kw1">NOT</span> <span class="kw1">NULL</span><span class="sy0">,</span>
	nombre <span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span><span class="br0">&#40;</span><span class="nu0">20</span><span class="br0">&#41;</span> <span class="kw1">NOT</span> <span class="kw1">NULL</span><span class="sy0">,</span>
	valor <span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span><span class="br0">&#40;</span><span class="nu0">200</span><span class="br0">&#41;</span> <span class="kw1">NOT</span> <span class="kw1">NULL</span> <span class="kw1">DEFAULT</span> <span class="st0">''</span>::<span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span><span class="sy0">,</span>
	audit_programa <span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span><span class="br0">&#40;</span><span class="nu0">20</span><span class="br0">&#41;</span> <span class="kw1">DEFAULT</span> <span class="st0">'miframework'</span>::<span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span> <span class="kw1">NOT</span> <span class="kw1">NULL</span><span class="sy0">,</span>
	audit_usuario <span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span><span class="br0">&#40;</span><span class="nu0">20</span><span class="br0">&#41;</span> <span class="kw1">DEFAULT</span> <span class="st0">'miframework'</span>::<span class="kw1">CHARACTER</span> <span class="kw1">VARYING</span> <span class="kw1">NOT</span> <span class="kw1">NULL</span><span class="sy0">,</span>
	audit_creado <span class="kw1">TIMESTAMP</span> <span class="kw1">WITHOUT</span> <span class="kw1">TIME</span> zone <span class="kw1">NOT</span> <span class="kw1">NULL</span> <span class="kw1">DEFAULT</span> now<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">,</span>
	audit_modificado <span class="kw1">TIMESTAMP</span> <span class="kw1">WITHOUT</span> <span class="kw1">TIME</span> zone <span class="kw1">NOT</span> <span class="kw1">NULL</span> <span class="kw1">DEFAULT</span> now<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">,</span>
	<span class="kw1">CONSTRAINT</span> parametro_pkey <span class="kw1">PRIMARY</span> <span class="kw1">KEY</span> <span class="br0">&#40;</span>modulo<span class="sy0">,</span> nombre<span class="br0">&#41;</span>
<span class="br0">&#41;</span>;
COMMENT <span class="kw1">ON</span> <span class="kw1">TABLE</span> parametro <span class="kw1">IS</span> <span class="st0">'Parámetros de la aplicación y sus módulos'</span>;
&nbsp;
<span class="co1">-- procedimiento para obtener los parámetros</span>
<span class="kw1">CREATE</span> <span class="kw1">OR</span> <span class="kw1">REPLACE</span> <span class="kw1">FUNCTION</span> getParametros<span class="br0">&#40;</span>c_result refcursor<span class="br0">&#41;</span>
<span class="kw1">RETURNS</span> SETOF refcursor
<span class="kw1">AS</span> $BODY$
<span class="kw1">BEGIN</span>
	<span class="kw1">OPEN</span> c_result <span class="kw1">FOR</span> <span class="kw1">SELECT</span> <span class="sy0">*</span> <span class="kw1">FROM</span> parametro;
	<span class="kw1">RETURN</span> <span class="kw1">NEXT</span> c_result;
<span class="kw1">END</span>;
$BODY$
<span class="kw1">LANGUAGE</span> plpgsql;
&nbsp;
<span class="co1">-- Procedimiento para calcular la edad de &quot;algo&quot; a partir de su fecha</span>
<span class="kw1">CREATE</span> <span class="kw1">OR</span> <span class="kw1">REPLACE</span> <span class="kw1">FUNCTION</span> edad<span class="br0">&#40;</span>v_fecha <span class="kw1">DATE</span><span class="br0">&#41;</span>
<span class="kw1">RETURNS</span> <span class="kw1">INTEGER</span> <span class="kw1">AS</span>
$BODY$
<span class="kw1">BEGIN</span>
	<span class="kw1">RETURN</span> <span class="kw1">FLOOR</span><span class="br0">&#40;</span><span class="br0">&#40;</span><span class="br0">&#40;</span>DATE_PART<span class="br0">&#40;</span><span class="st0">'YEAR'</span><span class="sy0">,</span><span class="kw1">CURRENT_DATE</span><span class="br0">&#41;</span><span class="sy0">-</span>DATE_PART<span class="br0">&#40;</span><span class="st0">'YEAR'</span><span class="sy0">,</span>v_fecha<span class="br0">&#41;</span><span class="br0">&#41;</span><span class="sy0">*</span> <span class="nu0">372</span> <span class="sy0">+</span> <span class="br0">&#40;</span>DATE_PART<span class="br0">&#40;</span><span class="st0">'MONTH'</span><span class="sy0">,</span><span class="kw1">CURRENT_DATE</span><span class="br0">&#41;</span> <span class="sy0">-</span> DATE_PART<span class="br0">&#40;</span><span class="st0">'MONTH'</span><span class="sy0">,</span>v_fecha<span class="br0">&#41;</span><span class="br0">&#41;</span><span class="sy0">*</span><span class="nu0">31</span> <span class="sy0">+</span> <span class="br0">&#40;</span>DATE_PART<span class="br0">&#40;</span><span class="st0">'DAY'</span><span class="sy0">,</span><span class="kw1">CURRENT_DATE</span><span class="br0">&#41;</span><span class="sy0">-</span>DATE_PART<span class="br0">&#40;</span><span class="st0">'DAY'</span><span class="sy0">,</span>v_fecha<span class="br0">&#41;</span><span class="br0">&#41;</span><span class="br0">&#41;</span><span class="sy0">/</span><span class="nu0">372</span><span class="br0">&#41;</span>;
<span class="kw1">END</span>
$BODY$
<span class="kw1">LANGUAGE</span> plpgsql;
&nbsp;
COMMIT;</pre>
</dd></dl>

Ejemplo de uso de la base de datos con este esquema:

<dl class="code">
<dt><a href="/doku.php/mvc/model/database/uso_basico?do=export_code&amp;codeblock=4" title="Descargar trozo de código fuente" class="mediafile mf_php">bd_ejemplo.php</a></dt>
<dd><pre class="code php"><span class="kw2">&lt;?php</span>
&nbsp;
<span class="co1">// obtener conexión</span>
<span class="co1">// se asume que la configuración está guardada en config.php</span>
<span class="re0">$db</span> <span class="sy0">=</span> <span class="sy0">&amp;</span>\sowerphp\core\Model_Datasource_Database<span class="sy0">::</span><span class="me2">get</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
&nbsp;
<span class="co1">// casos de uso</span>
<span class="co1">// descomentar cada uno de los casos para probarlos</span>
<span class="co1">//debug($db-&gt;getTableWithColsNames('SELECT * FROM parametro'));</span>
<span class="co1">//debug($db-&gt;getTable('SELECT * FROM parametro'));</span>
<span class="co1">//debug($db-&gt;getRow('SELECT * FROM parametro LIMIT 1'));</span>
<span class="co1">//debug($db-&gt;getCol('SELECT valor FROM parametro'));</span>
<span class="co1">//debug($db-&gt;getValue('SELECT valor FROM parametro LIMIT 1'));</span>
<span class="co1">//$db-&gt;toCSV('SELECT * FROM parametro', 'parametros', 'parametro');</span>
<span class="co1">//debug($db-&gt;exec('edad', '1986-01-02'));</span>
<span class="co1">//debug($db-&gt;getValueFromSP('edad', '1990-06-27'));</span>
<span class="co1">//debug($db-&gt;getTableFromSP('getParametros'));</span>
<span class="co1">//debug($db-&gt;getRowFromSP('getParametros'));</span>
<span class="co1">//debug($db-&gt;getColFromSP('getParametros'));</span>
<span class="co1">//debug($db-&gt;getInfoFromTable('parametro'));</span>
&nbsp;
<span class="co1">// cerrar conexión a la base de datos</span>
<span class="co1">// esto cierra todas las conexiones abiertas</span>
\sowerphp\core\Model_Datasource_Database<span class="sy0">::</span><span class="me2">close</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>
</dd></dl>

Para más información revisar la documentación de la clase [Manager](https://github.com/SowerPHP/sowerphp/wiki/Clase-Manager).



