# dOOMs Day

# Sherlock Scenario

> Suspicious traffic was observed on one of the internal Dev servers at DevNotes.org. Logs from the server and a packet capture from the subnet have been provided to you for analysis.

# Task 1: What version of PHP was running on the server?

we can easily find the php version running on the server through the error.log provided in the artifacts: 

<img width="1919" height="120" alt="image" src="https://github.com/user-attachments/assets/0f2c287c-ef64-4f29-96d5-d18f8d0aa2e5" />

Ans: `8.4.26`

# Task 2: At what exact date and time did the attacker send the first request belonging to the exploitation attempt? Provide the timestamp of the earliest anomalous request from the attacker's IP address in the web server logs.

lets search for current CVEs of the php version we found in the previous question

<img width="732" height="708" alt="image" src="https://github.com/user-attachments/assets/1e5b8ef3-d52c-4055-b648-1b7a80ea5a7c" />

we found a cve named PHP2SHELL 

after some googling we found out how this vulnerability works

<img width="704" height="608" alt="image" src="https://github.com/user-attachments/assets/acd50d93-23f4-47a8-a924-4dbbce7b9d49" />

if we understand it right the attacker sends crafted HTTP requests such as multipart uploads with session upload progress fields (PHP_SESSION_UPLOAD_PROGRESS)

since we have a pcap file provided lets scan it and see if we get anything 

<img width="1919" height="721" alt="image" src="https://github.com/user-attachments/assets/9becd8c4-b8d9-4ecd-bf2d-a629dc650edc" />

we find indeed some multipart uploads `multipart/form-data`

Ans: `2026-10-28 08:42:52` 
