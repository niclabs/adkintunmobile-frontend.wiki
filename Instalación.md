Instalación y configuración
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
$ virtualenv -p [python 3 interpreter] venv  
$ . venv/bin/activate
```

Instalar todos los requisitos en el ambiente virtual:

```
$ pip install -r requirements.txt
```

Para poder realizar muchas operaciones geocodificación inversa se necesita instalar nominatim (Con muchas antenas se gasta la cuota de googlemaps)

```
pip install -r requirements.txt
```

Database configuration
----------------------
In postgres:

```
$ sudo -u postgres psql
# CREATE ROLE <USER> WITH PASSWORD '<SECRET-KEY>';
# ALTER ROLE <USER> WITH LOGIN SUPERUSER;
# CREATE DATABASE adkintun WITH OWNER <USER>;
```

If you also wish to run the tests:

```
# CREATE ROLE user_test WITH PASSWORD 'password_test';
# ALTER ROLE user_test WITH LOGIN SUPERUSER;
# CREATE DATABASE adkintun_test WITH OWNER user_test;
```

Then initiate and migrate the database:

```
$ python manage.py db init
$ python manage.py db migrate
$ python manage.py db upgrade
```

At last, populate the database with Carrier Data, and an Admin User

```
$ python manage.py populate
```
