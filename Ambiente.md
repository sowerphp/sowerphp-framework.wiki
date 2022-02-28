Ambiente de desarrollo y producción
El framework dispone de una configuración especial si se encuentra en ambiente de desarrollo, por ejemplo:

No envía correos electrónicos en caso de excepciones de la base de datos.
Carga automáticamente el módulo Dev de la extensión app.
El uso de ambiente de desarrollo está disponible tanto en la aplicación web como en los comandos que se ejecuten de PHP en la terminal.

Ambiente de desarrollo web
Se revisa una variable de entorno de Apache para determinar si se está en ambiente de desarrollo. En el servidor de desarrollo agregar a la configuración del servidor Apache lo siguiente:

