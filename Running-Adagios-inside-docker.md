Docker is a convenient way to start up and test a clean instance of adagios for testing purposes.

If you are looking to simply try out the look and feel of the latest stable version of adagios, the [live demo](http://demo.adagios.org) might be more suited for you.


```
# To start up the latest stable version of adagios:
docker run -i -t palli/adagios:latest-stable

# Or the same, with the latest testing version:
docker run -i -t palli/adagios:latest-test

# Sometimes specific images exist for specific versions:
docker run -i -t palli/adagios:1.5.0

# Or do a pip install from latest git commit on github
docker run -i -t palli/adagios:latest-github
```

The docker images will print the ip address of the docker instance to screen and start up bash. Follow this up by:

* opening http://YOURIP:80/adagios/status/services
* username = nagiosadmin
* password = nagiosadmin


### docker development area
If you are developing a feature and want to see what it looks like in a clean environment. You can also start
an adagios instance that binds to pynag and adagios directories on your local server.

This instance will start adagios inside apache on port 80, and additionaly start up the django development server on port 8000
```
ADAGIOS=/home/palli/projects/adagios
PYNAG=/home/palli/projects/pynag
docker run -i -t -v $ADAGIOS:/opt/adagios -v $PYNAG:/opt/pynag palli/adagios:local-git
```






