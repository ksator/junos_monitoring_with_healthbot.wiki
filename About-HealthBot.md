You can use HealthBot to collect data from the network (using SNMP, NETCONF, OpenConfig ...), store the data collected in it's database, process the data collected.  

Healthbot has CLI, GUI, API.  

Here's the HealthBot documentation https://techlibrary.juniper.net/documentation/product/en_US/contrail-healthbot 


## Instructions to install HealthBot

- Install Docker (Docker is required before to install Healthbot)
- Download Healthbot from https://support.juniper.net/support/downloads/  
- Install Healthbot  
  Example with ```healthbot-1.0.0.tar.gz``` file
  ```
  $ tar xvf healthbot-1.0.0.tar.gz
  $ cd healthbot-1.0.0
  $ sudo ./install
  ```

- Start Healthbot
  ```
  $ healthbot start
  ```  

