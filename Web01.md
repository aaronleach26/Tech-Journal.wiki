## Networking
### Interface ens192 = 10.0.5.100
  
## Google Authenticator
### Install Google Authenticator  
* Run commands  
`sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`  
`sudo yum install google-authenticator -y`  
`google-authenticator`  

### Prompts  
```
Do you want authentication tokens to be time-based (y/n) y  
  
Do you want me to update your "/home/sammy/.google_authenticator" file (y/n) y
  
Do you want to disallow multiple uses of the same authentication
token? This restricts you to one login about every 30s, but it increases
your chances to notice or even prevent man-in-the-middle attacks (y/n) y  
  
By default, tokens are good for 30 seconds. In order to compensate for
possible time-skew between the client and the server, we allow an extra
token before and after the current time. If you experience problems with
poor time synchronization, you can increase the window from its default
size of +-1min (window size of 3) to about +-4min (window size of 17 acceptable tokens). 
Do you want to do so? (y/n) n  
  
If the computer that you are logging into isn't hardened against brute-force
login attempts, you can enable rate-limiting for the authentication module.
By default, this limits attackers to no more than 3 login attempts every 30s.
Do you want to enable rate-limiting (y/n) y
```  

## SSH Configuration
### Edit /etc/pam.d/sshd  
`sudo nano /etc/pam.d/sshd`  
* Add to end of file   
`auth required pam_google_authenticator.so nullok`   
* Example:
```
. . .
# Used with polkit to reauthorize users in remote sessions
-session   optional     pam_reauthorize.so prepare
auth required pam_google_authenticator.so nullok
```

### Edit /etc/ssh/sshd_config  
`sudo nano /etc/ssh/sshd_config`  
* Place in file
```
. . .
# Change to no to disable s/key passwords
ChallengeResponseAuthentication yes
#ChallengeResponseAuthentication no
. . .
```

### Restart SSH  
`sudo systemctl restart sshd.service`  

## Apache Install
### Install and start
`sudo install httpd -y`  
`sudo systemctl start httpd`

### Making Homepage
`sudo vi /var/www/html/index.html`
* Design webpage in HTML how you see fit
* Example:
```
Aaron's Web01
```