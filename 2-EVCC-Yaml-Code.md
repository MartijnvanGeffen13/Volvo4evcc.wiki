To implement your car you can for now use the below YAML code until a template will be made available. Please update the IP of the server hosting the Volvo4Evcc component.

```
vehicles:
    - name: EX30
    title: EX30
    type: custom
    capacity: 51 # in kWh
    soc:
      source: http
      uri: http://192.168.178.201:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .batteryChargeLevel.value
    status:
      source: http
      uri: http://192.168.178.201:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .data.EvccStatus.value
    range:
      source: http
      uri: http://192.168.178.201:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .electricRange.value


```