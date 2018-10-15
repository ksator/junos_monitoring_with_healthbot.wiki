# Start a shell session in an iagent container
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

### Tables and Views (PyEZ)
```
# ls jfit/salt/_tables/
```
### SaltStack state files
top file
```
# more jfit/salt/top.sls   
```  
states files 
```
# ls jfit/salt/         
```
