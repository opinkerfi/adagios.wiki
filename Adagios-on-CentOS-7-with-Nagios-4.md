# Under construction, not ready yet.

This chapter shows how to install adagios on Centos 7 Server with Nagios and pnp4nagios already installed.

## CentOS 7 OS info.

```
# uname -a
Linux nagios01t 3.10.0-327.22.2.el7.x86_64 #1 SMP Thu Jun 23 17:05:11 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

```
## Install the opensource.is repositories

```
rpm -ihv http://opensource.is/repo/ok-release.rpm
yum update -y ok-release
# check the ok repo.
cat /etc/yum.repos.d/ok.repo 
# we should see following
[ok]
name=Opin Kerfi Public Repo - $basearch
baseurl=http://opensource.is/repo/rhel6/$basearch
failovermethod=priority
enabled=1
gpgcheck=0

[ok-testing]
name=Opin Kerfi Public Repo - Testing - $basearch
baseurl=http://opensource.is/repo/testing/rhel6/$basearch
failovermethod=priority
enabled=1
gpgcheck=0

```
## Centos users need to install the epel repositories

```
yum install -y epel-release
# We should see following two files.  
/etc/yum.repos.d/epel.repo  
/etc/yum.repos.d/epel-testing.repo

```

# If you don't know how to configure SElinux, put it in permissive mode:
```
sed -i "s/SELINUX=enforcing/SELINUX=permissive/" /etc/sysconfig/selinux
setenforce 0
```

## Install adagios and other needed packages
```
yum --enablerepo=ok-testing install -y \
git adagios okconfig acl python-setuptools 
```

## Check

```
[me@nagios01t ~]$ okconfig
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
  init          Initilize nagios to use okconfig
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
[me@nagios01t ~]$

```
## Now all the packages have been installed, and we need to do a little bit of configuration before we start doing awesome monitoring. Lets make sure adagios can write to nagios configuration files, and that it is a valid git repo so we have audit trail

```
cd /etc/nagios/
git init
git config user.name "yourname"
git config user.email "yourname@yourdomain.com"
git add *
git commit -m "Initial commit"
```

## Make sure nagios group will always have write access to the configuration files:

```
chown -R nagios /etc/nagios/* /etc/nagios/.git
setfacl -R -m group:nagios:rwx /etc/nagios/
setfacl -R -m d:group:nagios:rwx /etc/nagios/
```
## By default objects created by adagios will go to /etc/nagios/adagios so make sure that this directory exists and nagios.cfg contains a reference to this directory.
```
mkdir -p /etc/nagios/adagios
pynag config --append cfg_dir=/etc/nagios/adagios
```
# The status view relies on broker modules livestatus and pnp4nagios, so lets configure nagios.cfg to use those

```
pynag config --append "broker_module=/usr/lib64/nagios/brokers/npcdmod.o config_file=/etc/pnp4nagios/npcd.cfg"
pynag config --append "broker_module=/usr/lib64/mk-livestatus/livestatus.o /var/spool/nagios/cmd/livestatus"
pynag config --set "process_performance_data=1"
```

## Add nagios to apache group so it has permissions to pnp4nagios's session files

```
usermod -G apache nagios
```

## We need to restart both apache and nagios so new changes take effect
TODO: service command below fails with: Unit npcd.service failed to load: No such file or directory
```
service nagios restart ; chkconfig nagios on
service httpd restart ; chkconfig httpd on
service npcd restart ; chkconfig npcd on
```
## We need to allow user nagios to restart nagios daemon

visudo 

## add the following three lines to the end of the file

```
cat << EOT > /etc/sudoers.d/nagios-adagios
# Nagios daemon control on CentOS 7
Defaults:nagios !requiretty
nagios ALL = (root) NOPASSWD: /usr/bin/systemctl
EOT
```
