# dOOMs Day

<img width="432" height="234" alt="image" src="https://github.com/user-attachments/assets/f590bd58-ca11-49cc-8513-c089793629f4" />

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

By filtering `access.log` for `POST` requests, one entry originating from `192.168.72.1` stood out because of its unusually large response size (`774455` bytes) compared to normal baseline traffic:

<img width="1919" height="399" alt="image" src="https://github.com/user-attachments/assets/6bf53143-aa08-44ea-bc5c-accd673e3b36" />

This gave us the correlation anchors needed to pivot to the `error.log`:

- **Client IP:** `192.168.72.1`
- **Timestamp:** `28/Oct/2026:08:43:01`
- **Endpoint:** `/api/health.php`

Next, we filtered the error.log by the attacker's IP address and target script to locate the matching mod_dumpio trace:

<img width="1919" height="632" alt="image" src="https://github.com/user-attachments/assets/522eb375-d8e5-45d2-ad32-fb405b1164ee" />

Matching the 08:43:01 timestamp identified the exact TCP connection via the client's ephemeral source port (49339), along with PHP session initialization warnings confirming abuse of PHP's session handling mechanism.

To isolate the response headers from the 774 KB memory dump body, we filtered the outgoing dumpio_out stream on that specific connection for Set-Cookie headers:

<img width="1919" height="779" alt="image" src="https://github.com/user-attachments/assets/84bd07b6-8570-4228-96d9-2a9ae822b333" />

The output confirmed a 773,518-byte Set-Cookie value assigned to PHPSESSID, containing the URL-encoded heap memory leak delivered back to the attacker.

**Answer:** `PHPSESSID`

## Task 8: What is the size of this leaked cookie according to the logs?

The cookie size was identified while examining the error.log entries generated by Apache's mod_dumpio module.

After locating the outgoing Set-Cookie header containing PHPSESSID, the subsequent log entries revealed the size of the leaked cookie data in bytes.

**Answer:** `773518`

## Task 9: When did the attacker achieve remote code execution capability?

Since the attacker exploited a PHP vulnerability to achieve Remote Code Execution (RCE), we can investigate whether commands were executed under the web server's account.

On Debian-based systems, Apache commonly runs under the `www-data` user. Therefore, we searched the PCAP for references to `www-data` to identify potential evidence of command execution and determine when the attacker gained RCE capability.

<img width="1919" height="286" alt="image" src="https://github.com/user-attachments/assets/b74fd85d-63f7-4c9f-816c-647d44920914" />

By following the TCP stream, we can identify commands executed by the attacker.

<img width="956" height="538" alt="image" src="https://github.com/user-attachments/assets/d111d06b-1a16-4747-a308-a221f5a3fa75" />

**Answer:** `2026-10-28 08:43:02`

## Task 10: What port was used for the remote code execution shell?

Inspecting the `Packet Details` pane on Wireshark reveals the port used by the attacker.

<img width="952" height="399" alt="image" src="https://github.com/user-attachments/assets/f1ee4bde-4d32-4566-a506-1f17d4a216af" />

**Answer:** `4444`

## Task 11: When did the exploit cause a second crash of an Apache worker process?

To identify the second Apache worker crash, we inspected the Apache `error.log` for process termination events.

We searched for crash-related indicators such as segfault, signal 11, and Apache child process termination messages.

By examining the timestamps of these events and correlating them with the exploitation activity, we identified the second worker crash caused by the exploit.

<img width="1495" height="130" alt="image" src="https://github.com/user-attachments/assets/bda2264d-bb12-48c2-b82a-4a51a4e0cdfd" />

**Answer:** `2026-10-28 08:47:42`

## Task 12: What is the command executed to find database files on the compromised server?

Following the TCP stream in Wireshark allows us to inspect the cleartext session and identify the exact commands executed by the attacker:

<img width="940" height="677" alt="image" src="https://github.com/user-attachments/assets/b2ad644d-bc1c-4c09-b44b-ece7fabba60b" />

**Answer:** `find / -type f \( -name "*.sqlite" -o -name "*.sqlite3" -o -name "*.db" -o -name "*.db3" -o -name "*.s3db" -o -name "*.sl3" \) 2>/dev/null`
