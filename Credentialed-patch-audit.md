To perform a credentialed patch audit of my Homelab environment to identify and report missing patch for Windows and Linux macOS systems.
-Note this was done in my Homelab on my VMs
 
Things needs
-Service accounts for the credentialed scan both Windows and Linux
-VMs or PCs
-Nessus essential 
-Scope for the scan (IP range)
Steps
1.     Created a new scan in Nessus.
a.     Went to Policies > New Policy.
b.     Selected Credentialed Patch Audit as the policy type.
c.     Entered a name for the policy.



![unknown](https://github.com/Baslocal/lab/assets/155853534/9fb9a919-ec56-4a77-aa04-dacc2e193b8b)￼
2.     Configured the scan settings.
A.    Selected the Scan Targets tab. Added the IP range for the scan Windows and Linux systems it wanted to target
B.    Configured the credentials for Linux and Windows
C.     Selected the Credentials tab.





![unknown](https://github.com/Baslocal/lab/assets/155853534/8ddd2bb8-11a4-4936-b727-51ea9de45c0a) 
￼
 
 
 
 
 
 
 
 
Before
￼![unknown](https://github.com/Baslocal/lab/assets/155853534/9d0f79be-fd66-4454-87b8-001ba026f1c7)
After
￼![unknown](https://github.com/Baslocal/lab/assets/155853534/9cb82af2-076c-4f71-9ca3-0c9c97b1c1c0) 
 
Remediation plan
To address the identified vulnerabilities, I prioritized remediating those classified as "High" severity.
Windows
-Check for update and apply missing updates
Linux
-Most of my Linux VMs and containers are command line driven usually the command that done to patch them is sudo apt-get update and sudo apt-get upgrade
decided to use this command (apt update && sudo apt full-upgrade -yy) 
MacOS -Check for update