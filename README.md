# lesson_44
ДЗ. MySQL: Backup + Репликация 

# Домашнее задание
Репликация mysql

# Исполнитель
Павел Смирнов

# Цель
Поработать с реаликацией MySQL.

Что нужно сделать?

В материалах приложены ссылки на вагрант для репликации и дамп базы bet.dmp
Базу развернуть на мастере и настроить так, чтобы реплицировались таблицы:

```
| bookmaker          |
| competition        |
| market              |
| odds               |
| outcome
```
Настроить GTID репликацию
варианты которые принимаются к сдаче
рабочий вагрантафайл
скрины или логи SHOW TABLES
конфиги*

пример в логе изменения строки и появления строки на реплике*# Среда выполнения

# Среда выполнения
  
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10, ВМ - CentOS 7,
  ВМ1 - master - 192.168.57.10, ВМ2 - slave - 192.168.57.20
  Percona Server MySql 5.7

# Протокол выполнения

**master**

Подключаюсь, исправляю репозиторий, устанавливаю MySQL Percona Server согласно рекомендаций с [офф.сайта][percona]

```
Microsoft Windows [Version 10.0.19045.6456]
(c) Корпорация Майкрософт (Microsoft Corporation). Все права защищены.

E:\Vagrant\mysql2>vagrant ssh master
[vagrant@master ~]$ sudo -i
[root@master ~]# ls /vagrant
bet.dmp  conf.d  Vagrantfile
[root@master ~]#
[root@master ~]#
[root@master ~]# sudo sed -i 's/mirror.centos.org/vault.centos.org/g' /etc/yum.repos.d/CentOS-*.repo
[root@master ~]# sudo sed -i 's|^#baseurl=http://baseurl=http://|baseurl=http://|g' /etc/yum.repos.d/CentOS-*.repo
[root@master ~]# sudo sed -i 's|^#baseurl=http://vault|baseurl=http://vault|g' /etc/yum.repos.d/CentOS-*.repo
[root@master ~]# sudo sed -i 's|^mirrorlist=http|#mirrorlist=http|g' /etc/yum.repos.d/CentOS-*.repo
[root@master ~]# sudo yum clean all && sudo yum makecache
Loaded plugins: fastestmirror
Cleaning repos: base extras updates
Loaded plugins: fastestmirror
Determining fastest mirrors
base                                                                                  | 3.6 kB  00:00:00
extras                                                                                | 2.9 kB  00:00:00
updates                                                                               | 2.9 kB  00:00:00
(1/10): base/7/x86_64/group_gz                                                        | 153 kB  00:00:00
(2/10): base/7/x86_64/filelists_db                                                    | 7.2 MB  00:00:01
(3/10): base/7/x86_64/other_db                                                        | 2.6 MB  00:00:00
(4/10): base/7/x86_64/primary_db                                                      | 6.1 MB  00:00:01
(5/10): extras/7/x86_64/primary_db                                                    | 253 kB  00:00:00
(6/10): extras/7/x86_64/other_db                                                      | 154 kB  00:00:00
(7/10): extras/7/x86_64/filelists_db                                                  | 305 kB  00:00:01
(8/10): updates/7/x86_64/primary_db                                                   |  27 MB  00:00:04
(9/10): updates/7/x86_64/other_db                                                     | 1.6 MB  00:00:00
(10/10): updates/7/x86_64/filelists_db                                                |  15 MB  00:00:04
Metadata Cache Created
[root@master ~]#
[root@master ~]#
[root@master ~]# yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
Loaded plugins: fastestmirror
percona-release-latest.noarch.rpm                                                     |  29 kB  00:00:00
Examining /var/tmp/yum-root-dXrmD2/percona-release-latest.noarch.rpm: percona-release-1.0-34.noarch
Marking /var/tmp/yum-root-dXrmD2/percona-release-latest.noarch.rpm to be installed
Resolving Dependencies
--> Running transaction check

***

For more information, please visit:
  https://docs.percona.com/percona-software-repositories/percona-release.html

  Verifying  : percona-release-1.0-34.noarch                                                             1/1

Installed:
  percona-release.noarch 0:1.0-34

Complete!
[root@master ~]#
[root@master ~]#
[root@master ~]# percona-release setup ps57
* Disabling all Percona Repositories
* Enabling the Percona Server for MySQL 5.7 repository
* Enabling the Percona XtraBackup 2.4 repository
<*> All done!
[root@master ~]# yum install Percona-Server-server-57
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
Resolving Dependencies
--> Running transaction check
---> Package Percona-Server-server-57.x86_64 0:5.7.44-48.1.el7 will be installed
--> Processing Dependency: Percona-Server-shared-57 for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: Percona-Server-client-57 for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: /usr/bin/perl for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64

***

Installed:
  Percona-Server-server-57.x86_64 0:5.7.44-48.1.el7 Percona-Server-shared-compat-57.x86_64 0:5.7.44-48.1.el7

Dependency Installed:
  Percona-Server-client-57.x86_64 0:5.7.44-48.1.el7     Percona-Server-shared-57.x86_64 0:5.7.44-48.1.el7
  libaio.x86_64 0:0.3.109-13.el7                        net-tools.x86_64 0:2.0-0.25.20131004git.el7
  perl.x86_64 4:5.16.3-299.el7_9                        perl-Carp.noarch 0:1.26-244.el7
  perl-Encode.x86_64 0:2.51-7.el7                       perl-Exporter.noarch 0:5.68-3.el7
  perl-File-Path.noarch 0:2.09-2.el7                    perl-File-Temp.noarch 0:0.23.01-3.el7
  perl-Filter.x86_64 0:1.49-3.el7                       perl-Getopt-Long.noarch 0:2.40-3.el7
  perl-HTTP-Tiny.noarch 0:0.033-3.el7                   perl-PathTools.x86_64 0:3.40-5.el7
  perl-Pod-Escapes.noarch 1:1.04-299.el7_9              perl-Pod-Perldoc.noarch 0:3.20-4.el7
  perl-Pod-Simple.noarch 1:3.28-4.el7                   perl-Pod-Usage.noarch 0:1.63-3.el7
  perl-Scalar-List-Utils.x86_64 0:1.27-248.el7          perl-Socket.x86_64 0:2.010-5.el7
  perl-Storable.x86_64 0:2.45-3.el7                     perl-Text-ParseWords.noarch 0:3.29-4.el7
  perl-Time-HiRes.x86_64 4:1.9725-3.el7                 perl-Time-Local.noarch 0:1.2300-2.el7
  perl-constant.noarch 0:1.27-2.el7                     perl-libs.x86_64 4:5.16.3-299.el7_9
  perl-macros.x86_64 4:5.16.3-299.el7_9                 perl-parent.noarch 1:0.225-244.el7
  perl-podlators.noarch 0:2.5.1-3.el7                   perl-threads.x86_64 0:1.87-4.el7
  perl-threads-shared.x86_64 0:1.43-6.el7

Replaced:
  mariadb-libs.x86_64 1:5.5.65-1.el7

Complete!
[root@master ~]#
[root@master ~]#
```
Копируем заготовленные файлы конфигурации mysql и запускаем службу. Смотрим в логе сгенерированный пароль, заходим под ним в mysql и меняем.

