La extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a> por defecto cargará el componente <code>Auth</code> por lo cual los controladores estarán obligados a revisar si el usuario que accede dispone de permisos para acceder a los recursos (o sea se ha autenticado y dispone de permisos).
</p>

<p>
En caso que se quieran permitir métodos de controladores públicos sin autenticación se debe sobreescribir el método <code>beforeFilter</code> del correspondiente controlador autorizando el método, ejemplo:
</p>
<pre class="code php"><span class="kw2">public</span> <span class="kw2">function</span> beforeFilter<span class="br0">&#40;</span><span class="br0">&#41;</span>
<span class="br0">&#123;</span>
    <span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">Auth</span><span class="sy0">-&gt;</span><span class="me1">allow</span><span class="br0">&#40;</span><span class="st_h">'ingresar'</span><span class="sy0">,</span> <span class="st_h">'salir'</span><span class="sy0">,</span> <span class="st_h">'imagen'</span><span class="br0">&#41;</span><span class="sy0">;</span>
    parent<span class="sy0">::</span><span class="me2">beforeFilter</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span> <span class="co1">/// SIEMPRE DEJAR ESTO AL FINAL</span>
<span class="br0">&#125;</span></pre>

<p>
En caso que se requiera que sólo se pida estar autenticado (y para evitar estar agregando recursos a la tabla auth en la base de datos) utilizar en el método <code>beforeFilter</code> el método <code>allowWithLogin</code> del componente <code>Auth</code>, ejemplo:
</p>
<pre class="code php"><span class="kw2">public</span> <span class="kw2">function</span> beforeFilter<span class="br0">&#40;</span><span class="br0">&#41;</span>
<span class="br0">&#123;</span>
    <span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">Auth</span><span class="sy0">-&gt;</span><span class="me1">allowWithLogin</span><span class="br0">&#40;</span><span class="st_h">'perfil'</span><span class="br0">&#41;</span><span class="sy0">;</span>
    parent<span class="sy0">::</span><span class="me2">beforeFilter</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span> <span class="co1">/// SIEMPRE DEJAR ESTO AL FINAL</span>
<span class="br0">&#125;</span></pre>

<p>
Revisa el <a href="/doku.php/howto/autenticacion_y_autorizacion" class="wikilink1" title="howto:autenticacion_y_autorizacion">tutorial de autenticación y autorización</a> para más detalles de como se puede realizar el proceso.
</p>