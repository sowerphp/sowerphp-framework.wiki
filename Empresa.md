Extensión con funcionalidades para empresas chilenas.

La extensión requiere que previamente se haya cargado la extensión [app](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app) y [general](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general), ya que son utilizadas por esta. Por lo cual verificar que el archivo `webroot/index.php` al menos contenga en la definición de extensiones:

<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/empresa'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/app'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

A continuación se listan las partes relevantes de la extensión.

## Helpers para renderizar respuestas

* View_Helper_Clientes: permite renderizar un listado de clientes, con sus logos y servicios que se han prestado.

## Módulos

* Module_Rrhh: módulo de recursos humanos.
* Module_Sistema.Empresa: permite definir áreas, clientes, cuentas corrientes, proveedores y sucursales.
* Module_Sistema.General: permite definir actividades económicas, bancos y días feríados.