# Issue 20: Replicación

* Se agrega lo siguiente en  /etc/percona-server.conf.d/mysqld.cnf 

     log-bin=mysql-bin
     server-id=1

* Se instala XtraBackup de percona

     yum install percona-xtrabackup
* innobackupex --user=root --password=passwd /path/to/backupdir