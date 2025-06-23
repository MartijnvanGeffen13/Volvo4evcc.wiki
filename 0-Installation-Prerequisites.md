# Installation Prerequisites

To have a succesfull integration between your car and EVCC a few components are needed. 

* Create a Volvo developer account for the Volvo API
* Have a windows or Linux server with Powershell 7.4 + 
* Powershell DNS module



## Volvo developer account

The volvo developer account will grant you the permissions to talk to the API. without this there is no authentication possible. 

1. Go to: https://developer.volvocars.com/  
1. Use the signup button on the right of the page to sign up.
1. It is KEY that you use the VOLVO ID and not one of the other options. Also make sure you USE the EMAIL that is allready linked to your car (The same account as you use for your apps and the dealer connected you VIN to.)

   ![image](https://github.com/user-attachments/assets/8eb0c2ee-8115-4691-9ca3-3c1c58cf682a)

1. Next you will need to create a developer app. The App will now be published for private use.
1. Click on your name in the right corner
   ![image](https://github.com/user-attachments/assets/3d787c1d-cc6b-4981-990d-9bb31116f252)

1. Create your application , the name is not important:
   ![image](https://github.com/user-attachments/assets/4f7837e3-c829-47b0-a208-d97e19705413)

1. You application is created and displayed above the create button , open the dropdown and use the publish button

![image](https://github.com/user-attachments/assets/47597213-6c88-47fe-b790-427688113a28)

1. Complete the request form and for any why or what question just use EVCC.

1. select atleast the follow 5 option for permissions:
![image](https://github.com/user-attachments/assets/2cfe6aca-f6c7-4702-8e7e-cef01fe65e2c)

1. For the REDIRECTURL this is the most important to use EXACTLY this url:  https://volvo4evcc.local/oauth/callback

![image](https://github.com/user-attachments/assets/53560933-6705-4906-a13e-5384377bfa52)

1. click view summary and submit

1. Next this will give you a 1 time only client ID and secret SAFE these now in a temp location and delete them after successful implementation!!!.

![image](https://github.com/user-attachments/assets/7f0c9542-fb9f-4b46-b4aa-f4727a0722f7)


# Installation of Powershell 7.4+

## Installation on a Linux host 

The Microsoft Docs describe the steps per distribution. For most distros its just a package.

https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-linux?view=powershell-7.4

On your host run powershell and install

```PWSH``` 
```Install-Module "DnsClient-PS"```

## Installation on a Windows host 

The Microsoft Docs describe the steps for downloading the latest via zip or exe install.

https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4

Start Powershell as admin and run

```Install-Module "DnsClient-PS"```