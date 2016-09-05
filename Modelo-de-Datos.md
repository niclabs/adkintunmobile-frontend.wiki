El diagrama entidad-relación es el siguiente:

![Modelo de Datos](https://github.com/niclabs/adkintunmobile-frontend/blob/dev/ERDiagram1.png)

* **Region**: Corresponde a una de las 15 regiones de Chile (Para sacar visualizaciones y datos por región).
* **City**: Representa una comuna (Para sacar visualizaciones y datos por comuna).
* **Antenna**: Antena lógica de una compañía operadora.
* **Carrier**: Compañía operadora (Entel, Movistar, etc)  //Se agregó una compañía con id 0 para representar a todos los operadores.
* **GsmCount**: Es un conteo de eventos GSM en un mes y operador específico (Contiene categorías de tipo de red).
* **GsmSignal**: Representa mediciones de señal agrupadas de eventos GSM en un mes y operador específico.
* **Ranking**: Ranking mensual de aplicaciones que descargan y suben más bytes por operador.
* **Report**: Conteo de sims, dispositivos y eventos GSM por mes.

