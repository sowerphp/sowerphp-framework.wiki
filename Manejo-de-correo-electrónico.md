El framework permite enviar correo electrónico a través de SMTP y recibir correo electrónico a través de IMAP.

# SMTP
A continuación se adjunta un ejemplo básico de como enviar correo electrónico utilizando SMTP.

<code php smtp.php>
$Email = new \sowerphp\core\Network_Email([
    'type' => 'smtp',
    'host' => 'ssl://smtp.gmail.com',
    'port' => 465,
    'user' => '',
    'pass' => '',
]);
// $Email->setDebug(true); // en caso de querer ver el log del envío activar (lo mostrará en bruto)
$Email->to('usuario@example.com');
$Email->subject('Prueba de correo #'.date('YmdHis'));
debug($Email->send('Hola!'));
</code>

## Configuración del correo para SMTP

Para el envío de correo electrónico a través del formulario de contacto, y en general, los envíos automáticos realizados a través de las aplicaciones web que se construyen con el framework, utilizarán la configuración del correo disponible en:

<dl class="code">
<dt><a href="/doku.php/core/network/email?do=export_code&amp;codeblock=0" title="Descargar trozo de código fuente" class="mediafile mf_php">smtp.php</a></dt>
<dd><pre class="code php"><span class="re0">$Email</span> <span class="sy0">=</span> <span class="kw2">new</span> \sowerphp\core\Network_Email<span class="br0">&#40;</span><span class="br0">&#91;</span>
    <span class="st_h">'type'</span> <span class="sy0">=&gt;</span> <span class="st_h">'smtp'</span><span class="sy0">,</span>
    <span class="st_h">'host'</span> <span class="sy0">=&gt;</span> <span class="st_h">'ssl://smtp.gmail.com'</span><span class="sy0">,</span>
    <span class="st_h">'port'</span> <span class="sy0">=&gt;</span> <span class="nu0">465</span><span class="sy0">,</span>
    <span class="st_h">'user'</span> <span class="sy0">=&gt;</span> <span class="st_h">''</span><span class="sy0">,</span>
    <span class="st_h">'pass'</span> <span class="sy0">=&gt;</span> <span class="st_h">''</span><span class="sy0">,</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="co1">// $Email-&gt;setDebug(true); // en caso de querer ver el log del envío activar (lo mostrará en bruto)</span>
<span class="re0">$Email</span><span class="sy0">-&gt;</span><span class="me1">to</span><span class="br0">&#40;</span><span class="st_h">'<a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="1560666074677c7a55706d74786579703b767a78">[email&#160;protected]</a>'</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$Email</span><span class="sy0">-&gt;</span><span class="me1">subject</span><span class="br0">&#40;</span><span class="st_h">'Prueba de correo #'</span><span class="sy0">.</span><a href="http://www.php.net/date"><span class="kw3">date</span></a><span class="br0">&#40;</span><span class="st_h">'YmdHis'</span><span class="br0">&#41;</span><span class="br0">&#41;</span><span class="sy0">;</span>
debug<span class="br0">&#40;</span><span class="re0">$Email</span><span class="sy0">-&gt;</span><span class="me1">send</span><span class="br0">&#40;</span><span class="st_h">'Hola!'</span><span class="br0">&#41;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>
</dd></dl>

En caso de querer usar otra configuración existen 2 opciones:

* Pasar el nombre de la configuración al constructor de Email (por defecto es default)
* Parar un arreglo con la configuración al constructor de Email (caso usado antes)