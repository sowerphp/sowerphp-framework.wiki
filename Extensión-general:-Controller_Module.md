Los menús de los módulos son definidos dentro del archivo de configuración de cada módulo. El menú se define como:
</p>
<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'nav.module'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
    <span class="st_h">'/enlacen_dentro_del_modulo'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
        <span class="st_h">'name'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Texto del icono'</span><span class="sy0">,</span>
        <span class="st_h">'desc'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Descripción opcional del icono'</span><span class="sy0">,</span>
        <span class="st_h">'imag'</span> <span class="sy0">=&gt;</span> <span class="st_h">'/img/icons/48x48/icono.png'</span><span class="sy0">,</span>
    <span class="br0">&#93;</span><span class="sy0">,</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Para la imagen del icono se puede utilizar una imagen verdadera usando el índice <code>imag</code> del arreglo del icono o bien se puede usar, por ejemplo, un <a href="https://fortawesome.github.io/Font-Awesome/icons" class="urlextern" title="http://fortawesome.github.io/Font-Awesome/icons" rel="nofollow">icono de Font-Awesome</a>, en cuyo caso en vez de usar el índice <code>imag</code> se deberá usar el índice <code>icon</code>, o sea:
</p>
<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'nav.module'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
    <span class="st_h">'/enlacen_dentro_del_modulo'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
        <span class="st_h">'name'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Texto del icono'</span><span class="sy0">,</span>
        <span class="st_h">'desc'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Descripción opcional del icono'</span><span class="sy0">,</span>
        <span class="st_h">'icon'</span> <span class="sy0">=&gt;</span> <span class="st_h">'fa fa-cogs'</span><span class="sy0">,</span>
    <span class="br0">&#93;</span><span class="sy0">,</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

</div>

<h2 class="sectionedit2" id="ejemplos">Ejemplos</h2>
<div class="level2">

<p>
Supongamos que deseamos modificar el menú del módulo sistema, el cual por defecto en la extensión <a href="/doku.php/extensions/app" class="wikilink1" title="extensions:app">app</a> es:
</p>
<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'nav.module'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
    <span class="st_h">'/usuarios'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
        <span class="st_h">'name'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Usuarios'</span><span class="sy0">,</span>
        <span class="st_h">'desc'</span> <span class="sy0">=&gt;</span> <span class="st_h">'Mantenedor de usuarios y grupos del sistema'</span><span class="sy0">,</span>
        <span class="st_h">'icon'</span> <span class="sy0">=&gt;</span> <span class="st_h">'fa fa-users'</span><span class="sy0">,</span>
    <span class="br0">&#93;</span><span class="sy0">,</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Entonces se deberá crear el archivo <code>website/Module/Sistema/Config/core.php</code> con la nueva configuración del módulo donde se deberá agregar al arreglo cada uno de los nuevos íconos del menú.
</p>

<p>
La extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-empresa" class="wikilink1" title="extensions:empresa">empresa</a> sobreescribe el archivo de configuración del módulo Sistema de la extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a>, es un buen ejemplo para ver como funcionan los menús. El código se encuentra en: <a href="https://github.com/SowerPHP/extension-empresa/blob/master/Module/Sistema/Config/core.php" class="urlextern" title="https://github.com/SowerPHP/extension-empresa/blob/master/Module/Sistema/Config/core.php" rel="nofollow">https://github.com/SowerPHP/extension-empresa/blob/master/Module/Sistema/Config/core.php</a>
</p>