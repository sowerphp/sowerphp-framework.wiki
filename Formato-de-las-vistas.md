SowerPHP puede soportar diferentes formatos de vistas, con lo cual un usuario podría programar de diferentes formas cada una de las páginas que serán renderizadas.

# Páginas soportadas por defecto

## Páginas PHP

Se debe utilizar extensión .php para este tipo de páginas.

### Variables

* `$_base`: base de la URL.
* `$_request`: solicitud realizada.
* `$_url: URL`: protocolo + dominio + base.

## Páginas Markdown

“Markdown is a text-to-HTML conversion tool for web writers. Markdown allows you to write using an easy-to-read, easy-to-write plain text format, then convert it to structurally valid XHTML (or HTML).” [[daringfireball]](https://daringfireball.net/projects/markdown/)

Se debe utilizar extensión `.md` para este tipo de páginas.

La generación del código HTML se realiza mediante [php Markdown Extra](https://michelf.ca/projects/php-markdown/extra/), la cual tiene una sintaxis adicional a la original de [Markdown](https://daringfireball.net/projects/markdown/syntax).

### Variables

* `{_base}`: base de la URL.
* `{_request}`: solicitud realizada.
* `{_url}`: URL: protocolo + dominio + base.

## Agregar soporte para un nuevo tipo de páginas

Supongamos que se quiere agregar soporte para páginas en formato ABC de extensión .abc, para tener soporte para estás páginas y que se puedan renderizar se debe:

* Crear archivo `View/Helper/Pages/Abc.php` con la clase `View_Helper_Pages_Abc` y el método estático `render()`, el cual recibirá el nombre del archivo que se deberá renderizar.

<pre class="code php"><span class="kw2">&lt;?php</span>
<span class="kw2">class</span> Abc
<span class="br0">&#123;</span>
    <span class="kw2">public</span> static <span class="kw2">function</span> render <span class="br0">&#40;</span><span class="re0">$file</span><span class="br0">&#41;</span>
    <span class="br0">&#123;</span>
        <span class="co1">// código que procesa el archivo file y lo retorna</span>
    <span class="br0">&#125;</span>
<span class="br0">&#125;</span></pre>

Editar el archivo `Config/core.php` para agregar la extensión `.abc` a la lista de extensiones permitidas.

<pre class="code php"><span class="co1">// Extensiones para las páginas que se desean renderizar</span>
<span class="co1">// ya no se permiten páginas .md (ya que se quitó del arreglo)</span>
\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'page.extensions'</span><span class="sy0">,</span> <a href="http://www.php.net/array"><span class="kw3">array</span></a><span class="br0">&#40;</span><span class="st_h">'php'</span><span class="sy0">,</span> <span class="st_h">'abc'</span><span class="br0">&#41;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Notar que siempre se deberá dejar `php`, ya que los layouts están en este formato de páginas.