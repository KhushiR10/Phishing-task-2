Phishing Email Analysis – Internship Task 2

Objective:
Analyze a suspicious email and identify signs of phishing using technical tools like email header analyzer and URL scanners.

Sample Email:
------------------------------------------------
From: Microsoft Team <rep_msteam@outlook.com>
Subject: Windows Error Report - Unusual sign-in activity

We detected something unusual to use an application to sign in to your Windows computer.  
Our security officers found a suspicious login attempt from a foreign IP address which may affect your Windows license key.

Sign-in details:
Country: Nigeria  
IP Address: 196.105.9.10  
Date: 05/07/2026 02:16 AM (GMT)

If this wasn’t you, please report it immediately by calling +801-618-2809  
Or visit: http://www.win-msoft.com/  
Reference No: 1190
-----------------------------








Header Analysis Using MxToolbox:
------------------------------------------------
Tool used: https://mxtoolbox.com/EmailHeaders.aspx

Header analyzed:
Received: from unknown (HELO fake-microsoft.com) ([196.105.9.10])
 by mailserver.fake.com with SMTP;

Result Summary:
- Sender IP traced to Nigeria (196.105.9.10)
- Sender address (rep_msteam@outlook.com) not matching Microsoft domain
- SPF check: Failed
- DKIM check: Failed
- Email is spoofed and likely a phishing attempt
------------------------------------------------









Link Analysis Using VirusTotal:
------------------------------------------------
Tool used: https://www.virustotal.com/

Link analyzed:
http://www.win-msoft.com/

Result Summary:
- VirusTotal did not flag the link as dangerous
- 0 out of 90+ vendors detected any malware or phishing
- However, the domain is suspicious and unrelated to Microsoft
- Since the link was used in a fake warning email, it is likely used for phishing
------------------------------------------------