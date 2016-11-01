# Authservice
## ¿Qué hace authservice?
> Es el encargado de crear nuevos usuarios y autorizar tokens de autentificación a los usuarios.

## ¿Como comenzar a usar authservice?

1. Crear una base de datos y un usuario en Postgres

> Archivo a ejecutar `init_database.sql` en el se contienen los parametros de entrada de nueva base de datos y del usuario a crear:

* `--variable=DBNAME` : Nombre de la base de datos a crear
* `--variable=PASSWORDDB` : Contraseña del usuario a crear
* `--variable=PROJECTUSER` : Nombre del usuario a crear


`psql -h localhost -U postgres --file=init_database.sql --variable=BDNAME=<string> --variable=PASSWORDDB=<"'string'"> --variable=PROJECTUSER=<string>`
