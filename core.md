# core

## ¿Qué hace core?
...
### Migraciones en core

1. Crear una base de dato y un usuario en Postgres

Archivo a ejecutar _init_database.sql_ en el se contienen los parametros de entrada de una nueva base de datos y el usuario a crear, asi como la asignación de ese usuario a esa base de datos creada:

* `--variable=BDNAME` : Nombre de la base de datos a crear.
* `--variable=PASSWORDDB` : Contraseña del usuario a crear.
* `--variable=PROJECTUSER` : Nombre del usuario a crear.

 `$ psql -h localhost -U postgres --file=init_database.sql --variable=BDNAME=<string> --variable=PASSWORDDB=<"'string'"> --variable=PROJECTUSER=<string>`


2. Implementar las migraciones a la base de datos con sequelize-cli.

* Ejecutar `$ node_modules/.bin/sequelize init`
 
    Crea las carpetas migrations, config, models y seeders

* Configurar _config/config.json_
 
    Este archivo contiene toda la configuración de conexión que usa sequelize-cli.

* Crear un nuevo modelo y crear su migración.

`$ node_modules/.bin/sequelize model:create --name NombreModelo --attributes "name_atributo:string, ..."`

* Realizar la migración de los modelos.

`$ node_modules/.bin/sequelize db:migrate`

3. Agregar un attributo, clave de indexación o modificación de algún atributo.

* Crearemos un nuevo archivo de migración.
 
`$ node_modules/.bin/sequelize migration:create --name <nombre_de_migracion>`

* Crea un archivo plantilla que editaremos, posteriormente podremos aplicar la migración.

`$ node_modules/.bin/sequelize db:migrate`

* Se podrán deshacer los cambios de la migración.

`$ node_modules/.bin/sequelize db:migrate:undo`

Notas importantes :100: 

** Eliminar sequelize.sync()
** Si se agrega un nuevo atributo a por medio de una migración es importante:
    
    1. Es imperativo que el atributo tenga un valor por default.
    2. Agregar el atributo o atributos al modelo.