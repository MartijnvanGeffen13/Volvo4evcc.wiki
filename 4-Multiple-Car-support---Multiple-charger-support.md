If you need Multiple volvo car support or multiple cars and chargers you can use the release on the branch: multiplecarsimpler V1.10.1

This version is altered to support the setup of multiple volvo cars and / or chargers and still have all functionality the main branch has. 

![image](https://github.com/user-attachments/assets/c989fd5d-8d2f-4036-a965-59aecd09163f)

# Installation

Setup:
1. Download the ZIP or clone from the branch multiple cars simple
![image](https://github.com/user-attachments/assets/5577d7de-bbd9-4e20-8a29-b761437d00bc)

1. Use WinSCP to upload to your linux machine if you downloaded ZIP: 
![image](https://github.com/user-attachments/assets/f0d8b536-b399-4d80-89b5-6b6e958bb3c7)

1. Rename folder to match the Git structure

![image](https://github.com/user-attachments/assets/3abb17a8-7aa7-4149-8497-aab2a0e6344f)

1. start Powershell via : PWSH
1. Import-module "./Volvo4Evcc/Volvo4Evcc.psd1"            <<-- make sure path and case in the command is correct you can also use FQN

![image](https://github.com/user-attachments/assets/fe420e6e-680b-45ef-b6a3-2cabda129e6d)

1. Set-Volvoauthentication                                        <<-- this will ask you the config questions

![image](https://github.com/user-attachments/assets/6db07b37-5cb7-4cae-97cf-c9cf5c8179d3)

1. Start the script start.ps1 or scheduled it via Cron or services (See normal installation wiki for cron.)

1. When asked for OTP you can edit the file directly from WinSCP:
![image](https://github.com/user-attachments/assets/0105ca76-90d0-413d-956f-7d6dbd5f3c23)

1. you should now be able to browse from a other pc to your Linux pachine on port 6060 and see the output from the API as per the sample screenshot above.

You can now update EVCC to read it using sample YAML below.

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