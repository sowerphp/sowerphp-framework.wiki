Extensión de propósito general, ya que el framework base (directorio lib/core) sólo provee un conjunto muy pequeño de funcionalidades. Por lo general será interesante y útil para el programador incluir esta extensión. A menos claro que desee implementar sus propias funcionalidades o no quiera depender de bibliotecas que aquí existan.

A continuación se listan las partes relevantes de la extensión.

## MVC (modelos, vistas y controladores)

* Controller_Exportar: permite realizar el exportado automágico de dos tipos de orígenes de datos:
> * Permite exportar tablas a ods, xls, csv, pdf, xml y json
> * Permite crear imágenes de códigos de barra, QR y PDF417.
* [Controller_Module](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general:-Controller_Module): permite desplegar los enlaces (iconos) del módulo que se está consultando o bien su página View/index.php en caso de que exista.

## Helpers para renderizar respuestas

* View_Helper_Chart: para la generación de gráficos utilizando libchart.
* [View_Helper_Form](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general:-View_Helper_Form): para la generación de formularios HTML.
* View_Helper_FTP: para la renderizado de directorios de un FTP.
* View_Helper_Gallery: para la generación de una galería de imágenes.
* View_Helper_HTML: para la generación de diferentes códigos HTML (como enlaces automáticos a los archivos de un directorio).
* [View_Helper_PDF](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general:-View_Helper_PDF): para la generación de archivos PDF extendiendo TCPDF.
* View_Helper_Spreadsheet: para la generación de planillas de cálculo extendiendo PHPExcel.
* [View_Helper_Table](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general:-View_Helper_Table) para la generación de tablas HTML (y guardado en caché para exportación).

## Utilidades

* Utility_Automata_AFD: provee clase AFD para correr autómata finito determinístico.
* Utility_Date: utilidad para trabajar con fechas.
* Utility_File: utilidad para trabajar con archivos.
* Utility_Image: utilidad para trabajar con imágenes.
* [Utility_Spreadsheet](https://github.com/SowerPHP/sowerphp/wiki/Extensi%C3%B3n-general:-Utility_Spreadsheet): provee métodos para leer y escribir tablas en diferentes formatos, por ejemplo CSV, ODS y XLS.