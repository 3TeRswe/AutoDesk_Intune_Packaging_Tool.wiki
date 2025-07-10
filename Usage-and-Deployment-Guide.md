# Usage and Deployment Guide:

## Generate AutoDesk Deployment Package:

Login to AutoDesk, select a application, click "Custom install"

<img width="361" alt="Package1" src="https://github.com/user-attachments/assets/386febcd-1493-44f8-aab0-756dcbe13c19" />

Configure you package as you like.
Specify package name. (I recommend to use "AppName_Version", for example "AutoCAD_2026" or "AutoCAD_2025.1.2")

<img width="889" alt="Package2" src="https://github.com/user-attachments/assets/86a2987c-9f7c-4cba-afad-c96379d0bf34" />

Download the deployent file and execute it on your Windows machine. This will extracet all nessassary files to C:\Windows\Temp\AutoDesk\"applicationname".

<img width="465" alt="Package3" src="https://github.com/user-attachments/assets/58fc4551-9dbd-49b9-9131-e57892b6772d" />


## Creating Intune files with AutoDesk_Package_Tool.ps1:

Download .\AutoDesk_Package_Tool.ps1 file to some directory
Start Powershell as "Administrator" privleges.

Navigate to the directory where AutoDesk_Package_Tool.ps1 is located and execute AutoDesk_Package_Tool.ps1 file.
.\AutoDesk_Package_Tool.ps1
or to bypass if scripts is disabled on this system
powershell.exe  -ExecutionPolicy Bypass -File '.\AutoDesk_Package_Tool.ps1'
<img width="694" alt="Powershell1" src="https://github.com/user-attachments/assets/1728383b-ca12-4672-9859-f8fae9d6b329" />

shouse from Autodesk packages in the C:\Windows\Temp\AutoDesk\ folder, by selecting a number and then hit Enter key.

<img width="695" alt="powershell3" src="https://github.com/user-attachments/assets/bbe4acd8-239b-4974-917f-57ddda2c7cc1" />

The script will now compress the files and generate a appname_IntuneInfo.txt file with all nessasary information u need to crate a Intune Application


