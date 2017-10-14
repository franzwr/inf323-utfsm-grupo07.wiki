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