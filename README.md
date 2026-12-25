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

[percona]: https://docs.percona.com/percona-server/5.7/installation/yum_repo.html#installing-from-the-percona-yum-repository
