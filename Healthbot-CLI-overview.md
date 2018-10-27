## About Healthbot CLI
Healthbot uses MGD (management daemon)  

So you can use ```commit```, ```compare```, ```rollback```, ```set```, ```delete```, ```show xxx | display xml``` ....

The data model is Healthbot specific. It is described in YANG.  

## Demo - update HEalthbot configuration using CLI 

ssh to healthbot and start a shell session in the MGD container
```
ssh healthbot
docker ps | grep mgd
docker exec -it <container_id> bash
```
Example with container b0841c08522a
```
docker exec -it b0841c08522a bash
```
start cli
```
root@b0841c08522a:/# cli
```
load the configuration to MGD
```
root@b0841c08522a> request iceberg load
```
edit candidate configuration
```
root@b0841c08522a> edit 
```
get healthbot configuration for device ```vmx102```
```
root@b0841c08522a# show iceberg device vmx102
host 10.49.102.157;
system-id vmx102;
open-config {
    port 32768;
}
iAgent {
    port 830;
}
authentication {
    password {
        username root;
        password Embe1mpls;
    }
}
```

remove the device ```vmx102```

```
root@b0841c08522a# delete iceberg device vmx102
root@b0841c08522a# show | compare
[edit iceberg]
-   device vmx102 {
-       host 10.49.102.157;
-       system-id vmx102;
-       open-config {
-           port 32768;
-       }
-       iAgent {
-           port 830;
-       }
-       authentication {
-           password {
-               username root;
-               password Embe1mpls;
-           }
-       }
-   }
```
add a new device
```
root@b0841c08522a# edit iceberg

[edit iceberg]
root@b0841c08522a# set device vmx108 host 10.49.102.111

[edit iceberg]
root@b0841c08522a# set device vmx108 system-id vmx102

[edit iceberg]
root@b0841c08522a# set device vmx108 open-config port 32768

[edit iceberg]
root@b0841c08522a# set device vmx108 iAgent port 830

[edit iceberg]
root@b0841c08522a# set device vmx108 authentication password username root

[edit iceberg]
root@b0841c08522a# set device vmx108 authentication password password Embe1mpls

[edit iceberg]
root@b0841c08522a# show | compare
[edit iceberg]
-  device vmx102 {
-      host 10.49.102.157;
-      system-id vmx102;
-      open-config {
-          port 32768;
-      }
-      iAgent {
-          port 830;
-      }
-      authentication {
-          password {
-              username root;
-              password Embe1mpls;
-          }
-      }
-  }
+  device vmx108 {
+      host 10.49.102.111;
+      system-id vmx102;
+      open-config {
+          port 32768;
+      }
+      iAgent {
+          port 830;
+      }
+      authentication {
+          password {
+              username root;
+              password Embe1mpls;
+          }
+      }
+  }

```
commit the changeset
```
[edit iceberg]
root@b0841c08522a# top
```
```
root@b0841c08522a# commit and-quit
```
deploy the change from mgd to heathbot
```
root@b0841c08522a> request iceberg deploy action ?
Possible completions:
  merge                Replace the objects if exists otherwise merge it (default)
  override             Override the rule configuration with the configuration available in api-server
root@b0841c08522a> request iceberg deploy action merge
```

## Demo - Healthbot full configuration 
This section has a full healthbot configuration (rules, playbooks, playbooks instances, devices, notifications, devices groups ...)  

ssh to healthbot and start a shell session in the MGD container
```
ssh healthbot
docker ps | grep mgd
docker exec -it <container_id> bash
```
Example with container b0841c08522a
```
docker exec -it b0841c08522a bash
```
start cli
```
root@b0841c08522a:/# cli
```
load the configuration to MGD
```
root@b0841c08522a> request iceberg load
```
```
root@b0841c08522a> edit 
```
device ```vmx101``` configuration
```
root@b0841c08522a# show iceberg device vmx101
host 10.49.102.160;
system-id vmx101;
open-config {
    port 32768;
}
iAgent {
    port 830;
}
authentication {
    password {
        username root;
        password Embe1mpls;
    }
}
```
device ```vmx101``` configuration in set format

