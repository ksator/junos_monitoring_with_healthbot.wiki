# About the demo

We will use the python module ```requests``` to make REST API calls to healthbot to: 
- configure healthbot with an end to end configuration (adding tables and views, devices, rules, playbooks, notifications, device-groups, playbook instances ...)   
- collect healthbot configuration (printing devices configuration, device groups configuration ....),  
- delete healthbot configuration (removing device groups, notifications, devices, ...)

# Demo

## install the requirements 

run this command on ubuntu to install the ```requests``` python library  
```
pip install requests
```
## Describe healthbot desired configuration 

edit the file ``` python_input.yml``` to indicate healtbot ip address and credentials, and the healthbot desired configuration (devices ip address ...)  
```
vi  python_input.yml

```
## configure healthbot using Python

Run this command to configure healthbot with the details described in the file ```python_input.yml```  
This will add tables and views, devices, rules, playbooks, notifications, device-groups ... 

```
python ./configure_healthbot.py
```

## Verify healthbot configuration using Python
Run this verify you were able to configure Healthbot properly with the details described in the file ```python_input.yml```  .  
```
python ./audit_healthbot.py
```

## Delete healthbot configuration using Python

Run this command to delete the healthtbot configuration described in the file ```python_input.yml```  
This will also remove the tables and views listed in the file ```python_input.yml```
```
python ./delete_healthbot_configuration 
```
