# KQL Queries for Microsoft Sentinel & Defender XDR


Artisanal handcrafted KQL Queries made to perjection by yours truly, Ahad Mehdi Khan.
I know its not much but I want to practice the Kusto Query Language (KQL). I will be posting here more and more queries as I find or make.
Thank you.


## Repository Structure

kql-queries/
├── README.md
├── Microsoft-Sentinel/
│ ├── Threat-Hunting/
│ └── Analytics-Rules/
├── Defender-XDR/
│ ├── Endpoint/
│ └── Identity/
└── Azure-Monitor/
└── Performance/

## Featured Queries

| Query Name | Platform | Data Tables | Description |
| :--- | :--- | :--- | :--- |
| [Brute Force Followed by Success](./Microsoft-Sentinel/Threat-Hunting/brute-force-success.kql) | Sentinel | `SigninLogs` | Identifies multiple failed logins followed by a successful sign-in. |
| [Suspicious PowerShell Execution](./Defender-XDR/Endpoint/encoded-powershell.kql) | Defender XDR | `DeviceProcessEvents` | Detects encoded or obfuscated PowerShell commands on endpoints. |
| [Inbound Phishing URL Clicks](./Defender-XDR/Email-Collaboration/phishing-url-clicks.kql) | Defender XDR | `UrlClickEvents` | Tracks users who clicked URLs later flagged as malicious. |


## Disclaimer

* Test all queries in a non-production environment or tune thresholds before deploying them as automated analytics rules.
* No sensitive information, tenant IDs, or internal IP addresses are included in this repository.
