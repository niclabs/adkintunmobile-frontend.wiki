Los comandos se realizan con: `python manage.py <comando>`
Están definidos en **manage_commands.py** y los más utiles son los siguientes:
* **populate**: Carga al usuario administrador y a los operadores.
* **populate_antennas**: Importa ascendientemente todas las antenas hasta llegar a una URL no existente.
* **populate_regions**: Carga las regiones a la base de datos (Sin geoposición).
* **populate_cities**: Carga las comunas a la base de datos (Sin geoposición).
* **location_cities**: Carga la geoposición de las ciudades.
* **monthly_import**: Fuerza a realizar la importación del mes actual.
* **city_antennas**: Asocia la antena a una ciudad (Demora tiempo, requiere Nominatim).

También hay 3 comandos con ejemplos de Ranking, Report y GsmCount.