```
[root@master ~]# cp /vagrant/conf.d/* /etc/my.cnf.d/
[root@master ~]# ls /etc/my.cnf.d/
01-base.cnf  02-max-connections.cnf  03-performance.cnf  04-slow-query.cnf  05-binlog.cnf
[root@master ~]# systemctl start mysql
[root@master ~]# systemctl status mysql
? mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2026-12-25 07:36:31 UTC; 6s ago
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
  Process: 24974 ExecStart=/usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid $MYSQLD_OPTS (code=exited, status=0/SUCCESS)
  Process: 24916 ExecStartPre=/usr/bin/mysqld_pre_systemd (code=exited, status=0/SUCCESS)
 Main PID: 24977 (mysqld)
   CGroup: /system.slice/mysqld.service
           L-24977 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid

Dec 25 07:36:27 master systemd[1]: Starting MySQL Server...
Dec 25 07:36:31 master systemd[1]: Started MySQL Server.
[root@master ~]# cat /var/log/mysqld.log | grep 'root@localhost:' | awk '{print $11}'
cZEQ1Ll&ShZ9
[root@master ~]# mysql -uroot -p'cZEQ1Ll&ShZ9'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.44-48-log

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> alter user user() identified by '1234Qwer!';
Query OK, 0 rows affected (0.00 sec)

mysql> exit
Bye
[root@master ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 3
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> select @@server_id;
+-------------+
| @@server_id |
+-------------+
|           1 |
+-------------+
1 row in set (0.00 sec)

mysql> exit
Bye
```

