* Link to [Lab](https://docs.google.com/document/d/176E9qV5ATZUmTuecYhRnYv5pcclOCEr5azYrKEeFr98/edit?ouid=110593054980674379222&usp=docs_home&ths=true)
* Install git on docker01 with _apt install git_
* Clone your git repo with _https://github.com/aaronleach26/Tech-Journal_
* Make the directory structure seen in [SYS265 directory](https://github.com/aaronleach26/Tech-Journal/tree/master/SYS265)
* Set your username and email with _git user.name aaronleach26_ and _git user.email "aaron.leach@mail.com"_
* Add, commit, and push with _git add ._, _git commit -m "message here"_, and _git push_
* You can delete items and recover them with _git checkout ._
* Install git on mgmt01
* Clone your repo on mgmt01
* Commit a README to git
* Pull on docker01 with _git pull_
* Check your status with _git status_
# Hardening SSH
* Clone your git to web01 and make sure you have "centos7" and "public-keys"
* Give executable permission to the "centos7"
* Make RSA keys from web01 with _ssh-keygen_
* Copy the public key to the directory _cp ~/.ssh/id_rsa.pub ._
* Push to git and pull from docker01
* Make the script to make a secure ssh user for passwordless login from web01->docker01
* [Secure Script](https://github.com/aaronleach26/Tech-Journal/blob/master/SYS265/linux/centos7/secure-ssh.sh)
* Run the script with _bash secure-ssh test_
* Then you should be able to ssh into docker01 from web01 with _ssh test@docker01-aaron_