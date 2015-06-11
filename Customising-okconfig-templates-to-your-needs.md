# Introduction

You want to customise the templates attached to a host when you add a host on adagios: Okconfig->Add host->Template. For example Standard Linux checks. The default checks don't fit your needs or you want to add to them. Its pretty easy when you know how.

# okconfig configuration

Listing out the files in the okconfig rpm gives an idea of whats in it.The main config file is /etc/okconfig.conf. If you check this file, you will see the examples dir. The examples files are the files to modify (/usr/share/okconfig/examples/linux.cfg-example); these are the files copied to a host. Don't touch the template files; they are not the default templates copied to new hosts (confusing huh?). I did not find any way to modify these example templates in the web gui (maybe a feature request?); thus modify them on the Linux command line. 

Modifying the template files (as opposed to the example files) might affect your ability to upgrade to a later okconfig release and get more checks.

Regarding new services and commands; just define these within the adagios web gui. Once you have them defined they can be added to the example templates. Services can be found under Configure->Services->Show service template. You can add a new service via Configure->Service->Add Service. Commands are more obvious: Configure->Commands.

# An example
