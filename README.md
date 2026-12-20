# Cloud Security & Identity Engineering Portfolio
 
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?style=flat&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat&logo=microsoft&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white)
![ServiceNow](https://img.shields.io/badge/ServiceNow-62D84E?style=flat&logo=servicenow&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
 
Welcome to my technical portfolio. I'm a Computer Science graduate with a background in university IT support, now focused on enterprise security, identity management, and cloud infrastructure.
 
My foundation was built as a Service Desk and Endpoint Tech Consultant — hardware deployments, ticket resolution, and Active Directory account lifecycle management (password resets, unlocks, disabling accounts). I'm currently self-studying cloud security and identity architecture, with hands-on labs in Microsoft Entra ID (formerly Azure AD), IAM, SIEM engineering, and infrastructure-as-code. I'm drawn to managing systems, infrastructure, and identities over traditional software development.
 
🎯 **Currently targeting:** System Administrator, Cloud Admin, Cloud Engineer, IAM Analyst, Splunk Analyst
 
📜 **Certifications in progress:** AZ-900, AZ-104
 
---
 
## Enterprise Security & Infrastructure Lab Suite
 
| Project Focus | Repository | What It Demonstrates |
| :--- | :--- | :--- |
| **Identity & Access Management** | [Active Directory Lab](https://github.com/garenigho/Active-Directory-Lab) | Built a Windows Server 2025 domain from scratch — promoted a Domain Controller, structured OUs, applied RBAC, managed full user lifecycle, and enforced Group Policy. |
| **Network Traffic Analysis** | [Wireshark Packet Analysis](https://github.com/garenigho/Wireshark-Network-Traffic-Packet-Analysis) | Captured and inspected live traffic in promiscuous mode — audited the TCP 3-way handshake, reassembled streams, and extracted cleartext credentials to show the risk of unencrypted protocols. |
| **SIEM & Log Monitoring** | [Splunk SIEM Threat Detection](https://github.com/garenigho/Splunk-SIEM-Log-Analysis-Threat-Detection-Lab) | Deployed Splunk Enterprise with a Universal Forwarder, engineered SPL queries, built a SOC dashboard, and configured automated alerting for privilege escalation attempts. |
| **ITSM & ITIL Operations** | [ServiceNow ITSM Architecture](https://github.com/garenigho/ServiceNow-ITSM-Service-Catalog-Architecture-) | Configured a ServiceNow PDI end-to-end — incident management lifecycle, service catalog, change governance, and SLA/MTTR reporting. |
| **Vulnerability Management** | [Nessus Assessment & Remediation](https://github.com/garenigho/Nessus-Vulnerability-Assessment-Remediation) | Ran credentialed Windows audits in Nessus Essentials, prioritized findings by CVSS risk, hardened SMB and TLS, and re-scanned to verify remediation. |
| **Active Directory in Azure (IaC + Vulnerability Management)** | [Azure Lab – AD + Terraform](https://github.com/garenigho/Azure-Lab-ad-terraform) | Provisioned Active Directory Domain Services in Azure with Terraform, then ran credentialed Nessus audits and CVSS v3 triage against it, hardening SMBv1 and TLS 1.0/1.1 and verifying post-remediation. |
| **NTFS File Server Lab** | [NTFS File Server](https://github.com/garenigho/NFTS-File-Server-Lab) | Deployed AD with Terraform, created OUs and security groups, configured NTFS permissions and secured SMB shares, stored secrets in Azure Key Vault, and automated deployment with `az vm run-command`. |
| **Azure RBAC Access Control Lab** | [RBAC Access Control](https://github.com/garenigho/Azure-RBAC-Access-Control) | Scoped role assignments to individual resources, used Terraform data sources against existing infrastructure, looked up Microsoft Entra ID object IDs, tested enforcement via the Azure CLI, and produced a structured validation report. |
| **Azure Update Manager (AUM) Lab** | [AUM Lab](https://github.com/garenigho/AUM-Lab) | Used Azure Policy for automatic enrollment into patch assessment, configured maintenance windows and assignments, validated compliance with structured JSON exports, and built modular Terraform covering assessment vs. patching. |
| **Static Website Hosting Lab** | [Static Web Lab](https://github.com/garenigho/Lab01-Static-Website) | Hosted a public website on Azure Blob Storage using the static website feature — created the resource group and storage account, enabled the `$web` container, uploaded content, validated the public endpoint, and cleaned up resources. Covers PaaS/serverless fundamentals. |
 
---
 
## Additional Technical Projects
 
* **Independent Cloud Home Lab** — Deployed an isolated Active Directory environment on an Azure VM, including remote access configuration and custom PowerShell automation.
* **Interactive Security Audit Portal** — Built a standalone HTML/JavaScript security dashboard applying cybersecurity framework principles, pairing technical auditing with clean, user-centric design.
 
---
 
## Core Competencies
 
* **Identity & Access:** Active Directory account maintenance, Domain Services, credential management, RBAC
* **Security Operations:** SIEM log ingestion, SPL threat hunting, packet analysis, vulnerability triage (CVSS v3), patch compliance reporting
* **Infrastructure Management:** Azure VM provisioning, Azure Blob Storage static hosting, Windows Server administration, endpoint deployment, Terraform/IaC
* **IT Service Management:** ITIL 4 frameworks, change management, ticketing & queue operations
 
---
 
## Connect With Me
 
* **LinkedIn:** [linkedin.com/in/garen-igho-8282a9253](https://www.linkedin.com/in/garen-igho-8282a9253)
* **Email:** garenigho8@gmail.com
 
