Por defecto PostgreSQL incluye el esquema `public `donde todos los objetos son colocados.

Supongamos que se requiere utilizar una misma base de datos para diferentes tareas. En este caso se pueden definir múltiples esquemas, cada esquema contendrá sus propios objetos, donde estos se pueden repetir entre los esquemas.

Crear un nuevo esquema:

`CREATE SCHEMA miesquema;`

Para crear/utilizar un esquema se antepone el nombre del esquema al objeto separando con un punto:

`miesquema.objeto`

Por ejemplo, para crear una tabla se realizará con:

`CREATE TABLE miesquema.mitabla (...);`

Luego para poder utilizar el esquema se debe especificar en la configuración de la base de datos la opción `sche`:

<pre class="code php">\sowerphp\core\Configure<span class="sy0">::</span><span class="me2">write</span><span class="br0">&#40;</span><span class="st_h">'database.default'</span><span class="sy0">,</span> <span class="br0">&#91;</span>
    <span class="st_h">'type'</span> <span class="sy0">=&gt;</span> <span class="st_h">'PostgreSQL'</span><span class="sy0">,</span>
    <span class="st_h">'name'</span> <span class="sy0">=&gt;</span> <span class="st_h">'database'</span><span class="sy0">,</span>
    <span class="st_h">'user'</span> <span class="sy0">=&gt;</span> <span class="st_h">'usuario'</span><span class="sy0">,</span>
    <span class="st_h">'pass'</span> <span class="sy0">=&gt;</span> <span class="st_h">'clave'</span><span class="sy0">,</span>
    <span class="st_h">'sche'</span> <span class="sy0">=&gt;</span> <span class="st_h">'miesquema'</span>
<span class="br0">&#93;</span><span class="br0">&#41;</span><span class="sy0">;</span></pre>

Si estamos trabajando en psql y queremos fijar un esquema para nuestros objetos utilizamos:

SET search_path TO miesquema;

Lo anterior dejará inaccesible `public` a menos que se haga de forma explícita, otra forma sería especificar los dos, donde los de la izquierda tienen preferencia en la búsqueda sobre los de la derecha:


<pre class="code sql"><span class="kw1">SET</span> search_path <span class="kw1">TO</span> miesquema<span class="sy0">,</span>public;</pre>