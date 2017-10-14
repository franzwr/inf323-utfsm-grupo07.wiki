# Issue 10: Instalación de PHP-FPM

Se solicita instalar PHP desde el repositorio **ius**, para esto agregamos el repositorio

     wget https://centos7.iuscommunity.org/ius-release.rpm
     rpm -Uvh ius-release*.rpm

Luego instalamos PHP 5.6 y PHP-FPM desde ius usando:
    
    yum install php56u php56u-fpm 

A continuación se explicaran algunos conceptos:

### Unix ocket y tcp socket
