# Introduction

This module is meant to make automating nagios tasks easy.  No database is required.  All parsing is done directly from the nagios configuration files.

The parser works by loading each nagios object (identified by the 'define object {' statement), into a python dictionary.  All template values are retained.

## Methods

All object types (except service objects) are fetched using a unique key value.  Services must be fetched using a combination of 2 values (service_description and host).  The key that the objects are returned against can be changed from the default using the 'user_key' variable.

*Default Keys*
```
----------------------------------
host             host_name
hostgroup        hostgroup_name
service          name
servicegroup     servicegroup_name
contact          contact_name
contactgroup     contactgroup_name
timeperiod       timeperiod_name
command          command_name
----------------------------------
```
### edit_object(self, object_type, object_name, field, new_value, user_key = None)
This method is used to edit an object's value.

Example:
To change the alias of 'server01' to "Primary Server", use the following:

```
edit_object('host','server01', 'alias','Primary Server')
```

### delete_object(self, object_type, object_name, user_key = None)
This will delete a given object, and remove it from the configuration files.  This is NOT a method of totally deleting all references to a given object. It only deletes the object you specify

Example:
To delete 'server01', use the following:

```
delete_object('host','server01')
```

### get_host(self, object_name, user_key = None)
This method can be used on other objects as well, by subsituting the object type (get_hostgroup, get_contact, etc...)

Example:
To get a host named 'server01', use the following:

```
get_host('server01')
```

### get_service(self, target_host, service_description)
Slightly more complex than other get commands, because it requires 2 keys.  Given the host name and service_description, it will return the correct service object.

```
get_service('server01','MySQL Service')
```





## Usage Examples
```
drew examples # cat get_service.py 
#!/usr/bin/python
import os,sys

## Check the usage first
if len(sys.argv) != 3:
        sys.stderr.write("Usage:  %s 'Service Description' 'Host Name'\n" % (sys.argv[0]))
        sys.exit(2)

service_description = sys.argv[1]
target_host = sys.argv[2]

## This is for the custom nagios module
from pynag.Parsers import config

## Create the plugin option
nc = config('/etc/nagios/nagios.cfg')

## This loads all the configuration files into dictionaries
nc.parse()

## Return the service object
service = nc.get_service(target_host, service_description)

## Error handling, if the service isn't found
if not service:
        sys.stderr.write("Service not found: %s %s\n" % (service_description, target_host))
        sys.exit(2)

## print_conf outputs the service object in a way readable by nagios config
## files.  Special 'meta' values are displayed in commented blocks
print nc.print_conf(service)

```

Parser Output

```

drew examples # ./get_service.py "Cron Daemon" polarbear
# Configuration file /etc/nagios/services/linux-cron.cfg
# Edited by PyNag on Fri Oct 17 19:49:16 2008
# Values from templates:
#        active_checks_enabled          1                             
#        obsess_over_service            1                             
#        is_volatile                    0                             
#        process_perf_data              1                             
#        check_period                   24x7                          
#        notification_interval          1440                          
#        notification_period            24x7                          
#        retain_status_information      1                             
#        event_handler_enabled          1                             
#        flap_detection_enabled         1                             
#        notification_options           w,c,r                         
#        retry_check_interval           1                             
#        retain_nonstatus_information   1                             
#        notifications_enabled          1                             
#        contact_groups                 linux-admins                  
#        parallelize_check              1                             
#        passive_checks_enabled         1                             
#        max_check_attempts             3                             
#        check_freshness                0                             

define service {
         use                            linux-service                 
         service_description            Cron Daemon                   
         name                           Cron                          
         check_command                  check_snmp_process_w!cron!0   
         hostgroup_name                 linux_servers                 
         normal_check_interval          120                           
}

```

