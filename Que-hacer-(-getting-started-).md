# JetStream

Laravel con jetstream es una de las estrellas de esta nueva actualización o versión de laravel 8, es un getting started muy grande, pero lo que tienen que hacer después del clone es:

Como es habitual correr siempre primero:

`composer install`

para las depedencias de laravel en si.

Correr:

`npm install && npm run dev`

Ahora hay que actualizar el archivo .env para desarrollo local con sus configuraciones de desarrollo local:
_( si quieren, puedo hacer una wiki para que vean como instalar lando para este tipo de cosas )_

Ahora deben de copiar el archivo .env.example y darle el nombre de .env

Estamos trabajando con postgres asi que tienen que editar las variables segun tengan su entorno de desarrollo local por ejemplo el mio luce algo asi:

`DB_CONNECTION=pgsql`  

`DB_HOST=database`  

`DB_PORT=5432`  

`DB_DATABASE=contapain`  

`DB_USERNAME=postgres`  

`DB_PASSWORD=null`  


Ahora deben de crear la base de datos con el nombre de `contapain` o el nombre que le dieron en la variable local `DB_DATABASE`

Una vez terminado el setup, ahora se pueden hacer las migraciones:

`php artisan migrate:fresh`

Ahora ya pueden servir la app si no estan ocupando vhost:

`php artisan serve`

Todo lo que miran ahí es funcional, esta es una de las ventajas de ocupar jetstream.