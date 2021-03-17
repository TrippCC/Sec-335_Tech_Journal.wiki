In the web browser of kali go to https://127.0.0.1:8834

log in to Nessus on kali (user: student pass:335Champ!)

Go to Policies - New - Advanced Scan

Name your scan 

Click on Discovery: 

Host Discovery: Uncheck "Test the local host" (this means it won't scan the nessus 
server itself if it is in scope)

Port Scanning and Service Discovery: Review options

Click on Assessment and review options - default should be OK.

Click on Plugins - Disable all of the "Local Security Checks" plugin families - these only work if you can log into the server

Save the policy

Go to Scans to create a new scan, and select a User Defined Policy to scan (the one you created)

Add your host-only network as the target (e.g. 192.168.160.0/24 - or whatever network your targets are on)

Name the scan (recommend using target_policy)

Launch the scan (should take 5-10 minutes to run)

View results - Filter so that only Medium, High, and Critical vulnerabilities show and export a CSV report