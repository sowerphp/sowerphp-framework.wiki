Las extensiones son parte de las capas que se pueden colocar sobre SowerPHP, están en un punto intermedio entre el framework y la aplicación final. Hay 3 tipos de capas: el framework, las extensiones y la aplicación en sí. En la siguiente imagen se puede ver como están montadas estas capas.

![image](https://user-images.githubusercontent.com/90434845/156014924-03374250-ac4e-44f3-8a36-cf1cbe970335.png)

El objetivo de las extensiones es poder agrupar diferentes funcionalidades y/o módulos bajo un mismo nombre. Actualmente existen 5 extensiones oficiales, estas son:

* [Exensión general](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general)
* [Exensión app](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app)
* [Exensión empresa](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-empresa)
* [Exensión aulavirtual](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-aulavirtual)
* [Exensión layouts](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-layouts)

De estas extensiones, por lo general se usarán general y app, donde esta última depende de la primera. Esto ya que estas dos extensiones proveen las funcionalidades necesarias para poder construir una aplicación web. Esto no significa que no se pueda construir una aplicación web usando sólo la primera capa del framework, sin embargo el trabajo que el desarrollador ahorrará al utilizar estas dos extensiones es considerable.

# Instalación y configuración

La instalación de las extensiones se realiza utilizando el gestor de paquetes de SowerPHP llamado [SowerPKG](https://github.com/SowerPHP/sowerpkg), es la forma más simple de instalar las extensiones.

El soporte para instalar a través de composer está disponible, sin embargo genera algunos conflictos entre dependencias. Desde que se desarrollo SowerPKG es la manera oficial de instalar las extensiones.

Para habilitar una extensión se debe editar el archivo `webroot/index.php` y agregar al arreglo de extensiones aquella que se quiera utilizar. Ejemplo, si queremos tener disponible la extensión oficial general:

<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

El orden es muy importante en las extensiones, ya que definen como se realizará la búsqueda de clases dentro de las extensiones. La extensión que depende de otra debe ir a la izquierda. Ejemplo con extensiones general y app (donde esta última depende de la primera):

<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/app'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

El nombre de la extensión se anota en el formato vendor/extension. El cual debe coincidir con lo que se encuentre en el directorio extensions del framework o del proyecto web (se pueden instalar extensiones en ambos directorios).