# Issue 7: Seguridad 

Fuente: Documento del curso sobre firewall

Fuente: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-7

Se solicita usar dos zonas (publica y privada) para las distintas interfaces.
Tenemos que para la interfaz `eth1` se utilizara la zona `public`, mientras que para la interfaz `eth0` se usara la zona `work`. 

Tenemos que por defecto ambas interfaces se encuentran en la zona `public`, por lo que hay que mover la interfaz `eth0` a la zona `work`, para esto editaremos directamente el archivo de la interfaz->`nano /etc/sysconfig/network-scripts/ifcfg-eth0-1` y al final del archivo colocaremos la linea `ZONE=work`. El archivo se vera asi:

     TYPE=Ethernet
     BOOTPROTO=none
     IPADDR=10.10.15.248
     PREFIX=24
     DEFROUTE=yes
     IPV4_FAILURE_FATAL=no
     IPV6INIT=yes
     IPV6_AUTOCONF=yes
     IPV6_DEFROUTE=yes
     IPV6_PEERDNS=yes
     IPV6_PEERROUTES=yes
     IPV6_FAILURE_FATAL=no
     NAME=eth0
     UUID=3ec50503-e726-4653-9837-e236a1df65ef
     DEVICE=eth0
     ONBOOT=yes
     ZONE=work

luego se reinicia el firewall y network

     systemctl restart network
     systemctl restart firewalld

El motivo por el que se usa este método es por que al usar `firewall-cmd` por algún extraño motivo que desconocemos los cambios no se guardan de forma permanente incluso usando `--permanent`.

También se agregan a la zona publica los servicio `http` y `https`

     firewall-cmd --permanent --zone=work --add-service=http 
     firewall-cmd --permanent --zone=work --add-service=https
     firewall-cmd --reload

# Issue 10: Instalación de PHP-FPM

Se solicita instalar PHP desde el repositorio **ius**, para esto agregamos el repositorio

     wget https://centos7.iuscommunity.org/ius-release.rpm
     rpm -Uvh ius-release*.rpm

Luego instalamos PHP 5.6 y PHP-FPM desde ius usando:
    
    yum install php56u php56u-fpm php56u-mysql

A continuación se explicaran algunos conceptos:

### Unix socket y tcp socket

Un UNIX socket es un mecanismo de comunicación que permite el intercambio de datos entre procesos que se están ejecutando dentro de la misma maquina. Estos sockets saben que se estan ejecutando dentro de la misma maquina, por lo que se omiten algunas comprobaciones y operaciones que se hacen en un socket de Internet (ej routing), haciéndolos mas rápidos para la comunicación entre procesos en el mismo host.

Un TCP/IP socket es un mecanismo que permite la comunicación entre procesos a través de la red. En ocasiones estos sockes son usados para comunicar procesos presentes en el mismo host.

### Usuarios y grupos

Usuarios: Los usuarios pueden ser personas, es decir cuentas pertenecientes a estas, o bien cuentas pertenecientes a aplicaciones especificas. Dependiendo del usuario, estos pueden tener distintos permisos, lo que limita las cosas que puede realizar dentro del sistema.

Grupos: Los grupos son expresiones lógicas que permiten organizar usuarios, para un propósito común. Los usuarios del mismo grupo pueden leer, escribir o ejecutar archivos pertenecientes al grupo.

### PHP-fpm

Según la documentación oficial de php-fpm, las siguientes directivas tienen relación directa con el número de hilos de proceso cuando es usado dinámicamente. A continuación se presenta la definición de cada una de ellas:

pm.max_children: El número de hilos de procesos a ser creados cuando pm es puesto a static y el máximo número de hilos de proceso a ser creados cuando pm es puesto a dynamic.

pm.start_servers: Número de hilos de procesos creados al inicio. Usado solamente cuando pm es puesto a dynamic. Valor por defecto: min_spare_servers + (max_spare_servers - min_spare_servers) / 2.

pm.min_spare_servers: El número mínimo deseado de procesos libres en el servidor. Usado sólo cuando pm es puesto a dynamic.

