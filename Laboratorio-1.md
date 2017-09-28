# Issue 1: Hora y ntp

Fuente: https://www.server-world.info/en/note?os=CentOS_7&p=ntp

* Se instala el paquete `ntp`: `yum install ntp`
* Se edita la configuración de ntp: `vim /etc/ntp.conf`, y se agregan los servidores NTP indicados en http://www.pool.ntp.org/zone/cl

  Los servidores incluidos por defecto eran:

      server 0.ntp.inf.utfsm.cl iburst
      server 1.ntp.inf.utfsm.cl iburst
      server 2.ntp.inf.utfsm.cl iburst
      server 3.ntp.inf.utfsm.cl iburst

* Se reinicia el servicio ntpd `systemctl enable ntpd`, `systemctl start ntpd`
* Se autoriza el servicio en el firewall mediante: `firewall-cmd --add-service=ntp --permanent`, `firewall-cmd --reload`
* Se verifica el resultado con el comando `ntpq -p`.

# Issue 2: Configuración de direcciones IP

Fuente: Diapositiva "Red" y documento "ippublica" del ramo

Fuente: http://www.itzgeek.com/how-tos/linux/centos-how-tos/change-hostname-in-centos-7-rhel-7.html

* Se editan los archivos de configuración para las interfaces
  * `eth0` (privada) en `/etc/sysconfig/network-scripts/ifcfg-eth0`, y
  * `eth1` (pública) en `/etc/sysconfig/network-scripts/ifcfg-eth1`

  según las instrucciones en el documento de IPs entregado.

* Se desactiva el servicio `NetworkManager`:

      systemctl stop NetworkManager
      systemctl disable NetworkManage

* Se usa `hostnamectl` para cambiar el hostname de la máquina: `hostnamectl set-hostname grupo07-m1`

# Issue 3: Configuración de repositorios

Fuente: https://www.digitalocean.com/community/tutorials/how-to-set-up-and-use-yum-repositories-on-a-centos-6-vps

* Los repositorios ya se encontraban configurados para usar los mirrors de la UTFSM. Se verifica: `vim /etc/yum.repos.d/CentOS-Base.repo`

      #
      # The mirror system uses the connecting IP address of the client and the
      # update status of each mirror to pick mirrors that are updated to and
      # geographically close to the client.  You should use this for CentOS updates
      # unless you are manually picking other mirrors.
      #
      # If the mirrorlist= does not work for you, as a fall back you can try the 
      # remarked out baseurl= line instead.
      #
      #
      
      [base]
      name=CentOS-$releasever - Base
      #mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=os&infra=$infra
      baseurl=http://ftp.inf.utfsm.cl/centos/$releasever/os/$basearch/
      gpgcheck=1
      gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
      
      #released updates 
      [updates]
      name=CentOS-$releasever - Updates
      #mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=updates&infra=$infra
      baseurl=http://ftp.inf.utfsm.cl/centos/$releasever/updates/$basearch/
      gpgcheck=1
      gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
      
      #additional packages that may be useful
      [extras]
      name=CentOS-$releasever - Extras
      #mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=extras&infra=$infra
      baseurl=http://ftp.inf.utfsm.cl/centos/$releasever/extras/$basearch/
      gpgcheck=1
      gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

* Se ejecuta `yum clean all` para eliminar errores al momento de actualizar.
      
# Issue 4: Configuración de OpenSSH server

Fuente: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/s1-ssh-configuration.html

* El servidor OpenSSH ya se encuentra activado.
* Se agregan las llaves públicas usando `vim ~/.ssh/authorized_keys` (el archivo ya existe y los permisos se mantienen)
* Se elimina el acceso por password en `/etc/ssh/ssh_config`, editando la línea 79: `PasswordAuthentication no`
* Se verifica que sin la clave pública, no se permite el acceso.

# Issue 5: Múltiples discos

Fuente: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Storage_Administration_Guide/ch-ext4.html

