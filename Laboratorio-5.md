# Issue 28: Balanceo de carga

Fuente: http://nginx.org/en/docs/http/load_balancing.html

**Métodos de balanceo**

* Round-robin: Las solicitudes a los servidores de aplicación son distribuidas usando el algoritmo Round Robin, es decir hace rotaciones entre los host de manera equitativa.
* Least Connections: La siguiente solicitud es enviada al servidor con la menor cantidad de conexiones activas.
* Ip hash: Se usa un hash en función de la dirección IP del cliente para determinar qué servidor se debe seleccionar en la próxima solicitud.
* Hash: El servidor al cual se envía la solicitud está determinado no por la IP del cliente, si no que por otra llave definida por este.

