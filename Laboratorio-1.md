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