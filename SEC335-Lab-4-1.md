### CeWL
* Use CeWL to make a list of words that will be used to make a password list
* Basic use is `cewl [Target]`
* -m minimum character count
* -w write to file 
* If you were to attack 192.168.4.243 and only wanted words with 7 or more characters and wanted to write the output to a file called "output.txt" the command would be `cewl 192.168.4.243 -m 7 -w output.txt`

### RSMANGLER
* Used to make password lists
* Basic use is `rsmangler --file [file name]`
* -m is minimum characters for passwords
* -x is maximum characters for passwords
* -o is the output file
* If you wanted a password list from "input.txt" that all the passwords are between 9 and 12 characters and write it to a file called "output.txt" the command would be `rsmangler --file input.txt -m 9 -x 12 -o output.txt`

### Medusa
* Used to attack the target
* Basic uses is `medusa -h [Host] -u [username] -P [Password file] -M [module]`
* -h is the host to attack | -H is a host file
* -u is a username | -U is a username file
* -p is a password | -P is a password file
* -M is the module EX: http, ssh, ftp
* Ex: `medusa -h 192.168.4.246 -u firstname.lastname -P passwordfile.txt -M http
* Good for http, slow with ssh

### Hydra
* Used to attack target
* Basic use is `hydra -l [username] -P [password file] [protocol]://[target]`
* -l is username | -L is username file
* -p is a password | -P is a password file
* Ex: `hydra -l firstname.lastname -P passwordfile.txt ssh://192.168.4.246`
* Good to use for ssh