Fuente: https://community.linuxmint.com/tutorial/view/1513

* Se listan los discos con `lsblk`

      NAME                    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
      sda                       8:0    0   12G  0 disk 
      ├─sda1                    8:1    0  500M  0 part /boot
      └─sda2                    8:2    0 11,5G  0 part 
        ├─centos--201512-root 253:0    0 10,5G  0 lvm  /
        └─centos--201512-swap 253:1    0 1020M  0 lvm  [SWAP]
      sdb                       8:16   0    5G  0 disk 
      sr0                      11:0    1 1024M  0 rom  

* Con esto logramos identificar que el disco que se debe formatear es `sdb`
* Para formatear el disco se usa el comando `mkfs.ext4 /dev/sdb`
* una vez formateado el disco comprobamos que quedo con formato `ext4` con el comando `lsblk -f`

      NAME                    FSTYPE      LABEL UUID                                   MOUNTPOINT
      sda                                                                              
      ├─sda1                  xfs               c3440e19-7890-4fbe-84e4-0fe5a8dd23ab   /boot            
      └─sda2                  LVM2_member       BkNCII-4Vhb-P4Kp-mES6-pxYu-jiPt-MPK861 
        ├─centos--201512-root xfs               8e243b0c-db5b-4b09-8dc0-9601799bca77   /
        └─centos--201512-swap swap              d12e49c2-f63f-4edc-b180-478a21b59884   [SWAP]
      sdb                     ext4              b4adc88a-ea24-4811-beba-d3dbd79f5386   
      sr0 

* Realizamos configuramos del automontado con `fstab`, para lo cual abrimos el archivo con `nano /etc/fstab` y agregamos la linea `/dev/sdb /srv/ ext4 defaults 0 0`. El archivo completo debería verse similar a esto:

      # /etc/fstab
      # Created by anaconda on Mon Dec 21 15:51:56 2015
      #
      # Accessible filesystems, by reference, are maintained under '/dev/disk'
      # See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
      #
      /dev/mapper/centos--201512-root /                       xfs     defaults        0 0
      UUID=c3440e19-7890-4fbe-84e4-0fe5a8dd23ab /boot                   xfs     defaults        0 0
      /dev/mapper/centos--201512-swap swap                    swap    defaults        0 0
      /dev/sdb /srv/                                          ext4    defaults        0 0

* Finalmente se reinicia la maquina, y posteriormente se comprueba que aparezca el punto de montaje del disco con `lsblk`

      NAME                    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
      sda                       8:0    0   12G  0 disk 
      ├─sda1                    8:1    0  500M  0 part /boot
      └─sda2                    8:2    0 11,5G  0 part 
        ├─centos--201512-root 253:0    0 10,5G  0 lvm  /
        └─centos--201512-swap 253:1    0 1020M  0 lvm  [SWAP]
      sdb                       8:16   0    5G  0 disk /srv
      sr0                      11:0    1 1024M  0 rom  



# Issue 6: Instalación de nginx

Fuente: https://www.nginx.com/resources/wiki/start/topics/tutorials/install/

Fuente: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html

* Se crea el archivo `nginx.repo` usando `touch /etc/yum.repos.d/nginx.repo`.
* Se agrega dentro del archivo nginx.repo

      [nginx]
      name=nginx repo
      baseurl=http://nginx.org/packages/centos/7/$basearch/
      gpgcheck=0
      enabled=1

* Se instala el paquete de nginx usando `yum install nginx`
* Una vez instalado nginx se habilita el servicio `systemctl enable nginx` y luego se inicia `systemctl start nginx`
* luego para comprobar el estado usamos `systemctl status nginx` el cual devuelve lo siguiente:

      ● nginx.service - nginx - high performance web server
         Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; vendor preset: disabled)
         Active: active (running) since mar 2017-09-19 23:56:17 CLT; 1 day 16h ago
           Docs: http://nginx.org/en/docs/
        Process: 1326 ExecStart=/usr/sbin/nginx -c /etc/nginx/nginx.conf (code=exited, status=0/SUCCESS)
        Process: 1259 ExecStartPre=/usr/sbin/nginx -t -c /etc/nginx/nginx.conf (code=exited, status=0/SUCCESS)
       Main PID: 1337 (nginx)
         CGroup: /system.slice/nginx.service
                 ├─1337 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx.conf
                 └─1341 nginx: worker process

