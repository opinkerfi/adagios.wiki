This chapter shows how to install adagios on Centos 7.4 Server with Nagios and pnp4nagios already installed.

# CentOS 7.4 OS info.

```bash
[root@nagios01 ~]# uname -a && cat /etc/redhat-release
Linux nagios01 3.10.0-693.11.6.el7.x86_64 #1 SMP Thu Jan 4 01:06:37 ...
CentOS Linux release 7.4.1708 (Core)
[root@nagios01 ~]#
```

# Install the **opensource.is** repository

```
rpm -ihv http://opensource.is/repo/ok-release.rpm
yum update -y ok-release
# check the ok repo.
cat /etc/yum.repos.d/ok.repo 
# we should see following
[ok]
name=Opin Kerfi Public Repo - $basearch
baseurl=http://opensource.is/repo/rhel$releasever/$basearch
failovermethod=priority
enabled=1
gpgcheck=0

[ok-testing]
name=Opin Kerfi Public Repo - Testing - $basearch
baseurl=http://opensource.is/repo/testing/rhel$releasever/$basearch
failovermethod=priority
enabled=0
gpgcheck=0

```
# Install the epel repositories

```
yum install -y epel-release
# We should see following two files.  
/etc/yum.repos.d/epel.repo  
/etc/yum.repos.d/epel-testing.repo

```
# Nagios Server rpm is from fedora project EPEL. 
As of 02/02/2018, Nagios 4.3.4 is available on EPEL for CentOS.
```
[root@nagios01 ~]# rpm -qi nagios-4.3.4-3.el7.x86_64
Name        : nagios
Version     : 4.3.4
Release     : 3.el7
Architecture: x86_64
Install Date: Wed 13 Dec 2017 02:36:49 PM CST
Group       : Applications/System
Size        : 9950932
License     : GPLv2
Signature   : RSA/SHA256, Mon 02 Oct 2017 02:11:26 PM CDT, Key ID 6a2faea2352c64e5
Source RPM  : nagios-4.3.4-3.el7.src.rpm
Build Date  : Tue 19 Sep 2017 08:13:06 PM CDT
Build Host  : buildvm-13.phx2.fedoraproject.org
Relocations : (not relocatable)
Packager    : Fedora Project
Vendor      : Fedora Project
URL         : https://www.nagios.org/projects/nagios-core/
Summary     : Host/service/network monitoring program
Description :
Nagios is a program that will monitor hosts and services on your
network.  It has the ability to send email or page alerts when a
problem arises and when a problem is resolved.  Nagios is written
in C and is designed to run under Linux (and some other *NIX
variants) as a background process, intermittently running checks
on various services that you specify.
<snipped>
[root@nagios01 ~]#
```

# Disable selinux and firewalld
If you don't know how to configure SElinux, put it in permissive mode:
```
sed -i "s/SELINUX=enforcing/SELINUX=permissive/" /etc/sysconfig/selinux
setenforce 0
systemctl stop firewalld && systemctl disable firewalld

```
# Package Installation

## Install Nagios

```
yum install -y nagios check-mk-livestatus
```

## Install adagios 1.6.3 from ok-testing repo. 
```
yum --enablerepo=ok-testing install -y \
git adagios okconfig acl python-setuptools check-mk-livestatus

<snipped>
Dependency Installed:
  mod_wsgi.x86_64 0:3.4-12.el7_0
  nagios-okplugin-apc.noarch 0:2.1.2-1.git.0.03f7389.el7.centos
  nagios-okplugin-brocade.x86_64 0:0.0.5-1.git.0.09dcc39.el7.centos
  nagios-okplugin-check_disks.noarch 0:1.0.7-1.git.0.f986b73.el7.centos
  nagios-okplugin-check_time.x86_64 0:1.0.3-1.git.0.5f604b8.el7.centos
  nagios-okplugin-mailblacklist.noarch 0:1.1-1.git.0.e9222eb.el7.centos
  perl-Class-Accessor.noarch 0:0.34-12.el7
  perl-Config-Tiny.noarch 0:2.14-7.el7
  perl-Math-Calc-Units.noarch 0:1.07-9.el7
  perl-Module-Implementation.noarch 0:0.06-6.el7
  perl-Module-Runtime.noarch 0:0.013-4.el7
  perl-Nagios-Plugin.noarch 0:0.36-7.el7
  perl-Net-DNS.x86_64 0:0.72-6.el7
  perl-Params-Validate.x86_64 0:1.08-4.el7
  perl-Try-Tiny.noarch 0:0.12-2.el7
  python-django.noarch 0:1.6.11.6-1.el7
  python-django-bash-completion.noarch 0:1.6.11.6-1.el7
  python2-ecdsa.noarch 0:0.13-4.el7
  python2-paramiko.noarch 0:1.16.1-2.el7
  python2-simplejson.x86_64 0:3.10.0-1.el7
  winexe.x86_64 0:1.01-1.git.11.d48449a

Complete!
[root@nagios03t ~]#
```

# Check
* Become nagios user

```
sudo su - nagios
cd /etc/nagios/servers
```
* Verify okconfig 
```
okconfig verify
-bash-4.2$ okconfig  verify
Okconfig verification
---------------------
* destination_directory /etc/nagios/okconfig is writable                ...success
* Main configuration file /etc/nagios/nagios.cfg is readable            ...success
* template_directory /usr/share/okconfig/templates exists               ...success
-bash-4.2$
```

