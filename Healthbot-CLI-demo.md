# About Healthbot CLI
Healthbot uses MGD (management daemon)  

So you can use ```commit```, ```compare```, ```rollback```, ```set``` commands, ```show xxx | display xml``` ....

The data model is Healthbot specific. 

# Demo 

ssh to healthbot and start a shell session in the MGD container
```
# ssh healthbot
# docker ps | grep mgd
# docker exec -it <container_id> bash
```
Example with container b0841c08522a
```
# docker exec -it b0841c08522a bash
```
start cli
```
root@b0841c08522a:/# cli
```
load the configuration to MGD
```
root@b0841c08522a> request iceberg load
```
use cli to get the configuration and to update the configuration
```
root@b0841c08522a> edit 
```
device vmx101 configuration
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
device vmx101 configuration

```
root@b0841c08522a# show iceberg device vmx101 | display set
set iceberg device vmx101 host 10.49.102.160
set iceberg device vmx101 system-id vmx101
set iceberg device vmx101 open-config port 32768
set iceberg device vmx101 iAgent port 830
set iceberg device vmx101 authentication password username root
set iceberg device vmx101 authentication password password Embe1mpls
```
device-group Group1 configuration  
it has devices vmx101 to vmx107.  
it uses notifications. 
it uses the playbook ast  
it runs the playbook instance ast1  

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
set iceberg device-group Group1 playbooks ast
set iceberg device-group Group1 notification minor another_notification
set iceberg device-group Group1 notification major another_notification
set iceberg device-group Group1 notification major heathbot_to_saltstack
set iceberg device-group Group1 variable ast1 ast protocol.bgp/ast
```
rule ast configuration. This rule is defined under the topic protocol.bgp
```
root@b0841c08522a# show iceberg topic protocol.bgp rule ast | display set
set iceberg topic protocol.bgp rule ast keys peer-address
set iceberg topic protocol.bgp rule ast sensor session_state iAgent file bgp_sessions_state.yml
set iceberg topic protocol.bgp rule ast sensor session_state iAgent table bgpTable
set iceberg topic protocol.bgp rule ast sensor session_state iAgent frequency 15s
set iceberg topic protocol.bgp rule ast field peer-address sensor session_state path peer-address
set iceberg topic protocol.bgp rule ast field peer-address type string
set iceberg topic protocol.bgp rule ast field peer-address description peer-address
set iceberg topic protocol.bgp rule ast field state sensor session_state path peer_state
set iceberg topic protocol.bgp rule ast field state type string
set iceberg topic protocol.bgp rule ast field state description state
set iceberg topic protocol.bgp rule ast trigger neighborship frequency 30s
set iceberg topic protocol.bgp rule ast trigger neighborship term is-establish when matches-with "$state" Established
set iceberg topic protocol.bgp rule ast trigger neighborship term is-establish then status color green
set iceberg topic protocol.bgp rule ast trigger neighborship term is_not_established then status color red
set iceberg topic protocol.bgp rule ast variable neighbors value .*
set iceberg topic protocol.bgp rule ast variable neighbors description "Enter neighbor name or address using regular expression"
set iceberg topic protocol.bgp rule ast variable neighbors type string
```
playbook ast configuration
```
root@b0841c08522a# show iceberg playbook ast | display set
set iceberg playbook ast rules protocol.bgp/ast
set iceberg playbook ast description ast
set iceberg playbook ast synopsis ast
```
notification heathbot_to_saltstack configuration
```
root@b0841c08522a# show iceberg notification heathbot_to_saltstack | display set
set iceberg notification heathbot_to_saltstack http-post url http://10.49.102.129:5001/healthbot
set iceberg notification heathbot_to_saltstack description "heathbot to saltstack webhook notifications"
```
remove a device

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
add a device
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
