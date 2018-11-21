influxdb is an open source time series database written in GO.  

Healthbot uses influxdb (docker container)  
The data collected by Healthbot from network devices is stored in Influxdb  

In the below demo, we will use Python to configure healthbot. It will collect data from the network and save the data collected in Influxdb. We will then use Influxdb CLI to query the database.  

## Configure healthbot to collect some data from network devices

- edit the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml) to indicate healtbot ip address and credentials
```
$ vi  python_input.yml
```
- Run this command to configure healthbot with the details described in the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml)
```
$ python ./configure_healthbot.py
```
- so, healthbot is now configured with 
  - devices ```vmx101``` to ```vmx107``` 
  - The rule ```check-bgp-state-using-netconf```. 
    - This rule uses an iagent sensor with the table and view ```bgp_sessions_state.yml```
  - The rule ```check-bgp-state-using-snmp```. 
    - This rule uses an SNMP sensor.
  - The playbook ```bgp-using-netconf``` 
    - This playbook uses the rule ```check-bgp-state-using-netconf```
  - The playbook ```bgp-using-snmp``` 
    - This playbook uses the rule ```check-bgp-state-using-snmp```
  - The device group ```Group1``` is configured with 
    - devices ```vmx101``` to ```vmx107``` 
    - an instance of the playbook ```bgp-using-netconf```
  - The device group ```Group3``` is configured with 
    - devices ```vmx103``` and ```vmx104``` 
    - an instance of the playbook ```bgp-using-snmp```

## Start a shell session in influxdb container

ssh to healthbot
```
$ ssh root@10.49.102.129
```
Run the command influx
```
$ docker ps | grep influxdb
```
Start a shell session in influxdb container
```
$ docker exec -it <container-id> bash
```
Example with the container_id b8897cfb9d8c
```
$ docker exec -it b8897cfb9d8c bash
```

## influxdb CLI demo

Run this command
```
bash-4.3# influx
Connected to http://localhost:8086 version 1.5.2
InfluxDB shell version: 1.5.2
>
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
bgp/check-bgp-state-using-netconf
bgp/check-bgp-state-using-netconf/neighborship
bgpTable
>

```
```bgp``` is a healthbot topic.  
```check-bgp-state-using-netconf``` is a healthbot rule.  
```neighborship``` is a trigger for the rule ```check-bgp-state-using-netconf```  
```bgpTable``` is a table (table and view ```bgp_sessions_state.yml```) used by iagent sensor in the rule ```check-bgp-state-using-netconf```   

```
> select * from bgpTable order by desc limit 10
name: bgpTable
time                flap_count hostname      peer-address     peer_address     peer_as peer_state  peer_type
----                ---------- --------      ------------     ------------     ------- ----------  ---------
1541155389362533327 0          10.49.102.160 11.0.0.107+179   11.0.0.107+179   11      Established Internal
1541155389362533327 0          10.49.102.160 11.0.0.102+179   11.0.0.102+179   11      Established Internal
1541155389362533327 0          10.49.102.160 11.0.0.105+179   11.0.0.105+179   11      Established Internal
1541155389362533327 0          10.49.102.160 11.0.0.106+179   11.0.0.106+179   11      Established Internal
1541155389362533327 1          10.49.102.160 11.0.0.103+179   11.0.0.103+179   11      Established Internal
1541155389362533327 1          10.49.102.160 11.0.0.104+52618 11.0.0.104+52618 11      Established Internal
1541155372397470219 1          10.49.102.160 11.0.0.103+179   11.0.0.103+179   11      Established Internal
1541155372397470219 1          10.49.102.160 11.0.0.104+52618 11.0.0.104+52618 11      Established Internal
1541155372397470219 0          10.49.102.160 11.0.0.107+179   11.0.0.107+179   11      Established Internal
1541155372397470219 0          10.49.102.160 11.0.0.106+179   11.0.0.106+179   11      Established Internal
>

```

