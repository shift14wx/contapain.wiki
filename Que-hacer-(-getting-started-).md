# JetStream

Laravel con jetstream es una de las estrellas de esta nueva actualización o versión de laravel 8, es un getting started muy grande, pero lo que tienen que hacer después del clone es:

Como es habitual correr siempre primero:

`composer install`

para las depedencias de laravel en si.

Correr:

`npm install && npm run dev`

Ahora hay que actualizar el archivo .env para desarrollo local con sus configuraciones de desarrollo local:
_( si quieren, puedo hacer una wiki para que vean como instalar lando para este tipo de cosas )_

Una vez terminado el setup, ahora se pueden hacer las migraciones:

`php artisan migrate:fresh`

Ahora ya pueden servir la app si no estan ocupando vhost:

`php artisan serve`

Todo lo que miran ahí es funcional, esta es una de las ventajas de ocupar jetstream.