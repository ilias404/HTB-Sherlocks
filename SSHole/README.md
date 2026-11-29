# SSHole

<img width="399" height="501" alt="image" src="https://github.com/user-attachments/assets/c008d9d1-0a27-4b28-a6d0-3c0dfc2d18be" />

# Sherlock Scenario

> Sherlock Overview:
> Suspicious traffic was observed from a misconfigured jumpbox to a suspicious domain. You have been provided with evidence pulled from the jumpbox server. Determine how the attackers gained access to the server and what activity they performed afterwards.

# Task 1: What Linux distribution name and version was the targeted server running?

we can find the distro name in `/etc/os-release`: 

<img width="1701" height="351" alt="image" src="https://github.com/user-attachments/assets/6b8328a7-1434-4fda-bf3d-ebec0cedd41d" />

Ans: `Alpine Linux 3.24.3`

# Task 2: What is the CVE ID of the vulnerability abused by the attacker to gain access?

a simple google search leads us to the following:

<img width="681" height="531" alt="image" src="https://github.com/user-attachments/assets/236729c1-052a-4460-a75e-cde5b9810de5" />

Ans: `CVE-2026-123158`

# Task 3: When did the attacker exploit the vulnerability?

first lets check if we find the asterisk in one of our users in /etc/shadow

<img width="1322" height="447" alt="image" src="https://github.com/user-attachments/assets/3ffc7416-5592-4572-9e9c-040b27943303" />

we indeed find one which means that the attacker likely used this cve to exploit the target system

the username exploited is adminsvc, lets search for any entries of this username in the logs provided in /var.log

<img width="1343" height="114" alt="image" src="https://github.com/user-attachments/assets/edcc3e98-17a5-4dbd-ac8f-7bfe75140332" />

Ans: `2026-11-06 11:27:08`

# Task 4: Which user account was abused by the attacker?

Ans: `adminsvc`

# Task 5: What string value causes the authentication bypass?

Ans: `*`

# Task 6: What command did the attacker use to scan the network reachable via the jumpbox, allowing them to target internal developer systems?

under /home/adminsvc/.ash_history we can find the command used to scan the nework and reach internal developer systems:

<img width="1104" height="432" alt="image" src="https://github.com/user-attachments/assets/928b1add-5020-485a-be99-02eca1a0076f" />

Ans: `for ip in {1..254}; do nc -zvw 1 192.168.18.$ip 1-65535 2>&1 | grep -E "succeeded|open"; done`

# Task 7: What was the exfiltration URI where the attacker exfiltrated a sensitive file?

<img width="1104" height="432" alt="image" src="https://github.com/user-attachments/assets/96a57a2c-2321-4549-9986-dc77e1ff60a8" />

Ans: `https://devv.coding.eu/process`

# Conclusion
