# Issue 20: Replicación

* Se agrega lo siguiente en  /etc/percona-server.conf.d/mysqld.cnf 

     log-bin=mysql-bin
     server-id=1

* Se instala XtraBackup de percona

     yum install percona-xtrabackup
* innobackupex --user=root --password=passwd /path/to/backupdir
* innobackupex --user=root --password=passwd --apply-log /root/backup/2017-11-10_13-01-14/
* scp -r /root/backup/2017-11-10_13-01-14/ root@10.10.15.201:/var/lib/mysql