Смотрим server_id, на мастере он будет =1, на слейве=2. Создаю бд bet, импортирую данные из дампа, проверяю данные.
Для репликации создаю пользователя repl, выдаю права и выгружаю логическую копию для запуска репликации.

```
[root@master ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> ceate database bet;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'ceate database bet' at line 1
mysql> create database bet;
Query OK, 1 row affected (0.00 sec)

mysql> exit
Bye
[root@master ~]# mysql -uroot -p -D bet < /vagrant/bet.dmp
Enter password:
[root@master ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 6
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> use bet;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+------------------+
| Tables_in_bet    |
+------------------+
| bookmaker        |
| competition      |
| events_on_demand |
| market           |
| odds             |
| outcome          |
| v_same_event     |
+------------------+
7 rows in set (0.00 sec)

mysql> create user 'repl'@'%' identified by '!OtusLinux2018';
Query OK, 0 rows affected (0.01 sec)

mysql> select user,host from mysql.user where user='repl';
+------+------+
| user | host |
+------+------+
| repl | %    |
+------+------+
1 row in set (0.00 sec)

mysql> grant replication slave on *.* to 'repl'@'%' identified by '!OtusLinux2018';
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> show grants for 'repl'@'%';
+----------------------------------------------+
| Grants for repl@%                            |
+----------------------------------------------+
| GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%' |
+----------------------------------------------+
1 row in set (0.00 sec)

mysql> exit
Bye
[root@master ~]# pwd
/root
[root@master ~]#
[root@master ~]# mysqldump --all-databases --triggers --routines --master-data --ignore-table=bet.events_on_demand --ignore-table=bet.v_same_event -uroot -p > master.sql
Enter password:
Warning: A partial dump from a server that has GTIDs will by default include the GTIDs of all transactions, even those that changed suppressed parts of the database. If you don't want to restore GTIDs, pass --set-gtid-purged=OFF. To make a complete dump, pass --all-databases --triggers --routines --events.
[root@master ~]# ls
anaconda-ks.cfg  master.sql  original-ks.cfg
[root@master ~]# ll
total 1000
-rw-------. 1 root root    5570 Apr 30  2020 anaconda-ks.cfg
-rw-r--r--. 1 root root 1006213 Dec 24 10:11 master.sql
-rw-------. 1 root root    5300 Apr 30  2020 original-ks.cfg
[root@master ~]# scp master.sql root@192.168.57.20:/root
master.sql                                                                 100%  983KB  55.4MB/s   00:00
[root@master ~]#

```
Переношу копию на слейв, настраиваю репликацию. По завершении добавляю строки в таблицу bookmaker и проверяю результат на слейве, данные должны появиться там.
```


[root@master ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> insert into bookmaker (id,bookmaker_name) values (1,'xbet');
ERROR 1046 (3D000): No database selected
mysql> use bet;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> insert into bookmaker (id,bookmaker_name) values (1,'xbet');
Query OK, 1 row affected (0.00 sec)

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
|  1 | xbet           |
+----+----------------+
5 rows in set (0.00 sec)

mysql> insert into bookmaker (id,bookmaker_name) values (7,'xbet!');
Query OK, 1 row affected (0.00 sec)

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
|  1 | xbet           |
|  7 | xbet!          |
+----+----------------+
6 rows in set (0.00 sec)

mysql>


```
**slave**

