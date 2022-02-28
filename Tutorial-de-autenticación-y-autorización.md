## Autenticación y autorización

<p>
El siguiente tutorial explica como poner en funcionamiento un sistema simple de autenticación y autorización utilizando el componente <a href="/doku.php/extensions/app/controller_component_auth" class="wikilink1" title="extensions:app:controller_component_auth">Auth</a> de la extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a> del framework.
</p>

<p>
<strong>Importante</strong>: si está usando memcached con la aplicación, al momento de actualizar los grupos de un usuario o los permisos de los grupos sobre recursos el usuario deberá cerrar sesión y volver a ingresar para que los cambios sean actualizados.
</p>

</div>

<h2 class="sectionedit2" id="usuarios_y_grupos">Usuarios y grupos</h2>
<div class="level2">

<p>
La extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a> provee un sistema de autenticación y autorización que hace uso de usuarios, roles y permisos. Los roles se definen a través de grupos a los que pueden pertenecer los usuarios y los permisos son asignados a los grupos. De esta forma un usuario podrá pertenecer a uno o más grupos y tener los permisos de todos ellos.
</p>

<p>
Existen 4 tablas, con sus 4 mantenedores, disponibles en el módulo <a href="/doku.php/extensions/app/module_sistema.usuarios" class="wikilink2" title="extensions:app:module_sistema.usuarios" rel="nofollow">Module_Sistema.Usuarios</a>:
</p>
<ul>
<li class="level1"><div class="li"> <code>usuario</code>: tabla de usuarios del sistema</div>
</li>
<li class="level1"><div class="li"> <code>grupo</code>: usuarios del sistema a los que pueden pertenecer los usuarios</div>
</li>
<li class="level1"><div class="li"> <code>usuario_grupo</code>: relación entre usuarios y los grupos a los que pertenencen. No es necesario usar este mantenedor, ya que a través del mantenedor de usuarios se pueden editar directamente los grupos de un usuario. Pero se deja porque es útil para obtener los listados de usuarios que pertenecen a cierto grupo.</div>
</li>
<li class="level1"><div class="li"> <code>auth</code>: esta tabla es la que asigna los permisos sobre recursos que tiene un grupo. Se explica en detalle a continuación como funciona esta tabla.</div>
</li>
</ul>

</div>

<h2 class="sectionedit3" id="sistema_de_autorizacion">Sistema de autorización</h2>
<div class="level2">

<p>
El mantenedor de la tabla <code>auth</code> permite definir nuevos permisos que tendrá un grupo sobre cierto recurso. Al agregar un nuevo permiso se solicitará el grupo que tendrá acceso y el recurso al que se quiere dar acceso.
</p>

<p>
El recurso corresponde al identificador del recurso sobre el que el grupo tendrá acceso. Por lo general será una <abbr title="Uniform Resource Identifier">URI</abbr>, esta <abbr title="Uniform Resource Identifier">URI</abbr> será sólo la parte de la solicitud de la <abbr title="Uniform Resource Locator">URL</abbr>. O sea, si la página de inicio se accede como example.com/sitio y las solicitudes son del tipo example.com/sitio/controlador/accion entonces el
recurso será <code>/controlador/accion</code>.
</p>

