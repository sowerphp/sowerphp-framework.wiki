<p>
Este componente permite llevar registros en la aplicación. El sistema está basado en <a href="https://es.wikipedia.org/wiki/Syslog" class="urlextern" title="https://es.wikipedia.org/wiki/Syslog" rel="nofollow">Syslog</a> y utiliza las mismas definiciones de códigos de recurso (<em>facility</em>) y gravedad (<em>severity</em>).
</p>

<p>
Para usar el componente se debe habilitar en el <code>Controller_App</code> del proyecto a través del atributo:
</p>
<pre class="code php"><span class="kw2">public</span> <span class="re0">$components</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'Log'</span><span class="br0">&#93;</span><span class="sy0">;</span> <span class="co1">///&lt; Componentes usados por el controlador</span></pre>

<p>
<strong>Nota</strong>: la extensión <a href="https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app" class="wikilink1" title="extensions:app">app</a> ya trae por defecto cargado el componente. Por lo cual si no se ha definido un atributo <code>components</code> en el proyecto no es necesario configurarlo.
</p>

<p>
Para registrar un evento en el log se debe utilizar en la acción de un controlador:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">Log</span><span class="sy0">-&gt;</span><span class="me1">write</span><span class="br0">&#40;</span><span class="st_h">'Mensaje a registrar'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Esto enviará el mensaje con gravedad <code>LOG_INFO</code> y como recurso se usará el atributo <code>log_facility</code> del controlador. Una buena idea es definir el <code>log_facility</code> en el <code>Controller_App</code> de esta forma todo controlador tendrá este atributo (luego en cada controlador se puede cambiar si es necesario):
</p>
<pre class="code php"><span class="kw2">public</span> <span class="re0">$log_facility</span> <span class="sy0">=</span> LOG_LOCAL0<span class="sy0">;</span> <span class="co1">///&lt; Ejemplo de LOG_FACILITY</span></pre>

<p>
En caso de querer cambiar en la misma llamada a la función la severidad o el recurso se deben pasan como segundo y tercer argumento respectivamente, ejemplo:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">Log</span><span class="sy0">-&gt;</span><span class="me1">write</span><span class="br0">&#40;</span><span class="st_h">'Mensaje a registrar'</span><span class="sy0">,</span> LOG_ERR<span class="sy0">,</span> LOG_USER<span class="br0">&#41;</span><span class="sy0">;</span></pre>

</div>

<h2 class="sectionedit2" id="metodos_de_reporte">Métodos de reporte</h2>
<div class="level2">

<p>
El sistema utiliza diferentes métodos para realizar los reportes de Logs. Actualmente se encuentran definidos:
</p>
<ul>
<li class="level1"><div class="li"> <code>syslog</code>: enviará el log a Syslog.</div>
</li>
<li class="level1"><div class="li"> <code>email</code>: enviará el log por email a los usuarios de los grupos configurados como receptores de logs.</div>
</li>
<li class="level1"><div class="li"> <code>db</code>: escribirá el log en la base de datos, se debe habilitar el módulo <code>Module_Sistema.Logs</code>.
</li>
<li class="level1"><div class="li"> <code>file</code>: escribirá el log en <code>TMP/log_FACILITY_SEVERITY_Ymd.log</code>.</div>
</li>
</ul>

<p>
La decisión de qué método se usará se realiza según la configuración de reportes del componente.
</p>

</div>

<h2 class="sectionedit3" id="configuracion_del_componente">Configuración del componente</h2>
<div class="level2">

<p>
En la configuración del componente se puede definir que será reportado y donde, además se podrá definir a quién reportar por email y finalmente que recurso será el que se informará a Syslog en caso que se utilice este método.
</p>

<p>
Para cambiar la configuración del componente, se deberá hacer en el controlador <code>Controller_App</code>, en el atributo de los componentes, ejemplo:
</p>
<pre class="code php"><span class="kw2">public</span> <span class="re0">$components</span> <span class="sy0">=</span> <span class="br0">&#91;</span>
    <span class="st_h">'Log'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
        <span class="st_h">'report'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
            LOG_LOCAL0 <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
                LOG_INFO <span class="sy0">=&gt;</span> <span class="br0">&#91;</span><span class="st_h">'db'</span><span class="br0">&#93;</span><span class="sy0">,</span>
            <span class="br0">&#93;</span><span class="sy0">,</span>
        <span class="br0">&#93;</span><span class="sy0">,</span>
        <span class="st_h">'report_email'</span> <span class="sy0">=&gt;</span> <span class="br0">&#91;</span>
            <span class="st_h">'attach'</span> <span class="sy0">=&gt;</span> <span class="kw4">true</span><span class="sy0">,</span>
        <span class="br0">&#93;</span><span class="sy0">,</span>
    <span class="br0">&#93;</span><span class="sy0">,</span>
<span class="br0">&#93;</span><span class="sy0">;</span> <span class="co1">///&lt; Componentes usados por el controlador (pueden haber otros)</span></pre>

<p>
Con esta configuración un controlador que tenga definido:
</p>
<pre class="code php"><span class="kw2">public</span> <span class="re0">$log_facility</span> <span class="sy0">=</span> LOG_LOCAL0<span class="sy0">;</span></pre>

<p>
Podrá utilizar escribir un log en la base de datos escribiendo solamente:
</p>
<pre class="code php"><span class="re0">$this</span><span class="sy0">-&gt;</span><span class="me1">Log</span><span class="sy0">-&gt;</span><span class="me1">write</span><span class="br0">&#40;</span><span class="st_h">'Mensaje a registrar en la base de datos'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
Lo anterior ya que en la configuración del componente se indicó que todos los logs provenientes del recurso <code>LOG_LOCAL0</code> con severidad <code>LOG_INFO</code> (la por defecto al escribir un log) sean registrados a través del método <code>db</code> (base de datos).
</p>

</div>