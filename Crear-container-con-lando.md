# Lando Desarrollo local con Docker

Primero debes de descargar la CLI de lando desde el siguiente enlace :

[https://github.com/lando/lando/releases](https://github.com/lando/lando/releases)

Ahora ya puedes crear un entorno de desarrollo local con lando, puedes ver las diferentes "recetas" que tienen en su pagina para poder empezar:

[https://docs.lando.dev/config/recipes.html](https://docs.lando.dev/config/recipes.html)

La mas optima para este proyecto es la siguiente receta:

**.lando.yml** :

  name: nombreDeLaApp

recipe: laravel  

config:  

  webroot: app/public  

  php: '7.4'  

  via: nginx  

  database: postgres  

  node: 10  

services:  

  node:  

    type: node  

    build:  

      - npm install  

tooling:  

  npm:  

    service: node  

  node:  

    service: node  


Una vez tengas editado el archivo .lando.yml con el contenido anterior, solo lanzas `lando start` y esperamos a que termine que tener todo listo