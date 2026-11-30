# dOOMs Day

# Sherlock Scenario

> Suspicious traffic was observed on one of the internal development servers at DevNotes.org. Server logs and a packet capture (PCAP) from the subnet were provided for investigation.

## Task 1: What version of PHP was running on the server?

The PHP version can be identified directly from the Apache `error.log` provided in the artifacts.

By inspecting the server startup entries, we can identify the PHP version loaded by the web server.

<img width="1919" height="120" alt="image" src="https://github.com/user-attachments/assets/0f2c287c-ef64-4f29-96d5-d18f8d0aa2e5" />

**Answer:** `8.4.26`

## Task 2: At what exact date and time did the attacker send the first request belonging to the exploitation attempt?

With the PHP version identified, the next step was to investigate potential vulnerabilities affecting the server.

A search for vulnerabilities associated with the identified PHP version led to **PHP2Shell**, which provided a possible explanation for the suspicious activity.

<img width="732" height="708" alt="image" src="https://github.com/user-attachments/assets/1e5b8ef3-d52c-4055-b648-1b7a80ea5a7c" />

After researching the exploitation technique, we learned that the attack involves specially crafted HTTP requests using `multipart/form-data` uploads and PHP's `PHP_SESSION_UPLOAD_PROGRESS` mechanism.

This gave us specific indicators to look for in the provided packet capture.

### PCAP Investigation

Using Wireshark, we searched the captured traffic for multipart upload requests with the following display filter:

```wireshark
frame contains "multipart/form-data"
```

<img width="1919" height="721" alt="image" src="https://github.com/user-attachments/assets/9becd8c4-b8d9-4ecd-bf2d-a629dc650edc" />

The results revealed multiple multipart upload requests. One notable lead was the unusual multipart boundary:

```text
boundary=ZZZZZZZZZZ
```

We also investigated the presence of `PHP_SESSION_UPLOAD_PROGRESS` to correlate the upload requests with the PHP2Shell exploitation mechanism.

By examining the timestamps of the suspicious requests and identifying the earliest anomalous request originating from the attacker's IP address, we established the beginning of the exploitation attempt.

**Answer:** `2026-10-28 08:42:52`

## Task 3: To occupy the worker pool, the exploit sent stalled multipart uploads. What is the value of the boundary separator used in these requests?

we found it in the previous quesiton

Ans: `ZZZZZZZZZZ`

## Task 4: The exploit deliberately occupied the Apache worker pool with stalled multipart uploads, forcing the exploit's requests to land on the same single worker so that memory is leaked from the same process heap. How many workers did the exploit deliberately occupy?

to find the number of workers we need to find the number of post requests sent from the attackers IP `192.168.72.1` 

<img width="1080" height="223" alt="image" src="https://github.com/user-attachments/assets/e644ee9a-f6fa-4461-9b1d-27936d6c4ba1" />

Ans: `149`

## Task 5: Which two CVEs are chained together to achieve remote code execution?

<img width="700" height="163" alt="image" src="https://github.com/user-attachments/assets/81877291-4e9e-4c6d-a6ad-b68b6da36a43" />

Ans: `CVE-2026-109618, CVE-2026-109619`

## Task 6: The exploit used the Out of Memory (OOM) primitive during exploitation. What was the PHP memory limit, in bytes, that the exploit exhausted to trigger the out-of-memory vulnerability?

<img width="1919" height="198" alt="image" src="https://github.com/user-attachments/assets/a40622f9-3cd7-4c91-9de8-0564e1a89d12" />

Ans:`134217728` 

## Task 7: The exploit leaks heap memory from the server to retrieve a heap address value, which is then used to facilitate the remote code execution process. What is the name of the cookie through which this leaked data is delivered to the attacker?

Ans:`PHPSESSID` 
