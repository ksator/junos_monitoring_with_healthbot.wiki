# About Influxdb

influxdb is an open source time series database written in GO.  

# About Healthbot 

Healthbot uses influxdb (docker container)  
The data collected by Healthbot from network devices is stored in Influxdb  

# influxdb CLI demo

## Start a shell session in influxdb container

ssh to healthbot
```
$ ssh root@10.49.126.46
```
Run this command 
```
# docker ps | grep influxdb
```
Start a shell session in influxdb container
```
# docker exec -it <container-id> bash
```
## influxdb CLI

Run this command

```
# influx
```
To list the databases, run this command. 

```
> show databases
name: databases
name
----
_internal
Group1_vmx101
Group1_vmx102
Group1_vmx103
Group1_vmx104
Group1_vmx105
Group1_vmx106
Group1_vmx107
Group2_vmx103
Group2_vmx104
>
```
There is one database per device group/device pair.  
To use the database related to the group ```Group1``` and device ```vmx101```, run this command

```
> use Group1_vmx101
Using database Group1_vmx101
```
Run this command to list measurements.  

```
> show measurements
name: measurements
name
----
Group1_vmx101.1.3.6.1.2.1.15.3
bgpTable
jfit_sensor_health
ksator.bgp/check-bgp-session-state
ksator.bgp/check-bgp-session-state-using-netconf
ksator.bgp/check-bgp-session-state-using-netconf/neighborship
ksator.bgp/check-bgp-session-state-using-snmp
ksator.bgp/check-bgp-session-state-using-snmp/check-bgp-session-state
ksator.bgp/check-bgp-session-state/neighborship
>
```
```ksator.bgp``` is a topic.  
```check-bgp-session-state-using-netconf``` and ```check-bgp-session-state-using-snmp``` are rules.  
```neighborship``` is a trigger for the rule ```check-bgp-session-state-using-netconf```  
```bgpTable``` is the table (tables and views ```bgp_sessions_state.yml```) used by Iagent in the rule ```check-bgp-session-state-using-netconf```  
bgpTable  
(PyEZ Tables and Views - bgp_sessions_state.yml - Iagent - Configured in a rule - used in a playbook instance)  
```
> select * from bgpTable order by desc limit 15
name: bgpTable
time                flap_count hostname      peer-address   peer_address   peer_as peer_state  peer_type
----                ---------- --------      ------------   ------------   ------- ----------  ---------
1539867623905661158 0          10.49.102.160 11.0.0.107+179 11.0.0.107+179 11      Established Internal
1539867623905661158 0          10.49.102.160 11.0.0.105+179 11.0.0.105+179 11 	   Established Internal
1539867623905661158 0          10.49.102.160 11.0.0.102+179 11.0.0.102+179 11      Established Internal
1539867623905661158 0          10.49.102.160 11.0.0.106+179 11.0.0.106+179 11      Established Internal
1539867623905661158 1          10.49.102.160 11.0.0.103+179 11.0.0.103+179 11      Established Internal
1539867623905661158 0          10.49.102.160 11.0.0.104+179 11.0.0.104+179 11      Established Internal
1539867606878508072 1          10.49.102.160 11.0.0.103+179 11.0.0.103+179 11      Established Internal
1539867606878508072 0          10.49.102.160 11.0.0.104+179 11.0.0.104+179 11      Established Internal
1539867606878508072 0          10.49.102.160 11.0.0.107+179 11.0.0.107+179 11      Established Internal
1539867606878508072 0          10.49.102.160 11.0.0.106+179 11.0.0.106+179 11      Established Internal
1539867606878508072 0          10.49.102.160 11.0.0.105+179 11.0.0.105+179 11      Established Internal
1539867606878508072 0          10.49.102.160 11.0.0.102+179 11.0.0.102+179 11      Established Internal
1539867590815303585 0          10.49.102.160 11.0.0.105+179 11.0.0.105+179 11      Established Internal
1539867590815303585 0          10.49.102.160 11.0.0.102+179 11.0.0.102+179 11      Established Internal
1539867590815303585 1          10.49.102.160 11.0.0.103+179 11.0.0.103+179 11      Established Internal
>
```

protocol.bgp/ast (rule protocol.bgp/ast - used in a playbook instance) 
```
> select * from "protocol.bgp/ast" order by desc limit 15
name: protocol.bgp/ast
time                _instance-id _playbook-name hostname      peer-address   state
----                ------------ -------------- --------      ------------   -----
1539867920881566969 ["ast774"]   ast            10.49.102.160 11.0.0.107+179 Established
1539867920881566969 ["ast774"]   ast            10.49.102.160 11.0.0.105+179 Established
1539867920881566969 ["ast774"]   ast            10.49.102.160 11.0.0.102+179 Established
1539867920881566969 ["ast774"]   ast            10.49.102.160 11.0.0.106+179 Established
1539867920881566969 ["ast774"]   ast            10.49.102.160 11.0.0.103+179 Established
1539867920881566969 ["ast774"]   ast            10.49.102.160 11.0.0.104+179 Established
1539867903918527118 ["ast774"]   ast            10.49.102.160 11.0.0.103+179 Established
1539867903918527118 ["ast774"]   ast            10.49.102.160 11.0.0.104+179 Established
1539867903918527118 ["ast774"]   ast            10.49.102.160 11.0.0.107+179 Established
1539867903918527118 ["ast774"]   ast            10.49.102.160 11.0.0.106+179 Established
1539867903918527118 ["ast774"]   ast            10.49.102.160 11.0.0.105+179 Established
1539867903918527118 ["ast774"]   ast            10.49.102.160 11.0.0.102+179 Established
1539867886849635000 ["ast774"]   ast            10.49.102.160 11.0.0.105+179 Established
1539867886849635000 ["ast774"]   ast            10.49.102.160 11.0.0.102+179 Established
1539867886849635000 ["ast774"]   ast            10.49.102.160 11.0.0.103+179 Established
```

protocol.bgp/ast/neighborship (rule protocol.bgp/ast - trigger neighborship - used in a playbook instance) 

```
>
> select * from "protocol.bgp/ast/neighborship" order by desc limit 15
name: protocol.bgp/ast/neighborship
time                _instance-id _playbook-name color hostname      is-establish_when1 is_not_established_when1 message peer-address   state       used_fields
----                ------------ -------------- ----- --------      ------------------ ------------------------ ------- ------------   -----       -----------
1539867894503298655 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.102+179 Established state
1539867894501441671 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.103+179 Established state
1539867894500637501 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.104+179 Established state
1539867894498746643 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.105+179 Established state
1539867894498471474 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.106+179 Established state
1539867894498045999 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.107+179 Established state
1539867864502309793 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.102+179 Established state
1539867864501769791 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.103+179 Established state
1539867864501278607 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.104+179 Established state
1539867864500777259 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.105+179 Established state
1539867864500297711 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.106+179 Established state
1539867864499639230 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.107+179 Established state
1539867834500253838 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.102+179 Established state
1539867834499812571 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.103+179 Established state
1539867834499121983 ["ast774"]   ast            green 10.49.102.160 True                                                11.0.0.104+179 Established state
>
```
