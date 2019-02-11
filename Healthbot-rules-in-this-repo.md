Here is a short description of the Healthbot rules available in this repository  

## Basic closed loop automation 

The rule [enforce-interfaces-state.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/enforce-interfaces-state.rule) continuously monitors interfaces status using openconfig.  
In case one of the interfaces monitored by this rule is disabled, Healthbot re-enabled it (**closed loop automation**) 

## Cross devices correlation and closed loop automation

The rule [collect-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule) uses openconfig to continuously collect interfaces mtu and update the database with this.  

The rule [compare-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-interfaces-mtu.rule) continuously queries the database updated by the rule [collect-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule), compares the mtu of 2 connected interfaces (**cross devices correlation**), and in case of mtu mismacth, it changes the junos configuration (**closed loop automation**) to enforce the same mtu across the 2 connected interfaces  

## Machine learning 

The rule [check-bgp-routes-with-3-sigma.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-routes-with-3-sigma.rule) uses Openconfig to continuously monitor the number of bgp prefixes received, and uses **3 sigma** machine learning algorithm to indicate if the current value is normal or not.  

The rule [check-bgp-routes-with-k-means.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-routes-with-k-means.rule) uses Openconfig to continuously monitor the number of bgp prefixes received and uses **k-means** machine learning algorithm to indicate if the current value is normal or not.  

## Simple rules

These simple rules: 
- collect data from the network devices (using snmp, netconf, openconfig telemetry) 
- store data in the database
- query continously the healthbot database to compare the actual state (i.e last datapoint in the database) against the desired state (described in the healtbot rule)
- indicate the result in healthbot GUI and database  

As example: to continously checking if bgp sessions are established, ... 

#### Product name and software version analyzer 

The rule [check-system-info.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-system-info.rule) uses netconf to collect devices details and indicates if the product name and Junos version are the ones we expected or not  

The rule [check-hw-sw.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-hw-sw.rule) uses netconf collect devices details and indicates if the product name and Junos version are are the ones we expected or not  

So the two rules aboves achieve the same thing, using differents netconf rpc.  

#### OSPF

The rule [check-ospf-state-using-netconf.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-ospf-state-using-netconf.rule) monitors ospf state using netconf  

The rule [check-ospf-state-using-snmp.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-ospf-state-using-snmp.rule) monitors ospf state using snmp  

#### Interfaces

The rule [check-interfaces-status-using-snmp.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-interfaces-status-using-snmp.rule) monitors interfaces status using snmp   

The rule [check-interfaces-status-using-openconfig.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-interfaces-status-using-openconfig.rule) monitors interfaces status using openconfig  

The rule [check-interfaces-description.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-interfaces-description.rule) uses openconfig to collect interfaces description and indicates which interfaces has no description configured   

#### BGP

The rule [check-bgp-state-using-netconf.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-netconf.rule) monitors bgp state using netconf  

The rule [check-bgp-state-using-snmp.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-snmp.rule) monitors bgp state using snmp  

The rule [check-bgp-state-using-openconfig.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule) monitors bgp state using openconfig with recent Junos releases  

The rule [check-bgp-state-using-openconfig-bgp-path.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig-bgp-path.rule) monitors bgp state using openconfig with old Junos releases  

The rule [check-bgp-routes.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-routes.rule) monitors the number of bgp prefixes using Openconfig  

## Rules checking if a value increased compared to a previous value

The rule [bgp-flap-detection-using-netconf.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/bgp-flap-detection-using-netconf.rule) uses Netconf and monitors if BGP flaps increased  

The rule [monitor-interfaces-errors-using-openconfig.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/monitor-interfaces-errors-using-openconfig.rule) uses Openconfig and monitors if errors increased  

## Load these files to Healthbot

The directory [rules](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/rules) has rules  
The directory [playbooks](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/playbooks) has playbooks  
The directory [tables_and_views](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/tables_and_views) has tables and views  
The directory [functions](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/functions) has functions  

Load these files (rules, playbooks, functions, tables and views) to healthbot using  healthbot API with python: 

requirements
```
$ pip install requests
$ pip install pyyaml
```

update this file with healthbot ip address and credentials
```
$ vi add_files_to_healthbot.py
```

Run this command to load these tables and views, functions, rules and playbooks to your healthbot
```
$ python add_files_to_healthbot.py
```
