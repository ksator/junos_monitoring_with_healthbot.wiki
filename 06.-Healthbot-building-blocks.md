Healthbot is installed in the directory ```/var/local/healthbot``` 
```
$ ls /var/local/healthbot 
```
Healthbot parameters such as port numbers are indicated in the file ```/var/local/healthbot/healthbot.sys``` 
```
$ more /var/local/healthbot/healthbot.sys
```
Check version
```
$ healthbot version
Healthbot vhealthbot-1.0.0
```
Check components version
```
$ healthbot version --detail
Healthbot vhealthbot-1.0.0
COMPONENT                     VERSION
jfit_alerta                   healthbot-1.0.0
jfit_analytical_engine        healthbot-1.0.0
jfit_api_server               healthbot-1.0.0
jfit_core                     healthbot-1.0.0
jfit_fluentd                  healthbot-1.0.0
jfit_gateway                  healthbot-1.0.0
jfit_grafana                  healthbot-1.0.0
jfit_gui                      healthbot-1.0.0
jfit_hbmon                    healthbot-1.0.0
jfit_iagent                   healthbot-1.0.0
jfit_influxdb                 healthbot-1.0.0
jfit_jtimon                   healthbot-1.0.0
jfit_kapacitor                healthbot-1.0.0
jfit_lfa                      1.2.4
jfit_mgd                      healthbot-1.0.0
jfit_postgres                 healthbot-1.0.0
jfit_redis                    healthbot-1.0.0
jfit_telegraf                 healthbot-1.0.0
ml                            healthbot-1.0.0

```
Healthbot uses several docker containers.  
Run this command to list docker images  
```
$ docker images
REPOSITORY               TAG                 IMAGE ID            CREATED             SIZE
jfit_iagent              healthbot-1.0.0     f8f2d72580c9        6 days ago          867MB
jfit_kapacitor           healthbot-1.0.0     cc9a6ca0f588        6 days ago          1.29GB
jfit_api_server          healthbot-1.0.0     74a3462d3cb4        6 days ago          688MB
jfit_gateway             healthbot-1.0.0     091311b31391        6 days ago          23.6MB
jfit_mgd                 healthbot-1.0.0     2b5cbedaf4bd        6 days ago          716MB
jfit_alerta              healthbot-1.0.0     cb63a6948c42        6 days ago          602MB
jfit_analytical_engine   healthbot-1.0.0     d773e9029d90        6 days ago          1.05GB
jfit_hbmon               healthbot-1.0.0     3e1f7b987020        6 days ago          806MB
jfit_lfa                 1.2.4               c30c51dfb954        6 days ago          2.47GB
jfit_fluentd             healthbot-1.0.0     6cb4e2eabca9        6 days ago          195MB
jfit_influxdb            healthbot-1.0.0     9bfb790b4a23        9 days ago          81.3MB
jfit_grafana             healthbot-1.0.0     d4df2a3f57dc        9 days ago          301MB
jfit_jtimon              healthbot-1.0.0     f26debdfd739        5 weeks ago         16MB
jfit_redis               healthbot-1.0.0     05097a3a0549        6 weeks ago         30MB
jfit_telegraf            healthbot-1.0.0     1c39f31c8702        3 months ago        44.6MB
jfit_postgres            healthbot-1.0.0     e6c5e6a76255        10 months ago       38.2MB

```
Display healthbot status
```
$ healthbot status
Name of service     Status
------------------------------
mgd                 Up
redis               Up
influxdb            Up
postgres            Up
api_server          Up
gateway             Up
lfa                 Up
grafana             Up
hbmon               Up
alerta              Up

```
run this command to list docker containers running:
```
$ docker ps
```
The list of running containers depends on HB configuration
- **jtimon** is used to collect data from junos devices using telemetry
- **telegraf** is used to collect data using SNMP
- **iagent** is used to collect data using Netconf
- **influxdb** is the database to store the data collected
- **Kapacitor** is used to process the data collected 
- **mgd** is Juniper management daemon (netconf server, cli) 