<p>
Las URIs serán evaluadas de forma exacta, sin embargo hay casos, como la edición de un registro o eliminación, que requieren un ID y no se puede poner ese ID como parte del recurso al que se da el permiso. Para estos casos los permisos se definen con una terminación en <code>*</code> Ejemplo, para dar acceso al grupo <code>passwd</code> al mantenedor de usuarios se podrían definir los permisos a los siguientes recursos:
</p>
<pre class="code">/sistema/usuarios/usuarios/listar
/sistema/usuarios/usuarios/crear
/sistema/usuarios/usuarios/editar/*
/sistema/usuarios/usuarios/eliminar*</pre>

<p>
Sin embargo, si lo que se desea es dar acceso a todas las opciones del mantenedor de usuarios, los 4 permisos anteriores se pueden resumir en:
</p>
<pre class="code">/sistema/usuarios/usuarios*</pre>

<p>
En el fondo, el <code>*</code> permite que se haga <em>match</em> con cualquier <abbr title="Uniform Resource Identifier">URI</abbr> que inicie con lo que está antes del <code>*</code>
</p>

</div>

<h2 class="sectionedit4" id="puesta_en_marcha_del_sistema_de_autenticacion_y_autorizacion">Puesta en marcha del sistema de autenticación y autorización</h2>
<div class="level2">

<p>
<strong>Importante</strong>: se asume una instalación existente para un proyecto (base de datos creada y configurada en <code>Config/core.php</code> entre otros).
</p>

<p>
Cargar esquema según base de datos:
</p>
<ul>
<li class="level1"><div class="li"> <a href="https://raw.githubusercontent.com/SowerPHP/extension-app/master/Module/Sistema/Module/Usuarios/Model/Sql/PostgreSQL/usuarios.sql" class="urlextern" title="https://raw.githubusercontent.com/SowerPHP/extension-app/master/Module/Sistema/Module/Usuarios/Model/Sql/PostgreSQL/usuarios.sql" rel="nofollow">Schema y datos para PostgreSQL</a></div>
</li>
<li class="level1"><div class="li"> <a href="https://raw.githubusercontent.com/SowerPHP/extension-app/master/Module/Sistema/Module/Usuarios/Model/Sql/MariaDB/usuarios.sql" class="urlextern" title="https://raw.githubusercontent.com/SowerPHP/extension-app/master/Module/Sistema/Module/Usuarios/Model/Sql/MariaDB/usuarios.sql" rel="nofollow">Schema y datos para MariaDB/MySQL</a></div>
</li>
</ul>

<p>
Se utilizará la extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a>, para esto se debe editar el archivo <code>webroot/index.php</code> dejando la variable <code>$_EXTENSIONS</code> como sigue:
</p>
<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/app'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

<p>
Listo!!, si, así de fácil, la extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a> carga por defecto el componente <a href="/doku.php/extensions/app/controller_component_auth" class="wikilink1" title="extensions:app:controller_component_auth">Auth</a> y ya trae incluídos los Controladores, Modelos y Vistas
necesarias para tener el sistema funcionando.
</p>

</div>

<h2 class="sectionedit5" id="pruebas">Pruebas</h2>
<div class="level2">

<p>
Para iniciar sesión ir a <a href="http://example.com/usuarios/ingresar" class="urlextern" title="http://example.com/usuarios/ingresar" rel="nofollow">http://example.com/usuarios/ingresar</a> El usuario por defecto es <code>admin</code> con contraseña <code>admin</code> Para cerrar sesión ir a <a href="http://example.com/usuarios/salir" class="urlextern" title="http://example.com/usuarios/salir" rel="nofollow">http://example.com/usuarios/salir</a>
</p>

</div>

<h2 class="sectionedit6" id="autenticacion_previa_preauth">Autenticación previa (preauth)</h2>
<div class="level2">

<p>
La autenticación previa es un mecanismo que permite a un usuario acceder a la aplicación web sin tener que volver a colocar sus credenciales, ya que un tercero confiable lo ha autorizado previamente. Esto sirve, por ejemplo, cuando un usuario ya ha iniciado sesión en otro software y queremos que pase a nuestra aplicación sin tener que volver a ingresar su usuario y contraseña.
</p>

<p>
La <abbr title="Uniform Resource Locator">URL</abbr> para pre-autenticación es la siguiente:
</p>
<pre class="code">https://example.com/usuarios/preauth/PREAUTH_TOKEN/USER/URI_REDIRECT</pre>

<p>
Donde los valores son:
</p>
<ul>
<li class="level1 node"><div class="li"> <code>PREAUTH_TOKEN</code>: tiene dos posibles valores, puede ser:</div>
<ol>
<li class="level2"><div class="li"> El <code>hash</code> del usuario (en cuyo caso el <code>USER</code> no se indica o es 0 si se usa <code><abbr title="Uniform Resource Identifier">URI</abbr>_REDIRECT</code>).</div>
</li>
<li class="level2"><div class="li"> Un token temporal (válido por el día) formado por una clave compartida entre la aplicación web y el tercero.</div>
</li>
</ol>
</li>
<li class="level1"><div class="li"> <code>USER</code>: nombre del usuario que se desea autenticar si se está usando el tipo 2 de <code>PREAUTH_TOKEN</code>.</div>
</li>
<li class="level1"><div class="li"> <code><abbr title="Uniform Resource Identifier">URI</abbr>_REDIRECT</code>: recurso codificado en base64 a donde se debe redireccionar al usuario una vez autenticado (opcional)</div>
</li>
</ul>

<p>
Por defecto la pre-autenticación está desactivada, para habilitarla se debe realizar la siguiente configuración:
</p>
<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'preauth'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
    <span class="st_h">'enabled'</span> <span class="sy0">=&gt;</span> <span class="kw4">true</span><span class="sy0">,</span>
    <span class="st_h">'key'</span> <span class="sy0">=&gt;</span> <span class="st_h">'pre-shared-key'</span><span class="sy0">,</span> <span class="co1">// clave compartida entre aplicaciones para autenticar con token de tipo 2</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Si se usa el tipo 2 de <code>PREAUTH_TOKEN</code> se deberá construir el token de la siguiente forma:
</p>
<pre class="code php"><span class="re0">$preauth_token</span> <span class="sy0">=</span> <a href="http://www.php.net/md5"><span class="kw3">md5</span></a><span class="br0">&#40;</span><span class="re0">$usuario</span><span class="sy0">.</span><a href="http://www.php.net/date"><span class="kw3">date</span></a><span class="br0">&#40;</span><span class="st_h">'Ymd'</span><span class="br0">&#41;</span><span class="sy0">.</span><span class="re0">$key</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Donde <code>$usuario</code> es el usuario que se desea pre-autenticar y <code>$key</code> es la clave compartida entre ambas aplicaciones.
</p>

<p>
El mismo proceso de pre-autenticación se puede hacer enviando los datos por POST en vez de usar GET con la <abbr title="Uniform Resource Locator">URL</abbr>. En dicho caso los campos a enviar por POST son <code>token</code>, <code>usuario</code> y <code>url</code>.
</p>

<p>
<strong>Importante</strong>: si el usuario tiene habilitada la autenticación secundaria, esta será revisada al momento de hacer la pre-autenticación.
</p>
