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

## Junos version

In order to collect data from Junos using openconfig telemetry, the devices require the packages Junos packages ```openconfig``` and ```network agent```

```
jcluser@vMX1> show version | match "Junos:|openconfig|na telemetry"
Junos: 18.2R1.9
JUNOS na telemetry [18.2R1-S3.2-C1]
JUNOS Openconfig [0.0.0.10-1]
```

Starting with Junos OS Release 18.3R1: 
- the Junos OS image includes the ```OpenConfig``` package; therefore, you do not need anymore to install ```OpenConfig``` separately on your device.  
- the Junos OS image includes the ```Network Agent```, therefore, you do not need anymore to install the ```network agent``` separately on your device.  

This setup is using an older Junos release, so it is required to install these packages. 
