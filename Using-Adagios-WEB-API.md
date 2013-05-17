Adagios has a number of "rest style" web interfaces that are designed to make it easy for remote programs to interact with nagios.

To browse what it available open up the following urls in browser:
* /adagios/rest/okconfig - wrapper around okconfig api
* /adagios/rest/pynag - useful methods for viewing and editing configuration files
* /adagios/rest/status - Good for interactive with status interface and sending commands to nagios

Formats supported include:

* Text
* JSON
* XML

In general the following quirks apply
* Access variables by using HTTP GET without querystrings
* Access python methods by using HTTP POST and parameters as querystrings

# Python examples

print all hosts:
```
import requests
import json

url = "http://localhost/adagios/rest/pynag/json/get_objects?object_type=host"

result = requests.get(url)
json_data = result.content
hosts = json.loads( json_data )

for i in hosts:
  print i
```
