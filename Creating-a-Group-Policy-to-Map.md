* First in your AD open the group policy management console
* Then select the OU, group, or user that you want to be able to see the new drive
* Then click "Create a GPO in this domain, and Link it here"
* Name the GPO something that makes sense
* Right click on the GPO and click edit
* Right click on Drive Maps and choose New then Mapped Drive
* Choose "Create" from the drop down
* Enter the drive location, Label , and a Drive letter
* Check the Reconnect Check box
* In the "Common" tab check the "Run in logged-on user's security context"
* In Powershell or cmd enter _gpupdate /force_ to force the group policy update
* In the powershell or cmd of a user that is impacted by the new policy enter _gpresult /R_ to see if it has taken affect
* Also check the drive location to see if it is there in File Explorer