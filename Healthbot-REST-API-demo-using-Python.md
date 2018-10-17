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
```
python ./configure_healthbot.py
```
This added the details described in the file variables.yml (tables and views, devices, notifications, device-groups ...) 

Verify with healthbot GUI 

### Delete healthbot configuration 
```
python ./delete_healthbot_configuration 
```
This deleted the healthtbot running configuration (device groups, notifications, devices, ...).  
This also removed the tables and views listed in the file variables.yml 
