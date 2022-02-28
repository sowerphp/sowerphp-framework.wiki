## Modelo Vista Controlador

SowerPHP utiliza [Modelo Vista Controlador](https://es.wikipedia.org/wiki/Modelo%E2%80%93vista%E2%80%93controlador) como patrón de arquitectura de software.

* **Modelo**: encargado de comunicación con los datos (consultas SQL por ejemplo).
* **Controlador**: recibe solicitudes del usuario, las procesa, hace consultas al modelo si son necesarias y asigna las variables para la vista.
* **Vista**: renderiza el código HTML.

El framework utiliza dos modelos, uno para trabajar con un registro (modelo singular) y uno para trabajar con varios (modelo plural).

## Ejemplo de código MVC

Se asume la existencia de la tabla usuario en la base de datos.

### Modelo

Para generar el modelo singular de la tabla usuario crear en el directorio Model el archivo Usuario.php con clase Model_Usuario: