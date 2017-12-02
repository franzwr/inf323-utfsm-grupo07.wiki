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
