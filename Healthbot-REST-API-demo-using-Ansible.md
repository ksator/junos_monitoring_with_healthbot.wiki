# About this demo 

This playbook generates healthbot configuration for new devices, load and commit this change. It then also collects the healthtbot running configuration for devices.   

# Demo 

### install healthbot  
This is not covered 

### install ansible 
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
### generate ansible inventory
```
python ./generate_ansible_inventory.py
more hosts
```

### generate ansible variables 
```
python ./generate_vars_for_ansible.py
ls host_vars
```
### execute this playbook
```
ansible-playbook pb_configure_healthbot.yml --forks 1
```
### Verify on your Ansible server
```
more output/healthbot_running_config_for_devices.json
```
### Verify on healthbot GUI
This is not covered 


