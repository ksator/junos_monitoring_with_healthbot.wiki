You can use Heathbot to: 
- collect data from the network
- store the data collected
- process the data collected  
  
The ```then``` clause in Healtboth ```rules``` is used to set actions to be taken.  
These actions can be: 
- pre-defined-actions (ex: text message to show, color to show, ...) 
- User-Defined-Actions (UDA).  

UDA invoke functions. These functions are implemented in Python.  
So you create your own python code, and healthbot will execute it automatically based on the data collected and the rules you defined. 

[This directory](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/functions) has python functions.    
These python functions can be triggered by Healthbot rules.  

# Rule driven automation demo 

Here's an end-to-end demo: 
- Healthbot will collect interfaces state 
- If you disable an interface on a device, healthbot will automatically re-enable it 

[This healthbot rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/enforce-interfaces-state.rule) uses openconfig telemetry to monitor interfaces state (admin state, op state, ...) of Junos devices.  
If an interface is DOWN/DOWN, this rule triggers a User-Defined-Actions.  
This UDA invokes this [python code](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/functions/enable_a_disabled_interface.py).  

The python code invoked: 
- makes REST calls to healthbot to get the ip address and credentials of the "faulty" device   
- uses pyez to connect to the "faulty" device and to enable the disabled interface, i.e configuring the "faulty" device with ```delete interfaces {{ interface }} disable```

[This healtboth playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/enforce-int-state.playbook) uses the above healthbot rule.  

So, to run this demo, you need to: 
- load this python UDA [code](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/functions/enable_a_disabled_interface.py) to healthbot
- load this healthbot [rule](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rules/enforce-interfaces-state.rule) to healthbot
- load this healthbot [playbook](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/playbooks/enforce-int-state.playbook) to healthbot
- configure healthbot with devices and a devices group
  - make sure your devices support openconfig 
- instantiate this playbook for a device group 

The script [rule_driven_automation.py](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/rule_driven_automation.py) executes the above tasks.  
Update this script with your healthbot and devices ip address and credentials  
```
$ vi rule_driven_automation.py
```
Run this command to execute this script
```
$ python ./rule_driven_automation.py
```
Healthbot is collecting interfaces state using openconfig telemetry.  
If you disable an interface on a device (```set interfaces {{ interface }} disable```), healthbot will automatically re-enable it (```delete interfaces {{ interface }} disable```). 
