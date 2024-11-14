# Installation Prerequisites

To have a succesfull integration between your car and EVCC a few components are needed. 

* Create a Volvo developer account for the Volvo API
* Have a windows or Linux server with Powershell 7.4 + 



## Volvo developer account

The volvo developer account will grant you the permissions to talk to the API. without this there is no authentication possible. 

1. Go to: https://developer.volvocars.com/  
1. Use the signup button on the right of the page to sign up.
1. It is KEY that you use the VOLVO ID and not one of the other options. Also make sure you USE the EMAIL that is allready linked to your car (The same account as you use for your apps and the dealer connected you VIN to.)

   ![image](https://github.com/user-attachments/assets/8eb0c2ee-8115-4691-9ca3-3c1c58cf682a)

1. Next you will need to create a developer app. Dont worry this wont be publisched and never leaves the development state
1. Click on your name in the right corner
   ![image](https://github.com/user-attachments/assets/3d787c1d-cc6b-4981-990d-9bb31116f252)

1. Create your application , the name is not important:
   ![image](https://github.com/user-attachments/assets/4f7837e3-c829-47b0-a208-d97e19705413)

1. This will give you the API Access keys. These are needed later in the application. (DO NOT PUBLISH YOUR APP. YOU HAVE 10K CALLS A DAY AS DEV APP YOU ONLY NEED 1500 a day if your car was charging all day long. The app is optimized to not poll when not connected or slow when not charging)
   
   ![image](https://github.com/user-attachments/assets/f42e19f6-680c-4c13-a453-3aa3ce6546ff)











## Installation on a Linux host 


