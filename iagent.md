# About iagent 

Healthbot uses iagent (ingest agent) containers  
Iagent containers use PyEZ "tables and views" to collect data from Junos devices.  
PyEZ uses ncclient (NETCONF client implementation in Python).  
Iagent is scheduled by SaltStack.  

# Configure healthbot with a rule that uses an iagent sensor

Example:  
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
  - The rule ```check-bgp-state-using-netconf```. This rule uses an iagent sensor with the table and view ```bgp_sessions_state.yml```
  - The playbook ```bgp-using-netconf``` uses the rule ```check-bgp-state-using-netconf```
  - The device group ```Group1``` is configured with devices ```vmx101``` to ```vmx107``` and with an instance of the playbook ```bgp-using-netconf```

# iagent troubleshooting

## Start a shell session in an iagent container

ssh to healthbot and run this command to list iagent containers
```
$ docker ps | grep iagent
```
Start a shell session in an iagent container
```
$ docker exec -it <container-id> bash
```
Example with container_id 8eb6358d7a9a
```
$ docker exec -it 8eb6358d7a9a bash
```

## Tables and Views (PyEZ)
```
root@8eb6358d7a9a:/# ls jfit/salt/_tables/
bgp_sessions_state.yml
```
```
root@8eb6358d7a9a:/# more jfit/salt/_tables/bgp_sessions_state.yml
---
bgpTable:
 rpc: get-bgp-neighbor-information
 item: bgp-peer
 view: bgpView
 key: peer-address

bgpView:
 fields:
  peer_as: peer-as
  flap_count: flap-count
  peer_state: peer-state
  peer_address: peer-address
  peer_type: peer-type

```

## SaltStack

