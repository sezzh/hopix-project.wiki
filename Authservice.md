# Authservice
## ¿Qué hace authservice?
    Es el encargado de crear nuevos usuarios y autorizar tokens de autentificación a los usuarios.

## ¿Como comenzar a usar authservice?

### 1. Crear una base de datos y un usuario en Postgres

Archivo a ejecutar `init_database.sql` en el se contienen los parametros de entrada de nueva base de datos y del usuario a crear, así como asignación de ese usuario a esa base de datos creada:

* `--variable=DBNAME` : Nombre de la base de datos a crear
* `--variable=PASSWORDDB` : Contraseña del usuario a crear
* `--variable=PROJECTUSER` : Nombre del usuario a crear


`psql -h localhost -U postgres --file=init_database.sql --variable=BDNAME=<string> --variable=PASSWORDDB=<"'string'"> --variable=PROJECTUSER=<string>`

### 2. Realizar la migración de la base de datos a Postgres

Archivo a ejecutar `migrate.py` este archivo nos permite las siguientes acciones:


* Crear la estructura de las carpetas y archivos necesarios para la migración.
- _`python migrate.py db init`_   

* Crea los archivos de los modelos y crea dentro de la base de datos una tabla de versionado.
- _`python migrate.py db migrate`_

* Crea las tablas correspondientes dentro de la base de datos.
- _`python migrate.py db upgrade`_

### 3. Crear un Superuser en la base de datos

Archivo a ejecutar `create_superuser.py`

- _`python create_superuser.py`_  