Здесь так же, подключаюсь, исправляю репозиторий, устанавливаю MySQL Percona Server согласно рекомендаций с [офф.сайта][percona]

```
Microsoft Windows [Version 10.0.19045.6456]
(c) Корпорация Майкрософт (Microsoft Corporation). Все права защищены.

E:\Vagrant\mysql2>vagrant ssh slave
[vagrant@slave ~]$
[vagrant@slave ~]$
[vagrant@slave ~]$ sudo -i
[root@slave ~]# sudo sed -i 's/mirror.centos.org/vault.centos.org/g' /etc/yum.repos.d/CentOS-*.repo
[root@slave ~]# sudo sed -i 's/mirror.centos.org/vault.centos.org/g' /etc/yum.repos.d/CentOS-*.repo
://|ba[root@slave ~]# sudo sed -i 's|^#baseurl=http://baseurl=http://|baseurl=http://|g' /etc/yum.repos.d/Cenrepo*.
[root@slave ~]# sudo sed -i 's|^#baseurl=http://vault|baseurl=http://vault|g' /etc/yum.repos.d/CentOS-*.repo
[root@slave ~]# sudo sed -i 's|^mirrorlist=http|#mirrorlist=http|g' /etc/yum.repos.d/CentOS-*.repo
[root@slave ~]# sudo yum clean all && sudo yum makecache
Loaded plugins: fastestmirror
Cleaning repos: base extras updates
Loaded plugins: fastestmirror
Determining fastest mirrors
base                                                                                  | 3.6 kB  00:00:00
extras                                                                                | 2.9 kB  00:00:00
updates                                                                               | 2.9 kB  00:00:00
(1/10): base/7/x86_64/group_gz                                                        | 153 kB  00:00:00
(2/10): base/7/x86_64/filelists_db                                                    | 7.2 MB  00:00:01
(3/10): base/7/x86_64/primary_db                                                      | 6.1 MB  00:00:01
(4/10): base/7/x86_64/other_db                                                        | 2.6 MB  00:00:00
(5/10): extras/7/x86_64/filelists_db                                                  | 305 kB  00:00:00
(6/10): extras/7/x86_64/primary_db                                                    | 253 kB  00:00:00
(7/10): extras/7/x86_64/other_db                                                      | 154 kB  00:00:00
(8/10): updates/7/x86_64/filelists_db                                                 |  15 MB  00:00:03
(9/10): updates/7/x86_64/other_db                                                     | 1.6 MB  00:00:00
(10/10): updates/7/x86_64/primary_db                                                  |  27 MB  00:00:04
Metadata Cache Created
[root@slave ~]# yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
Loaded plugins: fastestmirror
percona-release-latest.noarch.rpm                                                     |  29 kB  00:00:00
Examining /var/tmp/yum-root-arAZxu/percona-release-latest.noarch.rpm: percona-release-1.0-34.noarch
Marking /var/tmp/yum-root-arAZxu/percona-release-latest.noarch.rpm to be installed
Resolving Dependencies
--> Running transaction check
---> Package percona-release.noarch 0:1.0-34 will be installed
--> Finished Dependency Resolution

***

Installed:
  percona-release.noarch 0:1.0-34

Complete!
[root@slave ~]# percona-release setup ps57
* Disabling all Percona Repositories
* Enabling the Percona Server for MySQL 5.7 repository
* Enabling the Percona XtraBackup 2.4 repository
<*> All done!
[root@slave ~]# yum install Percona-Server-server-57
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
prel-release-noarch                                                                   | 3.0 kB  00:00:00
ps-57-release-x86_64                                                                  | 2.9 kB  00:00:00
pxb-24-release-x86_64                                                                 | 2.9 kB  00:00:00
telemetry-release-x86_64                                                              | 2.9 kB  00:00:00
(1/4): prel-release-noarch/7/primary_db                                               | 5.2 kB  00:00:00
***


Replaced:
  mariadb-libs.x86_64 1:5.5.65-1.el7

Complete!
[root@slave ~]#

```
Копируем заготовленные файлы конфигурации mysql и запускаем службу. Смотрим в логе сгенерированный пароль, заходим под ним в mysql и меняем.
```

[root@slave ~]#
[root@slave ~]# cp /vagrant/conf.d/* /etc/my.cnf.d/
[root@slave ~]# ls /etc/my.cnf.d/
01-base.cnf  02-max-connections.cnf  03-performance.cnf  04-slow-query.cnf  05-binlog.cnf
[root@slave ~]# systemctl start mysql
[root@slave ~]# systemctl status mysql
? mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2026-12-25 07:52:03 UTC; 6s ago
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
  Process: 24876 ExecStart=/usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid $MYSQLD_OPTS (code=exited, status=0/SUCCESS)
  Process: 24818 ExecStartPre=/usr/bin/mysqld_pre_systemd (code=exited, status=0/SUCCESS)
 Main PID: 24879 (mysqld)
   CGroup: /system.slice/mysqld.service
           L-24879 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid

Dec 25 07:52:00 slave systemd[1]: Starting MySQL Server...
Dec 25 07:52:03 slave systemd[1]: Started MySQL Server.
[root@slave ~]# cat /var/log/mysqld.log | grep 'root@localhost:' | awk '{print $11}'
olkzk5HHV:<)
[root@slave ~]# mysql -uroot -p'olkzk5HHV:<)'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.44-48-log

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> alter user user() identified by '1234Qwer!';
Query OK, 0 rows affected (0.00 sec)

mysql> exit
Bye
[root@slave ~]# nano /etc/my.cnf.d/01-base.cnf
-bash: nano: command not found

```
В конфиг-файлах меняем server_id=2 и указываем таблицы из реплицирования (bet.events_on_demand, bet.v_same_event) согласно условия ДЗ.

