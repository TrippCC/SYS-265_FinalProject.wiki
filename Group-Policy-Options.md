**Group Policy Options, (GPO's), is a feature of the Windows operating systems that controls the working environment of user and computer. Basically, these policies control what users can and cannot do on a computer system. Part of our project, was setting some basic GPO's on our environment.**

#### WKS Remote Desktop
First, go on to mgmt01 > Server Manager > Active Directory Users and Computers

Right-click on the domain.local > new > organizational unit

Call it "Remote Desktop"

Move wks01 and 2 into the OU

then go to tools > Group Policy Management

Click on "Forest: yourdomain.local" > Domains > yourdomain.local

Right-click on yourname.local and create " Create a GPO in this domain and link it here"

Name the GPO "Remote desktop"

Right-click on the gpo you just created within the "Remote Desktop" OU and click edit

This will bring you to the "Group Policy Management Editor"

Click on Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security >Windows Defender Firewall with Advanced Security > inbound rules

Right click on "Inbound rules" and click "New Rule"

Select Port

Specific local port: 3389

Allow the Connection and only select Domain and Private Profiles.

Name this rule – Inbound Rule for RDP Port 3389

Go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections

Allow users to connect remotely by using Remote Desktop Services to Enable.
 
Go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Security

Set Require user authentication for remote connections by using Network Level Authentication to Enable.

Then on wks01 and wks02 "gpupdate /force" on cmd and then you should be able to RDP with an authenticated user.

Resource: https://thesysadminchannel.com/how-to-enable-remote-desktop-via-group-policy-gpo/ 

#### Wallpaper
First you must create a shared folder that will hold the image that you would like the desired users to have.

on mgmt01 > Server Manager > File and Storage Services > Shares
Right click on ad01 > new share 

SMB Share - Quick

location -> ad01

Share name: Desktop Background

Select the parties that you want to be able to access the share and Finish

On file explorer move the desired image file to the share location which should be:
\\ad01.domain.local\Desktop Background

Similarly to last on create and New OU call it Desktop Background and move the desired users into the group.

Then go into tools > Group Policy Management

Create a new GPO in the OU you just created and call it Desktop Background

right-click and edit the gpo

User Configuration > Polices > Administrative Templates > Desktop > Desktop 
then double click the Desktop Wallpaper.

check enabled and then check fill

Make sure to sign into wks01 or wks02 with one of the users that is in the Desktop Background OU and right click on the desktop and click personalize you should be able to see the background in the thumbnail

#### DFS Shares
We were unable to get the DFS sharing to work on our network.