```
root@b0841c08522a# show iceberg device vmx101 | display set
set iceberg device vmx101 host 10.49.102.160
set iceberg device vmx101 system-id vmx101
set iceberg device vmx101 open-config port 32768
set iceberg device vmx101 iAgent port 830
set iceberg device vmx101 authentication password username root
set iceberg device vmx101 authentication password password Embe1mpls
```
rule ```check-bgp-session-state-using-snmp``` configuration. 
```
root@b0841c08522a# show iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp | display set
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp keys bgpPeerRemoteAddr
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp sensor bgpPeerTable snmp table 1.3.6.1.2.1.15.3
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp sensor bgpPeerTable snmp frequency 15s
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp field bgpPeerRemoteAddr sensor bgpPeerTable path bgpPeerRemoteAddr
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp field bgpPeerRemoteAddr type string
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp field bgpPeerRemoteAddr description bgpPeerRemoteAddr
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp field bgpPeerState sensor bgpPeerTable path bgpPeerState
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp field bgpPeerState type integer
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp field bgpPeerState description bgpPeerState
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp trigger state frequency 30s
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp trigger state term session_is_established when equal-to "$bgpPeerState" 6
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp trigger state term session_is_established then status color green
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp trigger state term session_is_established then status message "BGP neighbor $bgpPeerRemoteAddr is in ESTABLISHED state"
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp trigger state term session_is_not_established then status color red
set iceberg topic ksator.bgp rule check-bgp-session-state-using-snmp trigger state term session_is_not_established then status message "BGP neighbor $bgpPeerRemoteAddr is NOT in ESTABLISHED state"
```
rule ```check-bgp-session-state-using-netconf``` configuration. 
```
root@b0841c08522a# show iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf | display set
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf keys peer-address
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf sensor session_state iAgent file bgp_sessions_state.yml
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf sensor session_state iAgent table bgpTable
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf sensor session_state iAgent frequency 15s
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf field peer-address sensor session_state path peer-address
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf field peer-address type string
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf field peer-address description peer-address
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf field state sensor session_state path peer_state
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf field state type string
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf field state description state
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf trigger neighborship frequency 30s
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf trigger neighborship term session_is_established when matches-with "$state" Established
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf trigger neighborship term session_is_established then status color green
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf trigger neighborship term session_is_not_established then status color red
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf variable neighbors value .*
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf variable neighbors description "Enter neighbor name or address using regular expression"
set iceberg topic ksator.bgp rule check-bgp-session-state-using-netconf variable neighbors type string

```
playbook ```playbook_bgp_using_snmp``` configuration
```
root@b0841c08522a# show iceberg playbook playbook_bgp_using_snmp | display set
set iceberg playbook playbook_bgp_using_snmp rules ksator.bgp/check-bgp-session-state-using-snmp
set iceberg playbook playbook_bgp_using_snmp description playbook_bgp_using_snmp
set iceberg playbook playbook_bgp_using_snmp synopsis playbook_bgp_using_snmp
```
playbook ```playbook_bgp_using_netconf``` configuration

```
root@b0841c08522a# show iceberg playbook playbook_bgp_using_netconf | display set
set iceberg playbook playbook_bgp_using_netconf rules ksator.bgp/check-bgp-session-state-using-netconf
set iceberg playbook playbook_bgp_using_netconf description playbook_bgp_using_netconf
set iceberg playbook playbook_bgp_using_netconf synopsis playbook_bgp_using_netconf

```
notifications configuration
```
root@b0841c08522a# show iceberg notification heathbot_to_saltstack | display set
set iceberg notification heathbot_to_saltstack http-post url http://10.49.102.129:5001/healthbot
set iceberg notification heathbot_to_saltstack description "heathbot to saltstack webhook notifications"
```
```
root@b0841c08522a# show iceberg notification another_webhook_listener | display set
set iceberg notification another_webhook_listener http-post url http://10.49.102.128:5001/healthbot
set iceberg notification another_webhook_listener description another_webhook_listener

```
device-group ```Group1``` configuration  
- it has devices ```vmx101``` to ```vmx107```.  
- it uses notifications. 
- it uses the playbook ```playbook_bgp_using_netconf```
- it runs the playbook instance ```playbook_bgp_using_netconf_intance_1```  

```
root@b0841c08522a# show iceberg device-group Group1 | display set
set iceberg device-group Group1 description Group1
set iceberg device-group Group1 devices vmx101
set iceberg device-group Group1 devices vmx102
set iceberg device-group Group1 devices vmx103
set iceberg device-group Group1 devices vmx104
set iceberg device-group Group1 devices vmx105
set iceberg device-group Group1 devices vmx106
set iceberg device-group Group1 devices vmx107
set iceberg device-group Group1 playbooks playbook_bgp_using_netconf
set iceberg device-group Group1 notification minor another_webhook_listener
set iceberg device-group Group1 notification major another_webhook_listener
set iceberg device-group Group1 notification major heathbot_to_saltstack
set iceberg device-group Group1 variable playbook_bgp_using_netconf_intance_1 playbook_bgp_using_netconf ksator.bgp/check-bgp-session-state-using-netconf variable-value neighbors value 11.*

```
device-group ```Group2``` configuration  
- it has devices ```vmx103``` to ```vmx104```.  
- it uses the playbook ```playbook_bgp_using_snmp```
- it runs the playbook instance ```playbook_bgp_using_snmp_intance_1```  

```
root@b0841c08522a# show iceberg device-group Group2 | display set
set iceberg device-group Group2 description Group2
set iceberg device-group Group2 devices vmx103
set iceberg device-group Group2 devices vmx104
set iceberg device-group Group2 playbooks playbook_bgp_using_snmp
set iceberg device-group Group2 variable playbook_bgp_using_snmp_intance_1 playbook_bgp_using_snmp ksator.bgp/check-bgp-session-state-using-snmp

```

