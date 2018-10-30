
This Ansible playbook generates healthbot configuration for new devices, load and commit this change. It then also collects the healthtbot running configuration for devices.  
So this is a very basic demo.    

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
### indicate healthbot ip address and credentials, and devices you want to add to healthbot
```
vi ansible_input.yml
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
ls ansible_output/
more ansible_output/healthbot_running_config_for_devices.json
```


