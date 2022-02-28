* Ambientes: configuración del ambiente de desarrollo y producción.
* Directorios: estructura de directorio del framework.
* Doxygen: generación de la documentación del código fuente utilizando Doxygen.
* Modelo Vista Controlador
* Ciclo de ejecución de una página: desde la solicitud a la respuesta.
* Manejo de correo electrónico

# Modelo

* Gestor de conexiones a la base de datos
* Uso básico
* ORM
* Múltiples esquemas en PostgreSQL

# Vista

* Layouts
* Formato

### Ambientes:
**Ambiente de desarrollo y producción**

El framework dispone de una configuración especial si se encuentra en ambiente de desarrollo, por ejemplo:

No envía correos electrónicos en caso de excepciones de la base de datos.
Carga automáticamente el módulo Dev de la extensión app.

