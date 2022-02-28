## Ambiente de desarrollo y producción

El framework dispone de una configuración especial si se encuentra en ambiente de desarrollo, por ejemplo:

* No envía correos electrónicos en caso de excepciones de la base de datos.
* Carga automáticamente el módulo Dev de la extensión [app](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app).

El uso de ambiente de desarrollo está disponible tanto en la aplicación web como en los comandos que se ejecuten de PHP en la terminal.

## Ambiente de desarrollo web

Se revisa una variable de entorno de Apache para determinar si se está en ambiente de desarrollo. En el servidor de desarrollo agregar a la configuración del servidor Apache lo siguiente:

<pre class="code">SetEnv APPLICATION_ENV &quot;dev&quot;</pre>

## Ambiente de desarrollo en terminal

Se debe pasar como argumento al comando que se ejecute el flag `–dev`, ejemplo:

<pre class="code">$ Shell/shell.php codeGenerator --dev</pre>

## Forzar ambiente de desarrollo

Adicionalmente se puede forzar el ambiente de desarrollo agregando en el archivo `webroot/index.php` (o `Shell/shell.php`) lo siguiente:

<pre class="code php"><a href="http://www.php.net/define"><span class="kw3">define</span></a><span class="br0">&#40;</span><span class="st_h">'ENVIRONMENT_DEV'</span><span class="sy0">,</span> <span class="kw4">true</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Sin embargo el método anterior no es aconsejado, se recomienda usar los métodos mencionados antes, tanto para Apache como para la terminal. La principal ventaja de hacerlo de esa forma es que no queda en el código de la aplicación y al moverla al ambiente de producción no hay que hacer cambios en el código.