pm.max_spare_servers: El número máximo deseado de procesos libres en el servidor. usado sólo cuando pm es puesto a dynamic.

pm.max_requests: El número de pedidos que cada hilo de proceso debe ejecutar antes de reaparecer. Esto puede ser útil para evitar las fugas de memoria en librerías de terceros. para el procesamiento de solicitudes sin límites especifique '0'.

Para poder definir valores para estas directivas es necesario tener en la memoria ram del servidor y cuanta usa cada proceso.

slowlog: El fichero de registro para peticiones lentas. Valor por defecto: #INSTALL_PREFIX#/log/php-fpm.log.slow.

# Issue 11: Configuración de server block de nginx

Fuente: https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-centos-7

* Como primer paso abrimos el archivo de configuración de php-fpm  con `nano /etc/php.ini`. Luego descomentamos la linea `cgi.fix_pathinfo=1` y cambiamos su valor a '0', quedando `cgi.fix_pathinfo=0`.
* Ahora necesitamos editar la configuración del archivo www.conf. ejecutamos `nano /etc/php-fpm.d/www.conf` y buscamos la linea que especifica el parametro `listen`,una vez encontrada la cambiamos por o siguiente `listen = /var/run/php-fpm/php-fpm.sock`. Luego buscamos las lineas `listen.owner` y `listen.group` las descomentamos y cambiamos sus valores:

      listen.owner = nginx
      listen.group = nginx

a continuación buscamos `user` y `group` y seteamos sus valores con `nginx`:

    user = nginx
    group = nginx

* Finalmente le damos start y enable al servicio php-fpm

      systemctl start php-fpm
      systemctl enable php-fpm

Ahora creamos nuestro server block para opencart. 
* Primero creamos la carpeta que sera el document root `mkdir /srv/www/opencart`.
* luego copiamos el `default.conf` en la carpeta `sites-available` como opencart.conf `cp /etc/nginx/conf.d/default.conf /etc/nginx/sites-available/opencart.conf`.
* Modificamos el archivo opencart.conf quedando similar a esto:

      server {
        listen       80;
        server_name  grupo07.mosorio.me;
        root   /srv/www/opencart;
        index index.php  index.html index.htm;
        location / {
         try_files $uri $uri/ =404;
        }
        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
         root /usr/share/nginx/html;
       }

       # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        location ~ \.php$ {
          try_files $uri =404;
          fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
          fastcgi_index index.php;
          fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
          include fastcgi_params;
        }
      }

* Se crea un link simbólico para dejar nuestro server block en la carpeta sites-enable 

      ln -s /etc/nginx/sites-available/opencart.conf /etc/nginx/sites-enable/opencart.conf.

* Finalmente reiniciamos el nginx `systemctl restart nginx`

# Issue 12: Instalación de Percona Server

* Se instala el repositorio de percona
`yum install http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm`
* Se instala percona server
`yum install Percona-Server-server-57`
* Se inicia mysql `systemctl start mysqld`
* Habilitamos mysql `systemctl enable mysqld`
* Se crea una nueva base de datos y usuario para que pueda ser usada por opencart:

      #mysql
      mysql> CREATE DATABASE opencart;
      Query OK, 1 row affected (0.00 sec)
      mysql> CREATE USER 'admin'@'localhost' IDENTIFIED BY 'mi_password';
      Query OK, 0 rows affected (0.00 sec)
      mysql> GRANT ALL PRIVILEGES ON opencart.* TO 'admin'@'localhost';
      Query OK, 0 rows affected (0.00 sec)
      mysql> exit
      Bye

# Issue 13: Instalación de opencart

Para obtener opencart clonaremos el repositorio oficial, para lo que debemos:
* instalar git: `yum install git` 
* Crear una carpeta donde se clonara el repositorio de opencart y hacer git clone
      
      mkdir repo
      cd repo
      git init 
      git clone https://github.com/opencart/opencart.git

A continuación se siguen los siguientes pasos:
 
