# Bienvenidos al wiki de SowerPHP

SowerPHP es un framework, o ambiente de desarrollo, para PHP desarrollado en Chile. Este es el resultado de la evolución de diversos proyectos que dieron finalmente forma a este software.

El framework entrega las herramientas básicas para el desarrollo. Además existen extensiones oficiales que entregan nuevas funcionalidades y cualquier usuario puede desarrollar sus propias extensiones.

El objetivo principal del framework es entregar una estructura estándar y mínima que cualquier aplicación en PHP debería considerar utilizando los patrones y buenas prácticas que el equipo de SowerPHP considera.


> [Núcleo Framework](https://github.com/SowerPHP/sowerphp/wiki/N%C3%BAcleo-del-framework) > [Extensiones](https://github.com/SowerPHP/sowerphp/wiki/Extensiones-de-SowerPHP) > [Tutoriales](https://github.com/SowerPHP/sowerphp/wiki/Tutotiales) > [Preguntas y respuestas frecuentes](https://github.com/SowerPHP/sowerphp/wiki/Preguntas-y-respuestas-frecuentes)




* [Código fuente](https://github.com/SowerPHP)
* [Lista de correos](https://groups.google.com/g/sowerphp) [[src]](https://github.com/SowerPHP/sowerphp/wiki/Bienvenidos-al-wiki-de-SowerPHP/)
* [Charla Flisol 2014](http://archivos.sowerphp.org/charlas/SowerPHP_Flisol_2014.pdf)
* [Demo de aplicación con SowerPHP](https://github.com/SowerPHP/sowerphp/wiki/Bienvenidos-al-wiki-de-SowerPHP/)

# Instalación

Primero revisa que tu servidor cumpla con los requerimientos y configuración necesaria, encuentras esta información en la [documentación completa de instalación del framework.](https://github.com/SowerPHP/sowerphp/blob/master/INSTALL.md)
Para instalar se recomienda usar [SowerPKG](https://github.com/SowerPHP/sowerpkg), que corresponde a una herramienta que permite realizar la instalación y actualización del framework SowerPHP y sus extensiones oficiales.

Instalación con extensión [app](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app) y [general](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general) todo en un único directorio:

<pre class="code">$ wget -c https://github.com/SowerPHP/sowerpkg/raw/master/sowerpkg.sh
$ chmod +x sowerpkg.sh
$ ./sowerpkg.sh -e &quot;app general&quot; -d /var/www/html/webapp -W</pre>

Cambiar `/var/www/html/webapp` por el directorio donde se desea instalar el framework con el proyecto de la aplicación web.