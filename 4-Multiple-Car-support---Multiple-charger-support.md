If you need Multiple volvo car support or multiple cars and chargers you can use the release on the branch: multiplecarsimpler V1.10.1

This version is altered to support the setup of multiple volvo cars and / or chargers and still have all functionality the main branch has. 

Note: 
You have to update your YAML to support the names you choose during setup and as exposed to the JSON api 



![image](https://github.com/user-attachments/assets/c989fd5d-8d2f-4036-a965-59aecd09163f)
![image](https://github.com/user-attachments/assets/5577d7de-bbd9-4e20-8a29-b761437d00bc)

Setup:
1. Download the ZIP or clone from the branch multiple cars simple

![image](https://github.com/user-attachments/assets/f0d8b536-b399-4d80-89b5-6b6e958bb3c7)

1. Import-module "$($HOME)/Volvo4Evcc/Volvo4Evcc.psd1"            <<-- make sure path and case in the command is correct you can also use FQN
1. Set-Volvoauthentication                                        <<-- this will ask you the config questions

![image](https://github.com/user-attachments/assets/6db07b37-5cb7-4cae-97cf-c9cf5c8179d3)

Sample Yaml for EVCC: name in yaml **AND IN EACH JQ** Must corresponds to the name it asks you for during setup in powershell
```
vehicles:
  - name: EX30
    title: EX30
    type: custom
    capacity: 51 # in kWh
    soc:
      source: http
      uri: http://172.28.132.154:6060
      method: GET
      headers:
        - content-type: application/jso
      jq: .EX30.batteryChargeLevel.value
    status:
      source: http
      uri: http://172.28.132.154:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .EX30.EvccStatus.value
    range:
      source: http
      uri: http://172.28.132.154:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .EX30.electricRange.value
  - name: EX31
    title: EX31
    type: custom
    capacity: 51 # in kWh
    soc:
      source: http
      uri: http://172.28.132.154:6060
      method: GET
      headers:
        - content-type: application/jso
      jq: .EX31.batteryChargeLevel.value
    status:
      source: http
      uri: http://172.28.132.154:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .EX31.EvccStatus.value
    range:
      source: http
      uri: http://172.28.132.154:6060
      method: GET
      headers:
        - content-type: application/json
      jq: .EX31.electricRange.value
```