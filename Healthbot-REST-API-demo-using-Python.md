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
This added tables and views, and  created devices, notifications, device-groups ...  
Verify with healthbot GUI 
### Delete healthbot configuration 
```
python ./delete_healthbot_configuration
```
This deleted the healtbot configuration (device groups, notifications, devices, ...) and removed your own tables and views.  
