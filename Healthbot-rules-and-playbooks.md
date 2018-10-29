# Examples 

This directory has [tables and views](tables_and_views)
This directory has healthbot [rules](rules)  
This directory has healthbot [playbooks](playbooks)

# How to load these files using Healthbot GUI

# How to load these files using Heathbot API and CURL

```
git clone
cd 
```

## tables and views

Add a table to Heathbot
```
curl -X POST "https://10.49.102.129:8080/api/v1/files/helper-files/ospf.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure -F "up_file=@tables_and_views/ospf.yml"
```
Get a table from Healthbot
```
curl -X GET "https://10.49.102.129:8080/api/v1/files/helper-files/ospf.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Remove a table from Heathboth
```
curl -X DELETE "https://10.49.102.129:8080/api/v1/files/helper-files/ospf.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure

```
## rules

Add a rule to Heathbot
```
curl -X POST --insecure  -u "admin:Embe1mpls" https://10.49.102.129:8080/api/v1/topics/ -H 'Content-Type: multipart/form-data' -F topics=@rules/check-bgp-state-using-snmp.rule
```
Get a topic from the candidate configuration
```
curl -X GET "https://10.49.102.129:8080/api/v1/topics/bgp/?working=true" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```
Commit the candidate configuration
```
curl -X POST "https://10.49.102.129:8080/api/v1/configuration" -u "admin:Embe1mpls" --insecure
```
Get a topic from the running configuration
```
curl -X GET "https://10.49.102.129:8080/api/v1/topics/bgp/" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "admin:Embe1mpls" --insecure
```

## playbooks

# How to load these rules and playbooks using Heathbot API and Python

# How to load these rules and playbooks using Healthbot CLI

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
copy the files from [rules directory](rules) and [playbooks directory](playbooks) and paste them
```
load merge terminal relative
```
compare the candidate configuration and the running configuration
```
root@b0841c08522a# show | compare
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
request iceberg deploy action merge 
``` 