### SaltStack pillars (variables)
```
root@8eb6358d7a9a:/# more /srv/pillar/top.sls 
base:

    Group1_vmx101:
        - Group1_vmx101

    Group1_vmx102:
        - Group1_vmx102

    Group1_vmx103:
        - Group1_vmx103

    Group1_vmx104:
        - Group1_vmx104

    Group1_vmx105:
        - Group1_vmx105

    Group1_vmx106:
        - Group1_vmx106

    Group1_vmx107:
        - Group1_vmx107

```
```
root@8eb6358d7a9a:/# ls /srv/pillar/        
Group1_vmx101.sls  Group1_vmx103.sls  Group1_vmx105.sls  Group1_vmx107.sls
Group1_vmx102.sls  Group1_vmx104.sls  Group1_vmx106.sls  top.sls
```
```
root@8eb6358d7a9a:/# more /srv/pillar/Group1_vmx101.sls
proxy:
   proxytype: junos
   host: 10.49.102.160
   username: root
   passwd: Embe1mpls
   timeout: 300

```
### SaltStack states 
```
root@8eb6358d7a9a:/# more jfit/salt/top.sls
base:
  Group1_vmx101:
        - Group1_vmx101*
  Group1_vmx102:
        - Group1_vmx102*
  Group1_vmx103:
        - Group1_vmx103*
  Group1_vmx104:
        - Group1_vmx104*
  Group1_vmx105:
        - Group1_vmx105*
  Group1_vmx106:
        - Group1_vmx106*
  Group1_vmx107:
        - Group1_vmx107*

```  
```
root@8eb6358d7a9a:/# more jfit/salt/Group1_vmx101__scheduler__bgp_sessions_state_bgpTable.sls
bgp_sessions_state.yml bgpTable:
  schedule.present:
    - function: iagent.run
    - job_args:
      - bgpTable
      - bgp_sessions_state.yml
      - /jfit/salt/_tables
    - seconds: 15
    - splay: 2
    - run_on_start: True
    - returner: iagent_influxdb
    - return_config: Group1_vmx101

```
```
root@8eb6358d7a9a:/# ls jfit/salt/
Group1_vmx101__scheduler__bgp_sessions_state_bgpTable.sls  Group1_vmx104__scheduler__bgp_sessions_state_bgpTable.sls  
Group1_vmx107__scheduler__bgp_sessions_state_bgpTable.sls  top.sls  
Group1_vmx102__scheduler__bgp_sessions_state_bgpTable.sls  Group1_vmx105__scheduler__bgp_sessions_state_bgpTable.sls  
Group1_vmx103__scheduler__bgp_sessions_state_bgpTable.sls  Group1_vmx106__scheduler__bgp_sessions_state_bgpTable.sls  
      
```
### jobs currently scheduled 
Run this command to list the jobs currently scheduled 
```
root@8eb6358d7a9a:/# salt '*' schedule.list
Group1_vmx103:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx103
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
Group1_vmx107:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx107
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
Group1_vmx106:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx106
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
Group1_vmx101:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx101
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
Group1_vmx104:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx104
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
Group1_vmx102:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx102
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
Group1_vmx105:
    schedule:
      bgp_sessions_state.yml bgpTable:
        args:
        - bgpTable
        - bgp_sessions_state.yml
        - /jfit/salt/_tables
        enabled: true
        function: iagent.run
        jid_include: true
        maxrunning: 1
        name: bgp_sessions_state.yml bgpTable
        return_config: Group1_vmx105
        returner: iagent_influxdb
        seconds: 15
        splay: 2
      enabled: true
```
### Salt keys
Run this command to list the keys
```
root@8eb6358d7a9a:/# salt-key -L
Accepted Keys:
Group1_vmx101
Group1_vmx102
Group1_vmx103
Group1_vmx104
Group1_vmx105
Group1_vmx106
Group1_vmx107
Denied Keys:
Unaccepted Keys:
Rejected Keys:

```
### Salt-proxy processes
Run this command to see the Salt-proxy processes
```
root@8eb6358d7a9a:/# ps -ef | grep salt-proxy
root        31     1  0 11:03 ?        00:00:58 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx101 -d
root        41     1  0 11:03 ?        00:00:59 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx102 -d
root       120     1  0 11:03 ?        00:00:57 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx103 -d
root       138     1  0 11:03 ?        00:00:58 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx104 -d
root       152     1  0 11:03 ?        00:00:56 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx105 -d
root       167     1  0 11:03 ?        00:00:57 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx106 -d
root       209     1  0 11:03 ?        00:00:55 /usr/bin/python /usr/local/bin/salt-proxy --proxyid=Group1_vmx107 -d

```
### master <-> proxies communication 
Run this command to make sure the proxies are up and responding to the master. This is not an ICMP ping.
```
root@8eb6358d7a9a:/# salt '*' test.ping
Group1_vmx106:
    True
Group1_vmx107:
    True
Group1_vmx102:
    True
Group1_vmx104:
    True
Group1_vmx105:
    True
Group1_vmx103:
    True
Group1_vmx101:
    True

```
### proxies <-> junos communication
Run this command to make sure the proxies can communicate with Junos devices
```
root@8eb6358d7a9a:/# salt '*' junos.cli "show chassis hardware"
Group1_vmx103:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMXc65d           MX960
        Midplane
        Routing Engine 0                       e1fe9cec-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True
Group1_vmx107:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMX86d9           MX960
        Midplane
        Routing Engine 0                       e1fe9f08-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True
Group1_vmx104:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMXb6ba           MX960
        Midplane
        Routing Engine 0                       e1fe9d6e-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True
Group1_vmx105:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMXa69b           MX960
        Midplane
        Routing Engine 0                       e1fe9dfa-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True
Group1_vmx102:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMXd67c           MX960
        Midplane
        Routing Engine 0                       e1fe9c60-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True
Group1_vmx106:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMX96f8           MX960
        Midplane
        Routing Engine 0                       e1fe9e7c-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True
Group1_vmx101:
    ----------
    message:
        Hardware inventory:
        Item             Version  Part number  Serial number     Description
        Chassis                                VMXe61f           MX960
        Midplane
        Routing Engine 0                       e1fe9b98-d0       RE-VMX
        CB 0                                                     VMX SCB
        CB 1                                                     VMX SCB
        FPC 0                                                    Virtual FPC
          CPU            Rev. 1.0 RIOT-LITE    BUILTIN
          MIC 0                                                  Virtual 20x 1GE(LAN) SFP
            PIC 0                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
            PIC 1                 BUILTIN      BUILTIN           Virtual 10x 1GE(LAN) SFP
          MIC 1                                                  Virtual 4x 10GE(LAN) XFP
            PIC 2                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
            PIC 3                 BUILTIN      BUILTIN           Virtual 2x 10GE(LAN) XFP
    out:
        True

```
### ZMQ messages

