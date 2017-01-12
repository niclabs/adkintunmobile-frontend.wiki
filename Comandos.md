Los comandos se realizan con: `python manage.py <comando>`
Están definidos en **manage_commands.py** y los más útiles son los siguientes:
* **populate**: Carga al usuario administrador y a los operadores.
* **example_antennas**: Carga antenas aleatoriamente, sólo con fines de testing.
* **monthly_import**: Realiza un importe mensual de acuerdo a la fecha en la que se ejecute el comando. (Realiza lo mismo que el scheduler)
* **general_import_example**: Pide al usuario un año y un mes, y importa todos los reportes de dicha fecha.
