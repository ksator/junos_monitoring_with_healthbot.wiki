# About CURL

curl is an open source command line tool for transferring data.
```
$ curl --version
```
```
$ curl --help
```

# Demo

Here's a basic Healthbot REST API demo using CURL. 

Healthbot IP is ```10.49.126.46```, Healthbot credentials are ```Embe1mpls```/```Embe1mpls```

## Add a device to healthbot

get the list of devices from the running configuration 
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "detail": "No devices configured",
  "status": 404
}
```
Add a new device update to the candidate configuration
```
$ curl -X POST "https://10.49.126.46:8080/api/v1/device/vmx101/" -H  "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" -d '{"authentication": {"password": {"password": "Embe1mpls", "username": "root"}}, "description": "vmx101", "device-id": "vmx101", "host": "10.49.126.63", "iAgent": {"port": 830}, "open-config": {"port": 32768}, "system-id": "vmx101:10.49.126.63"}' --insecure
```
get the list of devices from the candidate configuration
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/?working=true" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
[
  "vmx101"
]
```
get the devices details from the candidate configuration
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/devices/?working=true" -H  "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "device": [
    {
      "authentication": {
        "password": {
          "password": "Embe1mpls",
          "username": "root"
        }
      },
      "device-id": "vmx101",
      "host": "10.49.126.63",
      "iAgent": {
        "port": 830
      },
      "open-config": {
        "port": 32768
      },
      "system-id": "vmx101:10.49.126.63"
    }
  ]
}
```
get the list of devices from the running configuration 
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "detail": "No devices configured",
  "status": 404
}
```
commit the candidate configuration
```
$ curl -X POST "https://10.49.126.46:8080/api/v1/configuration" -u "Embe1mpls:Embe1mpls" --insecure
```
get the list of devices from the running configuration

```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
[
  "vmx101"
]
```
get the devices details from running configuration
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/devices/" -H  "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "device": [
    {
      "authentication": {
        "password": {
          "password": "Embe1mpls",
          "username": "root"
        }
      },
      "device-id": "vmx101",
      "host": "10.49.126.63",
      "iAgent": {
        "port": 830
      },
      "open-config": {
        "port": 32768
      },
      "system-id": "vmx101:10.49.126.63"
    }
  ]
}
```
## Tables and views - Add a table to healthbot


clone this repository
```
git clone
cd 
ls tables_and_views
```
add a table to healthbot
```
curl -X POST "https://10.49.126.46:8080/api/v1/files/helper-files/bgp.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "Embe1mpls:Embe1mpls" -F "up_file=@tables_and_views/bgp.yml" --insecure
```
get a table from healthbot
```
curl -X GET "https://10.49.126.46:8080/api/v1/files/helper-files/bgp.yml" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "Embe1mpls:Embe1mpls" --insecure
```
Get the list of tables from healthbot
```
curl -X GET "https://10.49.126.46:8080/api/v1/files/helper-files/" -H  "accept: application/json" -H  "Content-Type: multipart/form-data" -u "Embe1mpls:Embe1mpls" --insecure
```

## Remove a device from healthbot

remove a device from the candidate configuration 
```
$ curl -X DELETE "https://10.49.126.46:8080/api/v1/device/vmx101/" -u "Embe1mpls:Embe1mpls" --insecure
```
Get the devices list from healthbot candidate configuration

```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/?working=true" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure

{
  "detail": "No devices configured",
  "status": 404
}
```
get the devices list from running configuration

```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure

[
  "vmx101"
]

```

commit the candidate configuration
```
$ curl -X POST "https://10.49.126.46:8080/api/v1/configuration" -u "Embe1mpls:Embe1mpls" --insecure
```
get the devices list from running configuration
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure

{
  "detail": "No devices configured",
  "status": 404
}
```

