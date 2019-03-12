Here is a short description of the Healthbot rules available in this repository  

## Cross devices correlation

The rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule) collects BGP details using Openconfig and monitor sessions state.  

The rule [compare-peer-type](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-peer-type.rule)  queries the database updated by the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule), and compares the BGP peer type configured on 2 BGP peers (same peer type should be used)

The rule [compare-as](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-as.rule) queries the database updated by the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule), and compares the local-as configured on a router with the peer-as configured on one of his BGP peer (same AS should be used)

## Closed loop automation 

The rule [enforce-interfaces-state](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/enforce-interfaces-state.rule)  monitors interfaces status using openconfig.  
In case one of the interfaces monitored by this rule is disabled, Healthbot re-enabled it 

## Cross devices correlation and closed loop automation

The rule [collect-interfaces-mtu](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule) uses openconfig to  collect interfaces mtu and update the database with this.  

The rule [compare-interfaces-mtu](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-interfaces-mtu.rule)  queries the database updated by the rule [collect-interfaces-mtu](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule), compares the mtu of 2 connected interfaces, and in case of mtu mismacth, it changes the junos configuration to enforce the same mtu across the 2 connected interfaces  

## Automated zoom in for root cause analysis 

The devices rule [check-bgp-state-with-automatic-zoom](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-with-automatic-zoom.rule) collects BGP details, store data in the database, and monitor sessions state. This rule doesnt run advanced tests (no cross devices correlation for root cause analysis, just BGP sessions state monitoring). If a BGP session state moves to a non established state, this rule automatically instanciates a playbook with BGP troubleshooting rules.   

These BGP troubleshooting rules do not collect data from devices. They process the data stored in the database, with a cross devices correlation. These rules help to understand the root cause of BGP issues:
- The network rule [troubleshooting-peer-type](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/troubleshooting-peer-type) queries the database updated by the rule [check-bgp-state-with-automatic-zoom](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-with-automatic-zoom.rule), and compares the BGP peer type configured on 2 BGP peers (same peer type should be used)
- The network rule [troubleshooting-as](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/troubleshooting-as) queries the database updated by the rule [check-bgp-state-with-automatic-zoom](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-with-automatic-zoom.rule), and compares the local-as configured on a router with the peer-as configured on one of his BGP peer (same AS should be used)

## Machine learning 

The rule [check-bgp-routes-with-3-sigma](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-routes-with-3-sigma.rule) uses Openconfig to monitor the number of bgp prefixes received, and uses **3 sigma** machine learning algorithm to indicate if the current value is normal or not.  

The rule [check-bgp-routes-with-k-means](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-routes-with-k-means.rule) uses Openconfig to monitor the number of bgp prefixes received and uses **k-means** machine learning algorithm to indicate if the current value is normal or not.  

## Physical topology validation

The rule [collect-lldp](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-lldp.rule) uses Netconf and collects LLDP details and updates the database

The rule [check-lldp](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-lldp.rule) validates the physical topology. This rule doesnt collect data from devices. This rule compares the desired/expected LLDP details against LLDP details collected by the rule [collect-lldp](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-lldp.rule)

## Simple rules

These simple rules: 
- collect data from the network devices (using snmp, netconf, openconfig telemetry) 
- store data in the database
- query continously the healthbot database to compare the actual state (i.e last datapoint in the database) against the desired state (described in the healtbot rule)
- indicate the result in healthbot GUI and database  

As example: to continously checking if bgp sessions are established, ... 

#### Product name and software version analyzer 

The rule [check-system-info](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-system-info.rule) uses netconf to collect devices details and indicates if the product name and Junos version are the ones we expected or not  

The rule [check-hw-sw](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-hw-sw.rule) uses netconf collect devices details and indicates if the product name and Junos version are are the ones we expected or not  

So the two rules aboves achieve the same thing, using differents netconf rpc.  

#### OSPF

The rule [check-ospf-state-using-netconf](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-ospf-state-using-netconf.rule) monitors ospf state using netconf  

The rule [check-ospf-state-using-snmp](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-ospf-state-using-snmp.rule) monitors ospf state using snmp  

#### Interfaces

The rule [check-interfaces-status-using-snmp](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-interfaces-status-using-snmp.rule) monitors interfaces status using snmp   

The rule [check-interfaces-status-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-interfaces-status-using-openconfig.rule) monitors interfaces status using openconfig  

The rule [check-interfaces-description](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-interfaces-description.rule) uses openconfig to collect interfaces description and indicates which interfaces has no description configured   

#### BGP

The rule [check-bgp-state-using-netconf](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-netconf.rule) monitors bgp state using netconf  

The rule [check-bgp-state-using-snmp](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-snmp.rule) monitors bgp state using snmp  

The rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule) monitors bgp state using openconfig with recent Junos releases  

The rule [check-bgp-state-using-openconfig-bgp-path](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig-bgp-path.rule) monitors bgp state using openconfig with old Junos releases  

The rule [check-bgp-routes](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-routes.rule) monitors the number of bgp prefixes using Openconfig  

## Rules checking if a value increased compared to a previous value

The rule [bgp-flap-detection-using-netconf](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/bgp-flap-detection-using-netconf.rule) uses Netconf and monitors if BGP flaps increased  

The rule [monitor-interfaces-errors-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/monitor-interfaces-errors-using-openconfig.rule) uses Openconfig and monitors if errors increased  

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
