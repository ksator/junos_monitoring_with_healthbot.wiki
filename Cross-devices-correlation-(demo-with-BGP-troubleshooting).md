### collect data and store data in the database

The devices rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule) collects BGP details and monitor sessions state.  

The playbook [bgp-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-using-openconfig.playbook) uses the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule)  

### process the data stored in the database with a cross devices correlation

The network rule [compare-peer-type](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-peer-type.rule) queries the database updated by the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule), and compares the BGP peer type configured on 2 BGP peers (same peer type should be used)

The network rule [compare-as](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-as.rule) queries the database updated by the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule), and compares the local-as configured on a router with the peer-as configured on one of his BGP peer (same AS should be used)

The playbook [bgp-troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-troubleshooting.playbook) uses the rule [compare-peer-type](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-peer-type.rule) and the rule rule [compare-as](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-as.rule)  

### demo

Instanciate the playbook [bgp-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-using-openconfig.playbook)  

![BGP_monitoring_vmx1_issue.png](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/resources/BGP_monitoring_vmx1_issue.png)

Run the python script [bgp_troubleshooting.py](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/bgp_troubleshooting.py) to instanciate the playbook [bgp-troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-troubleshooting.playbook) for: 
- vmx1 <-> vmx4 
- vmx1 <-> vmx5
- vmx1 <-> vmx6
- vmx1 <-> vmx7
- vmx2 <-> vmx4
- vmx2 <-> vmx5
- vmx2 <-> vmx6
- vmx2 <-> vmx7
- vmx3 <-> vmx4
- vmx3 <-> vmx5
- vmx3 <-> vmx6
- vmx3 <-> vmx7

Healthbot shows the root cause of the issue (AS configuration mismatch between vMX4 local-as and vMX1 remote-as) 

![bgp-troubleshooting.png](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/resources/bgp-troubleshooting.png)  






