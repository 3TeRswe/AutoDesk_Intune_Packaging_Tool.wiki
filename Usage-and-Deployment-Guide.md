# Usage and Deployment Guide

## Generate AutoDesk Deployment Package

1. Log in to AutoDesk.
2. Select an application.
3. Click **"Custom install"**.

<img width="335" height="428" alt="Package1" src="https://github.com/user-attachments/assets/21817163-fca9-449f-a332-fb5020362c9f" />

4. Configure your package as desired.  
5. Specify a package name. (We recommend using the format: **"AppName_Version"**, e.g., `AutoCAD_2026` or `AutoCAD_2025.1.2`.)
6. Set the "Deployment image path" to ```C:\Windows\Temp\AutoDesk\<applicationname>```

<img width="954" height="659" alt="Package2" src="https://github.com/user-attachments/assets/c54437c8-1bad-4cc0-a098-32a3cafe62da" />

7. Download the deployment file and run it on your Windows machine.  
   This will extract all necessary files to:

```
C:\Windows\Temp\AutoDesk\<applicationname>
```
<img width="465" alt="Package3" src="https://github.com/user-attachments/assets/58fc4551-9dbd-49b9-9131-e57892b6772d" />


## Creating Intune Files with `AutoDesk_Package_Tool.ps1`

1. Download the `AutoDesk_Package_Tool.ps1` file to any directory.
2. Open **PowerShell** with **Administrator** privileges.
3. Navigate to the directory where the script is located.

Run the script using one of the following commands:

```powershell
.\AutoDesk_Package_Tool.ps1
```

Or, if script execution is disabled:

```
powershell.exe -ExecutionPolicy Bypass -File '.\AutoDesk_Package_Tool.ps1'
```

4. You can choose to generate the full package or just the PowerShell script (if you only want to test the installation scripts)

<img width="428" height="238" alt="Package4" src="https://github.com/user-attachments/assets/68979de2-a215-49ce-af85-ab43ffbc9585" />

5. Choose from the Autodesk packages listed in the `C:\Windows\Temp\AutoDesk\` folder by entering the corresponding number and pressing **Enter**.

<img width="695" alt="powershell3" src="https://github.com/user-attachments/assets/bbe4acd8-239b-4974-917f-57ddda2c7cc1" />

6. The script will compress the files and generate an `AppName_IntuneInfo.txt` file containing all the necessary information you need to create an Intune Application.