* se copia la carpeta "upload" en `/srv/www/` -> `cp /opencart/upload /srv/www/`
* se renombra la carpeta copiada -> `cd /srv/www/upload`  luego `mv upload opencart`
* Se cambian los permisos `chmod 750 -R /srv/www/opencart`.
* Se continua con el proceso de instalación en el navegador.
* Falta instalar el complemento para php-gd -> `yum install php56u-gd`
* Se cambia los contextos con `/sbin/restorecon -R -v /srv/www/opencart`
* Se cambia contexto de SElinux para las carpetas `/srv/www/opencart/system/storage/logs/`, 
 `/srv/www/opencart/image/` y `/srv/www/opencart/system/storage/cache/` con:

      chcon -t  httpd_sys_rw_content_t <carpeta> -R 

# Issue 14: Automatización

Fuente: https://www.ansible.com/quick-start-video
Fuente: https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-centos-7
Fuente: https://www.digitalocean.com/community/tutorials/configuration-management-101-writing-ansible-playbooks

Para realizar las tareas de automatización usaremos Ansible.

* Como primer paso debemos instalar ansible -> `yum install ansible`
* Editamos el archivo hosts -> `nano /etc/ansible/hosts` y agregamos la siguiente linea

      [test]
      grupo07-m2 ansible_host=10.10.15.201 server_id=1 ansible_ssh_private_key_file=/root/.ssh/id_rsa

* luego creamos nuestro archivo `playbook.yml`, donde daremos las instrucciones para que se realicen de manera automática en la maquina 2 las siguientes instrucciones:

 * Instalación de nginx: incluye la instalación del repositorio.
 * Instalación de PHP-FPM: incluye la instalación del repositorio.
 * Configuración de serverblock
 * TLS: incluye subir los certificados a la máquina.

Nuestro playbook se ve de la siguiente forma:

      - hosts: test
        user: root
        vars: 
           packages: ['nginx', 'php56u' ,'php56u-fpm' ,'php56u-mysql' ]
      
        tasks:
          - copy:
             src: /etc/yum.repos.d/nginx.repo 
             dest: /etc/yum.repos.d
             owner: root
             group: root
             mode: 0644
      
          - name: Install ius repo
            yum: name=https://centos7.iuscommunity.org/ius-release.rpm state=installed

          - name: Install php php-fpm php-mysql
            yum: name={{ packages }} state=installed
            with_items: packages
            notify:
              - start-enable nginx
              - start-enable php-fpm

          - name: php-fpm configuration 1/3
            lineinfile: dest=/etc/php-fpm.d/www.conf regexp="^;listen =" line="listen = /var/run/php-fpm/php-fpm.sock" state=present
            notify:
              - restart php-fpm

          - name: php-fpm configuration 2/3
            lineinfile: dest=/etc/php-fpm.d/www.conf regexp="^;listen.group" line="listen.group = nginx" state=present
            notify:
              - restart php-fpm

          - name: php-fpm configuration 3/3
            lineinfile: dest=/etc/php-fpm.d/www.conf regexp="^;listen.owner" line="listen.owner = nginx" state=present
            notify:
              - restart php-fpm
          - copy:
             src: /etc/nginx/sites-available/opencart.conf
             dest: /etc/nginx/conf.d/
             owner: root
             group: root
             mode: 0644

          - copy:
             src: /etc/pki/tls/certs/grupo07.mosorio.me.crt
             dest: /etc/pki/tls/certs
             owner: root
             group: root
             mode: 0644

          - copy:
             src: /etc/pki/tls/private/private.key
             dest: /etc/pki/tls/private
             owner: root
             group: root
             mode: 0644

        handlers:
          - name: start-enable nginx
            service: name=nginx state=started enabled=yes
      
          - name: start-enable php-fpm
            service: name=php-fpm state=started enabled=yes
      
          - name: restart php-fpm
            service: name=php-fpm state=restarted

          - name: restart nginx
            service: name=nginx state=restarted    
      ...

* para ejecutar el playbook se ejecuta el siguiente comando

      ansible-playbook playbook.yml
  

# Issue 15: Nueva máquina

Para esta nueva maquina se realizan las tareas de configuración de manera manual para los siguientes issues:
* Hora y ntp
* Configuración de repositorios
* Configuración de OpenSSH server
* Seguridad Mandatory Access Control
* Instalación de Percona Server

