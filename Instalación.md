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

Para poder realizar muchas operaciones geocodificación inversa se necesita instalar nominatim (Con muchas antenas se gasta la cuota de googlemaps).

Las instrucciones de instalación se encuentran en la [wiki]( http://wiki.openstreetmap.org/wiki/Nominatim/Installation) de Nominatim. <br>
Una vez instalado se debe descargar la [información geográfica de Chile](http://download.geofabrik.de/south-america/chile-latest.osm.pbf) y cargar con el comando:

```
$ ./utils/setup.php --osm-file chile-latest.osm.pbf --all [--osm2pgsql-cache 18000] 2>&1 | tee setup.log
```
 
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
Se debe modificar el archivo config.py con los datos recién creados y el token que pide el servidor, además se debe escribir las urls de cada consulta: <br>
_Ejemplo_ <br>
Si la url para conseguir antenas es www.server.cl/antenna/id entonces:
```
    "server_url": "www.server.cl",
    "antenna_url" : "antenna",
```
Las URLs son la siguientes:
```
    "server_url": "",
    "antenna_url" : "",
    "report_url" : "",
    "ranking_url" : "",
    "network_url" : "",
    "signal_url" : "",
```
-----------------------
Crear e inicializar la base de datos:

```
$ python manage.py db init
$ python manage.py db migrate
$ python manage.py db upgrade
```

Poblar los datos del administrador y de los operadores:
```
$ python manage.py populate
```

Para otros comandos útiles en la carga de datos, ver la lista de [Comandos](https://github.com/niclabs/adkintunmobile-frontend/wiki/Comandos)