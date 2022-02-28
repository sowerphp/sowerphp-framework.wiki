El directorio principal del framework, y el directorio `website`, contienen un archivo `Doxyfile` para ser utilizado con Doxygen para la generación de la documentación del proyecto.

Las opciones que se han modificado en el archivo Doxyfile para el el directorio `website` son:

<pre class="code">OUTPUT_DIRECTORY       = webroot/doc
OUTPUT_LANGUAGE        = Spanish
TAB_SIZE               = 4
RECURSIVE              = YES
EXCLUDE                = Vendor
SOURCE_BROWSER         = YES
REFERENCED_BY_RELATION = YES
REFERENCES_RELATION    = YES
GENERATE_LATEX         = NO
HAVE_DOT               = YES
CALL_GRAPH             = YES</pre>

Se recomienda asignar los valores a:

<pre class="code">PROJECT_NAME           = &quot;&quot;
PROJECT_NUMBER         = &quot;&quot;
PROJECT_BRIEF          = &quot;&quot;</pre>

Para generar la documentación, dentro del directorio *website*, ejecutar:

<pre class="code">$ doxygen Doxyfile</pre>

Luego la documentación puede ser accedida mediante un navegador web en la dirección [http://example.com/website/doc](http://example.com/website/doc).