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

<img width="1322" height="447" alt="image" src="https://github.com/user-attachments/assets/3ffc7416-5592-4572-9e9c-040b27943303" />


