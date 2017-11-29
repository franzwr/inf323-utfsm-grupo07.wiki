# Issue 18: Optimización base de datos (master)

## Wizard

Para la máquina _master_ se contestó el wizard con las siguientes respuestas. La información sobre el hardware se obtuvo consultando `lshw` y `lscpu`.

* **What will this server's role be?**: Production
* **Will this be a dedicated server?**: Yes
* **What type of workload will this server receive?**: OLTP
* **Will this server be a replication slave?**: No

* **Where is this server hosted?**: Dedicated Hardware

* **Do you use virtualization?**: KVM

  Según `lshw` la máquina está virtualizada en el Red Hat Hypervisor, el cual se basa en KVM.

      grupo07-m1
          description: Computer
          product: RHEV Hypervisor
          vendor: Red Hat
          version: 7.3-7.el7
          serial: 33313934-3631-5532-5830-313930343853
          width: 64 bits
          capabilities: smbios-2.8 dmi-2.8 vsyscall32
          configuration: boot=normal family=Red Hat Enterprise Linux uuid=78D9507B-D084-C548-BCBE-CE11BC79A06B

* **What type of storage do you use?**: Other

  Según `lshw` el almacenamiento no es RAID, no es SSD/Flash y no es SAN (Storage Area Network).

* **How many CPUs does your system have?**: 1 (de acuerdo a `lscpu`)

* **How much memory does your server have?**: 1 GB

* **What is your operating system?**: Linux

* **How many tables will you have?**: less than 1000 (`show tables;` en la consola de `mysql` muestra que hay 135 tablas)

* **Specify your MySQL server version**: 5.7.19

* **Specify the data directory**: /var/lib/mysql/

* **Your preferred storage engine**: InnoDB

* **What variant of MySQL do you use?**: Percona Server

* **Configure the InnoDB buffer pool**: 592M (valor calculado)

* **Configure the InnoDB log files**: 64M

* **Configure InnoDB durability**: Make InnoDB 100% durable (por defecto).

  Se selecciona esta opción pues se asume que el hardware es de calidad.

* **Configure how InnoDB opens files**: O_DIRECT, por defecto.

* **Configure binary logging**: activado, por defecto

* **Set the server id**: 270180494 (por defecto)

  A pesar de ingresarla, esta opción aparentemente es ignorada y no se incluye en la configuración. Acorde al tutorial de sincronización finalmente usamos las IDs de 1 y 2 en master y slave respectivamente.

* **Configure the thread cache**: 50 por defecto

* **Configure the key buffer**: 32M por defecto

* **Configure the connection limit**: 500 por defecto

* **Configure the table cache**: vacío, por defecto

* Los safeguards fueron desactivados. De acuerdo a la documentación:

	> If you are building a new application, it is a good idea to start with safeguards enabled, but **it might not be a good idea for existing applications or off-the-shelf software.**

	Como estamos usando el software _off-the-shelf_ OpenCart decidimos desactivar los safeguards que ofrece el wizarrd.

* **Name your server**: master

