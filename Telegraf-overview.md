telegraf is an open source collector written in GO.  
Telegraf collects data and writes them in to a database.  
It is plugin-driven (it has input plugins, output plugins, ...)  
heathbot uses telegraf to collect data using SNMP (SNMP input plugin) and write the data collected to influxdb (influxdb output plugin).  

ssh to healthbot
```
ssh root@10.49.102.129
```
Run this command to list telegraf containers
```
docker ps | grep telegraf
```
Start a shell session in an telegraf container
```
docker exec -it <container-id> bash
```
Example with container_id 3c0070b7f7c6
```
docker exec -it 3c0070b7f7c6 bash
```
Run this command to print the telegraf version
```
# telegraf --version
```
Run this command to print the telegraf configuration file
```
more  /etc/telegraf/telegraf.conf
```
