# Issue 20: Replicación

* Se agrega lo siguiente en `/etc/percona-server.conf.d/mysqld.cnf`

      log-bin=mysql-bin
      server-id=1

* Se instala XtraBackup de percona

      yum install percona-xtrabackup
      innobackupex --user=root --password=passwd /path/to/backupdir
      innobackupex --user=root --password=passwd --apply-log /root/backup/2017-11-10_13-01-14/
      scp -r /root/backup/2017-11-10_13-01-14/ root@10.10.15.201:/var/lib/mysql
      GRANT REPLICATION SLAVE ON *.*  TO 'slave_admin'@'10.10.15.201' IDENTIFIED BY 'pass';

* [en m2] `mysql --host=10.10.15.248 --user=slave_admin --password=pass`
```
mysql> SHOW GRANTS;

+----------------------------------------------------------------+
| Grants for slave_admin@10.10.15.201                            |
+----------------------------------------------------------------+
| GRANT REPLICATION SLAVE ON *.* TO 'slave_admin'@'10.10.15.201' |
+----------------------------------------------------------------+
1 row in set (0.00 sec)

CHANGE MASTER TO MASTER_HOST='10.10.15.248',MASTER_USER='slave_master', MASTER_PASSWORD='grupo07opencart',MASTER_LOG_FILE='mysql-bin.000003',MASTER_LOG_POS=1552;

START SLAVE;
```