```
> select * from "bgp/check-bgp-state-using-netconf" order by desc limit 10
name: bgp/check-bgp-state-using-netconf
time                _instance-id                    _playbook-name    hostname      peer-address     state
----                ------------                    --------------    --------      ------------     -----
1541155455399029404 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.107+179   Established
1541155455399029404 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.102+179   Established
1541155455399029404 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.105+179   Established
1541155455399029404 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.106+179   Established
1541155455399029404 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.103+179   Established
1541155455399029404 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.104+52618 Established
1541155438328760892 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.103+179   Established
1541155438328760892 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.104+52618 Established
1541155438328760892 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.107+179   Established
1541155438328760892 ["bgp_using_netconf_intance_1"] bgp-using-netconf 10.49.102.160 11.0.0.106+179   Established
>

```

```
> select * from "bgp/check-bgp-state-using-netconf/neighborship" order by desc limit 10
name: bgp/check-bgp-state-using-netconf/neighborship
time                _instance-id                    _playbook-name    color hostname      message                                               peer-address     session_is_established_when1 state       used_fields
----                ------------                    --------------    ----- --------      -------                                               ------------     ---------------------------- -----       -----------
1541155473608691133 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.102+179 is in Established state   11.0.0.102+179   True                         Established peer-address, state
1541155473608262994 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.103+179 is in Established state   11.0.0.103+179   True                         Established peer-address, state
1541155473607740662 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.104+52618 is in Established state 11.0.0.104+52618 True                         Established peer-address, state
1541155473607168047 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.105+179 is in Established state   11.0.0.105+179   True                         Established peer-address, state
1541155473605377577 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.106+179 is in Established state   11.0.0.106+179   True                         Established peer-address, state
1541155473604844460 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.107+179 is in Established state   11.0.0.107+179   True                         Established peer-address, state
1541155443607186029 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.102+179 is in Established state   11.0.0.102+179   True                         Established peer-address, state
1541155443600180220 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.103+179 is in Established state   11.0.0.103+179   True                         Established peer-address, state
1541155443599834598 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.104+52618 is in Established state 11.0.0.104+52618 True                         Established peer-address, state
1541155443599285583 ["bgp_using_netconf_intance_1"] bgp-using-netconf green 10.49.102.160 BGP neighbor 11.0.0.105+179 is in Established state   11.0.0.105+179   True                         Established peer-address, state
>

```
```
> use Group2_vmx103
Using database Group2_vmx103
```
```
> show measurements
name: measurements
name
----
Group2_vmx103.1.3.6.1.2.1.15.3
bgp/check-bgp-state-using-snmp
bgp/check-bgp-state-using-snmp/state
>
```
```bgp``` is a healthbot topic.  
```check-bgp-state-using-snmp``` is a healthbot rule.  
```state``` is a trigger for the rule ```check-bgp-state-using-snmp```  
```1.3.6.1.2.1.15.3``` is the OID used by the SNMP sensor in the rule ```check-bgp-state-using-snmp```  
```
> select * from "Group2_vmx103.1.3.6.1.2.1.15.3" order by desc limit 6
name: Group2_vmx103.1.3.6.1.2.1.15.3
time                agent_host    bgpPeerAdminStatus bgpPeerConnectRetryInterval bgpPeerFsmEstablishedTime bgpPeerFsmEstablishedTransitions bgpPeerHoldTime bgpPeerHoldTimeConfigured bgpPeerIdentifier bgpPeerInTotalMessages bgpPeerInUpdateElapsedTime bgpPeerInUpdates bgpPeerKeepAlive bgpPeerKeepAliveConfigured bgpPeerLastError bgpPeerLocalAddr bgpPeerLocalPort bgpPeerMinASOriginationInterval bgpPeerMinRouteAdvertisementInterval bgpPeerNegotiatedVersion bgpPeerOutTotalMessages bgpPeerOutUpdates bgpPeerRemoteAddr bgpPeerRemoteAs bgpPeerRemotePort bgpPeerState host         index
----                ----------    ------------------ --------------------------- ------------------------- -------------------------------- --------------- ------------------------- ----------------- ---------------------- -------------------------- ---------------- ---------------- -------------------------- ---------------- ---------------- ---------------- ------------------------------- ------------------------------------ ------------------------ ----------------------- ----------------- ----------------- --------------- ----------------- ------------ ----         -----
1541155675000000000 10.49.102.151 2                  32                          1447578                   2                                90              90                        11.0.0.107        52788                  1447578                    4                30               30                                        11.0.0.103       179              1                               1                                    4                        52782                   3                 11.0.0.107        11              55136             6            26860d972993 11.0.0.107
1541155675000000000 10.49.102.151 2                  32                          1447596                   2                                90              90                        11.0.0.101        52796                  1447596                    8                30               30                                        11.0.0.103       179              1                               1                                    4                        52792                   5                 11.0.0.101        11              56257             6            26860d972993 11.0.0.101
1541155675000000000 10.49.102.151 2                  32                          1447596                   2                                90              90                        11.0.0.105        52690                  1447596                    4                30               30                                        11.0.0.103       179              1                               1                                    4                        52790                   4                 11.0.0.105        11              54421             6            26860d972993 11.0.0.105
1541155675000000000 10.49.102.151 2                  32                          1447588                   2                                90              90                        11.0.0.106        52789                  1447587                    6                30               30                                        11.0.0.103       65401            1                               1                                    4                        52782                   4                 11.0.0.106        11              179               6            26860d972993 11.0.0.106
1541155675000000000 10.49.102.151 2                  32                          1447596                   2                                90              90                        11.0.0.102        52796                  1447596                    9                30               30                                        11.0.0.103       179              1                               1                                    4                        52792                   5                 11.0.0.102        11              61076             6            26860d972993 11.0.0.102
1541155675000000000 10.49.102.151 2                  32                          850568                    3                                90              90                        11.0.0.104        31024                  850568                     10               30               30                                        11.0.0.103       179              1                               1                                    4                        31012                   5                 11.0.0.104        11              63029             6            26860d972993 11.0.0.104
>

```
```
> select * from "bgp/check-bgp-state-using-snmp" order by desc limit 6
name: bgp/check-bgp-state-using-snmp
time                _instance-id                 _playbook-name agent_host    bgpPeerRemoteAddr bgpPeerState host         index
----                ------------                 -------------- ----------    ----------------- ------------ ----         -----
1541155810000000000 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.107        6            26860d972993 11.0.0.107
1541155810000000000 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.101        6            26860d972993 11.0.0.101
1541155810000000000 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.105        6            26860d972993 11.0.0.105
1541155810000000000 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.106        6            26860d972993 11.0.0.106
1541155810000000000 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.102        6            26860d972993 11.0.0.102
1541155810000000000 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.104        6            26860d972993 11.0.0.104
>
```
```
> select * from "bgp/check-bgp-state-using-snmp/state" order by desc limit 6
name: bgp/check-bgp-state-using-snmp/state
time                _instance-id                 _playbook-name agent_host    bgpPeerRemoteAddr bgpPeerState color host         index      message                                         session_is_established_when1 used_fields
----                ------------                 -------------- ----------    ----------------- ------------ ----- ----         -----      -------                                         ---------------------------- -----------
1541155872272673366 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.101        6            green 26860d972993 11.0.0.101 BGP neighbor 11.0.0.101 is in ESTABLISHED state True                         bgpPeerRemoteAddr, bgpPeerState
1541155872272150999 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.102        6            green 26860d972993 11.0.0.102 BGP neighbor 11.0.0.102 is in ESTABLISHED state True                         bgpPeerRemoteAddr, bgpPeerState
1541155872271501992 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.104        6            green 26860d972993 11.0.0.104 BGP neighbor 11.0.0.104 is in ESTABLISHED state True                         bgpPeerRemoteAddr, bgpPeerState
1541155872268607571 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.105        6            green 26860d972993 11.0.0.105 BGP neighbor 11.0.0.105 is in ESTABLISHED state True                         bgpPeerRemoteAddr, bgpPeerState
1541155872268144266 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.106        6            green 26860d972993 11.0.0.106 BGP neighbor 11.0.0.106 is in ESTABLISHED state True                         bgpPeerRemoteAddr, bgpPeerState
1541155872265986602 ["bgp_using_snmp_intance_1"] bgp-using-snmp 10.49.102.151 11.0.0.107        6            green 26860d972993 11.0.0.107 BGP neighbor 11.0.0.107 is in ESTABLISHED state True                         bgpPeerRemoteAddr, bgpPeerState
>
```