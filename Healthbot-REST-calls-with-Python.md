We will use the python module ```requests``` to make REST calls to healthbot to: 
- configure healthbot with an end to end configuration
- collect and print the healthbot configuration 
- delete healthbot configuration

# Demo

## install the requirements 

run this command on ubuntu to install these python libraries  
```
$ pip install requests
$ pip install pyyaml
$ pip install jinja2
```
## Describe healthbot desired configuration 

edit the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml) to indicate healthbot ip address and credentials, and the healthbot desired configuration (devices ip address ...)  
```
$ vi  python_input.yml
```

## configure healthbot using Python

Run this command to configure healthbot with the details described in the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml)  
This will add an end to end configuration:  
   - tables and views for BGP
   - devices
   - topics and rules to monitor BGP using 
     - SNMP
     - NETCONF
   - playbooks 
   - notifications
   - device-groups (including playbook instances)

```
$ python ./configure_healthbot.py
```

## Verify healthbot configuration using Python
Run this command to verify you were able to configure Healthbot properly with the details described in the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml).  
This will collect configuration from Healthbot and print it.
```
$ python ./audit_healthbot_configuration.py

```

## Delete healthbot configuration using Python

Run this command to delete the healthtbot configuration described in the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml)  
This will delete:  
   - device-groups (including playbook instances)
   - playbooks 
   - topics and rules 
   - notifications
   - devices

This will also remove the tables and views listed in the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml)
```
$ python python ./delete_healthbot_configuration.py
```
