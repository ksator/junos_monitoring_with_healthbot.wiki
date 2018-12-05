## Building blocks   
You will need:  
- Junos devices 
- One Ubuntu VM (16.04) with healthbot (1.0)

## Management IP addresses 

Here are the management ip addresses I am using in my scripts.  
Update the scripts to use the management ip addresses of your lab.  
You can use less Junos devices if you want (you need at least 2 devices to test protocols).    

| Device        | Management IP address           |
| ------------- |:-------------:| 
| healthbot        | 100.123.35.0 |
| vMX1      | 100.123.1.0 |
| vMX2      | 100.123.1.1   |
| vMX3      | 100.123.1.2   |
| vMX4      | 100.123.1.3   |
| vMX5      | 100.123.1.4   |
| vMX6      | 100.123.1.5   |
| vMX7      | 100.123.1.6   |

## Topology

You can use less Junos devices if you want (you need at least 2 devices to test protocols).  

![topology.png](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/resources/topology.png)  

## Configure the lab

we will the python script [configure_junos.py](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/configure_junos.py) to configure the lab.

```
$ pip install junos-eznc
$ pip install jinja2
```
```
$ python configure_junos.py
configured device vMX1
configured device vMX2
configured device vMX3
configured device vMX4
configured device vMX5
configured device vMX6
configured device vMX7
```


