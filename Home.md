Welcome to the wiki!

## About Healthbot
You can use Healthbot to:  
 - collect data from the network
 - store the data collected  
 - process the data collected

Here's the Healthbot documentation https://techlibrary.juniper.net/documentation/product/en_US/contrail-healthbot 

## About this repository

This repository has healthbot automation examples and healthbot configuration examples.  
It describes some of the heathbot components.  

## About the lab

#### Building blocks   
You will need:  
- Junos devices 
- One Ubuntu VM (16.04) with healthbot (1.0)

#### Management IP addresses 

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

#### Topology

You can use less Junos devices if you want (you need at least 2 devices to test protocols).  

![topology.png](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/resources/topology.png)  


## Instructions

- Download Healthbot https://support.juniper.net/support/downloads/  
- Install Healthbot  
- clone this repository
- Visit the repository wiki
