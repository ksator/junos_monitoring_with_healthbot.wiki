Here's a Healthbot REST API demo using Ansible 

### install ansible and healthbot  
This is not covered 

### clone this repository
```
git clone
cd 
```
### indicate some healthbot details (ip address, credentials, desired configuration) 
```
vi variables.yml
```
### generate ansible variables 
```
python ./generate_vars_for_ansible.py
ls host_vars
```
### execute this playbook
```
ansible-playbook pb_configure_healthbot.yml
```
### Verify on your Ansible server
```
more output/healthbot_running_config_for_devices.json
```
### Verify on healthbot GUI
This is not covered 


