telegraf is an open source collector written in GO.  
Telegraf collects data and writes them into a database.  
It is plugin-driven (it has input plugins, output plugins, ...)  

heathbot uses telegraf to collect data using SNMP (SNMP input plugin) and write the data collected to influxdb (influxdb output plugin).  

ssh to healthbot and run this command to list telegraf containers
```
$ docker ps | grep telegraf
```
Start a shell session in an telegraf container
```
$ docker exec -it <container-id> bash
```
Example with container_id 3c0070b7f7c6
```
$ docker exec -it 3c0070b7f7c6 bash
```
Run this command to print the telegraf version
```
bash-4.3# telegraf --version
```
Run this command to print the telegraf configuration file
```
bash-4.3# more  /etc/telegraf/telegraf.conf
```
