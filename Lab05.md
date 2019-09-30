* Link to [Lab05](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit)
* OU structure creation
* Under Active Directory Users and Computers go to yourname.local, right click, select New -> Organizational Unit
* Create one called SYS255
* Create a folder under that for “Accounts” “Computers” “Groups”
* Under accounts create alice, bob, and charlie
* Drag WKS01 from yourname.local\computers to SYS255 OU
* Add a global security group called custom-desktop with users alice and bob
* Select SYS255 OU and create a new group policy called sys255-desktop the right click and select edit
* Add the custom desktop group and  domain computers to the security filter and remove authenticated users
* Domain Computers -> Delegation->Advanced(Uncheck Apply Group Policy, Select Deny)
* Select edit on the sys255-desktop policy
