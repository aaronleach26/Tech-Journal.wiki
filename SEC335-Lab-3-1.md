# NMAP Script Engine - Vulnerability Scanning

### Helpful Configuration
* The basic nmap script scan is `nmap -sC [IP of Target]`
* -sC will run the default scripts
* You can add the normal flags to a search as well
* To use specific scripts or a specific subset of scripts, use `nmap --script [script or scripts] [Target IP]`
* A list of scripts can be found [here](https://nmap.org/book/nse-usage.html)

### Issues encountered and resolutions
* Pay attention to the scripts being run and their output
* It is worth while to review the scripts being run first, it will help in clarifying the output
