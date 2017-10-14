# Issue 10: Instalación de PHP-FPM

Se solicita instalar PHP desde el repositorio **ius**, para esto agregamos el repositorio

     wget https://centos7.iuscommunity.org/ius-release.rpm
     rpm -Uvh ius-release*.rpm

Luego instalamos PHP 5.6 y PHP-FPM desde ius usando:
    
    yum install php56u php56u-fpm 

A continuación se explicaran algunos conceptos:

### Unix socket y tcp socket

Un UNIX socket es un mecanismo de comunicación que permite el intercambio de datos entre procesos que se están ejecutando dentro de la misma maquina. Estos sockets saben que se estan ejecutando dentro de la misma maquina, por lo que se omiten algunas comprobaciones y operaciones que se hacen en un socket de Internet (ej routing), haciéndolos mas rápidos para la comunicación entre procesos en el mismo host.

Un TCP/IP socket es un mecanismo que permite la comunicación entre procesos a través de la red. En ocasiones estos sockes son usados para comunicar procesos presentes en el mismo host.

### Usuarios y grupos

Usuarios: Los usuarios pueden ser personas, es decir cuentas pertenecientes a estas, o bien cuentas pertenecientes a aplicaciones especificas. Dependiendo del usuario, estos pueden tener distintos permisos, lo que limita las cosas que puede realizar dentro del sistema.

Grupos: Los grupos son expresiones lógicas que permiten organizar usuarios, para un propósito común. Los usuarios del mismo grupo pueden leer, escribir o ejecutar archivos pertenecientes al grupo.

### PHP-fpm

el número de hilos de proceso será usado dinámicamente basado en las siguientes directivas: pm.max_children, pm.start_servers, pm.min_spare_servers, pm.max_spare_servers.

pm.max_children: El número de hilos de procesos a ser creados cuando pm es puesto a static y el máximo número de hilos de proceso a ser creados cuando pm es puesto a dynamic.

pm.start_servers: Número de hilos de procesos creados al inicio. Usado solamente cuando pm es puesto a dynamic. Valor por defecto: min_spare_servers + (max_spare_servers - min_spare_servers) / 2.

pm.min_spare_servers: El número mínimo deseado de procesos libres en el servidor. Usado sólo cuando pm es puesto a dynamic.

pm.max_spare_servers: El número máximo deseado de procesos libres en el servidor. usado sólo cuando pm es puesto a dynamic.

pm.max_requests: El número de pedidos que cada hilo de proceso debe ejecutar antes de reaparecer. Esto puede ser útil para evitar las fugas de memoria en librerías de terceros. para el procesamiento de solicitudes sin límites especifique '0'.

slowlog: El fichero de registro para peticiones lentas. Valor por defecto: #INSTALL_PREFIX#/log/php-fpm.log.slow.

# Issue 11: Configuración de server block de nginx
Fuente: https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-7

* Como primer paso abrimos el archivo de configuración de php-fpm  con `nano /etc/php.ini`. Luego descomentamos la linea `cgi.fix_pathinfo=1` y cambiamos su valor a '0', quedando `cgi.fix_pathinfo=0`.
* Ahora necesitamos editar la configuración del archivo www.conf. ejecutamos `nano /etc/php-fpm.d/www.conf` y buscamos la linea que especifica el parametro `listen`,una vez encontrada la cambiamos por o siguiente `listen = /var/run/php-fpm/php-fpm.sock`. Luego buscamos las lineas `listen.owner` y `listen.group` las descomentamos y cambiamos sus valores:

    listen.owner = nobody
    listen.group = nobody

a continuación buscamos `user` y `group` y seteamos sus valores con `nginx`:

    user = nginx
    group = nginx

* Finalmente le damos start y enable al servicio php-fpm

    systemctl start php-fpm
    systemctl enable php-fpm


