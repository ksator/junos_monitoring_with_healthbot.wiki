# About Influxbd 
influxdb is an open source time series database written in GO.  

# Influxdb and healthbot
Healthbot uses influxdb (docker container)  
The data collected by Healthbot from network devices is stored in Influxdb  

# about the demo 
Here's an Influxdb demo using Python.  
You can use similar code to extract data from Influxdb

# Demo requirements

install the ```influxdb``` python library

```
pip install influxdb
```
Verify
```
pip list | grep influx
```

you can now interact with Influxdb using Python


# Demo

run this command to start a python interactive session
```
$ python
```
connect to influxdb using Python.  
10.49.102.129 is the healthbot ip address   
8086 is the influxdb port. 
```
>>> from influxdb import InfluxDBClient
>>> influx_client = InfluxDBClient('10.49.102.129',8086)
```
list the databases
```
>>> influx_client.query('show databases')
ResultSet({'(u'databases', None)': [{u'name': u'_internal'}, {u'name': u'ast_vmx101'}, {u'name': u'ast_vmx102'}, {u'name': u'ast_vmx103'}, {u'name': u'ast_vmx104'}, {u'name': u'ast_vmx105'}, {u'name': u'ast_vmx106'}, {u'name': u'ast_vmx107'}, {u'name': u'Group1_vmx101'}, {u'name': u'Group1_vmx102'}, {u'name': u'Group1_vmx103'}, {u'name': u'Group1_vmx104'}, {u'name': u'Group1_vmx105'}, {u'name': u'Group1_vmx106'}, {u'name': u'Group1_vmx107'}]})
```
There is one database per device group/device pair.
```
>>> gp=influx_client.query('show databases').get_points()
>>> for item in gp:
...     print item
...
{u'name': u'_internal'}
{u'name': u'ast_vmx101'}
{u'name': u'ast_vmx102'}
{u'name': u'ast_vmx103'}
{u'name': u'ast_vmx104'}
{u'name': u'ast_vmx105'}
{u'name': u'ast_vmx106'}
{u'name': u'ast_vmx107'}
{u'name': u'Group1_vmx101'}
{u'name': u'Group1_vmx102'}
{u'name': u'Group1_vmx103'}
{u'name': u'Group1_vmx104'}
{u'name': u'Group1_vmx105'}
{u'name': u'Group1_vmx106'}
{u'name': u'Group1_vmx107'}
```
list measurements for the database related to the group Group1 and device vmx101
```
>>> influx_client.query('show measurements', database='Group1_vmx101')

ResultSet({'(u'measurements', None)': [{u'name': u'bgpTable'}, {u'name': u'jfit_sensor_health'}, {u'name': u'protocol.bgp/ast'}, {u'name': u'protocol.bgp/ast/neighborship'}]})
>>>
```
bgpTable  
(PyEZ Tables and Views - bgp_sessions_state.yml)  
(Collected by Iagent - Configured in a rule - used in a playbook instance)

