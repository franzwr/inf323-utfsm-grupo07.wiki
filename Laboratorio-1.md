# Issue #1: Hora y ntp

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

# Issue 2: -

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

# Issue 6: Instalación de nginx

Fuente: https://www.nginx.com/resources/wiki/start/topics/tutorials/install/

* Se crea el archivo `nginx.repo` usando `touch /etc/yum.repos.d/nginx.repo`.
* Se agrega dentro del archivo nginx.repo

      [nginx]
      name=nginx repo
      baseurl=http://nginx.org/packages/centos/7/$basearch/
      gpgcheck=0
      enabled=1

* Se instala el paquete de nginx usando `yum install nginx`


