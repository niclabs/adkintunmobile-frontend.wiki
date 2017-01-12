Instalación de requisitos
-----------------------

Clonar proyecto:

```
$ git clone https://github.com/niclabs/adkintunmobile-frontend.git
```

Instalar pip, VirtualEnv, postgres y otros:

```
$ sudo apt-get install python3-dev
$ sudo apt-get install python-pip
$ sudo apt-get install virtualenv
$ sudo apt-get install postgresql
$ sudo apt-get install postgresql-server-dev-9.5
```

Crear y activar el ambiente virtual:

```
$ virtualenv -p python3.5 venv  
$ . venv/bin/activate
```

Instalar todos los requisitos en el ambiente virtual:

```
$ pip install -r requirements.txt
```

Recuerde que si usa Pycharm, en las configuraciones del proyecto, asigne el ambiente virtual creado para que no tenga problemas de dependencias.  

Configuración de la Base de Datos
----------------------
En postgres:

```
$ sudo -u postgres psql
# CREATE ROLE <USUARIO> WITH PASSWORD '<CONTRASEÑA>';
# ALTER ROLE <USUARIO> WITH LOGIN SUPERUSER;
# CREATE DATABASE visualization WITH OWNER <USUARIO>;
```

Archivo de configuración
-----------------------
Se debe modificar el archivo config.py con los datos recién creados y el token que pide el servidor, además se debe escribir las urls de cada consulta: 

<br>
_Ejemplo_ <br>
Si la url para conseguir antenas es www.server.cl/antenna/id entonces:
```
    "server_url": "www.server.cl",
    "antenna_url" : "antenna",
```
Las URLs son la siguientes:
```
    "server_url": "http://dev.niclabs.cl",
    "antenna_url" : "antenna",
    "report_url" : "reports",
    "ranking_url" : "reports",
    "network_url" : "reports",
    "signal_url" : "reports"
```

Inicialización del servidor
----------------------
Para inicializar el servidor, se debe usar el comando:
```
$ python manage.py runserver
```
Se recomienda que si utiliza Pycharm, cree una configuración personalizada para este comando que será bastante recurrente (edit configurations) con el ambiente virtual creado anteriormente. Así, cada vez que se use run, reiniciará el servidor.

Crear e inicializar la base de datos:
-----------------------

```
$ python manage.py db init
$ python manage.py db migrate
$ python manage.py db upgrade
```

El comando para poblar la base de datos con la lista de carriers, las regiones y las ciudades, es:
```
$ python manage.py populate
```

Se recomienda posteriormente aplicar el comando personalizado:
```
$ python manage.py generate_import_example
```

El cual le pedirá ingresar un año y un mes. Se recomienda ingresar el año 2016 y mes 12, así como año 2016 y mes 8, para poblar la base de datos con los reportes generados por adkintun mobile durante esas fechas.

Para otros comandos útiles en la carga de datos, ver la lista de [Comandos](https://github.com/niclabs/adkintunmobile-frontend/wiki/Comandos)