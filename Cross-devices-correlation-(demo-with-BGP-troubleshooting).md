### collect data and store data in the database

The devices rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule) collects BGP details and monitor sessions state.  

The playbook [bgp-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-using-openconfig.playbook) uses the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule)  

### process the data stored in the database with a cross devices correlation

The network rule [compare-peer-type](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-peer-type.rule) queries the database updated by the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule), and compares the BGP peer type configured on 2 BGP peers (same peer type should be used)

The network rule [compare-as](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-as.rule) queries the database updated by the rule [check-bgp-state-using-openconfig](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/check-bgp-state-using-openconfig.rule), and compares the local-as configured on a router with the peer-as configured on one of his BGP peer (same AS should be used)

The playbook [bgp-troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-troubleshooting.playbook) uses the rule [compare-peer-type](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-peer-type.rule) and the rule rule [compare-as](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-as.rule)  

### demo

run the python script [bgp_troubleshooting.py](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/bgp_troubleshooting.py) to instanciate the playbook [bgp-troubleshooting](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/bgp-troubleshooting.playbook)


