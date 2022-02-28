# Bienvenidos al wiki de SowerPHP

SowerPHP es un framework, o ambiente de desarrollo, para PHP desarrollado en Chile. Este es el resultado de la evolución de diversos proyectos que dieron finalmente forma a este software.

El framework entrega las herramientas básicas para el desarrollo. Además existen extensiones oficiales que entregan nuevas funcionalidades y cualquier usuario puede desarrollar sus propias extensiones.

El objetivo principal del framework es entregar una estructura estándar y mínima que cualquier aplicación en PHP debería considerar utilizando los patrones y buenas prácticas que el equipo de SowerPHP considera.

- [Núcleo Framework](https://github.com/SowerPHP/sowerphp/wiki/N%C3%BAcleo-del-framework)
- [Extensiones](https://github.com/SowerPHP/sowerphp/wiki/Extensiones-de-SowerPHP)
- [Tutoriales](https://github.com/SowerPHP/sowerphp/wiki/Tutotiales)
- [Preguntas y respuestas frecuentes](https://github.com/SowerPHP/sowerphp/wiki/Preguntas-y-respuestas-frecuentes)

Recursos descargables:

- [Charla Flisol 2014](https://sowerphp.org/files/slides/SowerPHP_Flisol_2014.pdf)
- [Demo de aplicación con SowerPHP](https://sowerphp.org/files/demo.tar.gz)

# Instalación

Primero revisa que tu servidor cumpla con los requerimientos y configuración necesaria, encuentras esta información en la [documentación completa de instalación del framework](https://github.com/SowerPHP/sowerphp/#instalaci%C3%B3n).

```shell
$ sudo mkdir /usr/share/sowerphp
$ sudo chown $(whoami): /usr/share/sowerphp
$ git clone -b 21.10.0 https://github.com/SowerPHP/sowerphp.git /usr/share/sowerphp
$ cd /usr/share/sowerphp
$ composer install
```

Donde `21.10.0` es la última versión disponible o bien la que se desea instalar.