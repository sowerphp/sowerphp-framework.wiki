Extensión cuyo único propósito es proporcionar diferentes layouts que funcionan con el framework out of the box. Al cargar la extensión se dispondrá de la página [http://example.com/layouts](http://example.com/layouts) que permitirá probar los diferentes layouts con la página web.

## Uso del layout seleccionado

Una vez elegido el o los layouts que se quieren tener disponibles en el sitio copiarlos al directorio principal y dejar de utilizar la extensión. Evitando con esto tenerla cargada, ya que no proveerá ninguna otra funcionalidad más que ser un repositorio de layouts.

Suponiendo que el layout se llame milayout se debe copiar al directorio principal los archivos:

<pre class="code">View/Layouts/milayout.php
webroot/layouts/milayout/</pre>

## Nuevos layouts

Si quieres enviar un diseño, ya sea tuyo o adaptado al framework de uno que tenga una licencia libre, por favor contáctanos.

Para conocer como crear un layout, los directorios y archivos involucrados se recomienda revisar el [tutorial de creación y uso de layouts](https://github.com/SowerPHP/sowerphp/wiki/Layouts).