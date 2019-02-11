We will use one rule to collect data and update the database, and another rule to process/query the database and take actions.  

## Collect interfaces MTU

The rule [collect-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule) uses openconfig to continuously collect interfaces mtu and update the database with this.  
 
The playbook [collect-mtu.playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/collect-mtu.playbook) uses the rule [collect-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule).  

You need to instanciate the playbook [collect-mtu.playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/collect-mtu.playbook) for a device group.  

The playbook [collect-mtu.playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/collect-mtu.playbook) doesnt show any data in Healthbot GUI because the rule [collect-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule) doesnt use any `trigger`   

Purpose of above rule and playbook is only to collect data and update the database. There is no database processing/queries in the above rule.  

## Compare interfaces MTU across two differents devices, and enforce same MTU 

The rule [compare-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-interfaces-mtu.rule) continuously queries the database updated by the rule [collect-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/collect-interfaces-mtu.rule), compares the mtu of 2 connected interfaces (**cross devices correlation**), and in case of mtu mismacth, it changes the junos configuration (**closed loop automation**) to enforce the same mtu across the 2 connected interfaces  

The rule [compare-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-interfaces-mtu.rule) is a `network-rule`  

The rule [compare-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-interfaces-mtu.rule) uses UDA (User Defined Action) the python script 

The playbook [compare-mtu.playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/compare-mtu.playbook) uses the rule [compare-interfaces-mtu.rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/compare-interfaces-mtu.rule)  

You need to instanciate the playbook [compare-mtu.playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/compare-mtu.playbook)  
