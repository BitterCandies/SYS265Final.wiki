
Server 2019 Core

DC1: 172.16.1.12

DC2: 172.16.1.13

DC1 SafeModeAdminPass: Admin2020!

Domain Admin: User/dc1dadmin Pass/Admin2020!

Gateway: 172.16.1.2

DNS: 8.8.8.8

On DC1
   - Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   - Import-Module ADDSDeployment
   - Install-ADDSForest -DomainName group31.local -InstallDNS -DomainNetbiosName “grp31dns”
   - New-ADUser -Name dc1dadmin
   - Set-ADAccountPassword -Identity 'CN=dc1dadmin,CN=Users,DC=group31,DC=local’ -Reset -NewPassword (ConvertTo-SecureString -AsPlainText "Admin2020!" -Force)
   - Enable-ADAccount -Identity dc1dadmin
   - Add-ADGroupmember -Identity “Domain Admins” -Members dc1dadmin

Go to powershell
   - $Password = Read-Host -AsSecureString
   - Add-LocalUser “ansible” -Password $Password -FullName “Ansible”
   - net localgroup administrators ansible /add
   - net localgroup administrators //this was done to make sure the user was in the group

On DC2
   - Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   - Import-Module ADDSDeployment
   - Add-Computer -DomainName group31.local -Credential dc1dadmin

Go to Powershell
   - net localgroup administrators //this was done to make sure the user was in the group

For Linux-Admins group:

On DC1
   - New-ADGroup -Name linux-admins -GroupCategory Security -GroupScope Global
   - New-ADUser -Name linux-test
   - Set-ADAccountPassword -Identity linux-test -Reset -NewPassword (ConvertTo-SecureString -AsPlainText ‘Linux2020!’ -Force)
   - Enable-ADAccount -Identity linux-test
   - Add-ADGroupMember -Identity linux-admins -Members linux-test

Switch to util
   - visudo

Find the all commands (where %wheel is)

Add linux-admins
   - su - linux-test
   - sudo -i (to test it)

Exit twice to leave linux-test
   - su - dc1dadmin (not in linux-admins group)
   - sudo -i (to test it)

Successful (receive “not in sudoers” msg)

For Ansible:

First:

Create ansible/Ans1ble2020! User

Next: Step 5 of Instructions:
   - $url = "https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1"
   - $file = "$env:temp\ConfigureRemotingForAnsible.ps1"
   - (New-Object -TypeName System.Net.WebClient).DownloadFile($url, $file)
   - powershell.exe -ExecutionPolicy ByPass -File $file
   - winrm enumerate winrm/config/Listener
   - winrm set winrm/config/service '@{AllowUnencrypted="true"}'
   - winrm set winrm/config/service/auth '@{Basic="true"}'

Install Chocolatey and Python
   - iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex
   - choco upgrade chocolatey
   - choco install -y python3
