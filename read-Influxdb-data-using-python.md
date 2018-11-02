InfluxDB is an open source time series database written in GO.  
Healthbot uses InfluxDB (docker container).    
The data collected by Healthbot from network devices is stored in InfluxDB.  

In the below demo, we will use Python to interact with InfluxDB.  

# Demo requirements

install the ```influxdb``` python library.  
This python library is a client for interacting with InfluxDB.

```
pip install influxdb
```
Verify
```
pip list | grep influx
```

you can now interact with InfluxDB using Python


# Demo

run this command to start a python interactive session
```
$ python
```
connect to InfluxDB using Python.  
```10.49.102.129``` is the Healthbot IP address   
```8086``` is the InfluxDB port. 
```
>>> from influxdb import InfluxDBClient
>>> influx_client = InfluxDBClient('10.49.102.129',8086)
```
list the databases
```
>>> influx_client.query('show databases')
ResultSet({'(u'databases', None)': [{u'name': u'_internal'}, {u'name': u'Group1_vmx101'}, {u'name': u'Group1_vmx102'}, {u'name': u'Group1_vmx103'}, {u'name': u'Group1_vmx104'}, {u'name': u'Group1_vmx105'}, {u'name': u'Group1_vmx106'}, {u'name': u'Group1_vmx107'}, {u'name': u'Group2_vmx103'}, {u'name': u'Group2_vmx104'}]})
```
There is one database per device group/device pair.
```
>>> gp=influx_client.query('show databases').get_points()
>>> for item in gp:
...     print item
...
{u'name': u'_internal'}
{u'name': u'Group1_vmx101'}
{u'name': u'Group1_vmx102'}
{u'name': u'Group1_vmx103'}
{u'name': u'Group1_vmx104'}
{u'name': u'Group1_vmx105'}
{u'name': u'Group1_vmx106'}
{u'name': u'Group1_vmx107'}
{u'name': u'Group2_vmx103'}
{u'name': u'Group2_vmx104'}
>>>

```
list measurements for a database
```
>>> influx_client.query('show measurements', database='Group1_vmx101')

ResultSet({'(u'measurements', None)': [{u'name': u'Group1_vmx101.1.3.6.1.2.1.15.3'}, {u'name': u'bgpTable'}, {u'name': u'jfit_sensor_health'}, {u'name': u'ksator.bgp/check-bgp-session-state-using-netconf'}, {u'name': u'ksator.bgp/check-bgp-session-state-using-netconf/neighborship'}, {u'name': u'ksator.bgp/check-bgp-session-state-using-snmp'}, {u'name': u'ksator.bgp/check-bgp-session-state-using-snmp/check-bgp-session-state'}]})
>>>

```
```ksator.bgp``` is a topic.  
```check-bgp-session-state-using-netconf``` and ```check-bgp-session-state-using-snmp``` are rules.  
```neighborship``` is a trigger for the rule ```check-bgp-session-state-using-netconf```  
```bgpTable``` is a table (tables and views, ```bgp_sessions_state.yml```) used by Iagent sensor in the rule ```check-bgp-session-state-using-netconf```   
the OID ```1.3.6.1.2.1.15.3``` used by an SNMP sensor in the rule ```check-bgp-session-state-using-snmp``` 


