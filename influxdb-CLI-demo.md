influxdb is an open source time series database written in GO.  

Healthbot uses influxdb (docker container)  
The data collected by Healthbot from network devices is stored in Influxdb  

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
## influxdb CLI demo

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
ksator.bgp/check-bgp-session-state-using-netconf
ksator.bgp/check-bgp-session-state-using-netconf/neighborship
ksator.bgp/check-bgp-session-state-using-snmp
ksator.bgp/check-bgp-session-state-using-snmp/check-bgp-session-state
>
```
```ksator.bgp``` is a topic.  
```check-bgp-session-state-using-netconf``` and ```check-bgp-session-state-using-snmp``` are rules.  
```neighborship``` is a trigger for the rule ```check-bgp-session-state-using-netconf```  
```bgpTable``` is a table (tables and views, ```bgp_sessions_state.yml```) used by Iagent sensor in the rule ```check-bgp-session-state-using-netconf```   
the OID ```1.3.6.1.2.1.15.3``` used by an SNMP sensor in the rule ```check-bgp-session-state-using-snmp``` 

```
> select * from bgpTable order by desc limit 10
name: bgpTable
time                flap_count hostname      peer-address     peer_address     peer_as peer_state  peer_type
----                ---------- --------      ------------     ------------     ------- ----------  ---------
1540339078480850323 0          10.49.102.160 11.0.0.107+179   11.0.0.107+179   11      Established Internal
1540339078480850323 0          10.49.102.160 11.0.0.102+179   11.0.0.102+179   11      Established Internal
1540339078480850323 0          10.49.102.160 11.0.0.105+179   11.0.0.105+179   11      Established Internal
1540339078480850323 0          10.49.102.160 11.0.0.106+179   11.0.0.106+179   11      Established Internal
1540339078480850323 1          10.49.102.160 11.0.0.103+179   11.0.0.103+179   11      Established Internal
1540339078480850323 1          10.49.102.160 11.0.0.104+52618 11.0.0.104+52618 11      Established Internal
1540339062516826641 1          10.49.102.160 11.0.0.103+179   11.0.0.103+179   11      Established Internal
1540339062516826641 1          10.49.102.160 11.0.0.104+52618 11.0.0.104+52618 11      Established Internal
1540339062516826641 0          10.49.102.160 11.0.0.102+179   11.0.0.102+179   11      Established Internal
1540339062516826641 0          10.49.102.160 11.0.0.105+179   11.0.0.105+179   11      Established Internal
>

```

```
> select * from "ksator.bgp/check-bgp-session-state-using-netconf" order by desc limit 10
name: ksator.bgp/check-bgp-session-state-using-netconf
time                _instance-id                             _playbook-name             hostname      peer-address     state
----                ------------                             --------------             --------      ------------     -----
1540339459450593015 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.107+179   Established
1540339459450593015 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.102+179   Established
1540339459450593015 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.105+179   Established
1540339459450593015 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.106+179   Established
1540339459450593015 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.103+179   Established
1540339459450593015 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.104+52618 Established
1540339443464142965 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.103+179   Established
1540339443464142965 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.104+52618 Established
1540339443464142965 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.107+179   Established
1540339443464142965 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf 10.49.102.160 11.0.0.106+179   Established
>

```

```
> select * from "ksator.bgp/check-bgp-session-state-using-netconf/neighborship" order by desc limit 10
name: ksator.bgp/check-bgp-session-state-using-netconf/neighborship
time                _instance-id                             _playbook-name             color hostname      message peer-address     session_is_established_when1 session_is_not_established_when1 state       used_fields
----                ------------                             --------------             ----- --------      ------- ------------     ---------------------------- -------------------------------- -----       -----------
1540339517037192312 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.102+179   True                                                          Established state
1540339517036747822 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.103+179   True                                                          Established state
1540339517036243313 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.104+52618 True                                                          Established state
1540339517035821121 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.105+179   True                                                          Established state
1540339517035286726 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.106+179   True                                                          Established state
1540339517024406601 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.107+179   True                                                          Established state
1540339487025197453 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.102+179   True                                                          Established state
1540339487024787780 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.103+179   True                                                          Established state
1540339487024291613 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.104+52618 True                                                          Established state
1540339487023792224 ["playbook_bgp_using_netconf_intance_1"] playbook_bgp_using_netconf green 10.49.102.160         11.0.0.105+179   True                                                          Established state
>

```
