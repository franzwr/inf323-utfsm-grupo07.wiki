https://docs.docker.com/engine/userguide/storagedriver/device-mapper-driver/#prerequisites

# 21: Instalar Docker
Se usa como fuente la documentación oficial de Docker. https://docs.docker.com/engine/installation/linux/docker-ce/centos/

Se ejecutan los siguientes comandos para la instalación y prueba de Docker.
```
# sudo yum install -y yum-utils device-mapper-persistent-data lvm2
# yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# yum install docker-ce
# systemctl start docker
# docker run hello-world
```
Para elegir un _storage driver_ se usa como fuente la documentación oficial de Docker. https://docs.docker.com/engine/userguide/storagedriver/selectadriver/

De acuerdo a esta guía la selección es automática:
> If multiple storage drivers are supported in your kernel, Docker has a prioritized list of which storage driver to use if no storage driver is explicitly configured, assuming that the prerequisites for that storage driver are met:

# 22 y 25: Levantar jenkins utilizando docker y proxy pass

Fuentes: 
* https://www.katacoda.com/courses/jenkins/build-docker-images
* https://success.docker.com/article/How_do_I_enable_the_remote_API_for_dockerd
* https://wiki.jenkins.io/display/JENKINS/Docker+Plugin
* https://www.nginx.com/resources/admin-guide/reverse-proxy/

Siguiendo el tutorial provisto por kataconda, el primer paso es cargar el contenedor de jenkins

```
docker run -d -u root --name jenkins \
    -p 8080:8080 -p 50000:50000 \
    -v /root/jenkins:/var/jenkins_home \
    jenkins:1.651.1-alpine
```
Podemos verificar con `docker ps` si nuestro contenedor esta corriendo
```
[root@grupo07-m1 ~]# docker ps
CONTAINER ID        IMAGE                    COMMAND                  CREATED             STATUS              PORTS                                              NAMES
78f05c48e224        jenkins:1.651.1-alpine   "/bin/tini -- /usr..."   26 hours ago        Up 16 hours         0.0.0.0:8080->8080/tcp, 0.0.0.0:50000->50000/tcp   jenkins
```

EL siguiente paso es habilitar la API remota de docker, para esto es necesario exponer los puertos TCP y el socket. Editamos el archivo

`/usr/lib/systemd/system/docker.service`
y reemplazamos la linea `ExecStart=/usr/bin/dockerd` por `ExecStart=/usr/bin/dockerd -H tcp://172.17.0.1:2376 -H unix:///var/run/docker.sock`

Reiniciamos el daemon y docker

```
systemctl daemon-reload
systemctl restart docker.service
```
Agregamos el puerto tcp al firewall
```
firewall-cmd --permanent zone=public --add-port=2376/tcp
firewall-cmd --reload
```




