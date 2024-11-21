# Weather Module Config and setup

The weather module uses Weather information from api.open-meteo.com. 

The idea is to optimise solar charge and automate the MinSoc value of EVCC , Simple idea,  No sun raise MinSoc so car gets charged to minimal level and seen no sun that should be higher. When there is sun the MinSoc will be set lower or lowest based on a 3 day average of sun. If the module detects changes or today is sunny it will directly overwrite the MinSoc to lowest level. 


To configure the module run 

```PWSH
   Import-module "$($HOME)/Volvo4Evcc/Volvo4Evcc.psd1"
   Set-VolvoConfig -WeatherInfo
``` 

Answer the config questions. For coordinates it is accurate enough to only use 2 decimal digits. 

![image](https://github.com/user-attachments/assets/f71c9dd2-2bca-4364-ab55-d5e45ef6e973)

If you need to disable it run the set command again. 

If you want to finetune the module all settings are stored in the volvo4evccconfig.xml file. You can change the weather settings there is you need to.


If configured properly than API will show you sun hours for today and 3 day average:

![image](https://github.com/user-attachments/assets/7a99d2cb-7907-4a9d-a4ca-4a675eaf1272)

## Weather Module in action

Today is sunny so MinSoc = 30,  3 day average is very low so tomorrow and day after is bad weather so good change tomorrow morning it will Raise MinSoc to 75 (Or 50 depending on how bad it will be on the new 3th day) leaving 25 % for solar charging if needed. 

![image](https://github.com/user-attachments/assets/94abbe02-d261-4fdf-bc72-ac480beca585)

![image](https://github.com/user-attachments/assets/b038e037-e3ad-4fb8-b839-512ba8f9451c)


***

## Weather module Extra settings

    'Weather.Enabled' = $false              - Enabled or Not
    'Weather.Longitude' = 1                 - Your location longitude (Encrypted)
    'Weather.Latitude' = 1                  - Your location latitude (Encrypted)
    'Weather.SunHoursHigh' = 7              - How many sunhours should there be in a 3 day average to trigger Low Minsoc
    'Weather.SunHoursMedium' = 4            - How many sunhours should there be in a 3 day average to trigger Medium Minsoc, And Overwrite trigger for 
                                              if today is very sunny compared to 3 day average.
    'Weather.SunHoursDaysDevider' = 3       - How many days to look a head (3 day reference)
    'Weather.SunHoursMinsocHigh' = 75       - Value of the High MinSoc
    'Weather.SunHoursMinsocMedium' = 50     - Value of the Medium MinSoc
    'Weather.SunHoursMinsocLow' = 30        - Value of the Low Minsoc
    'Weather.SunHoursTotalAverage' = 0      - Do not touch used to update the API
    'Weather.SunHoursToday' = 0             - Do not touch used to update the API
    
