# Installation of Volvo4Evcc

Welcome to the installation guide for the Volvo4Evcc module. See the below installation chapters for each OS system.

## Installation of Linux host

1. Use a git clone to clone the latest version to you home folder. (If you use a different folder make sure to update the start script later) 

   `Git Clone https://github.com/MartijnvanGeffen13/Volvo4evcc.git`

1. This should result into the clone being in /home/<Username>/Volvo4Evcc

   ![image](https://github.com/user-attachments/assets/f1cc0543-2574-4810-922c-c129d2725929)

1. Start Powershell and configure the module via the below commands

   ```PWSH
   Import-module "$($HOME)/Volvo4Evcc/Volvo4Evcc.psd1"
   ```

    ![image](https://github.com/user-attachments/assets/a91804f7-9c3c-4b91-b6fa-a6a67c42c15d)

1. Configure the module this only needs to be done once: Answer all questions.  Note the VCCAPI key you got from the prerequisite steps when you created the Volvo app. Note you cant copy there until you unhide the key on the portal.

   ```Set-Volvoauthentication```

   This should give you the global table with config and encrypted credentials back: 
   ![image](https://github.com/user-attachments/assets/7e39588e-53f2-45b7-ac2c-47f2dbeab96e)

1. At this point you can either create the crontab job or start the app once manually to do the OTP flow , i would advise start manually

1. Manual run: 

   ```./volvo4evcc/start.ps1```

   ![image](https://github.com/user-attachments/assets/79f43978-4cbf-4468-98e8-1bd475b31908)

   In a other session or tool open the volvo4evccconfig.xml and edit the OTP to the token you received via mail.

   ![image](https://github.com/user-attachments/assets/1f0b40d7-b4e9-4745-bfb6-361316e9dd66)

1. The console should now show success startup. you can now create a Cronjob to start the tool. (Note token is only valid for 25 min so Cron job should start with this time else you need a new OTP)


1. Add a Cronjob to recycle the app. i would recommend at least daily or faster so if for any reason something crashes it will auto resolve as long as the token is valid.
   
   The example below restarts the task every 1 minute past 0 6 12 and 18 hours (4 times a day the script will auto kill the old job)

   ```1 0,6,12,18 * * *  pwsh -file '/home/scriptkiddie/volvo4evcc/start.ps1'```

   ![image](https://github.com/user-attachments/assets/78c87daa-b941-4940-bc17-d9f794102069)


Sample Yaml for EVCC: name in yaml Must corresponds to the name it asks you for during setup in powershell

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
