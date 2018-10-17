# About Influxdb

influxdb is an open source time series database written in GO.  
Healthbot uses influxdb (docker container)  

# influxdb CLI demo

## Start a shell session in influxdb container

### ssh to healthbot
```
$ ssh root@10.49.126.46
```
### Run this command 
```
# docker ps | grep influxdb
```
### Start a shell session in influxdb container
```
# docker exec -it <container-id> bash
```
# influxdb CLI

Start a shell session in influxdb container and run these commands

```
# influx
Connected to http://localhost:8086 version 1.3.6
InfluxDB shell version: 1.3.6
```
To list the databases, run this command. 
```
> show databases
```
There is one database per device group/device pair.  
To use the database related to the device group group1 and device vmx101, run this command
```
> use group1_vmx101
```
Run this command to list measurements.  
```
> show measurements
```


