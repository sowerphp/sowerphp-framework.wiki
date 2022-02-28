<h2 class="sectionedit2" id="ejemplos_de_uso">Ejemplos de uso</h1>
<div class="level2">


## Ejemplo básico:

<pre class="code php"><span class="kw2">&lt;?php</span>
<span class="re0">$pdf</span> <span class="sy0">=</span> <span class="kw2">new</span> \sowerphp\general\View_Helper_PDF<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$pdf</span><span class="sy0">-&gt;</span><span class="me1">setFont</span> <span class="br0">&#40;</span><span class="st_h">'freemono'</span><span class="sy0">,</span> <span class="st_h">'B'</span><span class="sy0">,</span> <span class="nu0">32</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$pdf</span><span class="sy0">-&gt;</span><span class="me1">AddPage</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$logo</span> <span class="sy0">=</span> DIR_WEBSITE<span class="sy0">.</span><span class="st_h">'/webroot/img/logo.png'</span><span class="sy0">;</span>
<span class="re0">$pdf</span><span class="sy0">-&gt;</span><span class="me1">Image</span><span class="br0">&#40;</span><span class="re0">$logo</span><span class="sy0">,</span> <span class="nu0">10</span><span class="sy0">,</span> <span class="nu0">10</span><span class="sy0">,</span> <span class="nu0">0</span><span class="sy0">,</span> <span class="nu0">0</span><span class="sy0">,</span> <span class="st_h">'PNG'</span><span class="sy0">,</span> <span class="st_h">'http://example.com'</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$pdf</span><span class="sy0">-&gt;</span><span class="me1">SetTextColorArray</span><span class="br0">&#40;</span><span class="br0">&#91;</span><span class="nu0">255</span><span class="sy0">,</span> <span class="nu0">0</span><span class="sy0">,</span> <span class="nu0">0</span><span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$pdf</span><span class="sy0">-&gt;</span><span class="me1">MultiTexto</span> <span class="br0">&#40;</span><span class="nu0">10</span><span class="sy0">,</span> <span class="nu0">50</span><span class="sy0">,</span> <span class="st_h">'Texto de varias filas'</span><span class="sy0">,</span> <span class="st_h">'L'</span><span class="sy0">,</span> <span class="nu0">60</span><span class="br0">&#41;</span><span class="sy0">;</span>
<span class="re0">$pdf</span><span class="sy0">-&gt;</span><span class="me1">Output</span><span class="br0">&#40;</span><span class="st_h">'archivo.pdf'</span><span class="br0">&#41;</span><span class="sy0">;</span>
<a href="http://www.php.net/exit"><span class="kw3">exit</span></a><span class="br0">&#40;</span><span class="nu0">0</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

</div>