Draft

This document explains how to install Adagios and Naemon on different platforms. We recommend using redhat based platform because that is what the adagios developers use, so that one is tested the most.

If you find any errors in these docs, please be so kind to either update the wiki or file an issue in the issue tracker.


## Installing on redhat based systems
This chapter shows how to install naemon and adagios from scratch on redhat, centos or fedora based machines.

```
# First install the opensource.is and consol labs repositories
rpm -ihv http://opensource.is/repo/ok-release.rpm
rpm -Uvh https://labs.consol.de/repo/stable/rhel6/i386/labs-consol-stable.rhel6.noarch.rpm
yum update -y ok-release

# Redhat/Centos users need to install the epel repositories (fedora users skip this step)
yum install -y epel-release

# Install naemon, adagios and other needed packages
yum --enablerepo=ok-testing install -y pnp4nagios mk-livestatus naemon git adagios okconfig acl

# If you don't know how to configure SElinux, put it in permissive mode:
sed -i "s/SELINUX=enforcing/SELINUX=permissive/" /etc/sysconfig/selinux
setenforce 0

# Now all the packages have been installed, and we need to do a little bit of
# configuration before we start doing awesome monitoring

# Lets make sure adagios can write to nagios configuration files, and that
# it is a valid git repo so we have audit trail
cd /etc/naemon/
git init
git add .
git commit -a -m "Initial commit"

# Make sure naemon group will always have write access to the configuration files:
chown -R naemon:naemon /etc/naemon
# ACL group permissions need g+rwx
chmod g+rwx -R /etc/naemon
setfacl -R -m group:naemon:rwx -m d:group:naemon:rwx /etc/naemon/

# Make sure nagios doesn't interfere
cd /etc/nagios
mv nagios.cfg cgi.cfg disabled/

# Make objects created by adagios go to /etc/naemon/adagios
mkdir -p /etc/naemon/adagios
pynag config --append cfg_dir=/etc/naemon/adagios

# Make adagios naemon aware
sed -i 's|/etc/nagios/passwd|/etc/naemon/htpasswd|g' /etc/httpd/conf.d/adagios.conf
sed -i '
    s|/etc/nagios/nagios.cfg|/etc/naemon/naemon.cfg|g
    s|nagios_url = "/nagios|nagios_url = "/naemon|g
    s|/etc/nagios/adagios/|/etc/naemon/adagios/|g
    s|/etc/init.d/nagios|/etc/init.d/naemon|g
    s|/usr/sbin/nagios|/usr/bin/naemon|g' /etc/adagios/adagios.conf

# Add nagios to apache group so it has permissions to pnp4nagios's session files
usermod -G apache naemon

# We need to restart both apache and nagios so new changes take effect
service naemon restart ; chkconfig naemon on
service httpd restart ; chkconfig httpd on
```



## Installing on debian based systems
This chapter shows how to install nagios, and adagios from scratch on debian based machines.


```
# Install the opensource.is repositories put a line like this into your apt sources
# If you do not have the file /etc/lsb-release on your system you have to know
# the codename for your distribution so you can add the right repositories
#
# For example: Ubuntu 12.04 is "precise" and Debian 7 is "wheezy"
source /etc/lsb-release
echo "deb http://opensource.is/repo/debian $DISTRIB_CODENAME main" > /etc/apt/sources.list.d/opensource.is.list
apt-get update -y

# Install pre-requisits
apt-get install nagios3 git libapache2-mod-wsgi check-mk-livestatus pynag  -y

# Install adagios
apt-get install adagios -y


# If you plan on using the built-in status view in adagios you need these:
pynag config --append "broker_module=/usr/lib/check_mk/livestatus.o /var/lib/nagios3/rw/livestatus"

# New objects created with adagios go here, make sure nagios is reading
# that directory
mkdir -p /etc/nagios3/adagios
pynag config --append cfg_dir=/etc/nagios3/adagios


# Create git repo which adagios uses for version control
cd /etc/nagios3/
git init
git add .
git commit -a -m "Initial commit"

# Make sure nagios group will always have write access to the configuration files:
chown -R nagios /etc/nagios3 /etc/adagios

# Install pnp4nagios and get graphs working
apt-get install pnp4nagios -y
pynag config --set "process_performance_data=1"
pynag config --append "broker_module=/usr/lib/pnp4nagios/npcdmod.o config_file=/etc/pnp4nagios/npcd.cfg"
usermod -G www-data nagios
sed -i 's/RUN.*/RUN="yes"/' /etc/default/npcd
service npcd start


# Restart nagios so new configuration changes are applied
service nagios3 restart
```

## Installing from pip
If you are a python developer, or for some reasons the packages above do not work for you, adagios can be installed with pip by running the following command:

```
pip install pynag adagios
```

This assumes you already have a working monitoring environment and nagios, livestatus are already configured. Please consults the redhat or debian guides on how to configure everything.

## Configuration on non-standard set ups

If you install adagios from packages, it will assume that you are running nagios from packages as well. If you have installed nagios in a different location, or if you are using another monitoring core (naemon, icinga, shinken, etc) there are a few things you need to configure. 

Keep an eye our for the following, if you have non standard paths:

* Adagios main config (/etc/adagios/adagios.conf) Make sure paths to nagios.cfg and the nagios binary are correct
* Apache config file (/etc/httpd/conf.d/adagios.conf on rhel) - make sure adagios runs as a user that has access to the nagios.cfg file

## Other resources
- [[Install from source on Fedora]]
- [[Installing Adagios from source on Debian]]