##  See list of okconfig sub-commands.

```
[me@nagios03t ~]$ okconfig
Usage: okconfig <command> [arguments]

Common okconfig commands:
  addhost       Add a new host
  addtemplate   Add a new template to existing host
  addgroup      Add a new host/contact/service group
  addcontact    Add a new contact
  addservice    Add a service check to host
  removehost    Delete a host
  listtemplates List all available templates
  listhosts     List all hosts
  listhost      List a single host
  init          Initialize nagios to use okconfig
  install       Install an agent on a remote server
  upgrade       Runs migration routines in case of okconfig upgrades
  verify        Verifies current okconfig installation

For help on specific command type:
 okconfig <command> --help

Examples:
 okconfig addgroup linuxservers --alias "Example Linux Servers"
 okconfig addhost <host_name> --template linux --address 127.0.0.1 --group linuxservers
 okconfig addtemplate <host_name> --template oracle

okconfig: error: No command specified
[me@nagios03t ~]$

```

## GIT repo init.

Now all the packages have been installed, and we need to do a little bit of configuration before we start doing awesome monitoring. Lets make sure adagios can write to nagios configuration files, and that it is a valid git repo so we have audit trail

```
sudo chown -R nagios:nagios /etc/nagios
cd /etc/nagios/
git init
git config user.name "yourname"
git config user.email "yourname@yourdomain.com"
git add *
git commit -m "Initial commit"
```

## Make sure nagios group will always have write access to the configuration files:

```
chown -R nagios:nagios  /etc/nagios/* /etc/nagios/.git
setfacl -R -m group:nagios:rwx /etc/nagios/
setfacl -R -m d:group:nagios:rwx /etc/nagios/
```
## By default objects created by adagios will go to /etc/nagios/adagios so make sure that this directory exists and nagios.cfg contains a reference to this directory.
```
mkdir -p /etc/nagios/adagios
-bash-4.2$ mkdir -p /etc/nagios/adagios
-bash-4.2$ pynag config --append cfg_dir=/etc/nagios/adagios
/etc/nagios/nagios.cfg: set cfg_dir=/etc/nagios/adagios
-bash-4.2$

```
# nagios.cfg configuration

The status view relies on broker modules livestatus and pnp4nagios, so lets configure nagios.cfg to use those

```
-bash-4.2$ ls -l /usr/lib64/nagios/brokers/npcdmod.o
-rw-r--r-- 1 root root 19712 Jun  8  2015 /usr/lib64/nagios/brokers/npcdmod.o
-bash-4.2$ ls -l /etc/pnp4nagios/npcd.cfg
-rw-r--r-- 1 root root 4134 Jun  8  2015 /etc/pnp4nagios/npcd.cfg
-bash-4.2$

pynag config --append "broker_module=/usr/lib64/nagios/brokers/npcdmod.o config_file=/etc/pnp4nagios/npcd.cfg"
pynag config --append "broker_module=/usr/lib64/check_mk/livestatus.o  /var/spool/nagios/cmd/livestatus"
pynag config --set "process_performance_data=1"
```

## Add nagios to apache group so it has permissions to pnp4nagios's session files

```
usermod -G apache nagios
```

## We need to restart npcd, both apache and nagios so new changes take effect

```
sudo systemctl restart nagios  &&  sudo systemctl enable nagios
sudo systemctl restart httpd && sudo systemctl enable httpd
service npcd restart &&  chkconfig npcd on
```
## We need to allow user nagios to restart nagios daemon

visudo 

## add the following three lines to the end of the file
q!
```
cat << EOT >> /etc/sudoers.d/adagios
# Nagios daemon control on CentOS 7
%nagios ALL = (root) NOPASSWD: /usr/bin/systemctl
EOT
```
* After the adding

```
[root@ilclnagios03t ~]# cat /etc/sudoers.d/adagios
Defaults:%nagios    !requiretty
%nagios             ALL = (root) NOPASSWD: /etc/init.d/nagios
%nagios             ALL = (root) NOPASSWD: /sbin/service nagios *
%nagios             ALL = (root) NOPASSWD: /usr/sbin/nagios -v /etc/nagios/nagios.cfg
# Nagios daemon control on CentOS 7
%nagios ALL = (root) NOPASSWD: /usr/bin/systemctl
[root@ilclnagios03t ~]#

```
## allow connection from all hosts

```
cat << EOT >> /etc/adagios/adagios.conf
#https://github.com/opinkerfi/adagios/issues/620
ALLOWED_HOSTS = ['*']
EOT

[root@nagios03t ~]# tail -2  /etc/adagios/adagios.conf
#https://github.com/opinkerfi/adagios/issues/620
ALLOWED_HOSTS = ['*']
[root@nagios03t ~]#

```
## Run the server

```
# shell command
host="127.0.0.1"
python /usr/lib/python2.7/site-packages/adagios/manage.py runserver ${host} :8000
# log
[root@ilclnagios03t ~]# python /usr/lib/python2.7/site-packages/adagios/manage.py runserver 127.0.0.1:8000
Validating models...

0 errors found
October 04, 2017 - 11:17:59
Django version 1.6.11.6, using settings 'adagios.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.

```

## Test connecting

[http://localhost:8000]



## Adjust settings

Go to Misc -> Settings Adjust "nagios url" appropriately, eg http://localhost/nagios

## Start nagios and httpd

```
systemctl start  httpd start
systemctl nagios start
```
## adagio in action

* configure screenshot