```


[root@slave ~]# vi /etc/my.cnf.d/01-base.cnf
[root@slave ~]# [root@slave ~]# vi /etc/my.cnf.d/05-binlog.cnf
[root@slave ~]# [root@slave ~]# cat /etc/my.cnf.d/01-base.cnf
[mysqld]
pid-file=/var/run/mysqld/mysqld.pid
log-error=/var/log/mysqld.log
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
symbolic-links=0

server-id = 2
innodb_file_per_table = 1
skip-name-resolve
[root@slave ~]#
[root@slave ~]#
[root@slave ~]# cat /etc/my.cnf.d/05-binlog.cnf
[mysqld]
log-bin = mysql-bin
expire-logs-days = 7
max-binlog-size = 16M
binlog-format = "MIXED"

# GTID replication config
log-slave-updates = On
gtid-mode = On
enforce-gtid-consistency = On

# Эта часть только для слэйва - исключаем репликацию таблиц
replicate-ignore-table=bet.events_on_demand
replicate-ignore-table=bet.v_same_event
[root@slave ~]#
[root@slave ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 3
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> select @@server_id;
+-------------+
| @@server_id |
+-------------+
|           1 |
+-------------+
1 row in set (0.00 sec)

mysql> exit
Bye
[root@slave ~]# systemctl restart mysql
[root@slave ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> select @@server_id;
+-------------+
| @@server_id |
+-------------+
|           2 |
+-------------+
1 row in set (0.00 sec)

mysql> exit
Bye
[root@slave ~]#
[root@slave ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 5
Server version: 5.7.44-48-log Percona Server (GPL), Release 48, Revision 497f936a373

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
```

Импортируем и проверяем данные