```
>>> influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101')
ResultSet({'(u'bgpTable', None)': [{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:51.851636724Z', u'peer_address': u'11.0.0.107+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.105+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:51.851636724Z', u'peer_address': u'11.0.0.105+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.102+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:51.851636724Z', u'peer_address': u'11.0.0.102+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:51.851636724Z', u'peer_address': u'11.0.0.106+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-18T14:24:51.851636724Z', u'peer_address': u'11.0.0.103+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:51.851636724Z', u'peer_address': u'11.0.0.104+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-18T14:24:35.880060101Z', u'peer_address': u'11.0.0.103+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:35.880060101Z', u'peer_address': u'11.0.0.104+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:35.880060101Z', u'peer_address': u'11.0.0.107+179', u'peer_id': None}, {u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:24:35.880060101Z', u'peer_address': u'11.0.0.106+179', u'peer_id': None}]})
```
```
>>> r = influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101')
>>> for item in r.raw['series'][0]['values']:
...     print item
...
[u'2018-10-18T14:25:07.917304974Z', u'0', u'10.49.102.160', u'11.0.0.107+179', None, u'11.0.0.107+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:25:07.917304974Z', u'0', u'10.49.102.160', u'11.0.0.105+179', None, u'11.0.0.105+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:25:07.917304974Z', u'0', u'10.49.102.160', u'11.0.0.102+179', None, u'11.0.0.102+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:25:07.917304974Z', u'0', u'10.49.102.160', u'11.0.0.106+179', None, u'11.0.0.106+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:25:07.917304974Z', u'1', u'10.49.102.160', u'11.0.0.103+179', None, u'11.0.0.103+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:25:07.917304974Z', u'0', u'10.49.102.160', u'11.0.0.104+179', None, u'11.0.0.104+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:24:51.851636724Z', u'1', u'10.49.102.160', u'11.0.0.103+179', None, u'11.0.0.103+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:24:51.851636724Z', u'0', u'10.49.102.160', u'11.0.0.104+179', None, u'11.0.0.104+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:24:51.851636724Z', u'0', u'10.49.102.160', u'11.0.0.107+179', None, u'11.0.0.107+179', u'11', None, u'Established', u'Internal']
[u'2018-10-18T14:24:51.851636724Z', u'0', u'10.49.102.160', u'11.0.0.106+179', None, u'11.0.0.106+179', u'11', None, u'Established', u'Internal']
```
```
>>> for item in r.raw['series'][0]['columns']:
...     print item
...
time
flap_count
hostname
peer-address
peer-id
peer_address
peer_as
peer_id
peer_state
peer_type
```
```
>>> gp=influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101').get_points()
>>> for item in gp:
...     print item
...
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:23.885863537Z', u'peer_address': u'11.0.0.107+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.105+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:23.885863537Z', u'peer_address': u'11.0.0.105+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.102+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:23.885863537Z', u'peer_address': u'11.0.0.102+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:23.885863537Z', u'peer_address': u'11.0.0.106+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-18T14:25:23.885863537Z', u'peer_address': u'11.0.0.103+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:23.885863537Z', u'peer_address': u'11.0.0.104+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-10-18T14:25:07.917304974Z', u'peer_address': u'11.0.0.103+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:07.917304974Z', u'peer_address': u'11.0.0.104+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:07.917304974Z', u'peer_address': u'11.0.0.107+179', u'peer_id': None}
{u'peer-id': None, u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-10-18T14:25:07.917304974Z', u'peer_address': u'11.0.0.106+179', u'peer_id': None}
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
protocol.bgp/ast (rule used in a playbook instance)  

```
>>> influx_client.query('select * from "protocol.bgp/ast"  order by desc limit 10 ', database='Group1_vmx101')

ResultSet({'(u'protocol.bgp/ast', None)': [{u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.107+179', u'state': u'Established', u'time': u'2018-10-18T14:25:39.858754688Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.105+179', u'state': u'Established', u'time': u'2018-10-18T14:25:39.858754688Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.102+179', u'state': u'Established', u'time': u'2018-10-18T14:25:39.858754688Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.106+179', u'state': u'Established', u'time': u'2018-10-18T14:25:39.858754688Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.103+179', u'state': u'Established', u'time': u'2018-10-18T14:25:39.858754688Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.104+179', u'state': u'Established', u'time': u'2018-10-18T14:25:39.858754688Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.103+179', u'state': u'Established', u'time': u'2018-10-18T14:25:23.885863537Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.104+179', u'state': u'Established', u'time': u'2018-10-18T14:25:23.885863537Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.107+179', u'state': u'Established', u'time': u'2018-10-18T14:25:23.885863537Z', u'_instance-id': u'["ast774"]'}, {u'_playbook-name': u'ast', u'peer-id': None, u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.106+179', u'state': u'Established', u'time': u'2018-10-18T14:25:23.885863537Z', u'_instance-id': u'["ast774"]'}]})
>>>
```
```
>>> r = influx_client.query('select * from "protocol.bgp/ast"  order by desc limit 10 ', database='Group1_vmx101')
>>> for item in r.raw['series'][0]['values']:
...     print item
...
[u'2018-10-18T14:25:56.821748035Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.107+179', None, u'Established']
[u'2018-10-18T14:25:56.821748035Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.105+179', None, u'Established']
[u'2018-10-18T14:25:56.821748035Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.102+179', None, u'Established']
[u'2018-10-18T14:25:56.821748035Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.106+179', None, u'Established']
[u'2018-10-18T14:25:56.821748035Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.103+179', None, u'Established']
[u'2018-10-18T14:25:56.821748035Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.104+179', None, u'Established']
[u'2018-10-18T14:25:39.858754688Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.103+179', None, u'Established']
[u'2018-10-18T14:25:39.858754688Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.104+179', None, u'Established']
[u'2018-10-18T14:25:39.858754688Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.107+179', None, u'Established']
[u'2018-10-18T14:25:39.858754688Z', u'["ast774"]', u'ast', u'10.49.102.160', u'11.0.0.106+179', None, u'Established']
>>>

```