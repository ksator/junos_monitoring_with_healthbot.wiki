curl is an open source command line tool for transferring data.
```
curl --version
```
```
curl --help
```
Running configuration - List of devices
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "detail": "No devices configured",
  "status": 404
}
```
Running configuration - devices details

```
$ curl -X GET "https://10.49.126.46:8080/api/v1/devices/" -H  "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "detail": "No devices configured",
  "status": 404
}
```
update candidate configuration - Add a new device 
```
$ curl -X POST "https://10.49.126.46:8080/api/v1/device/vmx101/" -H  "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" -d '{"authentication": {"password": {"password": "Embe1mpls", "username": "root"}}, "description": "vmx101", "device-id": "vmx101", "host": "10.49.126.63", "iAgent": {"port": 830}, "open-config": {"port": 32768}, "system-id": "vmx101:10.49.126.63"}' --insecure
```
candidate configuration - List of devices
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/?working=true" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
[
  "vmx101"
]
```
candidate configuration - devices details 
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

Running configuration - List of devices
```
$ curl -X GET "https://10.49.126.46:8080/api/v1/device/" -H "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "detail": "No devices configured",
  "status": 404
}
```
Running configuration - devices details

```
$ curl -X GET "https://10.49.126.46:8080/api/v1/devices/" -H  "accept: application/json" -H "Content-Type: application/json" -u "Embe1mpls:Embe1mpls" --insecure
{
  "detail": "No devices configured",
  "status": 404
}
```
commit the candidate configuration 
```
curl -X POST "https://10.49.126.46:8080/api/v1/configuration" -u "Embe1mpls:Embe1mpls" --insecure
```


