We have an excellent guide in the [Adagios Readme](https://github.com/opinkerfi/adagios/blob/master/README.md) on how to install Adagios on with yum or from source. For non-supported platforms please feel free to reference the docs below.




## Installing on debian
This chapter shows how to install nagios, and adagios from scratch on debian based machines.


```
# Install the opensource.is repositories put a line like this into your apt sources
# If you do not have the file /etc/lsb-release on your system you have to know
# the codename for your distribution so you can add the right repositories
#
# For example: Ubuntu 12.04 is "precise" and Debian 7 is "wheezy"
source /etc/lsb-release
echo "deb http://opensource.is/repo/debian $DISTRIB_CODENAME main" > /etc/apt/sources.list.d/opensource.is.list
apt-get update

# Install pre-requisits
apt-get install nagios3 git libapache2-mod-wsgi check-mk-livestatus pynag 

# Install adagios
apt-get install adagios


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
apt-get install pnp4nagios
pynag config --set "process_performance_data=1"
pynag config --append "broker_module=/usr/lib/pnp4nagios/npcdmod.o config_file=/etc/pnp4nagios/npcd.cfg"
usermod -G www-data nagios
sed -i 's/RUN.*/RUN="yes"/' /etc/default/npcd
service npcd start


# Restart nagios so new configuration changes are applied
service nagios3 restart
```


== Other resources ==:
- [[Install from source on Fedora]]
- [[Installing Adagios from source on Debian]]