Salt provides a runner that displays events in real-time as they are received on the Salt master/sent from the master  
Run this command to watch the events bus.  
You should see the data collected from Junos devices by SaltStack.
```
root@8eb6358d7a9a:/# salt-run state.event pretty=True
salt/job/20181102085112629925/ret/Group1_vmx102 {
    "_stamp": "2018-11-02T08:51:12.631546",
    "arg": [
        "bgpTable",
        "bgp_sessions_state.yml",
        "/jfit/salt/_tables"
    ],
    "cmd": "_return",
    "fun": "iagent.run",
    "fun_args": [
        "bgpTable",
        "bgp_sessions_state.yml",
        "/jfit/salt/_tables"
    ],
    "id": "Group1_vmx102",
    "jid": "20181102085112629925",
    "pid": 45,
    "ret_config": "Group1_vmx102",
    "return": {
        "changes": {
            "hostname": "10.49.102.157",
            "out": true,
            "reply": {
                "11.0.0.101+49922": {
                    "flap_count": "9",
                    "peer_address": "11.0.0.101+49922",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.103+179": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.103+179",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.104+59203": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.104+59203",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.105+179": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.105+179",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.106+179": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.106+179",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.107+50107": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.107+50107",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                }
            },
            "table": {
                "bgpTable": {
                    "item": "bgp-peer",
                    "key": "peer-address",
                    "rpc": "get-bgp-neighbor-information",
                    "view": "bgpView"
                },
                "bgpView": {
                    "fields": {
                        "flap_count": "flap-count",
                        "peer_address": "peer-address",
                        "peer_as": "peer-as",
                        "peer_state": "peer-state",
                        "peer_type": "peer-type"
                    }
                }
            },
            "tablename": "bgpTable"
        },
        "comment": "",
        "name": "'iagent.run'",
        "result": true
    },
    "schedule": "bgp_sessions_state.yml bgpTable",
    "success": true,
    "tgt": "Group1_vmx102",
    "tgt_type": "glob"
}
salt/job/20181102085115436098/ret/Group1_vmx106 {
    "_stamp": "2018-11-02T08:51:15.437705",
    "arg": [
        "bgpTable",
        "bgp_sessions_state.yml",
        "/jfit/salt/_tables"
    ],
    "cmd": "_return",
    "fun": "iagent.run",
    "fun_args": [
        "bgpTable",
        "bgp_sessions_state.yml",
        "/jfit/salt/_tables"
    ],
    "id": "Group1_vmx106",
    "jid": "20181102085115436098",
    "pid": 167,
    "ret_config": "Group1_vmx106",
    "return": {
        "changes": {
            "hostname": "10.49.102.140",
            "out": true,
            "reply": {
                "11.0.0.101+59901": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.101+59901",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.102+53939": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.102+53939",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.103+65401": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.103+65401",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.104+60912": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.104+60912",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.105+55522": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.105+55522",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.107+57889": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.107+57889",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                }
            },
            "table": {
                "bgpTable": {
                    "item": "bgp-peer",
                    "key": "peer-address",
                    "rpc": "get-bgp-neighbor-information",
                    "view": "bgpView"
                },
                "bgpView": {
                    "fields": {
                        "flap_count": "flap-count",
                        "peer_address": "peer-address",
                        "peer_as": "peer-as",
                        "peer_state": "peer-state",
                        "peer_type": "peer-type"
                    }
                }
            },
            "tablename": "bgpTable"
        },
        "comment": "",
        "name": "'iagent.run'",
        "result": true
    },
    "schedule": "bgp_sessions_state.yml bgpTable",
    "success": true,
    "tgt": "Group1_vmx106",
    "tgt_type": "glob"
}

```

