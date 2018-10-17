# About the demo

we will use the python module ```requests``` to make REST API calls to healthbot.     
So we will use Python to: 
- configure healthbot (adding tables and views, devices, notifications, device-groups ...), 
- collect healthbot running/candidate configuration (devices configuration, device groups configuration ....),  
- delete healthbot configuration (removing device groups, notifications, devices, ...)

# Demo

### install healthbot  
This is not covered 

### install the requirements 

run this command on ubuntu to install the ```requests``` python library  
```
pip install requests
```
### clone this repository
```
git clone
cd 
```
### indicate some healthbot details (ip address, credentials, desired configuration) 
```
vi variables.yml
```
### configure healthbot

Run this command to add to healthbot configuration the details you described in the file variables.yml (tables and views, devices, notifications, device-groups ...) 

```
python ./configure_healthbot.py
```
Verify using healthbot GUI 

### Delete healthbot configuration 

Run this command to delete the healthtbot running configuration (device groups, notifications, devices, ...).  
This will also remove the tables and views listed in the file variables.yml 
```
python ./delete_healthbot_configuration 
```
Verify using healthbot GUI 
