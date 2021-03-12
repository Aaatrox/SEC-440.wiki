# Mitigation
## Windows 10 Documents Backup
### Windows Update
* Ensure Windows 10 is completely up-to-date
> Start > Settings > Update & Security > Windows Update
* This may take multiple restarts depending on the last time the operating system was updated

### Windows Features
* Open Windows Features
> Start > Control Panel > Programs and Features > Turn Windows features on or off
* Tick the **Virtual Machine Platform** and the **Windows Subsystem for Linux** boxes
* Click OK and restart Windows
#### OR
* Open PowerShell and enter the following scripts:
```
> dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
> dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

### Ubuntu
* Open the Microsoft Store and search for "ubuntu"
* Click **Ubuntu 20.04 LTS** and click Get
* Once installed, click Launch, and add a sudo user
#### OR
* Open PowerShell and enter the following scripts:
```
> Invoke-WebRequest -Uri https://aka.ms/wsl-ubuntu-2004 -OutFile Ubuntu.appx -UseBasicParsing
> Add-AppxPackage .\Ubuntu.appx
```
* Add a sudo user

### Bash Script
* Open CMD and type "bash"
```
$ sudo apt-get update
```
* (rsync is included in the Ubuntu distribution, so an update is all that is needed)
* Open a text editor (such as Notepad++)
* Change the line endings from Windows (CR LF) to Unix (LF)
* **Script:**
```
#!/bin/bash
if cd /mnt/e ; then
{
    rsync -r --verbose /mnt/c/Users/Josh/Documents /mnt/e/
    echo $(date) "- documents successfully backed up" >> /mnt/e/Logs/log.txt
}
else
{
    echo $(date) "- no backup drive detected" >> /mnt/e/Logs/log.txt
}
fi
```
* Place the Bash script file in the second disk drive (E:)
* (Ideally, when using rSync, backups would point to a remote file server, as it's the most secure method to ensure the integrity of files on a compromised system)

### BitLocker
* Ensure that another drive (not C:) is connected
* Turn on Bitlocker for second disk drive (E:)
> Start > Control Panel > System and Security > Bitlocker Drive Encryption
* Tick **Use a password to unlock the drive** and enter a secure password
* (Do not make the password the same any of the Windows user account passwords)
* Choose the desired method of backing up the recovery key
* (If choosing to save to a file, promptly transfer the file to another machine/drive)
* Continue through the windows selecting the desired options and encrypt the drive

### PowerShell Script
* Open PowerShell as admin and enter the following script:
```
> Set-ExecutionPolicy RemoteSigned
```
* Open PowerShell ISE and create the following script:
```
$pass = ConvertTo-SecureString "Ch@mpl@1n!21" -AsPlainText -Force
Unlock-BitLocker -MountPoint "E:" -Password $pass
Start-Sleep -s 60
Lock-BitLocker -MountPoint "E:"
```
* Place the script file within a hidden folder on the main drive (C:)

### Task Scheduler
* Open the **Task Scheduler**:
> Start > Apps > Task Scheduler
* Click **Create Basic Task...** in the Actions panel on the right
* Name the task "Documents Backup"
* Select **Daily**
* Keep the start date (as it should be set to the current day)
* Change the time to **12:00:00 PM** and set the task to recur everyday
* Select **Start a program**
* Point to "bash" for the **Program/script**
* Add the following to arguments:
> -c "/mnt/e/Script/backup.bash"
* Once the task is created, right-click it and select properties
* Select **Run whether user is logged on or not** and tick the **Do not store password** box
* Tick **Run with highest privileges** and **Hidden**
* Change the **Configure for** to Windows 10
* Create another task and name it "Pre-Backup" (as to draw less attention)
* Keep all the same task configurations with the exception of the start time:
> 11:59:30 AM
* For **Program/script**, point to PowerShell.exe
* For the arguments, enter the following:
> -ExecutionPolicy Bypass c:\Scripts\Unlock.ps1 -RunType $true
* Again, after the task is created, open its properties and choose all the same settings that were used before<br />

(Side note: May need to run "Lock-BitLocker -MountPoint "E:"" in PowerShell to ensure full functionality of the unlock task)