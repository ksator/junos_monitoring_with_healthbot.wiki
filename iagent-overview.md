Healthbot uses iagent containers.  

Iagent containers use PyEZ "tables and views" to collect data from Junos devices.  
PyEZ uses ncclient (NETCONF client implementation in Python).  

Iagent is scheduled by SaltStack. 

# Start a shell session in an iagent container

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
# iagent overview 

Start a shell session in an iagent container and execute these commands 

### Tables and Views (PyEZ)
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
### SaltStack pillars
top file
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
pillars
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
### SaltStack states 
top file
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
# more jfit/salt/Group1_vmx101__scheduler__bgp_sessions_state_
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
Schedulers 
```
# ls jfit/salt/
Group1_vmx101__scheduler__bgp_sessions_state_bgpTable.sls
Group1_vmx102__scheduler__bgp_sessions_state_bgpTable.sls
Group1_vmx103__scheduler__bgp_sessions_state_bgpTable.sls
Group1_vmx104__scheduler__bgp_sessions_state_bgpTable.sls
Group1_vmx105__scheduler__bgp_sessions_state_bgpTable.sls
Group1_vmx106__scheduler__bgp_sessions_state_bgpTable.sls
Group1_vmx107__scheduler__bgp_sessions_state_bgpTable.sls
top.sls
        
```
### jobs currently scheduled 
Run this command to list the jobs currently scheduled 
```
# salt '*' schedule.list

```
### Salt keys
Run this command to list the keys
```
# salt-key -L
```
### Salt-proxy processes
Run this command to see the Salt-proxy processes
```
# ps -ef | grep salt-proxy
```
### master <-> proxies communication 
Run this command to make sure the proxies are up and responding to the master. This is not an ICMP ping.
```
salt '*' test.ping
```
### proxies <-> junos communication
Run this command to make sure the proxies can communicate with Junos devices
```
salt '*' junos.cli "show version"
```
### ZMQ messages

Salt provides a runner that displays events in real-time as they are received on the Salt master/sent from the master  
Run this command to watch the events bus.  
You should see the data collected from Junos devices by SaltStack.
```
# salt-run state.event pretty=True
```