* Una vez realizado lo anterior comprobamos que este todo en orden `curl localhost`

      <!DOCTYPE html>
      <html>
      <head>
      <title>Welcome to nginx!</title>
      <style>
          body {
              width: 35em;
              margin: 0 auto;
              font-family: Tahoma, Verdana, Arial, sans-serif;
          }
      </style>
      </head>
      <body>
      <h1>Welcome to nginx!</h1>
      <p>If you see this page, the nginx web server is successfully installed and
      working. Further configuration is required.</p>

      <p>For online documentation and support please refer to
      <a href="http://nginx.org/">nginx.org</a>.<br/>
      Commercial support is available at
      <a href="http://nginx.com/">nginx.com</a>.</p>

      <p><em>Thank you for using nginx.</em></p>
      </body>
      </html>

# Issue 7: -

# Issue 8: Configuración de un serverblock

Fuente: https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-on-centos-7

* Se crea la carpeta donde estará nuestro código html `mkdir -p /var/www/example.com/html`
* Cambiamos el dueño y grupo de la carpeta con `chown ngimx:nginx /srv/www/test`
* Colocamos los permisos correctos a la carpeta `chmod -R 755 /srv/www/`
* Creamos un archivo HTML de prueba, usando `touch /srv/www/test/index.html`.
* Editamos el archivo previamente creado usando `nano /srv/www/test/index.html` e incluimos el código html

      <html>
        <head>
          <title>Grupo07 INF-323 2017-2</title>
        </head>
        <body>
          <h1> :D!</h1>
        </body>
      </html>

* Creamos las carpetas necesarias para el manejo de nuestros server blocks `mkdir /etc/nginx/sites-available` y `sudo mkdir /etc/nginx/sites-enabled`
* Editamos el archivo `nginx.conf` usando `nano /etc/nginx/nginx.conf` , donde al final del bloque `html{}` incluimos estas lineas:

      include /etc/nginx/sites-enabled/*.conf;
      server_names_hash_bucket_size 64;

Donde la primera instruccion hace que nginx busque server blocks en la carpeta sites-enables, mientras que la segunda aumenta la memoria asignada para manejar los domain names.
 
* Se copia el default.conf en la carpeta sites-available como test.conf `cp /etc/nginx/conf.d/default.conf /etc/nginx/sites-available/test.conf`
* abrimos el archivo `test.conf` con `nano /etc/nginx/sites-available/test.conf` y reemplzamos la linea `server_name localhost;` por `server_name  grupo07.mosorio.me;` y la linea `root   /usr/share/nginx/html;`  por `root   /srv/www/test/html;` ademas agregamos la linea `try_files $uri $uri/ =404;` al final del cuerpo `location / {}`.
* Por ultimo `ln -s /etc/nginx/sites-available/test.conf /etc/nginx/sites-enabled/test.conf`
* Finalmente reiniciamos el servicio `systemctl restart nginx`




# Issue 9: Seguridad Mandatory Access Control

Fuente: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html-single/selinux_users_and_administrators_guide/

Fuente: Documento sobre SELinux subido a plataforma Moodle.

* Se utiliza `setenforce` con argumento `1` o `0` para activar o desactivar SELinux, respectivamenta. Finalmente se verifica mediante el comando `getenforce` que SELinux se encuentra activado.
* Para el funcionamiento correcto de nginx, se cambia el policy de SELinux para el archivo `/srv/www/test/html/index.html`, mediante el comando
```
/sbin/restorecon -v /srv/www/test/html/index.html
```