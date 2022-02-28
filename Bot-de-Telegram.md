<p>
Aquí se explica como crear un Bot para Telegram que muestre el mensaje “Hola Mundo”. Se hace desde 0 para mostrar lo básico que permite hacer el framework.
</p>

<p>
La forma de usar el bot será a través de <a href="https://core.telegram.org/bots/api#setwebhook" class="urlextern" title="https://core.telegram.org/bots/api#setwebhook" rel="nofollow">webhook</a>.
</p>

</div>

<h2 class="sectionedit2" id="instalar_sowerphp">Instalar SowerPHP</h2>
<div class="level2">

<p>
Instalar framework con sus extensiones, se requiere extensión app y general:
</p>
<pre class="code">$ wget https://raw.githubusercontent.com/SowerPHP/sowerpkg/master/sowerpkg.sh
$ ./sowerpkg.sh install -e &quot;app general&quot; -d $HOME/public_html/bot -W</pre>

<p>
En este ejemplo, el directorio del proyecto del Bot es <code>$HOME/public_html/bot/project</code> en este se harán todos los cambios necesarios.
</p>

<p>
Si tienes el framework ya instalado, puedes copiar el proyecto solamente y compartir la instalación.
</p>

</div>

<h2 class="sectionedit3" id="crear_el_bot">Crear el Bot</h2>
<div class="level2">

<p>
Crea el bot con <a href="https://telegram.me/BotFather" class="urlextern" title="https://telegram.me/BotFather" rel="nofollow">@BotFather</a>, copia el <em>token</em> asignado y crea la siguiente configuración en <code>website/Config/core.php</code>:
</p>
<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'telegram'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
    <span class="st_h">'MiBot'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
        <span class="st_h">'bot'</span> <span class="sy0">=&gt;</span> <span class="st_h">'MiBot'</span><span class="sy0">,</span> <span class="co1">// Nombre de usuario del Bot</span>
        <span class="st_h">'token'</span> <span class="sy0">=&gt;</span> <span class="st_h">''</span><span class="sy0">,</span> <span class="co1">// Totek entregado por BotFather</span>
    <span class="br0">&#93;</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Edita <code>website/webroot/index.php</code> y agrega las extensiones para que quede así:
</p>
<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/app'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

<p>
Creamos el archivo <code>website/Controller/Bot.php</code> con el contenido:
</p>
<pre class="code php"><span class="kw2">&lt;?php</span>
<span class="kw2">namespace</span> website<span class="sy0">;</span>
<span class="kw2">class</span> Controller_Bot <span class="kw2">extends</span> \sowerphp\app\Controller_Bot
<span class="br0">&#123;</span>
    <span class="kw2">protected</span> <span class="kw2">function</span> _bot_start<span class="br0">&#40;</span><span class="re0">$token</span> <span class="sy0">=</span> <span class="kw4">null</span><span class="br0">&#41;</span>
    <span class="br0">&#123;</span>
        <span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">Bot</span><span class="sy0">-&gt;</span><span class="me1">send</span><span class="br0">&#40;</span><span class="st_h">'Hola Mundo!'</span><span class="br0">&#41;</span><span class="sy0">;</span>
    <span class="br0">&#125;</span>
<span class="br0">&#125;</span></pre>

<p>
La clase <code>Controller_Bot</code> es el Bot en sí, cada método del tipo <code>_bot_COMANDO</code> es un comando que se puede ejecutar en el Bot. Los parámetros son pasados al método de la misma forma que son pasados un argumento a un programa de la terminal, o sea, separados por espacio.
</p>

<p>
Ahora habilitamos el webhook para el Bot, para esto ir al enlace:
</p>
<pre class="code">https://api.telegram.org/bot&lt;token&gt;/setWebhook?url=https://example.com/api/bot/telegram/&lt;id_bot&gt;</pre>

<p>
Reemplaza <code>example.com</code> por la dirección que usas para acceder al proyecto creado. Además reemplazar <code>&lt;token&gt;</code> por el <em>token/ entregado por BotFather. El <code>&lt;id_bot&gt;</code> corresponde a los números que están en el </em>token<em> antes del <code>:</code>

Listo <img src="/lib/images/smileys/icon_smile.gif" class="icon" alt=":-)" /> Ahora en Telegram habla al Bot, al enviar “Iniciar” dirá “Hola Mundo!”.
</p>