# Issue 20: Replicación

Pasos a ejecutar en la maquina [MASTER]

* Se agrega lo siguiente en `/etc/percona-server.conf.d/mysqld.cnf`

      log-bin=mysql-bin
      server-id=1

* Se instala XtraBackup de percona

      yum install percona-xtrabackup

* Se crea el backup de la base de datos
 
      innobackupex --user=root --password=passwd /root/backup/
      innobackupex --user=root --password=passwd --apply-log /root/backup/2017-11-10_13-01-14/

* Se copia el backup desde la maquina `master` a la maquina `slave`

      scp -r /root/backup/2017-11-10_13-01-14/ root@10.10.15.201:/var/lib/mysql

* Se hace un backup de los archivos contenidos en `/var/lib/mysql` y para luego reemplazarlos por los que estan en la carpeta copiada desde el master

* Se le dan permisos al usuario `repl`

      GRANT REPLICATION SLAVE ON *.*  TO 'repl'@'10.10.15.201' IDENTIFIED BY 'pass';

Pasos a ejecutar en la mauina [SLAVE]

* Se agrega lo siguiente en `/etc/percona-server.conf.d/mysqld.cnf`

      log-bin=mysql-bin
      server-id=2

* Se instala XtraBackup de percona

      yum install percona-xtrabackup

* Se verifican la configuracion para el usuario `repl`

`mysql --host=10.10.15.248 --user=slave_admin --password=pass`

```
mysql> SHOW GRANTS;

+----------------------------------------------------------------+
| Grants for slave_admin@10.10.15.201                            |
+----------------------------------------------------------------+
| GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.10.15.201' |
+----------------------------------------------------------------+
1 row in set (0.00 sec)

```
* se verifica el contenido sel archivo `xtrabackup_binlog_info` mediante `cat /var/lib/mysql/xtrabackup_binlog_info`

```
mysql-bin.000003	1552

```
* se inicia la replicación

      mysql> CHANGE MASTER TO MASTER_HOST='10.10.15.248',MASTER_USER='repl',MASTER_PASSWORD='pass',MASTER_LOG_FILE='mysql-bin.000003',MASTER_LOG_POS=1552;

      mysql> START SLAVE;

* se chequea que todo este ok

      mysql> SHOW SLAVE STATUS \G
         ...
         Slave_IO_Running: Yes
         Slave_SQL_Running: Yes
         ...

