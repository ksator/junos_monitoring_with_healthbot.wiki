You can use Heathbot to: 
- collect data from the network
- store the data collected
- process the data collected  
  

The ```then``` clause in Healtboth ```rules``` is used to set actions to be taken.  
These actions can be: 
- pre-defined-actions (ex: text message to show, color to show, ...) 
- User-Defined-Actions (UDA).  

UDA invoke functions. These functions are implemented in Python

[This directory](functions) has python functions.    
These python functions can be triggered by Healthbot rules.  

# Demo 

Here's an end-to-end example 

[This healthbot rule]() uses openconfig telemetry to monitor interfaces state (admin state, op state, ...) of Junos devices.  
If an interface is DOWN/DOWN, this rule triggers a User-Defined-Actions.  
This UDA invokes this [python code]().  

The python code invoked: 
- makes REST calls to healthbot to get the ip address and credentials of the "faulty" device   
- uses pyez to connect to the "faulty" device and to enable the disabled interface (i.e configuring the "faulty" device with ```delete interfaces {{ interface }} disable```)

[This healtboth playbook]() use this healthbot rule.  

