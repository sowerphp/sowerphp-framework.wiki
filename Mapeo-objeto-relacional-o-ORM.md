Para el trabajo con una base de datos se recomienda mapear las tablas de la base de datos a clases en el código PHP. De esta forma un objeto instanciado de la clase `X` representará una fila de la tabla `X` en la base de datos.

Los modelos que trabajan con base de datos tendrán a su disposición el atributo `db`, este representa el objeto con la conexión a la base de datos. De esta forma si queremos hacer una consulta directa a la base de datos podemos hacerla así:

`$this->db->query('DELETE FROM usuario');`

Lo anterior es sólo un ejemplo de los métodos disponibles, existen más.

Para explicar como se realiza el mapeo se utilizará como ejemplo la tabla usuario, con esto se explicarán los archivos involucrados en el mapeo, que función cumple cada uno y como están relacionados.

Clases Usuario y Usuarios
Para el trabajo con los datos de la base de datos se dispondrán dos clases que se instanciarán según lo que se desee realizar. Estas clases implementarán funcionalidades extras, aquellas que no se puedan obtener directamente del diseño de la tabla. Si se está utilizando generación automática, lo recomendado, esta clase tiene mucho sentido, ya que esta clase estará vacía y será utilizada para escribir los métodos que no se pueden determinar directamente de la tabla, o bien para sobreescribir métodos que no sean adecuados para la tabla.

Model_Usuario: permitirá trabajar con una fila de la tabla, representará un registro.
$Usuario = new Model_Usuario();
Se define en archivo Model/Usuario.php y contiene:

