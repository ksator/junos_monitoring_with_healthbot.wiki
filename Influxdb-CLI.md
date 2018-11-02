influxdb is an open source time series database written in GO.  

Healthbot uses influxdb (docker container)  
The data collected by Healthbot from network devices is stored in Influxdb  

## Configure healthbot to collect some data from network devices

Example:  
- edit the file python_input.yml to indicate healtbot ip address and credentials
```
vi  python_input.yml
```
- Run this command to configure healthbot with the details described in the file python_input.yml
```
python ./configure_healthbot.py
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
```
> select * from "Group1_vmx101.1.3.6.1.2.1.15.3" order by desc limit 10
name: Group1_vmx101.1.3.6.1.2.1.15.3
time                agent_host    bgpPeerAdminStatus bgpPeerConnectRetryInterval bgpPeerFsmEstablishedTime bgpPeerFsmEstablishedTransitions bgpPeerHoldTime bgpPeerHoldTimeConfigured bgpPeerIdentifier bgpPeerInTotalMessages bgpPeerInUpdateElapsedTime bgpPeerInUpdates bgpPeerKeepAlive bgpPeerKeepAliveConfigured bgpPeerLastError bgpPeerLocalAddr bgpPeerLocalPort bgpPeerMinASOriginationInterval bgpPeerMinRouteAdvertisementInterval bgpPeerNegotiatedVersion bgpPeerOutTotalMessages bgpPeerOutUpdates bgpPeerRemoteAddr bgpPeerRemoteAs bgpPeerRemotePort bgpPeerState host         index
----                ----------    ------------------ --------------------------- ------------------------- -------------------------------- --------------- ------------------------- ----------------- ---------------------- -------------------------- ---------------- ---------------- -------------------------- ---------------- ---------------- ---------------- ------------------------------- ------------------------------------ ------------------------ ----------------------- ----------------- ----------------- --------------- ----------------- ------------ ----         -----
1540303210000000000 10.49.102.160 2                  32                          707783                    1                                90              90                        11.0.0.105        25763                  707783                     4                30               30                                        11.0.0.101       54704            1                               1                                    4                        25808                   3                 11.0.0.105        11              179               6            a25ba7af8ed9 11.0.0.105
1540303210000000000 10.49.102.160 2                  32                          437060                    1                                90              90                        11.0.0.102        15945                  437060                     9                30               30                                        11.0.0.101       51692            1                               1                                    4                        15935                   4                 11.0.0.102        11              179               6            a25ba7af8ed9 11.0.0.102
1540303210000000000 10.49.102.160 2                  32                          707775                    1                                90              90                        11.0.0.107        25813                  707775                     4                30               30                                        11.0.0.101       62300            1                               1                                    4                        25807                   4                 11.0.0.107        11              179               6            a25ba7af8ed9 11.0.0.107
1540303210000000000 10.49.102.160 2                  32                          595132                    2                                90              90                        11.0.0.103        21712                  595131                     9                30               30                                        11.0.0.101       56257            1                               1                                    4                        21702                   4                 11.0.0.103        11              179               6            a25ba7af8ed9 11.0.0.103
1540303210000000000 10.49.102.160 2                  32                          707770                    1                                90              90                        11.0.0.106        25814                  707769                     6                30               30                                        11.0.0.101       59901            1                               1                                    4                        25806                   3                 11.0.0.106        11              179               6            a25ba7af8ed9 11.0.0.106
1540303210000000000 10.49.102.160 2                  32                          707723                    1                                90              90                        11.0.0.104        25816                  707723                     10               30               30                                        11.0.0.101       64679            1                               1                                    4                        25804                   4                 11.0.0.104        11              179               6            a25ba7af8ed9 11.0.0.104
1540303195000000000 10.49.102.160 2                  32                          707755                    1                                90              90                        11.0.0.106        25814                  707754                     6                30               30                                        11.0.0.101       59901            1                               1                                    4                        25806                   3                 11.0.0.106        11              179               6            a25ba7af8ed9 11.0.0.106
1540303195000000000 10.49.102.160 2                  32                          707708                    1                                90              90                        11.0.0.104        25816                  707708                     10               30               30                                        11.0.0.101       64679            1                               1                                    4                        25804                   4                 11.0.0.104        11              179               6            a25ba7af8ed9 11.0.0.104
1540303195000000000 10.49.102.160 2                  32                          707768                    1                                90              90                        11.0.0.105        25762                  707768                     4                30               30                                        11.0.0.101       54704            1                               1                                    4                        25807                   3                 11.0.0.105        11              179               6            a25ba7af8ed9 11.0.0.105
1540303195000000000 10.49.102.160 2                  32                          437045                    1                                90              90                        11.0.0.102        15945                  437045                     9                30               30                                        11.0.0.101       51692            1                               1                                    4                        15935                   4                 11.0.0.102        11              179               6            a25ba7af8ed9 11.0.0.102
>

```
```
> select * from "ksator.bgp/check-bgp-session-state-using-snmp" order by desc limit 10
name: ksator.bgp/check-bgp-session-state-using-snmp
time                _instance-id _playbook-name          agent_host    bgpPeerRemoteAddr bgpPeerState host         index
----                ------------ --------------          ----------    ----------------- ------------ ----         -----
1540303210000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.107        6            a25ba7af8ed9 11.0.0.107
1540303210000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.102        6            a25ba7af8ed9 11.0.0.102
1540303210000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.105        6            a25ba7af8ed9 11.0.0.105
1540303210000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.106        6            a25ba7af8ed9 11.0.0.106
1540303210000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.103        6            a25ba7af8ed9 11.0.0.103
1540303210000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.104        6            a25ba7af8ed9 11.0.0.104
1540303195000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.103        6            a25ba7af8ed9 11.0.0.103
1540303195000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.104        6            a25ba7af8ed9 11.0.0.104
1540303195000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.107        6            a25ba7af8ed9 11.0.0.107
1540303195000000000 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.106        6            a25ba7af8ed9 11.0.0.106
>
```
```
> select * from "ksator.bgp/check-bgp-session-state-using-snmp/check-bgp-session-state" order by desc limit 10
name: ksator.bgp/check-bgp-session-state-using-snmp/check-bgp-session-state
time                _instance-id _playbook-name          agent_host    bgpPeerRemoteAddr bgpPeerState color host         index      is-established_when1 message                                                  used_fields
----                ------------ --------------          ----------    ----------------- ------------ ----- ----         -----      -------------------- -------                                                  -----------
1540303206708067191 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.102        6            green a25ba7af8ed9 11.0.0.102 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303206707464374 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.103        6            green a25ba7af8ed9 11.0.0.103 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303206704346670 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.104        6            green a25ba7af8ed9 11.0.0.104 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303206701065987 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.105        6            green a25ba7af8ed9 11.0.0.105 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303206699106370 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.106        6            green a25ba7af8ed9 11.0.0.106 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303206697421989 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.107        6            green a25ba7af8ed9 11.0.0.107 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303176701087217 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.102        6            green a25ba7af8ed9 11.0.0.102 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303176699174496 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.103        6            green a25ba7af8ed9 11.0.0.103 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303176698189039 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.104        6            green a25ba7af8ed9 11.0.0.104 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
1540303176696582831 ["test1"]    playbook_bgp_using_snmp 10.49.102.160 11.0.0.105        6            green a25ba7af8ed9 11.0.0.105 True                 "BGP neighbor $bgpPeerLocalAddr is in ESTABLISHED state" bgpPeerLocalAddr, bgpPeerState
>

```