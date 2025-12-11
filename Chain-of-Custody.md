# Chain of Custody
## Evidence Intake Log
### Hashes: 
* MD5: ded5f0029af0bcb71f4dc1116b9a2086​
* SHA-1: 66e32f7867851ca26d3b46b5798d818b6770c1fe​
* SHA-256: b04dfbdcb5735e64ea28ba801912c55395efca1c69ab0ac5c2672ebfd372a​
​
### Dataset:
* Botnet-capture-20110815-fast-flux.pcap​

### Dates & Acquisition 
The dates present within our system was August 15th, when the attack took place and compromised the user. We found this by reconstucting the attack methodology to determine when the attack began, where it spread to or attempted to, and the method of attack. We found a GET request to the attacker's IP address, for the malicious uri /rus.php. The attacker then sent POST requests of more than 200,000 bytes a total of five times, evidence of bot activity. Another GET request is sent for the malicious file kp.exe, which then allows the attacker to preform malicious connections via bot activity every 5 seconds through RDP protocol.

### Tool Verification
Our main use of verification was by Virus Total, were we inputted the hashes to determine if they were malicious. Virus Total returned to us that our files (in which we retrieved their hashes for input) were indeed malicious. 
This included files kp.exe and /rus.php. Virus Total returned to us that 45/48 vendors determined file kp.exe to be malicious, and that 57/70 vendors concluded file /rus.php to be malicious as well. 

## Overview of Role Delegation
* Role Delegation:
The roles under the Digital Forensics Project were as follows,
* Lead Investigator (Project Manager):** Responsible for the overall case strategy, managing the GitHub Project board, and ensuring deadlines are met.

* Evidence Analyst: Responsible for the hands-on analysis of the digital evidence using forensic tools.

* Scribe (Documentation Lead): Responsible for meticulously documenting every step of the investigation in the GitHub Wiki, maintaining the chain of custody, and preparing the final report.

Due to our team having two members, we split the roles amongst ourselves. Bryan Mileski, took the role of Lead Investigator, Caylan Barnes, took the role of Documentation Lead, and the role of Evidence Analyst was shared between us. We came to this by discussing our stengths and what we saw as a best fit for the project. With Mileski having prior experience to using GitHub and having done a similar project in the past, it was decided the Lead investigator would be a strong suit. Barnes having experience in documentation and finding it as a stronger suit, deicded Scibe would be the best fit. The role of Evidence Analyst was shared, due to the limit of members, but also for the gain of the team, identifying and sharing our findings solidifed our case and allowed us to get a better understanding of the project as a whole. 