# Installation of Volvo4Evcc

Welcome to the installation guide for the Volvo4Evcc module. See the below installation chapters for each OS system.

## Installation of Linux host

1. Use a git clone to clone the latest version to you home folder. (If you use a different folder make sure to update the start script later) 

   `Git Clone https://github.com/MartijnvanGeffen13/Volvo4evcc.git`

1. This should result into the clone being in /home/<Username>/Volvo4Evcc

   ![image](https://github.com/user-attachments/assets/f1cc0543-2574-4810-922c-c129d2725929)

1. Start Powershell (PWSH at linux shell) and configure the module via the below commands

   Note: the path used in import must be the path to the module psd1 file if you install in home the sample should be fine 

   ```PWSH
   Import-module "$($HOME)/Volvo4evcc/Volvo4evcc.psd1"
   ```
   ![image](https://github.com/user-attachments/assets/a000ac5c-eb15-4f40-8784-d4ab4d14e688)

1. Configure the module this only needs to be done once: Answer all questions.  Note the VCCAPI key you got from the prerequisite steps when you created the Volvo app. Note you cant copy there until you unhide the key on the portal.

   ```Set-Volvoauthentication```

- Redicrect URI MUST BE same as when you created the app registration on volvo site use this EXACTLY->  https%3A%2F%2Fvolvo4evcc.local%2Foauth%2Fcallback
- ClientID -> Value you got from the volvo site 
- ClientSecret -> Value you got from the volvo site 
- VCCApiKey -> Value you got from the volvo site 
- VIN -> Your car VIN (Only 1 supported atm)
- EVCC URL -> Your FQDN and port to evcc

   This should give you the global table with config and encrypted credentials back: 
   ![image](https://github.com/user-attachments/assets/17e522fe-a095-4bcd-9827-abf7f07a4b3f)

1. If you want the weather module enabled  
   
   ```PWSH
   set-volvoAuthentication -WeatherInfo
   ```

1. At this point you can either create the crontab job or start the app once manually to do the OAUTH flow , i would advise start manually

1. Manual run: 

   ```PWSH
   cd ./Volvo4evcc
   ./start.ps1
   ```

   ![image](https://github.com/user-attachments/assets/541c255a-dd2c-4036-84cb-1c6a90e81380)

1. Copy the Full BLUE URL to a browser and login

   ![image](https://github.com/user-attachments/assets/5bc492c8-682c-4269-9c29-6f47b87d6190)
 
   If asked for consent also consent but only Press the button Once it will look like it freeze but it reaches out to the site that does not exist.

1. on the new site that errors out take the challange code and past it in the volvo4evccconfig.xml  (Note you only have a small time window to do this as token is only valid for a few minutes.)

   ![image](https://github.com/user-attachments/assets/1c3ed894-ba77-4644-9986-25838b995a38)

1. Past the code in the volvo4evccconfig.xml file under Credentials.OAuthCode

   ![image](https://github.com/user-attachments/assets/7e7e45f8-fe46-40b5-a173-a533ef5d9348)

1. You should see the startup of the tool , if your to slow tool will stop and you need to start again the tool and login using the blue URL from above.

   ![image](https://github.com/user-attachments/assets/0488de6b-18bf-4d10-a8d9-d0bf20261133)


1. you can now create a Cronjob to start the tool (Must start within 5 minutes due to shorter Tokens livetime on the new API). 

1. Add a Cronjob to recycle the app. i would recommend at least daily or faster so if for any reason something crashes it will auto resolve as long as the token is valid.
   
   The example below restarts the task every 1 minute past 0 6 12 and 18 hours (4 times a day the script will auto kill the old job)

   ```1 0,6,12,18 * * *  pwsh -file '/home/scriptkiddie/volvo4evcc/start.ps1'```

   ![image](https://github.com/user-attachments/assets/78c87daa-b941-4940-bc17-d9f794102069)



