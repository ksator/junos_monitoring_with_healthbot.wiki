# About the demo

Let's use the python module ```requests``` to make REST API calls to healthbot.     
So we will use Python to: 
- configure healthbot (adding tables and views, devices, notifications, device-groups ...), 
- collect healthbot running/candidate configuration (devices configuration, device groups configuration ....),  
- delete healthbot configuration (removing device groups, notifications, devices, ...)

# Demo

## install healthbot  
This is not covered 

## install the requirements 

run this command on ubuntu to install the ```requests``` python library  
```
pip install requests
```
## clone this repository
```
git clone
cd 
```
## indicate some healthbot details (healtbot ip address and credentials, healthbot desired configuration) 
```
vi variables.yml
```
## configure healthbot with Python

Run this command to add to healthbot configuration the details you described in the file variables.yml (tables and views, devices, notifications, device-groups ...) 

```
python ./configure_healthbot.py
```

## Verify healthbot configuration 

### Verify healthbot configuration using GUI
This is not covered

### Verify healthbot configuration using Python
```
python ./audit_healthbot.py
```
### Delete healthbot configuration 

Run this command to delete the healthtbot running configuration (device groups, notifications, devices, ...).  
This will also remove the tables and views listed in the file variables.yml 
```
python ./delete_healthbot_configuration 
```
Verify using healthbot GUI/