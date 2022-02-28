Extensión con funcionalidades básicas para una aplicación web. Implementa código general que ayudará a crear el proyecto.

La extensión app requiere que previamente se haya cargado la extensión [general](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general), ya que es utilizada por esta. Se debe verificar que el archivo `webroot/index.php` contenga en la definición de extensiones a lo menos estas dos:

<pre class="code php"><span class="re0">$_EXTENSIONS</span> <span class="sy0">=</span> <span class="br0">&#91;</span><span class="st_h">'sowerphp/app'</span><span class="sy0">,</span> <span class="st_h">'sowerphp/general'</span><span class="br0">&#93;</span><span class="sy0">;</span></pre>

A continuación se listan las partes relevantes de la extensión.

## MVC (modelos, vistas y controladores)

* Controller_Bot: controlador que permite crear un Bot para [Telegram](https://telegram.org/).
* Controller_Documentacion: controlador que permite listar y renderizar de manera automática las vistas disponibles en `View/Documentacion` en el directorio del proyecto.

## Componentes

* Controller_Component_Api: se encarga de ejecutar las acciones de la API de la aplicación.
* [Controller_Component_Auth](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app:-Controller_Component_Auth): realiza autenticación y autorización en la aplicación.
* [Controller_Componet_Log](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-app:-Controller_Component_Log): permite registrar eventos que suceden en la aplicación.
* Controller_Component_Notify: permite enviar notificaciones a los usuarios.

## Módulos

* Module_Dev: provee funcionalidades para ayudar al desarrollo de la aplicación, por ejemplo una ejecución de cualquier consulta en la base de datos vía web o poder descargar el diccionario de datos de la base de datos. Este módulo es cargado automáticamente cuando el sistema está en ambiente de desarrollo.
* Module_Sistema.Enlaces: módulo que entrega el mantenedor y visualizador de enlaces disponibles en [http://example.com/enlaces](http://example.com/enlaces)
* Module_Sistema.General: provee mantenedores para AFDs y cambio de monedas.
* Module_Sistema.General.DivisionGeopolitica: provee mantenedores para Regiones, Provincias y Comunas de Chile.
* Module_Sistema.Logs: módulo que entrega el mantenedor y visualizador de logs registrados en la base de datos.
* Module_Sistema.Notificaciones: provee el mantenedor y visualizador de notificaciones almacenadas en la base de datos disponibles en [http://example.com/sistema/notificaciones/notificaciones](http://example.com/sistema/notificaciones/notificaciones)
* Module_Sistema.Usuarios: provee las funcionalidades básicas para administrar: usuarios, grupos y permisos sobre recursos. Se debe cargar el esquema de datos `Model/Sql/Base_de_Datos/usuarios.sql`

## Comandos

* Shell_Command_CodeGenerator: comando que permite generar código para MVC automágicamente.
* Shell_Command_Uf: comando que permite obtener y guardar los valores de la UF.

## Utilidades

* Utility_Bot_Telegram: provee una abstracción para la [API de los bots de Telegram](https://core.telegram.org/bots).
* Utility_Rut: para realizar operaciones sobre RUTs en Chile.