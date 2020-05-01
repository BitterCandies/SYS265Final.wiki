Server 2019 GUI

172.16.1.14

MGMT1 Administrator Password: Admin2020!

basicuser/Admin2020!

Gateway: 172.16.1.2

DNS: 172.16.1.12,13

In Server Manager

     Add Roles/Features

          DNS Manager

Join Domain

Powershell: 
   - Add-Computer -DomainName group31.local -Credential dc1dadmin
     (input password when prompted)

Server Manager

     Add Servers

          DNS

               Find DC1 & 2

Group Policy Objects:

RDP GPO
   - Open Group Policy Management
   - New GPO in group31.local named “RDP”
   - Edit “RDP” > Policies > Windows Settings > Security > Win Firewall > Inbound Rules
   - New Rule: Port, Enable Port 3389 
   - Policies > Admin Templates > Windows Components > Remote Desktop
   - Remote Desktop Session Hosts > Connections
   - Enable “Allow users to connect remotely by using Remote Desktop Services” 
   - Active Directory Users and Computers > New OU named “Final OU”
   - Move WKS1 & WKS2 into Final OU > Computers
   - Link existing GPO “RDP” to Final OU > Computers
   - Enforce GPO

On WKS1 and WKS2
   - gpupdate /force

Wallpaper GPO
   - Save wallpaper under C:\Wallpapers
   - Wallpapers > Properties > Sharing > Share to everyone with read permission
   - Open Group Policy Management 
   - Add MGMT1 to Final OU > Computers
   - Add basicuser to Final OU > Accounts
   - Final OU > Create a GPO and Link it here named “Wallpaper”
   - Edit “Wallpaper” > User Config > Policies > Admin Templates > Desktop >Desktop
   - Enable “Desktop Wallpaper” and specify file path as the share location
   - Enforce GPO

On WKS1, WKS2 & MGMT1
   - gpupdate /force

Works with basicuser, wksuser1-1 and wksuser1-2 profiles ONLY

Profiles and DFS Share GPO
   - Access DFS location “//group31.local/grp31DFSshare”
   - Create Folders “User Profiles” & “User Directories” within DFS location
   - For Both Folders
   - Edit security permissions > disable all inheritance
   - Manually add groups “CREATOR OWNER”, “SYSTEM”, “Domain Admins”, and “Domain Users” with full control.
   - Open Group Policy Management
   - Final OU > Create a GPO and Link it here named “Redirect”
   - Edit “Redirect” > User Config > Policies > Windows Settings > Folder Redirection
   - For every folder in Folder Redirection, properties > Setting: Basic
   - Enter DFS location of respective folder in Root Path: > Apply
   - Computer Config > Policies > Admin Templates > Policy > System > User Profiles
   - Enable “ Set roaming profile path for all users logging into this computer”
   - Enter DFS location of respective folder in Roaming Profile Path: > Apply
   - Enforce GPO

On WKS1, WKS2
   - gpupdate /force

Works with wksuser1-1 and wksuser1-2 profiles