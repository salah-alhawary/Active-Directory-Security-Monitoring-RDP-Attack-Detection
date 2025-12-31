# Active-Directory-Security-Monitoring-RDP-Attack-Detection


## Architecture Diagram

This diagram illustrates the project architecture, including a Domain Controller hosting Active Directory, a domain-joined user workstation, and a Splunk server running on Ubuntu.
All systems forward security logs to Splunk for centralized monitoring and analysis.

<img width="431" height="236" alt="Screenshot 2025-12-29 160328" src="https://github.com/user-attachments/assets/0b680216-34f3-4844-ac2a-0482f6665578" />


## Steps

### User Workstation Log Ingestion

Windows Security event logs from the domain-joined user workstation successfully collected and indexed in Splunk using the Universal Forwarder, confirming endpoint visibility.


<img width="937" height="410" alt="test-to-splunk-logs" src="https://github.com/user-attachments/assets/04927ce8-6f42-4c81-948d-463109b44259" />
<img width="944" height="408" alt="test-to-splunk-logs2" src="https://github.com/user-attachments/assets/ec270d45-61fe-4ed6-8db4-da7c69bff018" />


### Active Directory Domain Controller Log Ingestion

Active Directory authentication and account management logs collected from the Domain Controller, providing centralized visibility into domain-level security events.


<img width="953" height="405" alt="add-to-splunk-logs" src="https://github.com/user-attachments/assets/dd3203c6-3dfd-4756-ab2c-b2d4e1bc3d4e" />
<img width="944" height="406" alt="add-to-splunk-logs2" src="https://github.com/user-attachments/assets/f21f39fc-c741-442d-9acf-4088f453402d" />


### Successful Authentication Events Detection

Splunk search filtered to display Event ID 4624, representing successful authentication attempts within the Active Directory environment.

<img width="946" height="407" alt="succesful-logins-for-the-2-machines" src="https://github.com/user-attachments/assets/daf6c8a6-66f7-43ab-9f23-f00d1bc2ac29" />


### Remote Interactive Logon Identification

The search was further refined to include Logon Type 7 and Logon Type 10, indicating remote and RDP-based authentication activity, which may represent potential lateral access attempts.

<img width="936" height="409" alt="logins-by-rdp" src="https://github.com/user-attachments/assets/dd9910fd-819f-47e5-a0c4-0ac46aba3206" />


### Detection of Unauthorized Remote Access

The search query excludes local and trusted IP addresses, revealing a successful remote login originating from an external attacker machine.
This activity confirms unauthorized RDP access to the target system and demonstrates effective attack detection through log correlation in Splunk.

<img width="947" height="393" alt="attack" src="https://github.com/user-attachments/assets/89c3ea4d-4089-43b8-abcd-f1119d59839a" />


### Splunk Alert Triggered – Unauthorized RDP Access

The detection logic was saved as a Splunk alert and successfully triggered upon identifying unauthorized RDP authentication activity.
This alert represents a real SOC use case for detecting suspicious remote access attempts within an Active Directory environment.

<img width="941" height="385" alt="alert" src="https://github.com/user-attachments/assets/7b523d94-f7ee-429d-8a11-bac9739605a5" />

