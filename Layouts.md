Los layouts definen el maqueteado de la página en general, donde dentro de esta irá el contenido de cada página renderizada. Actualmente los layouts solo pueden ser generados mediante una página con extensión `.php`

**Importante:** el layout es asignado mediante una sesión de PHP por lo cual si cambia se debe:

* Destruir la sesión (limpiando cookies por ejemplo), o
* Forzar el cambio del layout a través de: [http://example.com/session/config/page.layout/NuevoLayout](http://example.com/session/config/page.layout/NuevoLayout)

# Layouts disponibles

El núcleo del framework trae por defecto el layout Bootstrap. La ventaja principal de este layout es que se adapta a las diferentes extensiones o módulos oficiales que puedan estar cargados. Entonces este sólo layout sirve para diferentes escenarios.

Además la extensión **`layouts`** provee algunos otros, muy básicos y por lo general no recomendados.

## Construir un nuevo layout

Supongamos que queremos crear el layout MiLayout, los pasos son:

1. Crear archivo `View/Layouts/MiLayout.php` con el código HTML y PHP del layout.
2. Crear archivo `webroot/layouts/MiLayout/css/screen.css` con el código CSS del layout.
3. Modificar el archivo `Config/core.php` para indicar que se utilizará el nuevo layout.

<pre class="code php">Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'page.layout'</span><span class="sy0">,</span> <span class="st_h">'MiLayout'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>
## Utilizar un layout existente para crear nuestro nuevo layout

Si se desea utilizar como base un layout ya existente solo se debe copiar al directorio `website/View/Layouts` el layout desde el directorio estándar (`lib/sowerphp/core/View/Layouts/Bootstrap.php`) o donde se encuentre el layout (por ejemplo si estuviese en una extensión).

Vamos a usar el layout `SimpleLight` para crear uno nuevo llamado NuevoLayout:

<pre class="code">$ mkdir -p website/View/Layouts
$ cp -avr /usr/share/sowerphp/extensions/sowerphp/layouts/View/Layouts/SimpleLight.php website/View/Layouts/NuevoLayout.php
$ mkdir -p website/webroot/layouts
$ cp -avr /usr/share/sowerphp/extensions/sowerphp/layouts/webroot/layouts/SimpleLight website/webroot/layouts/NuevoLayout</pre>

Una vez lo copiamos debemos editar el archivo `Config/core.php`:

<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'page.layout'</span><span class="sy0">,</span> <span class="st_h">'NuevoLayout'</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Luego solo nos queda editar el layout copiado para poder adaptarlo a nuestras necesidades.

### Variables disponibles en el layout:

<h3 class="sectionedit5" id="variables_disponibles_en_el_layout">Variables disponibles en el layout</h3>
<div class="level3">
<ul>
<li class="level1"><div class="li"> <code>$_header_title</code>: título de la página: título + ubicación (para usar en tag <em>title</em> dentro de <em>header</em>).</div>
</li>
<li class="level1"><div class="li"> <code>$_header_extra</code>: cabeceras extras con archivos <code>js</code> o <code>css</code> para incluir dentro del tag <em>header</em>.</div>
</li>
<li class="level1"><div class="li"> <code>$_body_title</code>: título de la página (para usar en <em>body</em>).</div>
</li>
<li class="level1"><div class="li"> <code>$_pag</code>: página que se está viendo.</div>
</li>
<li class="level1"><div class="li"> <code>$_nav_website</code>: arreglo con el menú para la navegación principal.</div>
</li>
<li class="level1"><div class="li"> <code>$_nav_app</code>: arreglo con el menú para la navegación de la aplicación.</div>
</li>
<li class="level1"><div class="li"> <code>$_footer</code>: pie de página.</div>
</li>
<li class="level1"><div class="li"> <code>$_timestamp</code>: última modificación del archivo de la página.</div>
</li>
<li class="level1"><div class="li"> <code>$_layout</code>: nombre del <em>layout</em> que se está utilizando.</div>
</li>
<li class="level1"><div class="li"> <code>$_content</code>: página solicitada ya renderizada.</div>