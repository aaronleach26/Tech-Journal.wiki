# Installing Windows Admin Center
## Mgmt1 commands
* Add roles and features to FS01
* Add Remote Admin feature

## FS01 commands
* Download the file  
`Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"`
* Start the process  
`$msiArgs = @("/i", "$pwd\WAC.msi", "/qn", "/L*v", "log.txt", "SME_PORT=6516", "SSL_CERTIFICATE_OPTION=generate")`
`Start-Process msiexec.exe -Wait -ArgumentList $msiArgs`
## Firewall rules
* Add these rules to fs01
`New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Outbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow`
`New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Inbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow`

# Adding AD and DNS functions
* Go to settings -> extentions
* Add AD and DNS extensions
* Will be under mgmt01 section

# Remote Remote Desktop
`Enable-PSRemoting`
* Use Control Panel to turn Remote Admin on