Todos estos procedimientos se encuentran documentados en la wiki del [Laboratorio 1](https://github.com/franzwr/inf323-utfsm-grupo07/wiki/Laboratorio-1), y la instalación y configuración de percona se encuentra en esta wiki.

Por las siguientes issues se realizan de manera automatizada usando Ansible:
* Instalación de nginx: incluye la instalación del repositorio.
* Instalación de PHP-FPM: incluye la instalación del repositorio.
* Configuración de serverblock
* TLS: incluye subir los certificados a la máquina.

Permitimos la comunicación por el puerto solicitado:

    firewall-cmd --permanent --zone=work --add-port=3306/tcp
    firewall-cmd --reload

# Issue 16: Reparando la configuración anterior

Fuente: https://www.digitalocean.com/community/tutorials/how-to-optimize-nginx-configuration
Fuente: http://nginx.org/en/docs/ngx_core_module.html

Fuente: https://www.nginx.com/blog/tuning-nginx/

Debemos setear los valores correctos para:

* worker_processes ;
* worker_connections;
* server_tokens;
* listen;
* Crear error y access log por separado

**worker_processes:** Nginx recomienda en su documentación oficial que se tenga 1 worker_processes por CPU. Para lograr esto dejaremos el valor de la directiva en automático. Para esto abrimos el archivo de configuración de nginx -> `nano /etc/nginx/nginx.conf` y cambiamos el valor de la directiva a automatico -> `worker_processes  auto;`.

**worker_connections:** La cantidad máxima de conexiones que cada worker_processes puede manejar simultáneamente depende del tamaño del servidor y de la naturaleza del tráfico. Para nuestro caso el valor por defecto es de 1024. Para verificar si este valor es correcto ejecutamos el siguiente comando:

    [root@grupo07-m1 nginx]# ulimit -n
    1024

Como podemos ver el valor que trae por defecto es el correcto.

**server_tokens:** Lo que hace esta directiva es mostrar la versión de nginx que nuestra maquina. Por motivos de seguridad es preferible ocultar esta información ya que se puede estar usando una versión antigua que contenga vulnerabilidades. Para solucionar el problema abrimos el archivo de configuración de nginx -> `nano /etc/nginx/nginx.conf` y al final del bloque `http{}` agregamos la linea `server_tokens off;`

**listen:** Establece la dirección y el puerto para IP, o la ruta para un socket de dominio UNIX en el que el servidor aceptará solicitudes. Se pueden especificar tanto la dirección como el puerto, o solo la dirección o solo el puerto. Para nuestro caso el listen de nuestro server block se vera de la siguiente forma:

`listen 443 ssl http2;`

**error.log y access.log:** Para incluir las rutas indicadas en nuestro server block añadimos las siguientes lineas dentro del bloque `server{}`

    access_log /var/log/nginx/grupo07.mosorio.me.access.log;
    error_log /var/log/nginx/grupo07.mosorio.me.error.log;

# Issue 17: TLS

Fuente: https://www.nginx.com/blog/http2-module-nginx/
Fuente: https://wiki.mozilla.org/Security/Server_Side_TLS
Fuente: https://mozilla.github.io/server-side-tls/ssl-config-generator/
Fuente: https://www.nginx.com/blog/creating-nginx-rewrite-rules/

* Como primer paso creamos los certificados `grupo07.mosorio.me.crt` y `private.key` mediante:

    touch /etc/pki/tls/certs/grupo07.mosorio.me.crt
    touch /etc/pki/tls/private/private.key

* Editamos `grupo07.mosorio.me.crt` colocando el contenido de `fullchain.pem`
* Editamos  `private.key` colocando el contenido de `privkey.pem`  

* A continuación se configurara nuestro server block. Como primer paso usaremos Mozilla SSL Configuration  Generator y copiaremos parte de la configuración en nuestro server block. Nuestro server block se vera similar a esto:

      server {
        listen	 80;
        server_name  grupo07.mosorio.me;
        #Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
        return 301 https://$host$request_uri;
      }
    
      server {
        
        listen 443 ssl http2;
        root   /srv/www/opencart;
        index index.php index.html index.htm;
    
        access_log /var/log/nginx/grupo07.mosorio.me.access.log;
        error_log /var/log/nginx/grupo07.mosorio.me.error.log;	
    
        #certs sent to the client in SERVER HELLO are concatenated in ssl_certificate
        ssl_certificate /etc/pki/tls/certs/grupo07.mosorio.me.crt;
        ssl_certificate_key /etc/pki/tls/private/private.key;
        ssl_session_timeout 1d;
        ssl_session_cache shared:SSL:50m;
        ssl_session_tickets off;

        # modern configuration. tweak to your needs.
        ssl_protocols TLSv1.2;
        ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256';
        ssl_prefer_server_ciphers on;

        # HSTS (ngx_http_headers_module is required) (15768000 seconds = 6 months)
        add_header Strict-Transport-Security max-age=15768000;

        # OCSP Stapling ---
        # fetch OCSP records from URL in ssl_certificate and cache them
        ssl_stapling on;
        ssl_stapling_verify on;
    
        ## verify chain of trust of OCSP response using Root CA and Intermediate certs
        #ssl_trusted_certificate /etc/pki/tls/certs/chain.crt;

        resolver 8.8.8.8 8.8.4.4;

        location / {
            try_files $uri $uri/ =404;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root /usr/share/nginx/html;
        }

        location ~ \.php$ {
            try_files $uri =404;
            fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;
       }
      }

 

## Conceptos

### Uso de Diffie-Hellman

Diffie-Hellman es un algoritmo criptográfico ampliamente usado para el intercambio de información encriptada.

El algoritmo se basa en la siguiente idea: 

Alicia y Bernardo desean crear una clave secreta en común y, para ello, acuerdan usar un numero primo p y una de sus raíces primitivas g; cada uno elige de manera privada y al azar un entero, digamos que Alicia elige "a" y Bernardo "b". Alicia calcula g^a y le envía a Bernardo de manera pública el residuo a′(módulo p). Bernardo hace lo mismo con su entero "b", es decir, calcula g^b y le envía a Alicia de manera pública el residuo b′ (módulo p). Ahora ambos tienen el código secreto ab y pueden calcular g^{ab}.


### ssl_stapling
Activa o desactiva el engrapado de respuestas OCSP por parte del servidor.
### ssl_protocols
Activa protocolos específicos. En nuestro caso esta directiva se usa para activar el uso de TLS 1.2.  

### Beneficios de HTTP 2

La versión 2 de HTTP, es compatible con el funcionamiento de las versiones 1.1 y 1.0, manteniendo los mismos códigos de estado (1XX, 2XX, 3XX, 4XX, 5XX), métodos (GET, POST, PUT, HEAD, etc) y la estructura de la cadena de llamada. 

Las principales diferencias son las siguientes:

* Cabeceras en formato binario en lugar de formato texto.
* Cabeceras comprimidas, por lo que junto al comprimir el formato binario se reduce la cantidad de información que se transmite en cada petición.
* Tecnología server push: Permite cargar los archivos (CSS, JS, imágenes, etc) desde el servidor al cliente sin que éste lo pida. Con HTTP 1.X cuando se solicitaba una página,los archivos se iban descargndo en orden, es decir primero se descargaba el HTML, después todos los archivos CSS, JS e imágenes enlazados por éste. Estos archivos a su vez podían hacer referencia a otros y como consecuencia se descargaban en último lugar. Con la tecnología server push de HTTP 2, es posible enviar todos los archivos necesarios para que se cargue la página desde el principio, sin tener que esperar a que el navegador interprete el HTML.
* Multiplexación: HTTP 1.x tiene un problema llamado "Head-of-line blocking", donde sólo una solicitud es usada por una conexión, llevando esto a cuellos de botella. La Multiplexación soluciona este problema al permitir que varias peticiones puedan resolverse a la vez. Esto permite que el cliente solamente necesite utilizar una conexión para cargar una página.

Por todo lo anterior HTTP 2 permite la carga más rápida para todos los recursos de la página.