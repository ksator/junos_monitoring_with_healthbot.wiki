# About Iagent  

Healthbot uses iagent containers.  

Iagent containers use PyEZ "tables and views" to collect data from Junos devices.  
PyEZ uses ncclient (NETCONF client implementation in Python).  

Iagent is scheduled by SaltStack.  

# Iagent troubleshooting demo 

## Start a shell session in an iagent container

### ssh to healthbot
```
$ ssh root@10.49.126.46
```
### Run this command to list iagent containers
```
# docker ps | grep iagent
```
### Start a shell session in an iagent container
```
# docker exec -it <container-id> bash
```
## Tables and Views (PyEZ)
```
# ls jfit/salt/_tables/
bgp_sessions_state.yml
```
```
# more jfit/salt/_tables/bgp_sessions_state.yml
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
## SaltStack pillars (variables)
```
# more /srv/pillar/top.sls 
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
# ls /srv/pillar/        
Group1_vmx101.sls  Group1_vmx103.sls  Group1_vmx105.sls  Group1_vmx107.sls
Group1_vmx102.sls  Group1_vmx104.sls  Group1_vmx106.sls  top.sls
```
```
# more /srv/pillar/Group1_vmx101.sls
proxy:
   proxytype: junos
   host: 10.49.102.160
   username: root
   passwd: Embe1mpls
   timeout: 300

```
## SaltStack states 
```
# more jfit/salt/top.sls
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
# more jfit/salt/Group1_vmx101__scheduler__bgp_sessions_state_bgpTable.sls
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
# ls jfit/salt/
Group1_vmx101__scheduler__bgp_sessions_state_bgpTable.sls  Group1_vmx104__scheduler__bgp_sessions_state_bgpTable.sls  
Group1_vmx107__scheduler__bgp_sessions_state_bgpTable.sls  top.sls  
Group1_vmx102__scheduler__bgp_sessions_state_bgpTable.sls  Group1_vmx105__scheduler__bgp_sessions_state_bgpTable.sls  
Group1_vmx103__scheduler__bgp_sessions_state_bgpTable.sls  Group1_vmx106__scheduler__bgp_sessions_state_bgpTable.sls  
      
```
## jobs currently scheduled 
Run this command to list the jobs currently scheduled 
```
# salt '*' schedule.list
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
# salt-key -L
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
# ps -ef | grep salt-proxy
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
# salt '*' test.ping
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
# salt '*' junos.cli "show chassis hardware"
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
## ZMQ messages

Salt provides a runner that displays events in real-time as they are received on the Salt master/sent from the master  
Run this command to watch the events bus.  
You should see the data collected from Junos devices by SaltStack.
```
# salt-run state.event pretty=True
salt/job/20181018125257692340/ret/Group1_vmx103 {
    "_stamp": "2018-10-18T12:52:57.693891",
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
    "id": "Group1_vmx103",
    "jid": "20181018125257692340",
    "pid": 120,
    "ret_config": "Group1_vmx103",
    "return": {
        "changes": {
            "hostname": "10.49.102.151",
            "out": true,
            "reply": {
                "11.0.0.101+56257": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.101+56257",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.102+61076": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.102+61076",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.104+179": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.104+179",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.105+54421": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.105+54421",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.106+179": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.106+179",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.107+55136": {
                    "flap_count": "1",
                    "peer_address": "11.0.0.107+55136",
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
    "tgt": "Group1_vmx103",
    "tgt_type": "glob"
}
salt/job/20181018125258592459/ret/Group1_vmx105 {
    "_stamp": "2018-10-18T12:52:58.594227",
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
    "id": "Group1_vmx105",
    "jid": "20181018125258592459",
    "pid": 152,
    "ret_config": "Group1_vmx105",
    "return": {
        "changes": {
            "hostname": "10.49.102.142",
            "out": true,
            "reply": {
                "11.0.0.101+54704": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.101+54704",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.0.0.102+53756": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.102+53756",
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
                "11.0.0.104+179": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.104+179",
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
                "11.0.0.107+56974": {
                    "flap_count": "0",
                    "peer_address": "11.0.0.107+56974",
                    "peer_as": "11",
                    "peer_state": "Established",
                    "peer_type": "Internal"
                },
                "11.105.199.1+179": {
                    "flap_count": "0",
                    "peer_address": "11.105.199.1+179",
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
    "tgt": "Group1_vmx105",
    "tgt_type": "glob"
}

```

