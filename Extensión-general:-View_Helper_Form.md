<h2 class="sectionedit2" id="ejemplos_de_uso">Ejemplos de uso</h2>
<div class="level2">

<p>
## Ejemplo básico:
</p>
<pre class="code php"><span class="re0">$f</span> <span class="sy0">=</span> <span class="kw2">new</span> \sowerphp\general\View_Helper_Form<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">begin</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">input</span><span class="br0">&#40;</span><span class="st_h">'nombre'</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><a href="http://www.php.net/end"><span class="kw3">end</span></a><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
## Validando campos del formulario:
</p>
<pre class="code php"><span class="re0">$f</span> <span class="sy0">=</span> <span class="kw2">new</span> \sowerphp\general\View_Helper_Form<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">begin</span><span class="br0">&#40;</span><span class="br0">&#91;</span><span class="st_h">'onsubmit'</span><span class="sy0">=&gt;</span><span class="st_h">'Form.check()'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">input</span><span class="br0">&#40;</span><span class="br0">&#91;</span><span class="st_h">'name'</span><span class="sy0">=&gt;</span><span class="st_h">'nombre'</span><span class="sy0">,</span> <span class="st_h">'label'</span><span class="sy0">=&gt;</span><span class="st_h">'Nombre'</span><span class="sy0">,</span> <span class="st_h">'check'</span><span class="sy0">=&gt;</span><span class="st_h">'notempty'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><a href="http://www.php.net/end"><span class="kw3">end</span></a><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

<p>
## Formulario de ingreso para un usuario:
</p>
<pre class="code php"><span class="re0">$f</span> <span class="sy0">=</span> <span class="kw2">new</span> \sowerphp\general\View_Helper_Form<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">begin</span><span class="br0">&#40;</span><span class="br0">&#91;</span><span class="st_h">'focus'</span><span class="sy0">=&gt;</span><span class="st_h">'usuario'</span><span class="sy0">,</span> <span class="st_h">'onsubmit'</span><span class="sy0">=&gt;</span><span class="st_h">'Form.check()'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">input</span><span class="br0">&#40;</span><span class="br0">&#91;</span><span class="st_h">'name'</span><span class="sy0">=&gt;</span><span class="st_h">'email'</span><span class="sy0">,</span> <span class="st_h">'label'</span><span class="sy0">=&gt;</span><span class="st_h">'Email'</span><span class="sy0">,</span> <span class="st_h">'check'</span><span class="sy0">=&gt;</span><span class="st_h">'notempty email'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><span class="me1">input</span><span class="br0">&#40;</span><span class="br0">&#91;</span><span class="st_h">'type'</span><span class="sy0">=&gt;</span><span class="st_h">'password'</span><span class="sy0">,</span> <span class="st_h">'name'</span><span class="sy0">=&gt;</span><span class="st_h">'contrasenia'</span><span class="sy0">,</span> <span class="st_h">'label'</span><span class="sy0">=&gt;</span><span class="st_h">'Contraseña'</span><span class="sy0">,</span> <span class="st_h">'check'</span><span class="sy0">=&gt;</span><span class="st_h">'notempty'</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="kw1">echo</span> <span class="re0">$f</span><span class="sy0">-&gt;</span><a href="http://www.php.net/end"><span class="kw3">end</span></a><span class="br0">&#40;</span><span class="st_h">'Ingresar'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

</div>