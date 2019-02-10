Welcome to the wiki!

[Lab description](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Lab-description)  
[Junos packages](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Junos-packages)  
[Openconfig yang modules](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Openconfig-yang-modules)  
[YANG modules validation and tree representation](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/YANG-modules-validation-and-tree-representation)  
[Junos configuration](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Junos-configuration)  
[Healthbot building blocks](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-building-blocks)  
[Healthbot CLI](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-CLI)  
[Healthbot NETCONF and YANG](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-NETCONF-and-YANG)  
[Healthbot files management (rules, playbooks) with CLI](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-files-management-(rules,-playbooks)-with-CLI)  
[Healthbot files management (rules, playbooks, functions, tables and views) with CURL](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-files-management-(rules,-playbooks,-functions,-tables-and-views)-with-CURL)  
[Healthbot files management (rules, playbooks, functions, tables and views) with Python](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-files-management-(rules,-playbooks,-functions,-tables-and-views)-with-Python)  
[Healthbot REST calls with CURL](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-REST-calls-with-CURL)  
[Healthbot REST calls with Jupyter notebook](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-REST-calls-with-Jupyter-notebook)  
[Healthbot REST calls with Python](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-REST-calls-with-Python)  
[Healthbot REST calls with Ansible](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Healthbot-REST-calls-with-Ansible)  
[Telegraf troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Telegraf-troubleshooting)  
[iagent troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/iagent-troubleshooting)  
[Influxdb troubleshooting using CLI](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Influxdb-troubleshooting-using-CLI)  
[Influxdb troubleshooting using python](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Influxdb-troubleshooting-using-python)  
[Kapacitor troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Kapacitor-troubleshooting)  
[Closed loop automation](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Closed-loop-automation)  
[Jtimon troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/wiki/Jtimon-troubleshooting)  





## About Healthbot
You can use Healthbot to collect data from the network, store the data collected, process the data collected.  
Here's the Healthbot documentation https://techlibrary.juniper.net/documentation/product/en_US/contrail-healthbot 

## About this repository

This repository has healthbot automation examples and healthbot configuration examples.  
It describes some of the heathbot components.  

## Instructions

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
- clone this repository
   ```
   $ cd 
   $ git clone https://github.com/ksator/junos_monitoring_with_healthbot.git
   $ cd junos_monitoring_with_healthbot
   ```
- Visit the repository wiki to get the instructions https://github.com/ksator/junos_monitoring_with_healthbot/wiki
