ssh to healthbot
```
$ ssh root@10.49.126.46
```
Run this command to list iagent containers
```
# docker ps | grep iagent
```
Start a shell session in an iagent container
```
# docker exec -it <container-id> bash
```
