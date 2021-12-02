# Installing Windows Admin Center

## FS01 commands
* Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"

* $msiArgs = @("/i", "$pwd\WAC.msi", "/qn", "/L*v", "log.txt", "SME_PORT=6516", "SSL_CERTIFICATE_OPTION=generate")
* Start-Process msiexec.exe -Wait -ArgumentList $msiArgs
## Firewall rules
* New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Outbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow
* New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Inbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow
## Mgmt1 commands
* Adding roles and features

# Adding AD and DNS functions

# Remote Remote Desktop
* Enable-PSRemoting
* Control Panel