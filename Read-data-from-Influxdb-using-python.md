InfluxDB is an open source time series database written in GO.  
Healthbot uses InfluxDB (docker container).    
The data collected by Healthbot from network devices is stored in InfluxDB.  

In the below demo, we will use Python to configure healthbot. healthbot will collect data from the network and save the data collected in Influxdb. We will then use python to query the database and audit the network.  

# Configure healthbot to collect some data from network devices

Example:  
- edit the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml) to indicate healtbot ip address and credentials
```
vi  python_input.yml
```
- Run this command to configure healthbot with the details described in the file [python_input.yml](https://github.com/ksator/junos_monitoring_with_healthbot/blob/master/python_input.yml)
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
  - The device group ```Group2``` is configured with 
    - devices ```vmx103``` and ```vmx104``` 
    - an instance of the playbook ```bgp-using-snmp```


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


# Read InfluxDB data using Python

run this command to start a python interactive session
```
$ python
```
## connect to InfluxDB using Python.
```10.49.102.129``` is the Healthbot IP address   
```8086``` is the InfluxDB port. 
```
>>> from influxdb import InfluxDBClient
>>> influx_client = InfluxDBClient('10.49.102.129',8086)
```
## list the databases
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
## list measurements for a database
```
>>> influx_client.query('show measurements', database='Group1_vmx101')
ResultSet({'(u'measurements', None)': [{u'name': u'bgp/check-bgp-state-using-netconf'}, {u'name': u'bgp/check-bgp-state-using-netconf/neighborship'}, {u'name': u'bgpTable'}]})

```
```bgp``` is a healthbot topic.  
```check-bgp-state-using-netconf``` is a healthbot rule.  
```neighborship``` is a trigger for the rule ```check-bgp-state-using-netconf```  
```bgpTable``` is a table (table and view ```bgp_sessions_state.yml```) used by iagent sensor in the rule ```check-bgp-state-using-netconf```   

## query data from a particular measurement and database
```
>>> influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101')
ResultSet({'(u'bgpTable', None)': [{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:21:54.394606444Z', u'peer_address': u'11.0.0.107+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.102+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:21:54.394606444Z', u'peer_address': u'11.0.0.102+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.105+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:21:54.394606444Z', u'peer_address': u'11.0.0.105+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:21:54.394606444Z', u'peer_address': u'11.0.0.106+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:21:54.394606444Z', u'peer_address': u'11.0.0.103+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:21:54.394606444Z', u'peer_address': u'11.0.0.104+52618'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:21:37.316906985Z', u'peer_address': u'11.0.0.103+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:21:37.316906985Z', u'peer_address': u'11.0.0.104+52618'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:21:37.316906985Z', u'peer_address': u'11.0.0.107+179'}, {u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:21:37.316906985Z', u'peer_address': u'11.0.0.106+179'}]})

```
```
>>> r = influx_client.query('select * from "bgpTable"  order by desc limit 10 ', database='Group1_vmx101')
>>> for item in r.raw['series'][0]['values']:
...     print item
...
[u'2018-11-02T11:22:11.381683312Z', u'0', u'10.49.102.160', u'11.0.0.107+179', u'11.0.0.107+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:22:11.381683312Z', u'0', u'10.49.102.160', u'11.0.0.102+179', u'11.0.0.102+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:22:11.381683312Z', u'0', u'10.49.102.160', u'11.0.0.105+179', u'11.0.0.105+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:22:11.381683312Z', u'0', u'10.49.102.160', u'11.0.0.106+179', u'11.0.0.106+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:22:11.381683312Z', u'1', u'10.49.102.160', u'11.0.0.103+179', u'11.0.0.103+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:22:11.381683312Z', u'1', u'10.49.102.160', u'11.0.0.104+52618', u'11.0.0.104+52618', u'11', u'Established', u'Internal']
[u'2018-11-02T11:21:54.394606444Z', u'1', u'10.49.102.160', u'11.0.0.103+179', u'11.0.0.103+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:21:54.394606444Z', u'1', u'10.49.102.160', u'11.0.0.104+52618', u'11.0.0.104+52618', u'11', u'Established', u'Internal']
[u'2018-11-02T11:21:54.394606444Z', u'0', u'10.49.102.160', u'11.0.0.107+179', u'11.0.0.107+179', u'11', u'Established', u'Internal']
[u'2018-11-02T11:21:54.394606444Z', u'0', u'10.49.102.160', u'11.0.0.106+179', u'11.0.0.106+179', u'11', u'Established', u'Internal']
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
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:23:34.356959942Z', u'peer_address': u'11.0.0.107+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.102+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:23:34.356959942Z', u'peer_address': u'11.0.0.102+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.105+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:23:34.356959942Z', u'peer_address': u'11.0.0.105+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:23:34.356959942Z', u'peer_address': u'11.0.0.106+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:23:34.356959942Z', u'peer_address': u'11.0.0.103+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:23:34.356959942Z', u'peer_address': u'11.0.0.104+52618'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.103+179', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:23:17.392132081Z', u'peer_address': u'11.0.0.103+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.104+52618', u'flap_count': u'1', u'peer_as': u'11', u'time': u'2018-11-02T11:23:17.392132081Z', u'peer_address': u'11.0.0.104+52618'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.107+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:23:17.392132081Z', u'peer_address': u'11.0.0.107+179'}
{u'peer_type': u'Internal', u'hostname': u'10.49.102.160', u'peer_state': u'Established', u'peer-address': u'11.0.0.106+179', u'flap_count': u'0', u'peer_as': u'11', u'time': u'2018-11-02T11:23:17.392132081Z', u'peer_address': u'11.0.0.106+179'}
```
Print the ```peer-state``` 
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
>>> influx_client.query('select * from "bgp/check-bgp-state-using-netconf"  order by desc limit 10 ', database='Group1_vmx101')
ResultSet({'(u'bgp/check-bgp-state-using-netconf', None)': [{u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.107+179', u'state': u'Established', u'time': u'2018-11-02T11:28:29.400828076Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.102+179', u'state': u'Established', u'time': u'2018-11-02T11:28:29.400828076Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.105+179', u'state': u'Established', u'time': u'2018-11-02T11:28:29.400828076Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.106+179', u'state': u'Established', u'time': u'2018-11-02T11:28:29.400828076Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.103+179', u'state': u'Established', u'time': u'2018-11-02T11:28:29.400828076Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.104+52618', u'state': u'Established', u'time': u'2018-11-02T11:28:29.400828076Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.103+179', u'state': u'Established', u'time': u'2018-11-02T11:28:13.422140643Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.104+52618', u'state': u'Established', u'time': u'2018-11-02T11:28:13.422140643Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.107+179', u'state': u'Established', u'time': u'2018-11-02T11:28:13.422140643Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}, {u'_playbook-name': u'bgp-using-netconf', u'hostname': u'10.49.102.160', u'peer-address': u'11.0.0.106+179', u'state': u'Established', u'time': u'2018-11-02T11:28:13.422140643Z', u'_instance-id': u'["bgp_using_netconf_intance_1"]'}]})
>>>
```
```
>>> r=influx_client.query('select * from "bgp/check-bgp-state-using-netconf/neighborship"  order by desc limit 10 ', database='Group1_vmx101')
>>> for item in r.raw['series'][0]['values']:
...     print item
...
[u'2018-11-02T11:29:03.606931345Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.102+179 is in Established state', u'11.0.0.102+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:29:03.60563988Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.103+179 is in Established state', u'11.0.0.103+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:29:03.604808058Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.104+52618 is in Established state', u'11.0.0.104+52618', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:29:03.602678079Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.105+179 is in Established state', u'11.0.0.105+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:29:03.600628399Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.106+179 is in Established state', u'11.0.0.106+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:29:03.599946312Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.107+179 is in Established state', u'11.0.0.107+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:28:33.602006468Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.102+179 is in Established state', u'11.0.0.102+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:28:33.601593967Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.103+179 is in Established state', u'11.0.0.103+179', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:28:33.60103973Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.104+52618 is in Established state', u'11.0.0.104+52618', u'True', u'Established', u'peer-address, state']
[u'2018-11-02T11:28:33.600526915Z', u'["bgp_using_netconf_intance_1"]', u'bgp-using-netconf', u'green', u'10.49.102.160', u'BGP neighbor 11.0.0.105+179 is in Established state', u'11.0.0.105+179', u'True', u'Established', u'peer-address, state']
>>>
```