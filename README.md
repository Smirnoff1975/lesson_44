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
```
E:\Vagrant\mysql>vagrant ssh master
[vagrant@master ~]$
[vagrant@master ~]$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.0.2.15/24 fd17:625c:f037:2:5054:ff:fe4d:77d3/64 fe80::5054:ff:fe4d:77d3/64
eth1             UP             192.168.57.10/24 fe80::a00:27ff:fe8d:2af0/64
[vagrant@master ~]$ ping mail.ru
PING mail.ru (185.180.201.1) 56(84) bytes of data.
64 bytes from mail.ru (185.180.201.1): icmp_seq=1 ttl=64 time=133 ms
^C
--- mail.ru ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 133.704/133.704/133.704/0.000 ms
[vagrant@master ~]$
[vagrant@master ~]$ mysql
-bash: mysql: command not found
[vagrant@master ~]$ cd /var/lib/mysql
-bash: cd: /var/lib/mysql: No such file or directory
[vagrant@master ~]$ yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
Loaded plugins: fastestmirror
You need to be root to perform this command.
[vagrant@master ~]$ sudo -i
[root@master ~]# yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
Loaded plugins: fastestmirror
percona-release-latest.noarch.rpm                                                     |  29 kB  00:00:00
Examining /var/tmp/yum-root-ufaUdu/percona-release-latest.noarch.rpm: percona-release-1.0-34.noarch
Marking /var/tmp/yum-root-ufaUdu/percona-release-latest.noarch.rpm to be installed
Resolving Dependencies
--> Running transaction check
---> Package percona-release.noarch 0:1.0-34 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

============================================================================================================= Package                   Arch             Version           Repository                                Size
=============================================================================================================Installing:
 percona-release           noarch           1.0-34            /percona-release-latest.noarch            54 k

Transaction Summary
=============================================================================================================Install  1 Package

Total size: 54 k
Installed size: 54 k
Is this ok [y/d/N]: y
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : percona-release-1.0-34.noarch                                                             1/1
* Enabling the Percona Release repository
<*> All done!
* Enabling the Percona Telemetry repository
<*> All done!
The percona-release package now contains a percona-release script that can enable additional repositories for our newer products.

Note: currently there are no repositories that contain Percona products or distributions enabled. We recommend you to enable Percona Distribution repositories instead of individual product repositories, because with the Distribution you will get not only the database itself but also a set of other componets that will help you work with your database.

For example, to enable the Percona Distribution for MySQL 8.0 repository use:

  percona-release setup pdps8.0

Note: To avoid conflicts with older product versions, the percona-release setup command may disable our original repository for some products.

For more information, please visit:
  https://docs.percona.com/percona-software-repositories/percona-release.html

  Verifying  : percona-release-1.0-34.noarch                                                             1/1

Installed:
  percona-release.noarch 0:1.0-34

Complete!
[root@master ~]# yum install Percona-Server-server-57 -y
Loaded plugins: fastestmirror
Determining fastest mirrors
Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=vag error was14: curl#6 - "Could not resolve host: mirrorlist.centos.org; Unknown error"


 One of the configured repositories failed (Unknown),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=<repoid> ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable <repoid>
        or
            subscription-manager repos --disable=<repoid>

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=<repoid>.skip_if_unavailable=true

Cannot find a valid baseurl for repo: base/7/x86_64
[root@master ~]# percona-release setup ps57
* Disabling all Percona Repositories
* Enabling the Percona Server for MySQL 5.7 repository
* Enabling the Percona XtraBackup 2.4 repository
<*> All done!
[root@master ~]# yum list | grep 5.7.38-41.1
Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=vag error was14: curl#6 - "Could not resolve host: mirrorlist.centos.org; Unknown error"


 One of the configured repositories failed (Unknown),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=<repoid> ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable <repoid>
        or
            subscription-manager repos --disable=<repoid>

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=<repoid>.skip_if_unavailable=true

Cannot find a valid baseurl for repo: base/7/x86_64
[root@master ~]# yum list
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=vag error was14: curl#6 - "Could not resolve host: mirrorlist.centos.org; Unknown error"


 One of the configured repositories failed (Unknown),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=<repoid> ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable <repoid>
        or
            subscription-manager repos --disable=<repoid>

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=<repoid>.skip_if_unavailable=true

Cannot find a valid baseurl for repo: base/7/x86_64
[root@master ~]# ping centos.org
PING centos.org (81.171.33.202) 56(84) bytes of data.
64 bytes from ip-81.171.33.202.centos.org (81.171.33.202): icmp_seq=1 ttl=64 time=142 ms
64 bytes from ip-81.171.33.202.centos.org (81.171.33.202): icmp_seq=2 ttl=64 time=142 ms
64 bytes from ip-81.171.33.202.centos.org (81.171.33.202): icmp_seq=3 ttl=64 time=142 ms
^C
--- centos.org ping statistics ---
4 packets transmitted, 3 received, 25% packet loss, time 3028ms
rtt min/avg/max/mdev = 142.400/142.552/142.693/0.119 ms
[root@master ~]# yum install Percona-Server-server-57
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=vag error was14: curl#6 - "Could not resolve host: mirrorlist.centos.org; Unknown error"


 One of the configured repositories failed (Unknown),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=<repoid> ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable <repoid>
        or
            subscription-manager repos --disable=<repoid>

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=<repoid>.skip_if_unavailable=true

Cannot find a valid baseurl for repo: base/7/x86_64
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]#
[root@master ~]# yum install
dhat/0.1-6/percona-release-0.1-6.noarch.rp
m -yLoaded plugins: fastestmirror
Error: Need to pass a list of pkgs to install
 Mini usage:

install PACKAGE...

Install a package or packages on your system

aliases: install-n, install-na, install-nevra
[root@master ~]# http://www.percona.com/downloads/percona-release/redhat/0.1-6/percona-release-0.1-6.noarch.rp
-bash: http://www.percona.com/downloads/percona-release/redhat/0.1-6/percona-release-0.1-6.noarch.rp: No such file or directory
[root@master ~]# m -y^C
[root@master ~]# ^C
[root@master ~]# ^C
[root@master ~]# yum install http://www.percona.com/downloads/percona-release/redhat/0.1-6/percona-release-0.1-6.noarch.rpm -y
Loaded plugins: fastestmirror
Cannot open: http://www.percona.com/downloads/percona-release/redhat/0.1-6/percona-release-0.1-6.noarch.rpm. Skipping.
Error: Nothing to do
[root@master ~]# cd /etc
[root@master etc]# ls
adjtime                  environment  ld.so.conf.d       popt.d            sestatus.conf
aliases                  ethertypes   libaudit.conf      postfix           shadow
aliases.db               exports      libnl              ppp               shadow-
alternatives             exports.d    libuser.conf       prelink.conf.d    shells
anacrontab               filesystems  locale.conf        printcap          skel
audisp                   firewalld    localtime          profile           ssh
audit                    fstab        login.defs         profile.d         ssl
bash_completion.d        fuse.conf    logrotate.conf     protocols         statetab
bashrc                   gcrypt       logrotate.d        python            statetab.d
binfmt.d                 gnupg        machine-id         qemu-ga           subgid
centos-release           GREP_COLORS  magic              rc0.d             subuid
centos-release-upstream  groff        man_db.conf        rc1.d             sudo.conf
chkconfig.d              group        mke2fs.conf        rc2.d             sudoers
chrony.conf              group-       modprobe.d         rc3.d             sudoers.d
chrony.keys              grub2.cfg    modules-load.d     rc4.d             sudo-ldap.conf
cifs-utils               grub.d       motd               rc5.d             sysconfig
cron.d                   gshadow      mtab               rc6.d             sysctl.conf
cron.daily               gshadow-     my.cnf             rc.d              sysctl.d
cron.deny                gss          my.cnf.d           rc.local          systemd
cron.hourly              gssproxy     netconfig          redhat-release    system-release
cron.monthly             host.conf    NetworkManager     request-key.conf  system-release-cpe
crontab                  hostname     networks           request-key.d     tcsd.conf
cron.weekly              hosts        nfs.conf           resolv.conf       terminfo
crypttab                 hosts.allow  nfsmount.conf      rpc               tmpfiles.d
csh.cshrc                hosts.deny   nsswitch.conf      rpm               tuned
csh.login                idmapd.conf  nsswitch.conf.bak  rsyncd.conf       udev
dbus-1                   init.d       openldap           rsyslog.conf      vconsole.conf
default                  inittab      opt                rsyslog.d         virc
depmod.d                 inputrc      os-release         rwtab             vmware-tools
dhcp                     iproute2     pam.d              rwtab.d           wpa_supplicant
DIR_COLORS               issue        passwd             samba             X11
DIR_COLORS.256color      issue.net    passwd-            sasl2             xdg
DIR_COLORS.lightbgcolor  krb5.conf    pkcs11             securetty         xinetd.d
dracut.conf              krb5.conf.d  pki                security          yum
dracut.conf.d            ld.so.cache  pm                 selinux           yum.conf
e2fsck.conf              ld.so.conf   polkit-1           services          yum.repos.d
[root@master etc]# cat yum.
yum.conf     yum.repos.d/
[root@master etc]# cat yum.
yum.conf     yum.repos.d/
[root@master etc]# cat yum.conf
[main]
cachedir=/var/cache/yum/$basearch/$releasever
keepcache=0
debuglevel=2
logfile=/var/log/yum.log
exactarch=1
obsoletes=1
gpgcheck=1
plugins=1
installonly_limit=5
bugtracker_url=http://bugs.centos.org/set_project.php?project_id=23&ref=http://bugs.centos.org/bug_report_page.php?category=yum
distroverpkg=centos-release


#  This is the default, if you make this bigger yum won't see if the metadata
# is newer on the remote and so you'll "gain" the bandwidth of not having to
# download the new metadata and "pay" for it by yum not having correct
# information.
#  It is esp. important, to have correct metadata, for distributions like
# Fedora which don't keep old packages around. If you don't like this checking
# interupting your command line usage, it's much better to have something
# manually check the metadata once an hour (yum-updatesd will do this).
# metadata_expire=90m

# PUT YOUR REPOS HERE OR IN separate files named file.repo
# in /etc/yum.repos.d
[root@master etc]# cd yum
[root@master yum]# ls
fssnap.d  pluginconf.d  protected.d  vars  version-groups.conf
[root@master yum]# cd /etc/yum
yum/         yum.repos.d/
[root@master yum]# cd /etc/yum.repos.d/
[root@master yum.repos.d]# ls
CentOS-Base.repo       CentOS-fasttrack.repo  CentOS-Vault.repo          percona-ps-57-release.repo
CentOS-CR.repo         CentOS-Media.repo      CentOS-x86_64-kernel.repo  percona-pxb-24-release.repo
CentOS-Debuginfo.repo  CentOS-Sources.repo    percona-prel-release.repo  percona-telemetry-release.repo
[root@master yum.repos.d]# cat CentOS-Base.repo
# CentOS-Base.repo
#
# The mirror system uses the connecting IP address of the client and the
# update status of each mirror to pick mirrors that are updated to and
# geographically close to the client.  You should use this for CentOS updates
# unless you are manually picking other mirrors.
#
# If the mirrorlist= does not work for you, as a fall back you can try the
# remarked out baseurl= line instead.
#
#

[base]
name=CentOS-$releasever - Base
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=os&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#released updates
[updates]
name=CentOS-$releasever - Updates
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=updates&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/updates/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#additional packages that may be useful
[extras]
name=CentOS-$releasever - Extras
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=extras&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/extras/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#additional packages that extend functionality of existing packages
[centosplus]
name=CentOS-$releasever - Plus
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=centosplus&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/centosplus/$basearch/
gpgcheck=1
enabled=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[root@master yum.repos.d]# ls
CentOS-Base.repo       CentOS-fasttrack.repo  CentOS-Vault.repo          percona-ps-57-release.repo
CentOS-CR.repo         CentOS-Media.repo      CentOS-x86_64-kernel.repo  percona-pxb-24-release.repo
CentOS-Debuginfo.repo  CentOS-Sources.repo    percona-prel-release.repo  percona-telemetry-release.repo
[root@master yum.repos.d]# cat percona-prel-release.repo
#
# This repo is managed by "percona-release" utility, do not edit!
#
[prel-release-noarch]
name = Percona Release release/noarch YUM repository
baseurl = http://repo.percona.com/prel/yum/release/$releasever/RPMS/noarch
enabled = 1
gpgcheck = 1
gpgkey = file:///etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY

[root@master yum.repos.d]# ls /etc/pki
CA  ca-trust  java  nssdb  nss-legacy  rpm-gpg  rsyslog  tls
[root@master yum.repos.d]# ls /etc/pki/rpm-gpg/
PERCONA-PACKAGING-KEY  RPM-GPG-KEY-CentOS-Debug-7    RPM-GPG-KEY-Percona
RPM-GPG-KEY-CentOS-7   RPM-GPG-KEY-CentOS-Testing-7
[root@master yum.repos.d]# man yum
[root@master yum.repos.d]# [root@master yum.repos.d]# sudo sed -i 's/mirror.centos.org/vault.centos.org/g' /eoc/yum.repos.d/CentOS-*.rep
[root@master yum.repos.d]# sudo sed -i 's|^#baseurl=http://baseurl=http://|baseurl=http://|g' /etc/yum.repos.d/CentOS-*.repo
[root@master yum.repos.d]# sudo sed -i 's|^#baseurl=http://vault|baseurl=http://vault|g' /etc/yum.repos.d/CentOS-*.repo
[root@master yum.repos.d]# sudo sed -i 's|^mirrorlist=http|#mirrorlist=http|g' /etc/yum.repos.d/CentOS-*.repo[root@master yum.repos.d]# sudo yum clean all && sudo yum makecache
Loaded plugins: fastestmirror
Cleaning repos: base extras prel-release-noarch ps-57-release-x86_64 pxb-24-release-x86_64
              : telemetry-release-x86_64 updates
Cleaning up list of fastest mirrors
Loaded plugins: fastestmirror
Determining fastest mirrors
base                                                                                  | 3.6 kB  00:00:00
extras                                                                                | 2.9 kB  00:00:00
prel-release-noarch                                                                   | 3.0 kB  00:00:00
ps-57-release-x86_64                                                                  | 2.9 kB  00:00:00
pxb-24-release-x86_64                                                                 | 2.9 kB  00:00:00
telemetry-release-x86_64                                                              | 2.9 kB  00:00:00
updates                                                                               | 2.9 kB  00:00:00
(1/22): base/7/x86_64/group_gz                                                        | 153 kB  00:00:00
(2/22): base/7/x86_64/filelists_db                                                    | 7.2 MB  00:00:01
(3/22): base/7/x86_64/other_db                                                        | 2.6 MB  00:00:00
(4/22): extras/7/x86_64/primary_db                                                    | 253 kB  00:00:00
(5/22): extras/7/x86_64/other_db                                                      | 154 kB  00:00:00
(6/22): base/7/x86_64/primary_db                                                      | 6.1 MB  00:00:01
(7/22): prel-release-noarch/7/filelists_db                                            | 2.5 kB  00:00:00
(8/22): prel-release-noarch/7/primary_db                                              | 5.2 kB  00:00:00
(9/22): extras/7/x86_64/filelists_db                                                  | 305 kB  00:00:00
(10/22): prel-release-noarch/7/other_db                                               | 2.9 kB  00:00:00
(11/22): ps-57-release-x86_64/7/primary_db                                            | 112 kB  00:00:00
(12/22): pxb-24-release-x86_64/7/primary_db                                           |  17 kB  00:00:00
(13/22): pxb-24-release-x86_64/7/other_db                                             | 6.5 kB  00:00:00
(14/22): telemetry-release-x86_64/7/primary_db                                        | 1.1 kB  00:00:00
(15/22): telemetry-release-x86_64/7/other_db                                          |  573 B  00:00:00
(16/22): telemetry-release-x86_64/7/filelists_db                                      |  593 B  00:00:00
(17/22): pxb-24-release-x86_64/7/filelists_db                                         | 239 kB  00:00:00
(18/22): ps-57-release-x86_64/7/other_db                                              | 314 kB  00:00:00
(19/22): ps-57-release-x86_64/7/filelists_db                                          | 1.5 MB  00:00:01
(20/22): updates/7/x86_64/filelists_db                                                |  15 MB  00:00:02
(21/22): updates/7/x86_64/other_db                                                    | 1.6 MB  00:00:00
(22/22): updates/7/x86_64/primary_db                                                  |  27 MB  00:00:05
Metadata Cache Created
[root@master yum.repos.d]# yum list | grep 5.7.38-41.1
[root@master yum.repos.d]# yum list | grep Per
Percona-Server-57-debuginfo.x86_64          5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-client-57.x86_64             5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-devel-57.x86_64              5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-rocksdb-57.x86_64            5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-server-57.x86_64             5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-shared-57.x86_64             5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-shared-compat-57.x86_64      5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-test-57.x86_64               5.7.44-48.1.el7            ps-57-release-x86_64
Percona-Server-tokudb-57.x86_64             5.7.44-48.1.el7            ps-57-release-x86_64
perl-File-Find-Rule-Perl.noarch             1.13-2.el7                 base
perl-Perl-Critic.noarch                     1.118-5.el7                base
perl-Perl-Critic-More.noarch                1.000-9.el7                base
perl-Perl-MinimumVersion.noarch             1.32-2.el7                 base
perl-Perl-OSType.noarch                     1.003-3.el7                base
perl-Perl4-CoreLibs.noarch                  0.003-7.el7                base
perl-Pod-Perldoc.noarch                     3.20-4.el7                 base
perl-Probe-Perl.noarch                      0.02-3.el7                 base
perl-Test-Perl-Critic.noarch                1.02-10.el7                base
perl-Test-Perl-Critic-Policy.noarch         1.118-5.el7                base
[root@master yum.repos.d]# yum install Percona-Server-server-57
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
Resolving Dependencies
--> Running transaction check
---> Package Percona-Server-server-57.x86_64 0:5.7.44-48.1.el7 will be installed
--> Processing Dependency: Percona-Server-shared-57 for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: Percona-Server-client-57 for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: /usr/bin/perl for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: libaio.so.1(LIBAIO_0.4)(64bit) for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: libaio.so.1(LIBAIO_0.1)(64bit) for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: net-tools for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Processing Dependency: libaio.so.1()(64bit) for package: Percona-Server-server-57-5.7.44-48.1.el7.x86_64
--> Running transaction check
---> Package Percona-Server-client-57.x86_64 0:5.7.44-48.1.el7 will be installed
---> Package Percona-Server-shared-57.x86_64 0:5.7.44-48.1.el7 will be installed
--> Processing Dependency: Percona-Server-shared-compat-57 for package: Percona-Server-shared-57-5.7.44-48.1.el7.x86_64
---> Package libaio.x86_64 0:0.3.109-13.el7 will be installed
---> Package net-tools.x86_64 0:2.0-0.25.20131004git.el7 will be installed
---> Package perl.x86_64 4:5.16.3-299.el7_9 will be installed
--> Processing Dependency: perl-libs = 4:5.16.3-299.el7_9 for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Socket) >= 1.3 for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Scalar::Util) >= 1.10 for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl-macros for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl-libs for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(threads::shared) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(threads) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(constant) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Time::Local) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Time::HiRes) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Storable) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Socket) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Scalar::Util) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Pod::Simple::XHTML) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Pod::Simple::Search) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Getopt::Long) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Filter::Util::Call) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(File::Temp) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(File::Spec::Unix) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(File::Spec::Functions) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(File::Spec) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(File::Path) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Exporter) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Cwd) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: perl(Carp) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Processing Dependency: libperl.so()(64bit) for package: 4:perl-5.16.3-299.el7_9.x86_64
--> Running transaction check
---> Package Percona-Server-shared-compat-57.x86_64 0:5.7.44-48.1.el7 will be obsoleting
---> Package mariadb-libs.x86_64 1:5.5.65-1.el7 will be obsoleted
---> Package perl-Carp.noarch 0:1.26-244.el7 will be installed
---> Package perl-Exporter.noarch 0:5.68-3.el7 will be installed
---> Package perl-File-Path.noarch 0:2.09-2.el7 will be installed
---> Package perl-File-Temp.noarch 0:0.23.01-3.el7 will be installed
---> Package perl-Filter.x86_64 0:1.49-3.el7 will be installed
---> Package perl-Getopt-Long.noarch 0:2.40-3.el7 will be installed
--> Processing Dependency: perl(Pod::Usage) >= 1.14 for package: perl-Getopt-Long-2.40-3.el7.noarch
--> Processing Dependency: perl(Text::ParseWords) for package: perl-Getopt-Long-2.40-3.el7.noarch
---> Package perl-PathTools.x86_64 0:3.40-5.el7 will be installed
---> Package perl-Pod-Simple.noarch 1:3.28-4.el7 will be installed
--> Processing Dependency: perl(Pod::Escapes) >= 1.04 for package: 1:perl-Pod-Simple-3.28-4.el7.noarch
--> Processing Dependency: perl(Encode) for package: 1:perl-Pod-Simple-3.28-4.el7.noarch
---> Package perl-Scalar-List-Utils.x86_64 0:1.27-248.el7 will be installed
---> Package perl-Socket.x86_64 0:2.010-5.el7 will be installed
---> Package perl-Storable.x86_64 0:2.45-3.el7 will be installed
---> Package perl-Time-HiRes.x86_64 4:1.9725-3.el7 will be installed
---> Package perl-Time-Local.noarch 0:1.2300-2.el7 will be installed
---> Package perl-constant.noarch 0:1.27-2.el7 will be installed
---> Package perl-libs.x86_64 4:5.16.3-299.el7_9 will be installed
---> Package perl-macros.x86_64 4:5.16.3-299.el7_9 will be installed
---> Package perl-threads.x86_64 0:1.87-4.el7 will be installed
---> Package perl-threads-shared.x86_64 0:1.43-6.el7 will be installed
--> Running transaction check
---> Package perl-Encode.x86_64 0:2.51-7.el7 will be installed
---> Package perl-Pod-Escapes.noarch 1:1.04-299.el7_9 will be installed
---> Package perl-Pod-Usage.noarch 0:1.63-3.el7 will be installed
--> Processing Dependency: perl(Pod::Text) >= 3.15 for package: perl-Pod-Usage-1.63-3.el7.noarch
--> Processing Dependency: perl-Pod-Perldoc for package: perl-Pod-Usage-1.63-3.el7.noarch
---> Package perl-Text-ParseWords.noarch 0:3.29-4.el7 will be installed
--> Running transaction check
---> Package perl-Pod-Perldoc.noarch 0:3.20-4.el7 will be installed
--> Processing Dependency: perl(parent) for package: perl-Pod-Perldoc-3.20-4.el7.noarch
--> Processing Dependency: perl(HTTP::Tiny) for package: perl-Pod-Perldoc-3.20-4.el7.noarch
---> Package perl-podlators.noarch 0:2.5.1-3.el7 will be installed
--> Running transaction check
---> Package perl-HTTP-Tiny.noarch 0:0.033-3.el7 will be installed
---> Package perl-parent.noarch 1:0.225-244.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

============================================================================================================= Package                             Arch       Version                       Repository                Size
=============================================================================================================Installing:
 Percona-Server-server-57            x86_64     5.7.44-48.1.el7               ps-57-release-x86_64      40 M
 Percona-Server-shared-compat-57     x86_64     5.7.44-48.1.el7               ps-57-release-x86_64     1.2 M
     replacing  mariadb-libs.x86_64 1:5.5.65-1.el7
Installing for dependencies:
 Percona-Server-client-57            x86_64     5.7.44-48.1.el7               ps-57-release-x86_64     7.7 M
 Percona-Server-shared-57            x86_64     5.7.44-48.1.el7               ps-57-release-x86_64     806 k
 libaio                              x86_64     0.3.109-13.el7                base                      24 k
 net-tools                           x86_64     2.0-0.25.20131004git.el7      base                     306 k
 perl                                x86_64     4:5.16.3-299.el7_9            updates                  8.0 M
 perl-Carp                           noarch     1.26-244.el7                  base                      19 k
 perl-Encode                         x86_64     2.51-7.el7                    base                     1.5 M
 perl-Exporter                       noarch     5.68-3.el7                    base                      28 k
 perl-File-Path                      noarch     2.09-2.el7                    base                      26 k
 perl-File-Temp                      noarch     0.23.01-3.el7                 base                      56 k
 perl-Filter                         x86_64     1.49-3.el7                    base                      76 k
 perl-Getopt-Long                    noarch     2.40-3.el7                    base                      56 k
 perl-HTTP-Tiny                      noarch     0.033-3.el7                   base                      38 k
 perl-PathTools                      x86_64     3.40-5.el7                    base                      82 k
 perl-Pod-Escapes                    noarch     1:1.04-299.el7_9              updates                   52 k
 perl-Pod-Perldoc                    noarch     3.20-4.el7                    base                      87 k
 perl-Pod-Simple                     noarch     1:3.28-4.el7                  base                     216 k
 perl-Pod-Usage                      noarch     1.63-3.el7                    base                      27 k
 perl-Scalar-List-Utils              x86_64     1.27-248.el7                  base                      36 k
 perl-Socket                         x86_64     2.010-5.el7                   base                      49 k
 perl-Storable                       x86_64     2.45-3.el7                    base                      77 k
 perl-Text-ParseWords                noarch     3.29-4.el7                    base                      14 k
 perl-Time-HiRes                     x86_64     4:1.9725-3.el7                base                      45 k
 perl-Time-Local                     noarch     1.2300-2.el7                  base                      24 k
 perl-constant                       noarch     1.27-2.el7                    base                      19 k
 perl-libs                           x86_64     4:5.16.3-299.el7_9            updates                  690 k
 perl-macros                         x86_64     4:5.16.3-299.el7_9            updates                   44 k
 perl-parent                         noarch     1:0.225-244.el7               base                      12 k
 perl-podlators                      noarch     2.5.1-3.el7                   base                     112 k
 perl-threads                        x86_64     1.87-4.el7                    base                      49 k
 perl-threads-shared                 x86_64     1.43-6.el7                    base                      39 k

Transaction Summary
=============================================================================================================Install  2 Packages (+31 Dependent packages)

Total download size: 62 M
Is this ok [y/d/N]: y
Downloading packages:
warning: /var/cache/yum/x86_64/7/ps-57-release-x86_64/packages/Percona-Server-client-57-5.7.44-48.1.el7.x86_64.rpm: Header V4 RSA/SHA256 Signature, key ID 8507efa5: NOKEY
Public key for Percona-Server-client-57-5.7.44-48.1.el7.x86_64.rpm is not installed
(1/33): Percona-Server-client-57-5.7.44-48.1.el7.x86_64.rpm                           | 7.7 MB  00:00:01
(2/33): Percona-Server-shared-57-5.7.44-48.1.el7.x86_64.rpm                           | 806 kB  00:00:00
(3/33): Percona-Server-shared-compat-57-5.7.44-48.1.el7.x86_64.rpm                    | 1.2 MB  00:00:00
warning: /var/cache/yum/x86_64/7/base/packages/libaio-0.3.109-13.el7.x86_64.rpm: Header V3 RSA/SHA256 Signature, key ID f4a80eb5: NOKEY
Public key for libaio-0.3.109-13.el7.x86_64.rpm is not installed
(4/33): libaio-0.3.109-13.el7.x86_64.rpm                                              |  24 kB  00:00:00
(5/33): net-tools-2.0-0.25.20131004git.el7.x86_64.rpm                                 | 306 kB  00:00:00
(6/33): perl-Carp-1.26-244.el7.noarch.rpm                                             |  19 kB  00:00:00
(7/33): perl-Exporter-5.68-3.el7.noarch.rpm                                           |  28 kB  00:00:00
(8/33): perl-Encode-2.51-7.el7.x86_64.rpm                                             | 1.5 MB  00:00:00
(9/33): perl-File-Path-2.09-2.el7.noarch.rpm                                          |  26 kB  00:00:00
(10/33): perl-File-Temp-0.23.01-3.el7.noarch.rpm                                      |  56 kB  00:00:00
(11/33): perl-Filter-1.49-3.el7.x86_64.rpm                                            |  76 kB  00:00:00
(12/33): perl-Getopt-Long-2.40-3.el7.noarch.rpm                                       |  56 kB  00:00:00
(13/33): perl-PathTools-3.40-5.el7.x86_64.rpm                                         |  82 kB  00:00:00
(14/33): perl-Pod-Perldoc-3.20-4.el7.noarch.rpm                                       |  87 kB  00:00:00
(15/33): perl-HTTP-Tiny-0.033-3.el7.noarch.rpm                                        |  38 kB  00:00:00
(16/33): perl-Pod-Usage-1.63-3.el7.noarch.rpm                                         |  27 kB  00:00:00
Public key for perl-5.16.3-299.el7_9.x86_64.rpm is not installed
(17/33): perl-5.16.3-299.el7_9.x86_64.rpm                                             | 8.0 MB  00:00:01
(18/33): perl-Pod-Simple-3.28-4.el7.noarch.rpm                                        | 216 kB  00:00:00
(19/33): perl-Scalar-List-Utils-1.27-248.el7.x86_64.rpm                               |  36 kB  00:00:00
(20/33): perl-Socket-2.010-5.el7.x86_64.rpm                                           |  49 kB  00:00:00
(21/33): perl-Storable-2.45-3.el7.x86_64.rpm                                          |  77 kB  00:00:00
(22/33): perl-Text-ParseWords-3.29-4.el7.noarch.rpm                                   |  14 kB  00:00:00
(23/33): perl-Time-HiRes-1.9725-3.el7.x86_64.rpm                                      |  45 kB  00:00:00
(24/33): perl-Time-Local-1.2300-2.el7.noarch.rpm                                      |  24 kB  00:00:00
(25/33): perl-constant-1.27-2.el7.noarch.rpm                                          |  19 kB  00:00:00
(26/33): perl-libs-5.16.3-299.el7_9.x86_64.rpm                                        | 690 kB  00:00:00
(27/33): perl-macros-5.16.3-299.el7_9.x86_64.rpm                                      |  44 kB  00:00:00
(28/33): perl-parent-0.225-244.el7.noarch.rpm                                         |  12 kB  00:00:00
(29/33): perl-podlators-2.5.1-3.el7.noarch.rpm                                        | 112 kB  00:00:00
(30/33): perl-threads-1.87-4.el7.x86_64.rpm                                           |  49 kB  00:00:00
(31/33): perl-threads-shared-1.43-6.el7.x86_64.rpm                                    |  39 kB  00:00:00
(32/33): perl-Pod-Escapes-1.04-299.el7_9.noarch.rpm                                   |  52 kB  00:00:05
(33/33): Percona-Server-server-57-5.7.44-48.1.el7.x86_64.rpm                          |  40 MB  00:00:13
-------------------------------------------------------------------------------------------------------------Total                                                                        4.4 MB/s |  62 MB  00:00:13
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Importing GPG key 0xF4A80EB5:
 Userid     : "CentOS-7 Key (CentOS 7 Official Signing Key) <security@centos.org>"
 Fingerprint: 6341 ab27 53d7 8a78 a7c2 7bb1 24c6 a8a7 f4a8 0eb5
 Package    : centos-release-7-8.2003.0.el7.centos.x86_64 (@anaconda)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Is this ok [y/N]: y
Retrieving key from file:///etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY
Importing GPG key 0x8507EFA5:
 Userid     : "Percona MySQL Development Team (Packaging key) <mysql-dev@percona.com>"
 Fingerprint: 4d1b b29d 63d9 8e42 2b21 13b1 9334 a25f 8507 efa5
 Package    : percona-release-1.0-34.noarch (@/percona-release-latest.noarch)
 From       : /etc/pki/rpm-gpg/PERCONA-PACKAGING-KEY
Is this ok [y/N]: y
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : 1:perl-parent-0.225-244.el7.noarch                                                       1/34
  Installing : perl-HTTP-Tiny-0.033-3.el7.noarch                                                        2/34
  Installing : perl-podlators-2.5.1-3.el7.noarch                                                        3/34
  Installing : perl-Pod-Perldoc-3.20-4.el7.noarch                                                       4/34
  Installing : 1:perl-Pod-Escapes-1.04-299.el7_9.noarch                                                 5/34
  Installing : perl-Text-ParseWords-3.29-4.el7.noarch                                                   6/34
  Installing : perl-Encode-2.51-7.el7.x86_64                                                            7/34
  Installing : perl-Pod-Usage-1.63-3.el7.noarch                                                         8/34
  Installing : 4:perl-macros-5.16.3-299.el7_9.x86_64                                                    9/34
  Installing : perl-Storable-2.45-3.el7.x86_64                                                         10/34
  Installing : perl-Exporter-5.68-3.el7.noarch                                                         11/34
  Installing : perl-constant-1.27-2.el7.noarch                                                         12/34
  Installing : perl-Socket-2.010-5.el7.x86_64                                                          13/34
  Installing : perl-Time-Local-1.2300-2.el7.noarch                                                     14/34
  Installing : perl-Carp-1.26-244.el7.noarch                                                           15/34
  Installing : 4:perl-Time-HiRes-1.9725-3.el7.x86_64                                                   16/34
  Installing : perl-PathTools-3.40-5.el7.x86_64                                                        17/34
  Installing : perl-Scalar-List-Utils-1.27-248.el7.x86_64                                              18/34
  Installing : 1:perl-Pod-Simple-3.28-4.el7.noarch                                                     19/34
  Installing : perl-File-Temp-0.23.01-3.el7.noarch                                                     20/34
  Installing : perl-File-Path-2.09-2.el7.noarch                                                        21/34
  Installing : perl-threads-shared-1.43-6.el7.x86_64                                                   22/34
  Installing : perl-threads-1.87-4.el7.x86_64                                                          23/34
  Installing : perl-Filter-1.49-3.el7.x86_64                                                           24/34
  Installing : 4:perl-libs-5.16.3-299.el7_9.x86_64                                                     25/34
  Installing : perl-Getopt-Long-2.40-3.el7.noarch                                                      26/34
  Installing : 4:perl-5.16.3-299.el7_9.x86_64                                                          27/34
  Installing : Percona-Server-shared-compat-57-5.7.44-48.1.el7.x86_64                                  28/34
  Installing : Percona-Server-shared-57-5.7.44-48.1.el7.x86_64                                         29/34
  Installing : Percona-Server-client-57-5.7.44-48.1.el7.x86_64                                         30/34
  Installing : libaio-0.3.109-13.el7.x86_64                                                            31/34
  Installing : net-tools-2.0-0.25.20131004git.el7.x86_64                                               32/34
  Installing : Percona-Server-server-57-5.7.44-48.1.el7.x86_64                                         33/34
 -------------
   *  The suggested mysql options and settings are in /etc/percona-server.conf.d/mysqld.cnf
   *  If you want to use mysqld.cnf as default configuration file please make backup of /etc/my.cnf
   *  Once it is done please execute the following commands:
 rm -rf /etc/my.cnf
 update-alternatives --install /etc/my.cnf my.cnf "/etc/percona-server.cnf" 200
 -------------
Percona Server is distributed with several useful UDF (User Defined Function) from Percona Toolkit.
Run the following commands to create these functions:
mysql -e "CREATE FUNCTION fnv1a_64 RETURNS INTEGER SONAME 'libfnv1a_udf.so'"
mysql -e "CREATE FUNCTION fnv_64 RETURNS INTEGER SONAME 'libfnv_udf.so'"
mysql -e "CREATE FUNCTION murmur_hash RETURNS INTEGER SONAME 'libmurmur_udf.so'"
See http://www.percona.com/doc/percona-server/5.7/management/udf_percona_toolkit.html for more details
  Erasing    : 1:mariadb-libs-5.5.65-1.el7.x86_64                                                      34/34
  Verifying  : perl-HTTP-Tiny-0.033-3.el7.noarch                                                        1/34
  Verifying  : Percona-Server-client-57-5.7.44-48.1.el7.x86_64                                          2/34
  Verifying  : perl-threads-shared-1.43-6.el7.x86_64                                                    3/34
  Verifying  : perl-Storable-2.45-3.el7.x86_64                                                          4/34
  Verifying  : perl-Exporter-5.68-3.el7.noarch                                                          5/34
  Verifying  : perl-constant-1.27-2.el7.noarch                                                          6/34
  Verifying  : perl-PathTools-3.40-5.el7.x86_64                                                         7/34
  Verifying  : perl-Socket-2.010-5.el7.x86_64                                                           8/34
  Verifying  : 1:perl-parent-0.225-244.el7.noarch                                                       9/34
  Verifying  : 4:perl-macros-5.16.3-299.el7_9.x86_64                                                   10/34
  Verifying  : Percona-Server-server-57-5.7.44-48.1.el7.x86_64                                         11/34
  Verifying  : perl-File-Temp-0.23.01-3.el7.noarch                                                     12/34
  Verifying  : net-tools-2.0-0.25.20131004git.el7.x86_64                                               13/34
  Verifying  : 1:perl-Pod-Simple-3.28-4.el7.noarch                                                     14/34
  Verifying  : perl-Time-Local-1.2300-2.el7.noarch                                                     15/34
  Verifying  : 1:perl-Pod-Escapes-1.04-299.el7_9.noarch                                                16/34
  Verifying  : perl-Text-ParseWords-3.29-4.el7.noarch                                                  17/34
  Verifying  : libaio-0.3.109-13.el7.x86_64                                                            18/34
  Verifying  : perl-Carp-1.26-244.el7.noarch                                                           19/34
  Verifying  : Percona-Server-shared-57-5.7.44-48.1.el7.x86_64                                         20/34
  Verifying  : 4:perl-Time-HiRes-1.9725-3.el7.x86_64                                                   21/34
  Verifying  : perl-Scalar-List-Utils-1.27-248.el7.x86_64                                              22/34
  Verifying  : perl-Pod-Usage-1.63-3.el7.noarch                                                        23/34
  Verifying  : perl-Encode-2.51-7.el7.x86_64                                                           24/34
  Verifying  : perl-Pod-Perldoc-3.20-4.el7.noarch                                                      25/34
  Verifying  : perl-podlators-2.5.1-3.el7.noarch                                                       26/34
  Verifying  : 4:perl-5.16.3-299.el7_9.x86_64                                                          27/34
  Verifying  : perl-File-Path-2.09-2.el7.noarch                                                        28/34
  Verifying  : perl-threads-1.87-4.el7.x86_64                                                          29/34
  Verifying  : Percona-Server-shared-compat-57-5.7.44-48.1.el7.x86_64                                  30/34
  Verifying  : perl-Filter-1.49-3.el7.x86_64                                                           31/34
  Verifying  : perl-Getopt-Long-2.40-3.el7.noarch                                                      32/34
  Verifying  : 4:perl-libs-5.16.3-299.el7_9.x86_64                                                     33/34
  Verifying  : 1:mariadb-libs-5.5.65-1.el7.x86_64                                                      34/34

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
[root@master yum.repos.d]# mysql
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2)
[root@master yum.repos.d]# exit
logout
[vagrant@master ~]$ mysql
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2)
[vagrant@master ~]$ sudo -i
[root@master ~]# syste,ctl status mysql
-bash: syste,ctl: command not found
[root@master ~]# systemctl status mysql
mysqld.service  mysql.service
[root@master ~]# systemctl status mysql
mysqld.service  mysql.service
[root@master ~]# systemctl status mysql
mysqld.service  mysql.service
[root@master ~]# systemctl status mysql.service
? mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: inactive (dead)
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
[root@master ~]# systemctl start mysql.service
[root@master ~]# systemctl status mysql.service
? mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2026-12-24 08:38:08 UTC; 1s ago
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
  Process: 6304 ExecStart=/usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid $MYSQLD_OPTS (code=exited, status=0/SUCCESS)
  Process: 6246 ExecStartPre=/usr/bin/mysqld_pre_systemd (code=exited, status=0/SUCCESS)
 Main PID: 6307 (mysqld)
   CGroup: /system.slice/mysqld.service
           L-6307 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid

Dec 24 08:38:04 master systemd[1]: Starting MySQL Server...
Dec 24 08:38:08 master systemd[1]: Started MySQL Server.
[root@master ~]# mysql
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO)
[root@master ~]# ps axf
  PID TTY      STAT   TIME COMMAND
    2 ?        S      0:00 [kthreadd]
    4 ?        S<     0:00  \_ [kworker/0:0H]
    5 ?        S      0:00  \_ [kworker/u4:0]
    6 ?        S      0:00  \_ [ksoftirqd/0]
    7 ?        S      0:00  \_ [migration/0]
    8 ?        S      0:00  \_ [rcu_bh]
    9 ?        S      0:00  \_ [rcu_sched]
   10 ?        S<     0:00  \_ [lru-add-drain]
   11 ?        S      0:00  \_ [watchdog/0]
   12 ?        S      0:00  \_ [watchdog/1]
   13 ?        S      0:00  \_ [migration/1]
   14 ?        S      0:00  \_ [ksoftirqd/1]
   16 ?        S<     0:00  \_ [kworker/1:0H]
   18 ?        S      0:00  \_ [kdevtmpfs]
   19 ?        S<     0:00  \_ [netns]
   20 ?        S      0:00  \_ [khungtaskd]
   21 ?        S<     0:00  \_ [writeback]
   22 ?        S<     0:00  \_ [kintegrityd]
   23 ?        S<     0:00  \_ [bioset]
   24 ?        S<     0:00  \_ [bioset]
   25 ?        S<     0:00  \_ [bioset]
   26 ?        S<     0:00  \_ [kblockd]
   27 ?        S<     0:00  \_ [md]
   28 ?        S<     0:00  \_ [edac-poller]
   29 ?        S<     0:00  \_ [watchdogd]
   30 ?        S      0:00  \_ [kworker/0:1]
   31 ?        S      0:00  \_ [kworker/u4:1]
   39 ?        S      0:00  \_ [kswapd0]
   40 ?        SN     0:00  \_ [ksmd]
   41 ?        SN     0:00  \_ [khugepaged]
   42 ?        S<     0:00  \_ [crypto]
   50 ?        S<     0:00  \_ [kthrotld]
   51 ?        S<     0:00  \_ [kmpath_rdacd]
   52 ?        S<     0:00  \_ [kaluad]
   53 ?        S<     0:00  \_ [kpsmoused]
   54 ?        S<     0:00  \_ [ipv6_addrconf]
   55 ?        S      0:00  \_ [kworker/0:2]
   68 ?        S<     0:00  \_ [deferwq]
  101 ?        S      0:00  \_ [kauditd]
  128 ?        S<     0:00  \_ [ata_sff]
  132 ?        S      0:00  \_ [scsi_eh_0]
  135 ?        S<     0:00  \_ [scsi_tmf_0]
  136 ?        S      0:00  \_ [scsi_eh_1]
  137 ?        S<     0:00  \_ [scsi_tmf_1]
  164 ?        S<     0:00  \_ [bioset]
  165 ?        S<     0:00  \_ [xfsalloc]
  166 ?        S<     0:00  \_ [xfs_mru_cache]
  167 ?        S<     0:00  \_ [xfs-buf/sda1]
  168 ?        S<     0:00  \_ [xfs-data/sda1]
  169 ?        S<     0:00  \_ [xfs-conv/sda1]
  170 ?        S<     0:00  \_ [xfs-cil/sda1]
  171 ?        S<     0:00  \_ [xfs-reclaim/sda]
  172 ?        S<     0:00  \_ [xfs-log/sda1]
  173 ?        S<     0:00  \_ [xfs-eofblocks/s]
  174 ?        S      0:00  \_ [xfsaild/sda1]
  175 ?        S<     0:00  \_ [kworker/0:1H]
  238 ?        S<     0:00  \_ [kworker/1:1H]
  297 ?        S<     0:00  \_ [rpciod]
  298 ?        S<     0:00  \_ [xprtiod]
 5889 ?        S      0:00  \_ [kworker/1:2]
 5924 ?        S      0:00  \_ [kworker/1:1]
 6010 ?        S      0:00  \_ [kworker/1:0]
 6287 ?        S<     0:00  \_ [dio/sda1]
    1 ?        Ss     0:01 /usr/lib/systemd/systemd --switched-root --system --deserialize 21
  239 ?        Ss     0:00 /usr/lib/systemd/systemd-journald
  268 ?        Ss     0:00 /usr/lib/systemd/systemd-udevd
  292 ?        S<sl   0:00 /sbin/auditd
  341 ?        Ssl    0:00 /usr/lib/polkit-1/polkitd --no-debug
  343 ?        Ssl    0:00 /usr/bin/dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-ac  347 ?        Ssl    0:00 /usr/sbin/gssproxy -D
  380 ?        Ss     0:00 /usr/sbin/irqbalance --foreground
  383 ?        Ss     0:00 /usr/lib/systemd/systemd-logind
  401 ?        Ss     0:00 /sbin/rpcbind -w
  402 ?        S      0:00 /usr/sbin/chronyd
  432 ?        Ss     0:00 /usr/sbin/crond -n
  433 tty1     Ss+    0:00 /sbin/agetty --noclear tty1 linux
  620 ?        Ss     0:00 /usr/sbin/sshd -D -u0
 3382 ?        Ss     0:00  \_ sshd: vagrant [priv]
 3385 ?        S      0:00      \_ sshd: vagrant@pts/0
 3386 pts/0    Ss     0:00          \_ -bash
 6171 pts/0    S      0:00              \_ sudo -i
 6173 pts/0    S      0:00                  \_ -bash
 6339 pts/0    R+     0:00                      \_ ps axf
  622 ?        Ssl    0:00 /usr/bin/python2 -Es /usr/sbin/tuned -l -P
  624 ?        Ssl    0:00 /usr/sbin/rsyslogd -n
  868 ?        Ss     0:00 /usr/libexec/postfix/master -w
  871 ?        S      0:00  \_ pickup -l -t unix -u
  872 ?        S      0:00  \_ qmgr -l -t unix -u
 2506 ?        Ssl    0:00 /usr/sbin/NetworkManager --no-daemon
 2535 ?        S      0:00  \_ /sbin/dhclient -d -q -sf /usr/libexec/nm-dhcp-helper -pf /var/run/dhclient-eth 6307 ?        Sl     0:01 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid
[root@master ~]# ps axf| grep mysql
 6341 pts/0    S+     0:00                      \_ grep --color=auto mysql
 6307 ?        Sl     0:01 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid
[root@master ~]# systemctl stop mysql.service
[root@master ~]# systemctl status mysql.service
? mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: inactive (dead) since Thu 2026-12-24 08:39:09 UTC; 7s ago
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
  Process: 6304 ExecStart=/usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid $MYSQLD_OPTS (code=exited, status=0/SUCCESS)
  Process: 6246 ExecStartPre=/usr/bin/mysqld_pre_systemd (code=exited, status=0/SUCCESS)
 Main PID: 6307 (code=exited, status=0/SUCCESS)

Dec 24 08:38:04 master systemd[1]: Starting MySQL Server...
Dec 24 08:38:08 master systemd[1]: Started MySQL Server.
Dec 24 08:39:07 master systemd[1]: Stopping MySQL Server...
Dec 24 08:39:09 master systemd[1]: Stopped MySQL Server.
[root@master ~]# cat /etc/my.cnf
[mysqld]
pid-file=/var/run/mysqld/mysqld.pid
log-error=/var/log/mysqld.log
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
# Settings user and group are ignored when systemd is used.
# If you need to run mysqld under a different user or group,
# customize your systemd unit file for mariadb according to the
# instructions in http://fedoraproject.org/wiki/Systemd

[mysqld_safe]
log-error=/var/log/mariadb/mariadb.log
pid-file=/var/run/mariadb/mariadb.pid

#
# include all files from the config directory
#
!includedir /etc/my.cnf.d

[root@master ~]# ls /etc/my.cnf.
my.cnf.d/                     my.cnf.rpmsave-20261224-0836
[root@master ~]# ls /etc/my.cnf.d/
[root@master ~]# ls
anaconda-ks.cfg  original-ks.cfg
[root@master ~]# ls /var/lib/mysql
auto.cnf    client-cert.pem  ibdata1      mysql               public_key.pem   sys
ca-key.pem  client-key.pem   ib_logfile0  performance_schema  server-cert.pem
ca.pem      ib_buffer_pool   ib_logfile1  private_key.pem     server-key.pem
[root@master ~]# cat /var/log/mysqld.log | grep 'root@localhost:' | awk '{print $11}'
mu3oHE=i:DT:
[root@master ~]# cat /var/log/mysqld.log
2026-12-24T08:38:04.082524Z 0 [Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
2026-12-24T08:38:04.375459Z 0 [Warning] InnoDB: New log files created, LSN=45790
2026-12-24T08:38:04.423032Z 0 [Warning] InnoDB: Creating foreign key constraint system tables.
2026-12-24T08:38:04.431839Z 0 [Warning] No existing UUID has been found, so we assume that this is the first time that this server has been started. Generating a new UUID: 5600620c-ff75-11f1-9d14-5254004d77d3.
2026-12-24T08:38:04.432748Z 0 [Warning] Gtid table is not ready to be used. Table 'mysql.gtid_executed' cannot be opened.
2026-12-24T08:38:04.727096Z 0 [Warning] A deprecated TLS version TLSv1 is enabled. Please use TLSv1.2 or higher.
2026-12-24T08:38:04.727110Z 0 [Warning] A deprecated TLS version TLSv1.1 is enabled. Please use TLSv1.2 or higher.
2026-12-24T08:38:04.728043Z 0 [Warning] CA certificate ca.pem is self signed.
2026-12-24T08:38:04.925882Z 1 [Note] A temporary password is generated for root@localhost: mu3oHE=i:DT:
2026-12-24T08:38:08.512602Z 0 [Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
2026-12-24T08:38:08.514788Z 0 [Note] /usr/sbin/mysqld (mysqld 5.7.44-48) starting as process 6307 ...
2026-12-24T08:38:08.518622Z 0 [Note] InnoDB: PUNCH HOLE support available
2026-12-24T08:38:08.518659Z 0 [Note] InnoDB: Mutexes and rw_locks use GCC atomic builtins
2026-12-24T08:38:08.518663Z 0 [Note] InnoDB: Uses event mutexes
2026-12-24T08:38:08.518666Z 0 [Note] InnoDB: GCC builtin __atomic_thread_fence() is used for memory barrier
2026-12-24T08:38:08.518670Z 0 [Note] InnoDB: Compressed tables use zlib 1.2.13
2026-12-24T08:38:08.518674Z 0 [Note] InnoDB: Using Linux native AIO
2026-12-24T08:38:08.518873Z 0 [Note] InnoDB: Number of pools: 1
2026-12-24T08:38:08.518969Z 0 [Note] InnoDB: Using CPU crc32 instructions
2026-12-24T08:38:08.520796Z 0 [Note] InnoDB: Initializing buffer pool, total size = 128M, instances = 1, chunk size = 128M
2026-12-24T08:38:08.527255Z 0 [Note] InnoDB: Completed initialization of buffer pool
2026-12-24T08:38:08.530096Z 0 [Note] InnoDB: If the mysqld execution user is authorized, page cleaner thread priority can be changed. See the man page of setpriority().
2026-12-24T08:38:08.541764Z 0 [Note] InnoDB: Crash recovery did not find the parallel doublewrite buffer at /var/lib/mysql/xb_doublewrite
2026-12-24T08:38:08.542359Z 0 [Note] InnoDB: Highest supported file format is Barracuda.
2026-12-24T08:38:08.553051Z 0 [Note] InnoDB: Created parallel doublewrite buffer at /var/lib/mysql/xb_doublewrite, size 3932160 bytes
2026-12-24T08:38:08.557913Z 0 [Note] InnoDB: Creating shared tablespace for temporary tables
2026-12-24T08:38:08.558131Z 0 [Note] InnoDB: Setting file './ibtmp1' size to 12 MB. Physically writing the file full; Please wait ...
2026-12-24T08:38:08.583833Z 0 [Note] InnoDB: File './ibtmp1' size is now 12 MB.
2026-12-24T08:38:08.584377Z 0 [Note] InnoDB: 96 redo rollback segment(s) found. 96 redo rollback segment(s) are active.
2026-12-24T08:38:08.584390Z 0 [Note] InnoDB: 32 non-redo rollback segment(s) are active.
2026-12-24T08:38:08.585882Z 0 [Note] InnoDB: Waiting for purge to start
2026-12-24T08:38:08.637204Z 0 [Note] InnoDB: Percona XtraDB (http://www.percona.com) 5.7.44-48 started; log sequence number 2773719
2026-12-24T08:38:08.637527Z 0 [Note] InnoDB: Loading buffer pool(s) from /var/lib/mysql/ib_buffer_pool
2026-12-24T08:38:08.637666Z 0 [Note] Plugin 'FEDERATED' is disabled.
2026-12-24T08:38:08.640417Z 0 [Note] InnoDB: Buffer pool(s) load completed at 261224  8:38:08
2026-12-24T08:38:08.645308Z 0 [Note] Found ca.pem, server-cert.pem and server-key.pem in data directory. Trying to enable SSL support using them.
2026-12-24T08:38:08.645335Z 0 [Note] Skipping generation of SSL certificates as certificate files are present in data directory.
2026-12-24T08:38:08.645339Z 0 [Warning] A deprecated TLS version TLSv1 is enabled. Please use TLSv1.2 or higher.
2026-12-24T08:38:08.645350Z 0 [Warning] A deprecated TLS version TLSv1.1 is enabled. Please use TLSv1.2 or higher.
2026-12-24T08:38:08.646084Z 0 [Warning] CA certificate ca.pem is self signed.
2026-12-24T08:38:08.646125Z 0 [Note] Skipping generation of RSA key pair as key files are present in data directory.
2026-12-24T08:38:08.647436Z 0 [Note] Server hostname (bind-address): '*'; port: 3306
2026-12-24T08:38:08.647638Z 0 [Note] IPv6 is available.
2026-12-24T08:38:08.647649Z 0 [Note]   - '::' resolves to '::';
2026-12-24T08:38:08.647668Z 0 [Note] Server socket created on IP: '::'.
2026-12-24T08:38:08.657200Z 0 [Note] Event Scheduler: Loaded 0 events
2026-12-24T08:38:08.657399Z 0 [Note] /usr/sbin/mysqld: ready for connections.
Version: '5.7.44-48'  socket: '/var/lib/mysql/mysql.sock'  port: 3306  Percona Server (GPL), Release 48, Revision 497f936a373
2026-12-24T08:38:14.970131Z 2 [Note] Access denied for user 'root'@'localhost' (using password: NO)
2026-12-24T08:39:07.322005Z 0 [Note] Giving 0 client threads a chance to die gracefully
2026-12-24T08:39:07.322029Z 0 [Note] Shutting down slave threads
2026-12-24T08:39:07.322036Z 0 [Note] Forcefully disconnecting 0 remaining clients
2026-12-24T08:39:07.322043Z 0 [Note] Event Scheduler: Purging the queue. 0 events
2026-12-24T08:39:07.322086Z 0 [Note] Binlog end
2026-12-24T08:39:07.322546Z 0 [Note] Shutting down plugin 'validate_password'
2026-12-24T08:39:07.322566Z 0 [Note] Shutting down plugin 'ngram'
2026-12-24T08:39:07.322569Z 0 [Note] Shutting down plugin 'partition'
2026-12-24T08:39:07.322571Z 0 [Note] Shutting down plugin 'ARCHIVE'
2026-12-24T08:39:07.322574Z 0 [Note] Shutting down plugin 'BLACKHOLE'
2026-12-24T08:39:07.322576Z 0 [Note] Shutting down plugin 'CSV'
2026-12-24T08:39:07.322579Z 0 [Note] Shutting down plugin 'MEMORY'
2026-12-24T08:39:07.322584Z 0 [Note] Shutting down plugin 'INNODB_TABLESPACES_SCRUBBING'
2026-12-24T08:39:07.322587Z 0 [Note] Shutting down plugin 'INNODB_TABLESPACES_ENCRYPTION'
2026-12-24T08:39:07.322589Z 0 [Note] Shutting down plugin 'INNODB_SYS_VIRTUAL'
2026-12-24T08:39:07.322591Z 0 [Note] Shutting down plugin 'INNODB_CHANGED_PAGES'
2026-12-24T08:39:07.322593Z 0 [Note] Shutting down plugin 'INNODB_SYS_DATAFILES'
2026-12-24T08:39:07.322595Z 0 [Note] Shutting down plugin 'INNODB_SYS_TABLESPACES'
2026-12-24T08:39:07.322597Z 0 [Note] Shutting down plugin 'INNODB_SYS_FOREIGN_COLS'
2026-12-24T08:39:07.322599Z 0 [Note] Shutting down plugin 'INNODB_SYS_FOREIGN'
2026-12-24T08:39:07.322601Z 0 [Note] Shutting down plugin 'INNODB_SYS_FIELDS'
2026-12-24T08:39:07.322603Z 0 [Note] Shutting down plugin 'INNODB_SYS_COLUMNS'
2026-12-24T08:39:07.322605Z 0 [Note] Shutting down plugin 'INNODB_SYS_INDEXES'
2026-12-24T08:39:07.322607Z 0 [Note] Shutting down plugin 'INNODB_SYS_TABLESTATS'
2026-12-24T08:39:07.322610Z 0 [Note] Shutting down plugin 'INNODB_SYS_TABLES'
2026-12-24T08:39:07.322611Z 0 [Note] Shutting down plugin 'INNODB_FT_INDEX_TABLE'
2026-12-24T08:39:07.322613Z 0 [Note] Shutting down plugin 'INNODB_FT_INDEX_CACHE'
2026-12-24T08:39:07.322616Z 0 [Note] Shutting down plugin 'INNODB_FT_CONFIG'
2026-12-24T08:39:07.322617Z 0 [Note] Shutting down plugin 'INNODB_FT_BEING_DELETED'
2026-12-24T08:39:07.322619Z 0 [Note] Shutting down plugin 'INNODB_FT_DELETED'
2026-12-24T08:39:07.322621Z 0 [Note] Shutting down plugin 'INNODB_FT_DEFAULT_STOPWORD'
2026-12-24T08:39:07.322623Z 0 [Note] Shutting down plugin 'INNODB_METRICS'
2026-12-24T08:39:07.322625Z 0 [Note] Shutting down plugin 'INNODB_TEMP_TABLE_INFO'
2026-12-24T08:39:07.322627Z 0 [Note] Shutting down plugin 'INNODB_BUFFER_POOL_STATS'
2026-12-24T08:39:07.322629Z 0 [Note] Shutting down plugin 'INNODB_BUFFER_PAGE_LRU'
2026-12-24T08:39:07.322631Z 0 [Note] Shutting down plugin 'INNODB_BUFFER_PAGE'
2026-12-24T08:39:07.322633Z 0 [Note] Shutting down plugin 'INNODB_CMP_PER_INDEX_RESET'
2026-12-24T08:39:07.322635Z 0 [Note] Shutting down plugin 'INNODB_CMP_PER_INDEX'
2026-12-24T08:39:07.322637Z 0 [Note] Shutting down plugin 'INNODB_CMPMEM_RESET'
2026-12-24T08:39:07.322639Z 0 [Note] Shutting down plugin 'INNODB_CMPMEM'
2026-12-24T08:39:07.322650Z 0 [Note] Shutting down plugin 'INNODB_CMP_RESET'
2026-12-24T08:39:07.322653Z 0 [Note] Shutting down plugin 'INNODB_CMP'
2026-12-24T08:39:07.322655Z 0 [Note] Shutting down plugin 'INNODB_LOCK_WAITS'
2026-12-24T08:39:07.322657Z 0 [Note] Shutting down plugin 'INNODB_LOCKS'
2026-12-24T08:39:07.322659Z 0 [Note] Shutting down plugin 'INNODB_TRX'
2026-12-24T08:39:07.322661Z 0 [Note] Shutting down plugin 'XTRADB_ZIP_DICT_COLS'
2026-12-24T08:39:07.322689Z 0 [Note] Shutting down plugin 'XTRADB_ZIP_DICT'
2026-12-24T08:39:07.322694Z 0 [Note] Shutting down plugin 'XTRADB_RSEG'
2026-12-24T08:39:07.322696Z 0 [Note] Shutting down plugin 'XTRADB_INTERNAL_HASH_TABLES'
2026-12-24T08:39:07.322698Z 0 [Note] Shutting down plugin 'XTRADB_READ_VIEW'
2026-12-24T08:39:07.322700Z 0 [Note] Shutting down plugin 'InnoDB'
2026-12-24T08:39:07.322807Z 0 [Note] InnoDB: FTS optimize thread exiting.
2026-12-24T08:39:07.323732Z 0 [Note] InnoDB: Starting shutdown...
2026-12-24T08:39:07.495836Z 0 [Note] InnoDB: Dumping buffer pool(s) to /var/lib/mysql/ib_buffer_pool
2026-12-24T08:39:07.496316Z 0 [Note] InnoDB: Buffer pool(s) dump completed at 261224  8:39:07
2026-12-24T08:39:07.703581Z 0 [Note] InnoDB: Waiting for page_cleaner to finish flushing of buffer pool
2026-12-24T08:39:08.919004Z 0 [Note] InnoDB: Shutdown completed; log sequence number 2773747
2026-12-24T08:39:08.920602Z 0 [Note] InnoDB: Removed temporary tablespace data file: "ibtmp1"
2026-12-24T08:39:08.920617Z 0 [Note] Shutting down plugin 'MRG_MYISAM'
2026-12-24T08:39:08.920622Z 0 [Note] Shutting down plugin 'MyISAM'
2026-12-24T08:39:08.920635Z 0 [Note] Shutting down plugin 'PERFORMANCE_SCHEMA'
2026-12-24T08:39:08.920681Z 0 [Note] Shutting down plugin 'sha256_password'
2026-12-24T08:39:08.920687Z 0 [Note] Shutting down plugin 'mysql_native_password'
2026-12-24T08:39:08.920902Z 0 [Note] Shutting down plugin 'binlog'
2026-12-24T08:39:08.921783Z 0 [Note] /usr/sbin/mysqld: Shutdown complete

[root@master ~]# mysql -pmu3oHE=i:DT:
mysql: [Warning] Using a password on the command line interface can be insecure.
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2)
[root@master ~]# systemctl start mysql.service
[root@master ~]# mysql -pmu3oHE=i:DT:
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.44-48

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> exit
Bye
[root@master ~]# systemctl stop mysql.service
[root@master ~]# ls /va
vagrant/ var/
[root@master ~]# ls /va
vagrant/ var/
[root@master ~]# ls /vagrant/
Vagrantfile
[root@master ~]# reboot
Connection to 127.0.0.1 closed by remote host.

E:\Vagrant\mysql>
E:\Vagrant\mysql>
E:\Vagrant\mysql>
E:\Vagrant\mysql>
E:\Vagrant\mysql>ping 192.168.57.10

Обмен пакетами с 192.168.57.10 по с 32 байтами данных:
Ответ от 192.168.57.10: число байт=32 время<1мс TTL=64
Ответ от 192.168.57.10: число байт=32 время<1мс TTL=64
Ответ от 192.168.57.10: число байт=32 время<1мс TTL=64
Ответ от 192.168.57.10: число байт=32 время<1мс TTL=64

Статистика Ping для 192.168.57.10:
    Пакетов: отправлено = 4, получено = 4, потеряно = 0
    (0% потерь)
Приблизительное время приема-передачи в мс:
    Минимальное = 0мсек, Максимальное = 0 мсек, Среднее = 0 мсек

E:\Vagrant\mysql>vagrant ssh master
Last login: Thu Dec 24 08:16:09 2026 from 10.0.2.2
[vagrant@master ~]$ ls /vagrant/
Vagrantfile
[vagrant@master ~]$ exit
logout

E:\Vagrant\mysql>vagrant halt
==> slave: Attempting graceful shutdown of VM...
==> master: Attempting graceful shutdown of VM...

E:\Vagrant\mysql>vagrant up
Bringing machine 'master' up with 'virtualbox' provider...
Bringing machine 'slave' up with 'virtualbox' provider...
==> master: Checking if box 'centos/7' version '1.0.0' is up to date...
==> master: Clearing any previously set forwarded ports...
==> master: Clearing any previously set network interfaces...
==> master: Preparing network interfaces based on configuration...
    master: Adapter 1: nat
    master: Adapter 2: hostonly
==> master: Forwarding ports...
    master: 22 (guest) => 2222 (host) (adapter 1)
==> master: Running 'pre-boot' VM customizations...
==> master: Booting VM...
==> master: Waiting for machine to boot. This may take a few minutes...
    master: SSH address: 127.0.0.1:2222
    master: SSH username: vagrant
    master: SSH auth method: private key
==> master: Machine booted and ready!
==> master: Checking for guest additions in VM...
    master: No guest additions were detected on the base box for this VM! Guest
    master: additions are required for forwarded ports, shared folders, host only
    master: networking, and more. If SSH fails on this machine, please install
    master: the guest additions and repackage the box to continue.
    master:
    master: This is not an error message; everything may continue to work properly,
    master: in which case you may ignore this message.
==> master: Setting hostname...
==> master: Configuring and enabling network interfaces...
==> master: Rsyncing folder: /cygdrive/e/Vagrant/mysql/ => /vagrant
==> master: Machine already provisioned. Run `vagrant provision` or use the `--provision`
==> master: flag to force provisioning. Provisioners marked to run always will still run.
==> slave: Checking if box 'centos/7' version '1.0.0' is up to date...
==> slave: Clearing any previously set forwarded ports...
==> slave: Fixed port collision for 22 => 2222. Now on port 2200.
==> slave: Clearing any previously set network interfaces...
==> slave: Preparing network interfaces based on configuration...
    slave: Adapter 1: nat
    slave: Adapter 2: hostonly
==> slave: Forwarding ports...
    slave: 22 (guest) => 2200 (host) (adapter 1)
==> slave: Running 'pre-boot' VM customizations...
==> slave: Booting VM...
==> slave: Waiting for machine to boot. This may take a few minutes...
    slave: SSH address: 127.0.0.1:2200
    slave: SSH username: vagrant
    slave: SSH auth method: private key
==> slave: Machine booted and ready!
==> slave: Checking for guest additions in VM...
    slave: No guest additions were detected on the base box for this VM! Guest
    slave: additions are required for forwarded ports, shared folders, host only
    slave: networking, and more. If SSH fails on this machine, please install
    slave: the guest additions and repackage the box to continue.
    slave:
    slave: This is not an error message; everything may continue to work properly,
    slave: in which case you may ignore this message.
==> slave: Setting hostname...
==> slave: Configuring and enabling network interfaces...
==> slave: Rsyncing folder: /cygdrive/e/Vagrant/mysql/ => /vagrant
==> slave: Machine already provisioned. Run `vagrant provision` or use the `--provision`
==> slave: flag to force provisioning. Provisioners marked to run always will still run.

E:\Vagrant\mysql>vagrant ssh master
Last login: Thu Dec 24 08:51:22 2026 from 10.0.2.2
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$ ls /vagrant/
conf.d  Vagrantfile
[vagrant@master ~]$ ls /vagrant/conf.d/
01-base.cnf  02-max-connections.cnf  03-performance.cnf  04-slow-query.cnf  05-binlog.cnf
[vagrant@master ~]$
[vagrant@master ~]$ cp * /etc/my.cnf.
my.cnf.d/                     my.cnf.rpmsave-20261224-0836
[vagrant@master ~]$ cp * /etc/my.cnf.d/
cp: cannot stat ‘*’: No such file or directory
[vagrant@master ~]$ cp ../* /etc/my.cnf.d/
cp: omitting directory ‘../vagrant’
[vagrant@master ~]$ cp ./* /etc/my.cnf.d/
cp: cannot stat ‘./*’: No such file or directory
[vagrant@master ~]$ cp * /etc/my.cnf.d/
cp: cannot stat ‘*’: No such file or directory
[vagrant@master ~]$ ls
[vagrant@master ~]$ pwd
/home/vagrant
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$
[vagrant@master ~]$ ls /vagrant/conf.d/
01-base.cnf  02-max-connections.cnf  03-performance.cnf  04-slow-query.cnf  05-binlog.cnf
[vagrant@master ~]$ cp /vagrant/conf.d/* /etc/my.cnf.d/
cp: cannot create regular file ‘/etc/my.cnf.d/01-base.cnf’: Permission denied
cp: cannot create regular file ‘/etc/my.cnf.d/02-max-connections.cnf’: Permission denied
cp: cannot create regular file ‘/etc/my.cnf.d/03-performance.cnf’: Permission denied
cp: cannot create regular file ‘/etc/my.cnf.d/04-slow-query.cnf’: Permission denied
cp: cannot create regular file ‘/etc/my.cnf.d/05-binlog.cnf’: Permission denied
[vagrant@master ~]$ sudo -i
[root@master ~]# cp /vagrant/conf.d/* /etc/my.cnf.d/
[root@master ~]# ls /etc/my.cnf.d/
01-base.cnf  02-max-connections.cnf  03-performance.cnf  04-slow-query.cnf  05-binlog.cnf
[root@master ~]#
[root@master ~]# systemctl start mysql
[root@master ~]# systemctl status mysql
? mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2026-12-24 08:52:37 UTC; 5min ago
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
  Process: 739 ExecStart=/usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid $MYSQLD_OPTS (code=exited, status=0/SUCCESS)
  Process: 699 ExecStartPre=/usr/bin/mysqld_pre_systemd (code=exited, status=0/SUCCESS)
 Main PID: 750 (mysqld)
   CGroup: /system.slice/mysqld.service
           L-750 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid

Dec 24 08:52:36 master systemd[1]: Starting MySQL Server...
Dec 24 08:52:37 master systemd[1]: Started MySQL Server.
[root@master ~]# cat /var/log/mysqld.log | grep 'root@localhost:' | awk '{print $11}'
mu3oHE=i:DT:
[root@master ~]#
[root@master ~]# mysql -uroot -p'mu3oHE=i:DT:'
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.44-48

Copyright (c) 2009-2023 Percona LLC and/or its affiliates
Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> alter user user() identified by '1qa2ws3ed'
    -> ;
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
mysql> alter user user() identified by '1qa2ws3ED'
    -> ;
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
mysql> alter user user() identified by 'YourStrongPassword';
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
mysql> SHOW VARIABLES LIKE 'validate_password%';
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
mysql>
mysql>
mysql> alter user user() identified by '1234Qwer!'
    -> ;
Query OK, 0 rows affected (0.00 sec)

mysql> SELECT @@server_id;
+-------------+
| @@server_id |
+-------------+
|           0 |
+-------------+
1 row in set (0.00 sec)

mysql>
mysql> exit
Bye
[root@master ~]# systemctl restart mysql
[root@master ~]# mysql -uroot -p'1234Qwer!'
mysql: [Warning] Using a password on the command line interface can be insecure.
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
|           1 |
+-------------+
1 row in set (0.00 sec)

mysql> show variables like 'dtid_mode';
Empty set (0.01 sec)

mysql> show variables like 'gtid_mode';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| gtid_mode     | ON    |
+---------------+-------+
1 row in set (0.00 sec)

mysql> create database bet;
Query OK, 1 row affected (0.00 sec)

mysql> exit
Bye
[root@master ~]# Connection to 127.0.0.1 closed by remote host.

E:\Vagrant\mysql>vagrant ssh master
Last login: Thu Dec 24 09:15:47 2026 from 10.0.2.2
[vagrant@master ~]$ sudo -i
[root@master ~]# ls /vagrant/
bet.dmp  conf.d  Vagrantfile
[root@master ~]# mysql -uroot -p -D bet < /vagrant/bet.dmp
Enter password:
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

