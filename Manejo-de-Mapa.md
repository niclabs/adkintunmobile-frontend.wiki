El mapa usado en el frontend migró desde google maps a Leaflet [<http://leafletjs.com/>] la cual es una librería open source escrita en JavaScript, que sirve para interactuar con mapas. Actualmente el mapa de las antenas se ve de las siguiente forma:

![Imgur](http://i.imgur.com/cz7TKzU.png)

Se puede visualizar que las antenas están agrupadas en forma de cluster. Cuando se le hace click al grupo ubicado en santiago, el mapa se acerca y muestra en el nuevo nivel de zoom, las nuevas clusterizaciones. Cuando se llega al nivel de zoom máximo, muestra las antenas directamente (Marcadores azules).

![Imgur](http://i.imgur.com/PPxYcqD.png)

Al pasar el mouse sobre un cluster, se visualiza un popup con la cantidad de antenas correspondientes a cada uno de los operadores, y a la derecha un gráfico que muestra el porcentaje del total que ocupa cada uno. Por ejemplo, al pasar el mouse por el cluster de santiago, notamos que entel tiene superioridad en cantidad de antenas con un 38%, seguido de movistar con un 35.4%.

![Imgur](http://i.imgur.com/klZkWK8.png)

Al pasar el mouse sobre una antena (Marcadores azules), se visualiza también un popup señalando el operador a la cual pertenece, así como la cantidad de eventos registrados. A la derecha se muestra su información corresponde a la cantidad de eventos registrados para dicha antena, en una determinada red (2G, 3G, 4G u otras), en caso de no existir información mostrará el mensaje correspondiente.

![Imgur](http://i.imgur.com/DsbAfKA.png)

_**Importante:**_ El mapa tiene un zoom mínimo (4) a partir del cual no puede seguir alejándose. Aparte, tiene un _bounding box_ centrado de acuerdo a los marcadores (antenas), por lo que si el usuario intenta desplazar el mapa hacia un lugar distinto, el mapa rebotará.  

 