Se incluye el archivo de configuración generado en un [anexo](https://github.com/franzwr/inf323-utfsm-grupo07/wiki/Laboratorio-3:-Anexo-configuraciones-generadas).

## Explicación

Para las explicaciones se usa como fuente la [documentación oficial de MySQL](https://dev.mysql.com/doc/refman/5.5/en/mysqld-option-tables.html). El énfasis siempre es agregado.

* El **innodb_buffer_pool_size** (592MB) corresponde al tamaño del buffer pool en memoria. El buffer pool corresponde a un área donde se trabaja con parte de la base de datos en memoria para lectura y escritura, funcionando un poco como un caché. Según la documentación:

  >  Ideally, you set the size of the buffer pool to **as large a value as practical**, leaving enough memory for other processes on the server to run without excessive paging. The larger the buffer pool, the more InnoDB acts like an in-memory database, reading data from disk once and then accessing the data from memory during subsequent reads. Buffer pool size is configured using the innodb_buffer_pool_size configuration option. 

	Considerando que sólo contamos con 1GB de memoria, el wizard de Percona asigna 592MB de ésta al buffer pool, casi el 60% de la memoria total del sistema.

* La opción **innodb_log_file_size** (64MB) indica el tamaño de cada archivo de log de la base de datos. Esto va de la mano con el número de estos archivos, **innodb-log-files-in-group** (2), es decir en total 128MB de logs. Según la documentación:

  > Generally, the combined size of the log files should be **large enough that the server can smooth out peaks and troughs in workload activity**, which often means that there is enough redo log space to **handle more than an hour of write activity**. The larger the value, the less checkpoint flush activity is required in the buffer pool, saving disk I/O. Larger log files also make crash recovery slower, although improvements to recovery performance in MySQL 5.5 and higher make the log file size less of a consideration. 

  De acuerdo al número de tablas, tipo de almacenamiento, etc. que indicamos, el wizard considera que estas opciones son ideales para el rendimiento de la BD.

* La opción **max_connections** (500) es el número de conexiones máximas a la BD. Por cada conexión debe crearse un descriptor de archivo en el sistema de archivos. Según [una página de *troubleshooting*](https://dev.mysql.com/doc/refman/5.5/en/too-many-connections.html):

  >  The maximum number of connections MySQL supports depends on the quality of the thread library on a given platform, the amount of RAM available, how much RAM is used for each connection, the workload from each connection, and the desired response time. Linux or Solaris should be able to support **at least 500 to 1000 simultaneous connections routinely** and as many as 10,000 connections if you have many gigabytes of RAM available and the workload from each is low or the response time target undemanding. Windows is limited to (open tables × 2 + open connections) < 2048 due to the Posix compatibility layer used on that platform. 

	A pesar de esto el valor por defecto es de 151; la opción elegida por el wizard es mejor e incluso conservadora.

* **innodb_file_per_table** (1): Esta opción permite que cada tabla se guarde en un archivo de InnoDB diferente, lo cual permite funcionalidad como compresión a nivel de tablas, y hacer más veloz algunas operaciones a nivel de tablas (como `TRUNCATE TABLE`).

* **innodb_flush_log_at_trx_commit** (1): Esta opción controla el equilibrio entre integridad de los datos y mayor rendimiento de la BD, controlando con cuánta frecuencia se pasan las transacciones del _log buffer_ en memoria al _log file_ en el disco. La opción seleccionada es la que conlleva mayor integridad, pues se escribe a los archivos en cada transacción. La documentación también indica:

  >  For the greatest possible durability and consistency in a replication setup using InnoDB with transactions, use innodb_flush_log_at_trx_commit=1 and sync_binlog=1 in your master server my.cnf file. 

	En nuestra configuración se encuentran ambas opciones activadas, por lo que contaremos con la mayor durabilidad y consistencia de nuestros datos.

* **innodb_flush_method** (O_DIRECT): El método usado a nivel de sistema operativo para escribir los archivos de datos y logs, que influyen en el rendimiento del sistema. La documentación recomienda hacer _benchmarking_ para elegir la alternativa más eficiente. El wizard Percona recomienda usar para sistemas Linux la opción O_DIRECT, que es la que elegimos.

* **innodb_log_buffer_size** (8MB): El tamaño del buffer que se usa para escribir a los _log files_, es decir, hasta cuántos bytes se escriben a la vez. La configuración generada por el wizard no especifica esta opción, por lo que queda en su valor por defecto de 8MB.

* **query_cache_size** (0): La memoria dedicada a hacer caché de los resultados de las queries. Un valor de cero desactiva el caché. La documentación no explica tan claramente cuándo puede ser conveniente habilitar el caché, pero el wizard optó por desactivarlo.

* **log_bin** (/var/lib/mysql/mysql-bin): En caso de especificarse, habilita el registro binario en la ruta indicada, almacenando todas las modificaciones a los datos en formato binario. Esto es importante según la documentación por dos razones:

  > * For replication, the binary log on a master replication server **provides a record of the data changes to be sent to slave servers**. The master server sends the events contained in its binary log to its slaves, which execute those events to make the same data changes that were made on the master. See Section 17.2, “Replication Implementation”.
  >
  > * Certain data recovery operations require use of the binary log. After a backup has been restored, the events in the binary log that were recorded after the backup was made are re-executed. These events bring databases up to date from the point of the backup. See Section 7.5, “Point-in-Time (Incremental) Recovery Using the Binary Log”. 

	Como nosotros haremos uso de la replicación, mantener un log binario será de suma utilidad.

# Issue 19: Optimización base de datos (slave)

## Wizard

Las respuestas ingresadas para la máquina slave fueron idénticas al master, salvo las diferencias:

* **Will this server be a replication slave?**: Yes

* **Set the server id**: 270180495 (1 más que el anterior)

* **Name your server**: slave

Se incluye el archivo de configuración generado en un [anexo](https://github.com/franzwr/inf323-utfsm-grupo07/wiki/Laboratorio-3:-Anexo-configuraciones-generadas).

## Explicación

La configuración generada para el slave es prácticamente idéntica a la del master, por lo que no es necesario explicar los mismos conceptos nuevamente. La única diferencia son dos líneas referentes a la replicación, que no se encuentran en la configuración del master:

    relay-log                      = /var/lib/mysql/relay-bin
    slave-net-timeout              = 60

El [relay log](https://dev.mysql.com/doc/refman/5.7/en/slave-logs-relaylog.html) consiste en un conjunto de archivos con eventos que describen los cambios en la base de datos, y un índice que contiene el nombre de todos estos archivos. Esta opción permite elegir el nombre como "prefijo" para los archivos que serán creados.

La opción [slave-net-timeout](https://dev.mysql.com/doc/mysql-replication-excerpt/5.6/en/replication-options-slave.html#option_mysqld_slave-net-timeout) indica el número de segundos a esperar por parte del slave a recibir más datos del master antes de romper la conexión e intentar reconectar. Tiene un valor por defecto en MySQL de una hora. Reducirlo a un minuto permite reconectar más seguido en caso de necesidad, lo que significa que al momento de reconectarse el número de cambios a sincronizar no será tan grande como con la opción por defecto.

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

      GRANT SUPER, REPLICATION SLAVE ON *.*  TO 'repl'@'10.10.15.201' IDENTIFIED BY 'grupo07';

Pasos a ejecutar en la mauina [SLAVE]

* Se agrega lo siguiente en `/etc/percona-server.conf.d/mysqld.cnf`

      log-bin=mysql-bin
      server-id=2

* Se instala XtraBackup de percona

      yum install percona-xtrabackup

* Se verifican la configuracion para el usuario `repl`

`mysql --host=10.10.15.248 --user=repl --password=grupo07`

```
mysql> SHOW GRANTS;

+----------------------------------------------------------------+
| Grants for repl@10.10.15.201                                   |
+----------------------------------------------------------------+
| GRANT SUPER, REPLICATION SLAVE ON *.* TO 'repl'@'10.10.15.201' |
| GRANT ALL PRIVILEGES ON `opencart`.* TO 'repl'@'10.10.15.201'  |
+----------------------------------------------------------------+
2 rows in set (0.00 sec)

```
* se verifica el contenido del archivo `xtrabackup_binlog_info`:
```
cat /var/lib/mysql/xtrabackup_binlog_info
 mysql-bin.000003	1552

```
* se inicia la replicación

      mysql> CHANGE MASTER TO MASTER_HOST='10.10.15.248',MASTER_USER='repl',MASTER_PASSWORD='grupo07',MASTER_LOG_FILE='mysql-bin.000006',MASTER_LOG_POS=26156;

      mysql> START SLAVE;

* se chequea que todo este ok

      mysql> SHOW SLAVE STATUS \G
         ...
         Slave_IO_Running: Yes
         Slave_SQL_Running: Yes
         ...

***** sudo grep 'temporary password' /var/log/mysqld.log *****