<p>
La idea es poder usar los usuarios existentes en la aplicación construída con SowerPHP como usuarios para la autenticación y autorización de equipos de la red a través de Freeradius.
</p>

<p>
Básicamente se creará una vista llamada <code>radcheck</code> con los usuarios y las contraseñas de la tabla <code>usuario</code> del framework pero con el formato que usa Freeradius. Los usuarios que se podrán autenticar a través de radius son aquellos que estén dentro del grupo <em>radius</em> de la aplicación.
</p>

<p>
Se debe tener instalado SowerPHP con la extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a> funcionando y el esquema de usuarios por defecto que utiliza la extensión cargado en la base de datos.
</p>

<p>
La explicación se realiza para Debian GNU/Linux y una base de datos MariaDB. Es análogo con otras base de datos que son soportadas por el framework y Freeradius.
</p>

</div>

<h2 class="sectionedit2" id="instalacion">Instalación</h2>
<div class="level2">

<p>
Instalar Freeradius y soporte para <code>bcrypt</code>:
</p>
<pre class="code"># apt-get install freeradius freeradius-mysql libxcrypt1</pre>

</div>

<h2 class="sectionedit3" id="configuracion_base_de_datos">Configuración base de datos</h2>
<div class="level2">

<p>
Se creará base de datos radius y usuarios radius para ser usados por Freeradius. Para esto se debe cargar el siguiente script SQL en la base de datos:
</p>
<pre class="code">$ mysql -u root -p &lt; sowerphp_radius.sql</pre>
<dl class="code">
<dt><a href="/doku.php/howto/freeradius?do=export_code&amp;codeblock=0" title="Descargar trozo de código fuente" class="mediafile mf_sql">sowerphp_radius.sql</a></dt>
<dd><pre class="code sql"><span class="kw1">CREATE</span> <span class="kw1">DATABASE</span> radius;
<span class="kw1">GRANT</span> <span class="kw1">ALL</span> PRIVILEGES <span class="kw1">ON</span> radius<span class="sy0">.*</span> <span class="kw1">TO</span> <a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="9be9fafff2eee8dbf7f4f8faf7f3f4e8ef">[email&#160;protected]</a> <span class="kw1">IDENTIFIED</span> <span class="kw1">BY</span> <span class="st0">'password'</span>;
<span class="kw1">CREATE</span> <span class="kw1">OR</span> <span class="kw1">REPLACE</span> <span class="kw1">VIEW</span> radius<span class="sy0">.</span>radcheck <span class="kw1">AS</span>
  <span class="kw1">SELECT</span>
    CONV<span class="br0">&#40;</span><span class="kw1">SUBSTRING</span><span class="br0">&#40;</span><span class="kw1">CAST</span><span class="br0">&#40;</span>SHA<span class="br0">&#40;</span>CONCAT<span class="br0">&#40;</span>u<span class="sy0">.</span>usuario<span class="sy0">,</span> <span class="st0">'|Crypt-Password'</span><span class="br0">&#41;</span><span class="br0">&#41;</span> <span class="kw1">AS</span> <span class="kw1">CHAR</span><span class="br0">&#41;</span><span class="sy0">,</span> <span class="nu0">1</span><span class="sy0">,</span> <span class="nu0">16</span><span class="br0">&#41;</span><span class="sy0">,</span> <span class="nu0">16</span><span class="sy0">,</span> <span class="nu0">10</span><span class="br0">&#41;</span> <span class="kw1">AS</span> id<span class="sy0">,</span>
    u<span class="sy0">.</span>usuario <span class="kw1">AS</span> username<span class="sy0">,</span>
    <span class="st0">'Crypt-Password'</span> <span class="kw1">AS</span> attribute<span class="sy0">,</span>
    <span class="st0">':='</span> <span class="kw1">AS</span> op<span class="sy0">,</span>
    u<span class="sy0">.</span>contrasenia <span class="kw1">AS</span> <span class="kw1">VALUE</span>
  <span class="kw1">FROM</span> appdb<span class="sy0">.</span>usuario <span class="kw1">AS</span> u<span class="sy0">,</span> appdb<span class="sy0">.</span>grupo <span class="kw1">AS</span> g<span class="sy0">,</span> appdb<span class="sy0">.</span>usuario_grupo <span class="kw1">AS</span> ug
  <span class="kw1">WHERE</span>
    u<span class="sy0">.</span>id <span class="sy0">=</span> ug<span class="sy0">.</span>usuario
    <span class="kw1">AND</span> ug<span class="sy0">.</span>grupo <span class="sy0">=</span> g<span class="sy0">.</span>id
    <span class="kw1">AND</span> g<span class="sy0">.</span>grupo <span class="sy0">=</span> <span class="st0">'radius'</span>
    <span class="kw1">AND</span> g<span class="sy0">.</span>activo <span class="sy0">=</span> <span class="kw1">TRUE</span>
    <span class="kw1">AND</span> u<span class="sy0">.</span>activo <span class="sy0">=</span> <span class="kw1">TRUE</span>
;
<span class="kw1">CREATE</span> <span class="kw1">OR</span> <span class="kw1">REPLACE</span> <span class="kw1">VIEW</span> radius<span class="sy0">.</span>radreply <span class="kw1">AS</span>
  <span class="kw1">SELECT</span> CONV<span class="br0">&#40;</span><span class="kw1">SUBSTRING</span><span class="br0">&#40;</span><span class="kw1">CAST</span><span class="br0">&#40;</span>SHA<span class="br0">&#40;</span>CONCAT<span class="br0">&#40;</span>u<span class="sy0">.</span>usuario<span class="sy0">,</span> <span class="st0">'|Reply-Message'</span><span class="br0">&#41;</span><span class="br0">&#41;</span> <span class="kw1">AS</span> <span class="kw1">CHAR</span><span class="br0">&#41;</span><span class="sy0">,</span> <span class="nu0">1</span><span class="sy0">,</span> <span class="nu0">16</span><span class="br0">&#41;</span><span class="sy0">,</span> <span class="nu0">16</span><span class="sy0">,</span> <span class="nu0">10</span><span class="br0">&#41;</span> <span class="kw1">AS</span> id<span class="sy0">,</span>
    u<span class="sy0">.</span>usuario <span class="kw1">AS</span> username<span class="sy0">,</span>
    <span class="st0">'Reply-Message'</span> <span class="kw1">AS</span> attribute<span class="sy0">,</span>
    <span class="st0">':='</span> <span class="kw1">AS</span> op<span class="sy0">,</span>
    CONCAT<span class="br0">&#40;</span><span class="st0">'Hola '</span><span class="sy0">,</span> u<span class="sy0">.</span>nombre<span class="br0">&#41;</span> <span class="kw1">AS</span> <span class="kw1">VALUE</span>
  <span class="kw1">FROM</span> appdb<span class="sy0">.</span>usuario <span class="kw1">AS</span> u<span class="sy0">,</span> appdb<span class="sy0">.</span>grupo <span class="kw1">AS</span> g<span class="sy0">,</span> appdb<span class="sy0">.</span>usuario_grupo <span class="kw1">AS</span> ug
  <span class="kw1">WHERE</span>
    u<span class="sy0">.</span>id <span class="sy0">=</span> ug<span class="sy0">.</span>usuario
    <span class="kw1">AND</span> ug<span class="sy0">.</span>grupo <span class="sy0">=</span> g<span class="sy0">.</span>id
    <span class="kw1">AND</span> g<span class="sy0">.</span>grupo <span class="sy0">=</span> <span class="st0">'radius'</span>
    <span class="kw1">AND</span> g<span class="sy0">.</span>activo <span class="sy0">=</span> <span class="kw1">TRUE</span>
    <span class="kw1">AND</span> u<span class="sy0">.</span>activo <span class="sy0">=</span> <span class="kw1">TRUE</span>
;</pre>
</dd></dl>

<p>
<code>appdb</code> es la base de datos de la aplicación construída con SowerPHP.
</p>

</div>

<h2 class="sectionedit4" id="configuracion_freeradius">Configuración Freeradius</h2>
<div class="level2">

</div>

<h3 class="sectionedit5" id="clientes">Clientes</h3>
<div class="level3">

<p>
Editar el archivo <code>/etc/freeradius/clients.conf</code> y configurar el o los clientes que tendrán acceso al servidor Freeradius.
</p>

</div>

<h2 class="sectionedit6" id="pruebas">Pruebas</h2>
<div class="level2">

<p>
Verificar con:
</p>
<pre class="code">echo &quot;User-Name=test,User-Password=mypass&quot; | /usr/local/bin/radclient localhost:1812 auth s3cr3t</pre>

</div>

<h2 class="sectionedit7" id="referencias">Referencias</h2>
<div class="level2">
<ul>
<li class="level1"><div class="li"> <a href="https://wiki.freeradius.org/guide/SQL-HOWTO" class="urlextern" title="http://wiki.freeradius.org/guide/SQL-HOWTO" rel="nofollow">http://wiki.freeradius.org/guide/SQL-HOWTO</a></div>
</li>
<li class="level1"><div class="li"> <a href="https://wiki.freeradius.org/modules/Rlm_sql" class="urlextern" title="http://wiki.freeradius.org/modules/Rlm_sql" rel="nofollow">http://wiki.freeradius.org/modules/Rlm_sql</a></div>
</li>
<li class="level1"><div class="li"> <a href="https://wiki.freeradius.org/config/Radclient" class="urlextern" title="http://wiki.freeradius.org/config/Radclient" rel="nofollow">http://wiki.freeradius.org/config/Radclient</a></div>
</li>
</ul>