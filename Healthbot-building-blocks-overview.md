# install Heathbot
Download, install, and start Healthbot.  
This is not covered 

# Verify

Healthbot is installed in the directory ```/var/local/healthbot``` 
```
$ ls /var/local/healthbot 
```
Healthbot parameters such as port numbers are indicated in the file ```/var/local/healthbot/healthbot.sys``` 
```
$ more /var/local/healthbot/healthbot.sys
```
Check if all the images are present
```
$ healthbot version --detail
```
Healthbot uses several docker containers.  
Run this command to list docker images  
```
$ docker images
```
```
$ healthbot status
```
run this command to list docker containers running:
```
$ docker ps
```

