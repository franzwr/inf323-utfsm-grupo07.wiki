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
Antes de continuar con el paso 2 y 3 es necesario realizar algunas configuraciones: 

Se debe habilitar la API remota de docker, para esto es necesario exponer los puertos TCP y el socket. Editamos el archivo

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
El siguiente paso es hacer el proxy pass en nginx, para esto creamos un nuevo server block
`touch /etc/nginx/sites-available/jenkins.conf`
Lo editamos agregando lo siguiente:
```
server {
 
    listen 80;
    server_name jenkins.grupo07.mosorio.me;
     
    location / {
      proxy_set_header        Host $host:$server_port;
      proxy_set_header        X-Real-IP $remote_addr;
      proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header        X-Forwarded-Proto $scheme;
 
      # Fix the "It appears that your reverse proxy set up is broken" error.
      proxy_pass          http://204.87.169.125:8080;
      proxy_read_timeout  90;
 
    }
  }
```
Creamos el link simbólico y reiniciamos nginx 
```
# ln -s /etc/nginx/sites-available/jenkins.conf /etc/nginx/sites-enable/jenkins.conf
# systemctl restart nginx
```
Finalmente podemos acceder a jenkins desde http://jenkins.grupo07.mosorio.me/

Una vez hecho lo anterior se puede seguir con el tutorial de kataconda.

En el paso 2 debemos instalar los plugins de docker y git. Para esto desde el dashboard vamos a 
`Administrar jenkins -> Administrar plugins -> Todos los plugins`, donde buscamos los plugins indicados y procedemos a instalarlos.

Finalmente el paso 3 del tutorial indica que debemos cambiar algunos parámetros de la configuración de jenkins.

**Configurar el plugin**

Desde el dashboard vamos a `Administrar jenkins -> Configurar el sistema`, donde al final esta el dropdown agrear nube, donde debemos seleccionar la opción Docker. Realizado este paso se mostraran algunos campos asociados a este que debemos modificar:
```
nombre: docker-agent
Docker URL: tcp://172.17.0.1:2376
```
**Configurar la imagen**

Usando el dropdown images agregamos Docker template y modificamos los siguientes parámetros:
```
Docker image: benhall/dind-jenkins-agent 
Remote Filing System Root: /home/jenkins
Labels: docker-agent
```
Finalmente guardamos nuestras configuraciones.

# 23 y 24: Levantar Django y crear imagenes

* Se creo un repositorio en DockerHub donde se enlazo con el contenido de este repositorio github. El usuario del repositorio es: utfsmgrupo07


