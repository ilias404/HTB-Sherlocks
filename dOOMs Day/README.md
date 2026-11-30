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

This value was identified during the previous PCAP investigation.

While inspecting the multipart upload requests, we noticed that the suspicious requests repeatedly used the same unusual boundary separator:

```text
boundary=ZZZZZZZZZZ
```

This boundary was used in the stalled multipart uploads involved in occupying the Apache worker pool.

**Answer:** `ZZZZZZZZZZ`

## Task 4: The exploit deliberately occupied the Apache worker pool with stalled multipart uploads, forcing the exploit's requests to land on the same single worker so that memory is leaked from the same process heap. How many workers did the exploit deliberately occupy?

To determine the number of occupied workers, we examined the Apache `access.log` and focused on requests originating from the attacker's IP address, `192.168.72.1`.

The exploit's stalled upload requests can be identified using the following request signature:

```text
"POST /index.php HTTP/1.1" 200 0
```

By filtering for this specific request pattern and correlating it with the attacker's IP address, we counted the requests used to occupy the Apache workers.

<img width="1080" height="223" alt="image" src="https://github.com/user-attachments/assets/e644ee9a-f6fa-4461-9b1d-27936d6c4ba1" />

**Answer:** `149`

## Task 5: Which two CVEs are chained together to achieve remote code execution?

After identifying PHP2Shell as the likely exploitation technique, we investigated its underlying vulnerabilities to understand how the attack achieves remote code execution.

Research into the PHP2Shell vulnerability chain revealed two CVEs involved in the exploitation:

- **CVE-2026-109618**
- **CVE-2026-109619**

These vulnerabilities are chained together: the first provides the out-of-memory-related memory corruption primitive, while the second involves stale global state and use-after-free behavior. Together, they enable the exploitation chain leading to remote code execution.

<img width="700" height="163" alt="image" src="https://github.com/user-attachments/assets/81877291-4e9e-4c6d-a6ad-b68b6da36a43" />

**Answer:** `CVE-2026-109618, CVE-2026-109619`

## Task 6: The exploit used the Out of Memory (OOM) primitive during exploitation. What was the PHP memory limit, in bytes, that the exploit exhausted to trigger the out-of-memory vulnerability?

To identify the memory limit, we inspected the Apache `error.log` for PHP memory exhaustion errors.

Searching for the following message helps locate the relevant entries:

```text
Allowed memory size of
```

The error message reports the maximum memory allocation allowed by PHP before the process encounters an out-of-memory condition.

The relevant entry showed:

<img width="1919" height="198" alt="image" src="https://github.com/user-attachments/assets/a40622f9-3cd7-4c91-9de8-0564e1a89d12" />

**Answer:** `134217728`

## Task 7: The exploit leaks heap memory from the server to retrieve a heap address value, which is then used to facilitate the remote code execution process. What is the name of the cookie through which this leaked data is delivered to the attacker?

To identify the cookie used to deliver the leaked heap memory, we correlated the large multipart POST requests in the Apache `access.log` with the corresponding entries in the `error.log`.

One particularly suspicious request stood out because of its unusually large size. It was a POST request to:

```text
/api/health.php
```

<img width="1919" height="399" alt="image" src="https://github.com/user-attachments/assets/6bf53143-aa08-44ea-bc5c-accd673e3b36" />


The request contained a large multipart body, which was consistent with the PHP session upload progress mechanism used by the exploitation technique.

Next, we examined the corresponding PHP session initialization entries in the `error.log`. These entries showed the server generating a `Set-Cookie` response header containing a PHP session cookie.

The cookie value was unusually large and contained the leaked memory data, making it the delivery mechanism used by the exploit.

**Answer:** `PHPSESSID`
