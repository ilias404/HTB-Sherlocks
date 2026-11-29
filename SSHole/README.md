# SSHole

![SSHole](https://github.com/user-attachments/assets/c008d9d1-0a27-4b28-a6d0-3c0dfc2d18be)

## Sherlock Scenario

> **Sherlock Overview:**
> Suspicious traffic was observed from a misconfigured jumpbox to a suspicious domain. Evidence was collected from the jumpbox server to determine how the attackers gained initial access and what actions they performed afterwards.

---

## Task 1: What Linux distribution name and version was the targeted server running?

The `/etc/os-release` file contains information about the installed Linux distribution, including its name and version.

![OS Release](https://github.com/user-attachments/assets/6b8328a7-1434-4fda-bf3d-ebec0cedd41d)

**Answer:** `Alpine Linux 3.24.3`

## Task 2: What is the CVE ID of the vulnerability abused by the attacker to gain access?

A search based on the identified authentication bypass vulnerability led to the corresponding CVE identifier.

<img width="681" height="531" alt="image" src="https://github.com/user-attachments/assets/236729c1-052a-4460-a75e-cde5b9810de5" />

**Answer:** `CVE-2026-123158`

## Task 3: When did the attacker exploit the vulnerability?

The investigation started with `/etc/shadow`, where the `adminsvc` account was found to contain an unusual `*` password field.

To identify the exploitation time, the available logs under `/var/log/` were examined for entries associated with this account.

![Shadow Analysis](https://github.com/user-attachments/assets/3ffc7416-5592-4572-9e9c-040b27943303)

![Log Analysis](https://github.com/user-attachments/assets/edcc3e98-17a5-4dbd-ac8f-7bfe75140332)

The corresponding log entry revealed the timestamp associated with the exploitation.

**Answer:** `2026-11-06 11:27:08`

## Task 4: Which user account was abused by the attacker?

Analysis of `/etc/shadow` and the corresponding log entries identified the compromised account.

**Answer:** `adminsvc`

## Task 5: What string value causes the authentication bypass?

The authentication bypass was triggered by the special character found in the password field of the compromised account.

**Answer:** `*`

## Task 6: What command did the attacker use to scan the network reachable via the jumpbox, allowing them to target internal developer systems?

The attacker's shell history was recovered from `/home/adminsvc/.ash_history`.

It contained a Netcat-based scanning loop targeting the internal `192.168.18.0/24` subnet and attempting connections across the entire TCP port range.

![Shell History Analysis](https://github.com/user-attachments/assets/928b1add-5020-485a-be99-02eca1a0076f)

**Recovered command:**

```bash
for ip in {1..254}; do nc -zvw 1 192.168.18.$ip 1-65535 2>&1 | grep -E "succeeded|open"; done
```

**Answer:** `for ip in {1..254}; do nc -zvw 1 192.168.18.$ip 1-65535 2>&1 | grep -E "succeeded|open"; done`

## Task 7: What was the exfiltration URI where the attacker exfiltrated a sensitive file?

Analysis of the available evidence revealed the external endpoint used by the attacker to exfiltrate a sensitive file.

![Exfiltration Analysis](https://github.com/user-attachments/assets/96a57a2c-2321-4549-9986-dc77e1ff60a8)

**Answer:** `https://devv.coding.eu/process`

---

## Conclusion

The investigation revealed an attack chain involving an authentication bypass, unauthorized account access, internal network reconnaissance, and data exfiltration.

The attacker exploited **CVE-2026-123158** to gain access through the `adminsvc` account, used Netcat to discover accessible services across the internal network, and ultimately exfiltrated sensitive information to an external endpoint.

This Sherlock demonstrates the importance of Linux authentication security, shell history analysis, and log investigation when reconstructing attacker activity.

<img width="597" height="437" alt="image" src="https://github.com/user-attachments/assets/7788b97f-7ec4-46fc-bcce-001c7086c1d3" />