```
>>> influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101')
ResultSet({'(u'bgpTable', None)': [{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:16:13.505404558Z', u'peer_address': u'11.0.0.107+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.102+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:16:13.505404558Z', u'peer_address': u'11.0.0.102+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.105+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:16:13.505404558Z', u'peer_address': u'11.0.0.105+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:16:13.505404558Z', u'peer_address': u'11.0.0.106+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:16:13.505404558Z', u'peer_address': u'11.0.0.103+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:16:13.505404558Z', u'peer_address': u'11.0.0.104+52618'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:15:57.505217862Z', u'peer_address': u'11.0.0.103+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:15:57.505217862Z', u'peer_address': u'11.0.0.104+52618'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:15:57.505217862Z', u'peer_address': u'11.0.0.107+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:15:57.505217862Z', u'peer_address': u'11.0.0.106+179'}]})
>>>
```
```
>>> r = influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101')
>>> for item in r.raw['series'][0]['values']:
...     print item
...
[u'2018-10-24T00:16:30.452977297Z', u'0', u'10.49.102.160', u'11.0.0.107+179', u'11.0.0.107+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:30.452977297Z', u'0', u'10.49.102.160', u'11.0.0.102+179', u'11.0.0.102+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:30.452977297Z', u'0', u'10.49.102.160', u'11.0.0.105+179', u'11.0.0.105+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:30.452977297Z', u'0', u'10.49.102.160', u'11.0.0.106+179', u'11.0.0.106+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:30.452977297Z', u'1', u'10.49.102.160', u'11.0.0.103+179', u'11.0.0.103+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:30.452977297Z', u'1', u'10.49.102.160', u'11.0.0.104+52618', u'11.0.0.104+52618', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:13.505404558Z', u'1', u'10.49.102.160', u'11.0.0.103+179', u'11.0.0.103+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:13.505404558Z', u'1', u'10.49.102.160', u'11.0.0.104+52618', u'11.0.0.104+52618', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:13.505404558Z', u'0', u'10.49.102.160', u'11.0.0.107+179', u'11.0.0.107+179', u'11', u'Established', u'Internal']
[u'2018-10-24T00:16:13.505404558Z', u'0', u'10.49.102.160', u'11.0.0.106+179', u'11.0.0.106+179', u'11', u'Established', u'Internal']
>>>
```
```
>>> for item in r.raw['series'][0]['columns']:
...     print item
...
time
flap_count
hostname
peer-address
peer_address
peer_as
peer_state
peer_type

```
```
>>> gp=influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101').get_points()
>>> for item in gp:
...     print item
...
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:17:53.443528869Z', u'peer_address': u'11.0.0.107+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.102+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:17:53.443528869Z', u'peer_address': u'11.0.0.102+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.105+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:17:53.443528869Z', u'peer_address': u'11.0.0.105+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:17:53.443528869Z', u'peer_address': u'11.0.0.106+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:17:53.443528869Z', u'peer_address': u'11.0.0.103+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:17:53.443528869Z', u'peer_address': u'11.0.0.104+52618'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:17:36.483885287Z', u'peer_address': u'11.0.0.103+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-24T00:17:36.483885287Z', u'peer_address': u'11.0.0.104+52618'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:17:36.483885287Z', u'peer_address': u'11.0.0.107+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-24T00:17:36.483885287Z', u'peer_address': u'11.0.0.106+179'}
```
```
>>> gp=influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101').get_points()
>>> for item in gp:
...    print item['peer_state']
...
Established
Established
Established
Established
Established
Established
Established
Established
Established
Established
>>>

```

```
>>> influx_client.query('select * from "ksator.bgp/check-bgp-session-state-using-netconf"  order by desc limit 10 ', database='Group1_vmx101')

ResultSet({'(u'ksator.bgp/check-bgp-session-state-using-netconf', None)': [{u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.107+179', u'state': u'Established', u'time': u'2018-10-24T00:19:47.466794362Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.102+179', u'state': u'Established', u'time': u'2018-10-24T00:19:47.466794362Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.105+179', u'state': u'Established', u'time': u'2018-10-24T00:19:47.466794362Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.106+179', u'state': u'Established', u'time': u'2018-10-24T00:19:47.466794362Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.103+179', u'state': u'Established', u'time': u'2018-10-24T00:19:47.466794362Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.104+52618', u'state': u'Established', u'time': u'2018-10-24T00:19:47.466794362Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.103+179', u'state': u'Established', u'time': u'2018-10-24T00:19:31.405979309Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.104+52618', u'state': u'Established', u'time': u'2018-10-24T00:19:31.405979309Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.107+179', u'state': u'Established', u'time': u'2018-10-24T00:19:31.405979309Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'playbook_bgp_using_netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.106+179', u'state': u'Established', u'time': u'2018-10-24T00:19:31.405979309Z', u'_instance-id': u'["playbook_bgp_using_netconf_intance_1"]'}]})
>>>
```
```
>>> r = influx_client.query('select * from "protocol.bgp/ast"  order by desc limit 10 ', database='Group1_vmx101')
>>> for item in r.raw['series'][0]['values']:
...     print item
...
[u'2018-10-24T00:20:36.469295563Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.107+179', u'Established']
[u'2018-10-24T00:20:36.469295563Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.102+179', u'Established']
[u'2018-10-24T00:20:36.469295563Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.105+179', u'Established']
[u'2018-10-24T00:20:36.469295563Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.106+179', u'Established']
[u'2018-10-24T00:20:36.469295563Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.103+179', u'Established']
[u'2018-10-24T00:20:36.469295563Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.104+52618', u'Established']
[u'2018-10-24T00:20:19.528132242Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.103+179', u'Established']
[u'2018-10-24T00:20:19.528132242Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.104+52618', u'Established']
[u'2018-10-24T00:20:19.528132242Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.107+179', u'Established']
[u'2018-10-24T00:20:19.528132242Z', u'["playbook_bgp_using_netconf_intance_1"]', u'playbook_bgp_using_netconf', u'10.49.102.160', u'11.0.0.106+179', u'Established']
>>>

```