```
mysql> source /root/master.sql
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

***

Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 15 rows affected (0.00 sec)
Records: 15  Duplicates: 0  Warnings: 0

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

ERROR 1840 (HY000): @@GLOBAL.GTID_PURGED can only be set when @@GLOBAL.GTID_EXECUTED is empty.
Query OK, 0 rows affected (0.01 sec)

Query OK, 0 rows affected (0.00 sec)
Statement prepared

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)

mysql> show databases like 'bet';
+----------------+
| Database (bet) |
+----------------+
| bet            |
+----------------+
1 row in set (0.00 sec)

mysql> use bet;
Database changed
mysql> show tables;
+---------------+
| Tables_in_bet |
+---------------+
| bookmaker     |
| competition   |
| market        |
| odds          |
| outcome       |
+---------------+
5 rows in set (0.00 sec)

mysql>

```
Стартую репликацию, проверяю статус. С первого раза не запустилось, точнее подключение произошло, а подъем данных нет.
Анализ показал , что во врем импорта данных по непонятной причине не произошло обновление GTID на слейве.
Пришлось остановить репликацию, очистить текущий GTID и установить его на GTID из копии master.sql. После запуска репликации данные полетели.
```

mysql> CHANGE MASTER TO MASTER_HOST = "192.168.57.10", MASTER_PORT = 3306, MASTER_USER = "repl", MASTER_PASSWORD = "!OtusLinux2018", MASTER_AUTO_POSITION = 1;
Query OK, 0 rows affected, 2 warnings (0.00 sec)

mysql> start slave;
Query OK, 0 rows affected (0.00 sec)

mysql> show slave status\G;
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 192.168.57.10
                  Master_User: repl
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000003
          Read_Master_Log_Pos: 119192
               Relay_Log_File: slave-relay-bin.000002
                Relay_Log_Pos: 367
        Relay_Master_Log_File: mysql-bin.000002
             Slave_IO_Running: Yes
            Slave_SQL_Running: No
              Replicate_Do_DB:
          Replicate_Ignore_DB:
           Replicate_Do_Table:
       Replicate_Ignore_Table: bet.events_on_demand,bet.v_same_event
      Replicate_Wild_Do_Table:
  Replicate_Wild_Ignore_Table:
                   Last_Errno: 1007
                   Last_Error: Error 'Can't create database 'bet'; database exists' on query. Default database: 'bet'. Query: 'create database bet'
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 154
              Relay_Log_Space: 120188
              Until_Condition: None
               Until_Log_File:
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File:
           Master_SSL_CA_Path:
              Master_SSL_Cert:
            Master_SSL_Cipher:
               Master_SSL_Key:
        Seconds_Behind_Master: NULL
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 1007
               Last_SQL_Error: Error 'Can't create database 'bet'; database exists' on query. Default database: 'bet'. Query: 'create database bet'
  Replicate_Ignore_Server_Ids:
             Master_Server_Id: 1
                  Master_UUID: 5600620c-ff75-11f1-9d14-5254004d77d3
             Master_Info_File: /var/lib/mysql/master.info
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
      Slave_SQL_Running_State:
           Master_Retry_Count: 86400
                  Master_Bind:
      Last_IO_Error_Timestamp:
     Last_SQL_Error_Timestamp: 261224 10:32:09
               Master_SSL_Crl:
           Master_SSL_Crlpath:
           Retrieved_Gtid_Set: 5600620c-ff75-11f1-9d14-5254004d77d3:1-38
            Executed_Gtid_Set: 6ff9c817-ff7b-11f1-aa8e-5254004d77d3:1
                Auto_Position: 1
         Replicate_Rewrite_DB:
                 Channel_Name:
           Master_TLS_Version:
1 row in set (0.00 sec)

ERROR:
No query specified

mysql> select * from boolmaker;
ERROR 1146 (42S02): Table 'bet.boolmaker' doesn't exist
mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
4 rows in set (0.00 sec)

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
4 rows in set (0.00 sec)

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
4 rows in set (0.01 sec)

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
4 rows in set (0.00 sec)

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
4 rows in set (0.00 sec)


mysql> STOP SLAVE;
Query OK, 0 rows affected (0.00 sec)

mysql> set global gtid_purged='5600620c-ff75-11f1-9d14-5254004d77d3:1-38';
ERROR 1840 (HY000): @@GLOBAL.GTID_PURGED can only be set when @@GLOBAL.GTID_EXECUTED is empty.
mysql> select @@GLOBAL.GTID_EXECUTED;
+----------------------------------------+
| @@GLOBAL.GTID_EXECUTED                 |
+----------------------------------------+
| 6ff9c817-ff7b-11f1-aa8e-5254004d77d3:1 |
+----------------------------------------+
1 row in set (0.00 sec)

mysql> reset master;
Query OK, 0 rows affected (0.00 sec)

mysql> set global gtid_purged='5600620c-ff75-11f1-9d14-5254004d77d3:1-38';
Query OK, 0 rows affected (0.00 sec)

mysql> start slave;
Query OK, 0 rows affected (0.00 sec)

mysql> show slave status\G;
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 192.168.57.10
                  Master_User: repl
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000003
          Read_Master_Log_Pos: 119785
               Relay_Log_File: slave-relay-bin.000004
                Relay_Log_Pos: 454
        Relay_Master_Log_File: mysql-bin.000003
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
              Replicate_Do_DB:
          Replicate_Ignore_DB:
           Replicate_Do_Table:
       Replicate_Ignore_Table: bet.events_on_demand,bet.v_same_event
      Replicate_Wild_Do_Table:
  Replicate_Wild_Ignore_Table:
                   Last_Errno: 0
                   Last_Error:
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 119785
              Relay_Log_Space: 120505
              Until_Condition: None
               Until_Log_File:
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File:
           Master_SSL_CA_Path:
              Master_SSL_Cert:
            Master_SSL_Cipher:
               Master_SSL_Key:
        Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 0
               Last_SQL_Error:
  Replicate_Ignore_Server_Ids:
             Master_Server_Id: 1
                  Master_UUID: 5600620c-ff75-11f1-9d14-5254004d77d3
             Master_Info_File: /var/lib/mysql/master.info
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
      Slave_SQL_Running_State: Slave has read all relay log; waiting for more updates
           Master_Retry_Count: 86400
                  Master_Bind:
      Last_IO_Error_Timestamp:
     Last_SQL_Error_Timestamp:
               Master_SSL_Crl:
           Master_SSL_Crlpath:
           Retrieved_Gtid_Set: 5600620c-ff75-11f1-9d14-5254004d77d3:1-40
            Executed_Gtid_Set: 5600620c-ff75-11f1-9d14-5254004d77d3:1-40
                Auto_Position: 1
         Replicate_Rewrite_DB:
                 Channel_Name:
           Master_TLS_Version:
1 row in set (0.00 sec)

ERROR:
No query specified

mysql> select * from bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
|  1 | xbet           |
|  7 | xbet!          |
+----+----------------+
6 rows in set (0.00 sec)

mysql> exit
Bye
[root@slave ~]# ls
123  anaconda-ks.cfg  master.sql  original-ks.cfg
[root@slave ~]# cd /var/lib/mysql
[root@slave mysql]# ls
auto.cnf         ib_buffer_pool  mysql               private_key.pem         slave-relay-bin.000004
bet              ibdata1         mysql-bin.000001    public_key.pem          slave-relay-bin.index
ca-key.pem       ib_logfile0     mysql-bin.index     relay-log.info          slave-slow.log
ca.pem           ib_logfile1     mysql.sock          server-cert.pem         sys
client-cert.pem  ibtmp1          mysql.sock.lock     server-key.pem          xb_doublewrite
client-key.pem   master.info     performance_schema  slave-relay-bin.000003
[root@slave mysql]#  mysqlbinlog /var/lib/mysql/mysql-bin.000001 | less
[root@slave mysql]#

```
Скриншот бинлога
<img width="902" height="852" alt="image" src="https://github.com/user-attachments/assets/6af5c99b-9d04-44a7-bd32-16d8e5ef3efe" />




[percona]: https://docs.percona.com/percona-server/5.7/installation/yum_repo.html#installing-from-the-percona-yum-repository
