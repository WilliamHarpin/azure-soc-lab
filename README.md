<h1>Cloud-Based SOC (Azure) with Microsoft Sentinel</h1>

<h2>Description</h2>
This project involved building a simple cloud-based Security Operations Center (SOC) in Microsoft Azure, leveraging Microsoft Sentinel for threat detection and visualization. A deliberately vulnerable Windows 10 honeypot virtual machine was deployed and exposed to the public internet to attract real-world attacks. Security events were collected, enriched with geographic data, and visualized on an interactive global heat map to identify and analyze the origins of malicious activity.
<br/>

<h2>Platforms and Technology Used</h2>

- <b>Microsoft Azure VMs</b> 
- <b>Microsoft Sentinel (SIEM)</b>
- <b>KQL</b>

<h2>Step-by-step outline of the actions I performed</h2>

- <b>Provisioned a Windows 10 honeypot VM in Azure, intentionally exposed to the public internet by disabling firewall and security controls to attract malicious traffic.</b> 
- <b>Captured and centralized security logs from the VM into Azure Log Analytics Workspace (LAW) and connected to Sentinel for real-time monitoring.</b>
- <b>Queried and analyzed failed login attempts (Event ID 4625) using KQL (Kusto Query Language).</b>
- <b>Enriched log data with geographic information by importing an IP-to-Geo watchlist, enabling location tracking of malicious IPs.</b>
- <b>Built an interactive global attack heat map in Sentinel Workbooks to visualize attacker origins in real time.</b>
- <b>Gained hands-on experience with threat detection, log correlation, and visualization in a cloud SOC environment.</b>

<h2>Screenshots</h2>

<p align="center">Resource Group Overview</p>
<img width="100%" height="100%" alt="resource-group-overview" src="https://github.com/user-attachments/assets/60241094-0ab9-44d0-9414-022b8378dbc4" />
<br/>
<br/>

<p align="center">Sample Login Attempts</p>
<img width="100%" height="100%" alt="sample-login-attempts" src="https://github.com/user-attachments/assets/09111b50-f159-449f-8899-b47378c8c15b" />
<br/>
<br/>

<p align="center">24-Hour Attack Heat Map</p>
<img width="100%" height="100%" alt="24hr-heatmap" src="https://github.com/user-attachments/assets/87e56acc-e8c0-4ea3-a404-b25242c2b1f0" />
<br/>
<br/>

<p align="center">72-Hour Attack Heat Map</p>
<img width="100%" height="100%" alt="72hr-heatmap" src="https://github.com/user-attachments/assets/81cafc62-2b1b-4c75-8dce-086ab8e55445" />
<br/>
<br/>

<h2>Possible Next Steps</h2>

- <b>Analyze attack patterns by correlating failed logins (4625) with successful logins (4624) and other critical events to detect intrusions.</b> 
- <b>Enrich attacker data by cross-referencing IPs with threat intelligence feeds (e.g., AbuseIPDB, VirusTotal) for reputation scoring.</b>
- <b>Block malicious sources by automating the addition of high-risk IPs to Azure NSG deny lists or updating security rules.</b>


