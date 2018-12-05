# About Jtimon

jtimon is a grpc client.  
it is opensourced and written in GO  

https://github.com/nileshsimaria/jtimon  

# Jtimon and Healthbot 

Healthbot uses jtimon to collect telemetry on junos devices

Run these commands on healthbot to connect to jtimon container
```
$ docker ps | grep jtimon
```
```
$ docker exec -it <container-id> sh
```
Example with container_id 25791fbca153
```
$ docker exec -it 25791fbca153 sh
/u #
```
Run this command on jtimon container to read the jtimon config-file-list
```
/u # more /etc/jtimon/jti_oc_jtimon.json
```
Run this command on jtimon container to list the jtimon config files
```
/u # ls /etc/jtimon/configs/
```
Run this command on jtimon container to exit the container
```
/u # exit
$ 
```
run this command on healthbot to show logs from jtimon container
```
$ docker logs 25791fbca153 --tail 30
```
