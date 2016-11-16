# Authservice
## ¿Qué hace authservice?
    Es el encargado de crear nuevos usuarios y autorizar tokens de autentificación a los usuarios.

## ¿Como comenzar a usar authservice?

### 1. Crear una base de datos y un usuario en Postgres

Archivo a ejecutar `init_database.sql` en el se contienen los parametros de entrada de nueva base de datos y del usuario a crear, así como asignación de ese usuario a esa base de datos creada:

* `--variable=BDNAME` : Nombre de la base de datos a crear
* `--variable=PASSWORDDB` : Contraseña del usuario a crear
* `--variable=PROJECTUSER` : Nombre del usuario a crear


`psql -h localhost -U postgres --file=init_database.sql --variable=BDNAME=<string> --variable=PASSWORDDB=<"'string'"> --variable=PROJECTUSER=<string>`

### 2. Realizar la migración de la base de datos a Postgres

Archivo a ejecutar `migrate.py` este archivo nos permite las siguientes acciones:


* Crear la estructura de las carpetas y archivos necesarios para la migración.
- _`python migrate.py db init`_   

* Crea los archivos de los modelos y crea dentro de la base de datos una tabla de versionado.
- _`python migrate.py db migrate`_

> En caso de ocupar un tipo de dato ARRAY de SQLAlchemy o un tipo de dato con anidación en los modelos agregar directamente en el archivo de la carpeta **migrations**.

- _`SQLAlchemy as sa`_

> Tendríamos algo  como esto:

- _`name_attribute = sa.Column(sa.ARRAY(String))`_

> Agregar `sa` al `String` o al tipo de dato correspondiente.

- _`name_attribute = sa.Column(sa.ARRAY(sa.String))`_

* Crea las tablas correspondientes dentro de la base de datos.
- _`python migrate.py db upgrade`_

### 3. Crear un Superuser en la base de datos

Archivo a ejecutar `create_superuser.py`

- _`python create_superuser.py`_  


### 4. ¿Como crear nuevas tablas o nuevas columnas y realizar su migración? :+1: 

Archivo a ejecutar `migrate.py` : 

* Crea los archivos de los modelos agregando y/o elimando campos y/o tablas también actualiza la tabla del versionado en la base de datos.
 
* Es imperativo que si la base de datos ya contiene registros y se desea agregar un nuevo campo a una tabla este campo contenga `server_default` con un valor referente a la información de dicho campo.

- _`python migrate.py db migrate`_

* El siguiente comando crea y/o elimina tablas y/o campos dentro de nuestra base de datos, si ya existen datos estos no se perderan.
- _`python migrate.py db upgrade`_

