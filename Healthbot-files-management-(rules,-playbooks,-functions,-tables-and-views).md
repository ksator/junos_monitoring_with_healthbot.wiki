You will find below healthbot files (rules, playbooks, functions, tables and views)      
We will also see below how to load these files to healthbot using CLI, GUI, API  

# Files examples

This section has examples of healthbot files:
- [This directory has tables and views examples](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/tables_and_views)  
- [This directory has rules examples](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/rules)   
- [This directory has playbooks examples](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/playbooks)    
- [This directory has functions examples](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/functions)  

# How to load these files to healthbot 

This section shows how to load these files using healthbot API (python and curl) and healthbot CLI

## How to load these files using Heathbot API and Python

requirements
```
$ pip install requests
$ pip install pyyaml
```
update this file with healthbot ip address and credentials
```
$ vi add_files_to_healthbot.py
```
Run this command to load these tables and views, functions, rules and playbooks to your healthbot
```
$ python add_files_to_healthbot.py
```

## How to load these files using Heathbot API and CURL

### tables and views management

Add a table to Heathbot
```
$ curl -X POST "https://10.49.102.129:8080/api/v1/files/helper-files/ospf.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure -F "up_file=@tables_and_views/ospf.yml"
```
Get a table from Healthbot
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/files/helper-files/ospf.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Remove a table from Heathboth
```
$ curl -X DELETE "https://10.49.102.129:8080/api/v1/files/helper-files/ospf.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```

### functions management 

Add a function to Heathboth

```
$ curl -X POST "https://10.49.102.129:8080/api/v1/files/helper-files/enable_a_disabled_interface.py" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure -F "up_file=@functions/enable_a_disabled_interface.py"
```
Get a function from Heathboth

```
$ curl -X GET "https://10.49.102.129:8080/api/v1/files/helper-files/enable_a_disabled_interface.py" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Remove a function from Heathboth
```
$ curl -X DELETE "https://10.49.102.129:8080/api/v1/files/helper-files/enable_a_disabled_interface.py" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
## topics and rules management

Add a rule to Heathbot candidate configuration
```
$ curl -X POST --insecure  -u "admin:Embe1mpls" https://10.49.102.129:8080/api/v1/topics/ -H 'Content-Type: multipart/form-data' -F topics=@rules/check-bgp-state-using-snmp.rule
```
Get a topic from the candidate configuration
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/topic/bgp/?working=true" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Commit the candidate configuration
```
$ curl -X POST "https://10.49.102.129:8080/api/v1/configuration" -u "admin:Embe1mpls" --insecure
```
Get a topic from the running configuration
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/topic/bgp/" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
### playbooks management

Add a playbook to healthbot candidate configuration
```
$ curl -X POST --insecure  -u "admin:Embe1mpls" https://10.49.102.129:8080/api/v1/playbooks/ -H 'Content-Type: multipart/form-data' -F playbooks=@playbooks/interfaces-using-snmp.playbook
```
Get all playbooks from the candidate configuration
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/playbooks/?working=true" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Get a playbook from the candidate configuration
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/playbook/interfaces-using-snmp/?working=true" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Commit the candidate configuration
```
$ curl -X POST "https://10.49.102.129:8080/api/v1/configuration" -u "admin:Embe1mpls" --insecure
```
Get a playbook from the running configuration
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/playbook/interfaces-using-snmp/" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Get all playbooks from the running configuration
```
$ curl -X GET "https://10.49.102.129:8080/api/v1/playbooks/" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Delete a playbook from the candidate configuration
```
$ curl -X DELETE "https://10.49.102.129:8080/api/v1/playbook/interfaces-using-snmp/" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
commit the candidate configuration
```
$ curl -X POST "https://10.49.102.129:8080/api/v1/configuration" -u "admin:Embe1mpls" --insecure
```

## How to load these rules and playbooks using Healthbot CLI

You can also load rules and playbooks using Healthbot CLI 

ssh to healthbot and start a shell session in the MGD container
```
$ docker ps | grep mgd
$ docker exec -it <container_id> bash
```
Example with container b0841c08522a
```
$ docker exec -it b0841c08522a bash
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
to load these rules and playbooks:
 - run the below command
 - copy the files from [rules directory](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/rules) and [playbooks directory](https://github.com/ksator/junos_monitoring_with_healthbot/tree/master/playbooks) 
 - and paste them

```
root@b0841c08522a# load merge terminal relative
```
compare the candidate configuration and the running configuration
```
root@b0841c08522a# show | compare
```
commit the changeset
```
root@b0841c08522a# commit and-quit
```
deploy the change from mgd to heathbot
```
root@b0841c08522a> request iceberg deploy 
``` 
