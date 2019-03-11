Let's connect on the vMX1 and apply a bad configuration change in order to break the BGP session session between vMX1 and vMX4
```
jcluser@vMX-addr-0# show | compare
[edit protocols bgp group underlay neighbor 192.168.1.1]
-     peer-as 104;
+     peer-as 200;

[edit]
jcluser@vMX-addr-0# commit and-quit
commit complete
Exiting configuration mode

jcluser@vMX-addr-0> show bgp summary
Groups: 1 Peers: 4 Down peers: 1
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
inet.0
                      33         12          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
192.168.1.1             200          0          0       0       0           8 Active
192.168.1.3             105        423        426       0       0     3:08:56 4/11/11/0            0/0/0/0
192.168.1.5             106        423        428       0       0     3:08:53 4/11/11/0            0/0/0/0
192.168.1.7             107        423        428       0       0     3:08:51 4/11/11/0            0/0/0/0

jcluser@vMX-addr-0>
```
The monitoring rule shows the issue: 
![vmx1_monitoring.png](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/resources/vmx1_monitoring.png) 

The monitoring rule uses `UDA` (user defined action) to automatically instantiated the troubleshooting rules.  
These rules show the root cause of the issue.    
![bgp_troubleshooting.png](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/resources/bgp_troubleshooting.png) 
