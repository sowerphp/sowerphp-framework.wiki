Esta extensión provee funcionalidades para crear un “Aula Virtual” muy básica, sin el uso de bases de datos. Permite el despliegue de cursos y archivos dentro de los mismos de una manera muy simple.

## MVC (modelo, vista y controlador)

* [Controller_Cursos](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-aulavirtual:-Controller_Cursos): controlador que permite mostrar los datos de un curso. El método mostrar (que se encargará de llamar a otros) permite mostrar contenido automágicamente.

## Páginas

* Listado de documentos: que debe existir en el directorio `webroot/archivos/documentos` y se accede a través de [http://example.com/documentos](http://example.com/documentos)
* Horario: que debe existir en `webroot/archivos/horario.pdf` y se accede a través de [http://example.com/horario](http://example.com/horario)