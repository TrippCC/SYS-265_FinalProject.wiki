**Create an AD security group called Linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems.**

### Create a Security Group

On mgmt01 go to "active directory users and computers"

right click on the domain and click "new" > "group"

call it linux-admins

make it the group scope domain and the group type security

add desired users to the group by find the user > properties > memberof > add > linux-admins

### Edit the sudoers file

as a user that can elevate to root, use command "visudo" to open the sudoers file and at the bottom add %NameOfGroup@domain.local ALL=(ALL) ALL
Save and quit with :wq


