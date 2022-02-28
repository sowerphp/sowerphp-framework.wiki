## Modelo Vista Controlador

SowerPHP utiliza [Modelo Vista Controlador](https://es.wikipedia.org/wiki/Modelo%E2%80%93vista%E2%80%93controlador) como patrón de arquitectura de software.

* **Modelo**: encargado de comunicación con los datos (consultas SQL por ejemplo).
* **Controlador**: recibe solicitudes del usuario, las procesa, hace consultas al modelo si son necesarias y asigna las variables para la vista.
* **Vista**: renderiza el código HTML.

El framework utiliza dos modelos, uno para trabajar con un registro (modelo singular) y uno para trabajar con varios (modelo plural).

## Ejemplo de código MVC

Se asume la existencia de la tabla usuario en la base de datos.

### Modelo

Para generar el modelo singular de la tabla usuario crear en el directorio `Model` el archivo `Usuario.php` con clase `Model_Usuario`:

<pre class="code php"><span class="kw2">&lt;?php</span>
<span class="kw2">namespace</span> website<span class="sy0">;</span>
<span class="kw2">class</span> Model_Usuario <span class="kw2">extends</span> \Model_App
<span class="br0">&#123;</span>
    <span class="co1">// código para trabajar con un registro</span>
<span class="br0">&#125;</span></pre>

Para generar el modelo plural de la tabla usuario crear en el directorio `Model` el archivo `Usuarios.php` con clase `Model_Usuarios`:

<pre class="code php"><span class="kw2">&lt;?php</span>
<span class="kw2">namespace</span> website<span class="sy0">;</span>
<span class="kw2">class</span> Model_Usuarios <span class="kw2">extends</span> \Model_Plural_App
<span class="br0">&#123;</span>
    <span class="co1">// código para trabajar con varios registros</span>
<span class="br0">&#125;</span></pre>

### Vista

En el directorio `View/Usuarios` crear archivos para vistas, uno por cada acción (método público) del controlador de Usuarios. O sea si hay un método `listar` se debe crear el archivo `View/Usuarios/listar.php`

### Controlador

En el directorio `Controller` crear archivo `Usuarios.php` con la clase `Controller_Usuarios`:

<pre class="code php"><span class="kw2">&lt;?php</span>
<span class="kw2">namespace</span> website<span class="sy0">;</span>
<span class="kw2">class</span> Controller_Usuarios <span class="kw2">extends</span> \Controller_App
<span class="br0">&#123;</span>
    <span class="kw2">public</span> <span class="kw2">function</span> listar<span class="br0">&#40;</span><span class="br0">&#41;</span>
    <span class="br0">&#123;</span>
        <span class="co1">// código de la acción listar</span>
    <span class="br0">&#125;</span>
<span class="br0">&#125;</span></pre>
