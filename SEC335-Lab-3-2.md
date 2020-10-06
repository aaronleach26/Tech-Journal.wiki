# Nessus

### Set Up
* To start type `sudo systemctl start nessusd` from terminal
* To verify use `sudo systemctl status nessusd`
* Connect to https://127.0.0.1:8834 to connect to the Nessus GUI
* Turn on the target boxes and start running services

### Configure a Scan
* Go to policies and create and Advanced Scan
* You can name it and customize it
* Take out all the "Local Security Checks" plugins as we will be running it remotely
* Save the Scan

### Run Scan
* Go to the Scans and choose your policy as a template
* Add your target IP or target network to the Hosts section
* Name and Launch the scan

### Filter Results
* Add filters by various fields
* To filter by vulnerability level click on the filters and choose vulnerability
* Then choose your level
* You can add more filters, but make sure that you choose "Meets ones of these requirements" instead of "Meets all of these requirements"