# How to start a shell session in an iagent container

### ssh to healthbot
```
$ ssh root@10.49.126.46
```
### Run this command to list iagent containers
```
# docker ps | grep iagent
```
### Start a shell session in an iagent container
```
# docker exec -it <container-id> bash
```
# iagent overview 

Iagent containers use PyEZ tables and views to collect data from Junos devices.  
PyEZ uses ncclient (NETCONF client implementation in Python).  
This is orchestrated by SaltStack.  

Start a shell session in an iagent container and execute these commands 

### Tables and Views (PyEZ)
```
# ls jfit/salt/_tables/
```
### SaltStack pillars
top file
```
# more /srv/pillar/top.sls 
```
pillars
```
# ls /srv/pillar/        
```
### SaltStack states 
top file
```
# more jfit/salt/top.sls   
```  
Schedulers 
```
# ls jfit/salt/         
```
### List the jobs currently scheduled 
```
# salt '*' schedule.list

```
### List the keys
```
# salt-key -L
```
### To see the Salt-proxy processes:
```
# ps -ef | grep salt-proxy
```
