# Monthly Vulnerability Summary: 2026-12

These vulnerabilities have been added to the CISA Known Exploited Vulnerabilities (KEV) Catalog.

## Executive Summary
This section provides a high-level overview of the vulnerabilities recently identified and added to the CISA Known Exploited Vulnerabilities (KEV) catalog. The table below summarizes the critical metrics and the overall risk landscape for this reporting period.

| Metric | Value |
| :--- | :--- |
| **Total Vulnerabilities** | 73 |
| **Critical Severity** | 37 |
| **High Severity** | 22 |
| **Medium Severity** | 12 |
| **Low Severity** | 1 |
| **Public Exploit (PoC) Available** | 4 |

### Affected Products
Here is the list of affected products included in this report:

* .NET Framework
* Acronis Backup
* ADOdb
* AI Guardrails and Red Team
* Argo CD
* Azure API Management (APIM)
* BIG-IP
* BIG-IP APM
* boss Supervisors
* CatDV
* Chromium
* Core
* Email Security Gateway (ESG)
* Exchange Server
* Experience Manager
* FileMaker Server
* FortiAnalyzer and FortiManager
* FortiWeb
* GenericObject
* GLPI
* Grafana
* HaloPSA
* HTTP Server
* iOS and iPadOS
* Kernel
* MF
* MiCollab
* MiCollab and MiVoice
* Movable Type
* Multiple Firewalls
* Multiple Products
* NetWeaver AS ABAP and ABAP Platform
* Next.js
* NG/MF
* Nu.Validator
* PAN-OS
* PaperCut NG/MF
* PingAM
* Portal and DXP
* Rocket Terminal Emulator
* Secure Email Gateway
* Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software
* Service Provider Console
* ServiceNow AI Platform
* SMA1000 Appliances
* TeamCity
* Tomcat
* Trellix HX Console
* Vite
* VMware vCenter
* VMware vCenter Server
* WhatsApp
* Windows
* Workspace

## Detailed Findings
Technical details for each identified CVE, including product impact, CVSS enrichment from the NIST NVD, and specific required actions.

---
### cveID: CVE-2026-160777

**vendorProject:** Halo Service Solutions

**product:** HaloPSA

**vulnerabilityName:** Halo Service Solutions HaloPSA Authentication Bypass Using an Alternate Path or Channel Vulnerability

**shortDescription:** Halo Service Solutions HaloPSA contains an authentication bypass using an alternate path or channel vulnerability in the /api/Tickets endpoint that allows an unauthenticated attacker to access trusted ticket-import functionality and execute attacker-controlled SQL operations as the HaloPSA database login. This can be used to create an Administrator API application, reset administrator passwords, and delete tickets.

**dateAdded:** 2026-12-31

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306 ; https://www.usehalo.com/checking-for-a-halo2shell-exploit ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160777

**nistReferences:** https://blog.previdian.com/halo2shell-halopsa/ | https://github.com/MSPNightmare/CVEs/tree/main/0-Days/Halo/Halo2Shell | https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306 | https://www.huntress.com/blog/halo2shell-halopsa | https://www.vulncheck.com/advisories/halopsa-2.250.115-and-beta-2.264.9-unauthenticated-authentication-bypass-via-slack-import-in-api-tickets | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160777

---
### cveID: CVE-2026-107105

**vendorProject:** Trellix

**product:** Trellix HX Console

**vulnerabilityName:** Trellix HX Console Authentication Bypass Using an Alternate Path or Channel Vulnerability

**shortDescription:** Trellix HX Console contains an authentication bypass using an alternate path or channel vulnerability. An unauthenticated remote attacker with network access to an affected HX Console may send specially crafted data to bypass application authorization controls and upload arbitrary files to the security-content update directory. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-13403.

**dateAdded:** 2026-12-30

**baseSeverity:** CRITICAL

**baseScore:** 9.1

**exploitabilityScore:** 3.9

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.trellix.com/trust/information-security/security-advisory/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-107105

**nistReferences:** https://support.trellix.com/s/article/000015975 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-107105

---
### cveID: CVE-2026-149566

**vendorProject:** Broadcom

**product:** VMware vCenter

**vulnerabilityName:** Broadcom VMware vCenter OS Command Injection Vulnerability

**shortDescription:** Broadcom VMware vCenter contains an OS command injection vulnerability in the sendmail workflow that allows an authenticated attacker with administrative privileges and network access to execute arbitrary commands on vCenter.

**dateAdded:** 2026-12-30

**baseSeverity:** HIGH

**baseScore:** 7.2

**exploitabilityScore:** 1.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-149566

**nistReferences:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-149566

---
### cveID: CVE-2026-13403

**vendorProject:** Trellix

**product:** Trellix HX Console

**vulnerabilityName:** Trellix HX Console Server-Side Request Forgery Vulnerability

**shortDescription:** Trellix HX Console contains a server-side request forgery vulnerability in an unauthenticated PDF generation endpoint. An unauthenticated remote attacker can supply an arbitrary code query parameter that causes server-side requests and permits arbitrary command execution. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-107105.

**dateAdded:** 2026-12-30

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-13403

**nistReferences:** https://support.trellix.com/s/article/000015975 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-13403

---
### cveID: CVE-2026-107101

**vendorProject:** Trellix

**product:** Trellix HX Console

**vulnerabilityName:** Trellix HX Console Authentication Bypass by Spoofing Vulnerability

**shortDescription:** Trellix HX Console contains an authentication bypass by spoofing vulnerability caused by improper Host header validation. An unauthenticated remote attacker can inject a crafted Host header to bypass authentication and gain access to protected information. This vulnerability can be chained with CVE-2026-107105 and CVE-2026-13403.

**dateAdded:** 2026-12-30

**baseSeverity:** CRITICAL

**baseScore:** 10

**exploitabilityScore:** 3.9

**impactScore:** 5.8

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-107101

**nistReferences:** https://support.trellix.com/s/article/000015975 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-107101

---
### cveID: CVE-2026-94182

**vendorProject:** PaperCut

**product:** PaperCut NG/MF

**vulnerabilityName:** PaperCut NG/MF Weak Authentication Vulnerability

**shortDescription:** PaperCut NG/MF contains a weak authentication vulnerability in its Release Station XML-RPC functionality that can allow an unauthenticated remote attacker to obtain a valid authentication token and access protected application functionality.

**dateAdded:** 2026-12-30

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.papercut.com/kb/Main/security-bulletin-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-94182

**nistReferences:** https://www.papercut.com/kb/Main/security-bulletin-dec-2026/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-94182

---
### cveID: CVE-2026-160616

**vendorProject:** PaperCut

**product:** PaperCut NG/MF

**vulnerabilityName:** PaperCut NG/MF Insufficient Granularity of Access Control Vulnerability

**shortDescription:** PaperCut NG/MF contains an insufficient granularity of access control vulnerability in an external API that allows an authenticated nonprivileged attacker to modify restricted configuration and security settings.

**dateAdded:** 2026-12-30

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 2.8

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160616

**nistReferences:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160616

---
### cveID: CVE-2026-160618

**vendorProject:** PaperCut

**product:** NG/MF

**vulnerabilityName:** PaperCut MF External Control of File Name or Path Vulnerability

**shortDescription:** PaperCut MF contains an external control of file name or path vulnerability that can allow a privileged attacker to write attacker-controlled content to locations writable by the Application Server account.

**dateAdded:** 2026-12-30

**baseSeverity:** MEDIUM

**baseScore:** 4.9

**exploitabilityScore:** 1.2

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160618

**nistReferences:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160618

---
### cveID: CVE-2026-160619

**vendorProject:** PaperCut

**product:** MF

**vulnerabilityName:** PaperCut MF Deserialization of Untrusted Data Vulnerability

**shortDescription:** PaperCut MF contains a deserialization of untrusted data vulnerability that can allow an attacker able to place a crafted file in a sensitive location to execute arbitrary code with Application Server privileges.

**dateAdded:** 2026-12-30

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-160619

**nistReferences:** https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160619

---
### cveID: CVE-2026-161211

**vendorProject:** Validator

**product:** Nu.Validator

**vulnerabilityName:** Validator Nu.Validator Improper Control of Generation of Code Vulnerability

**shortDescription:** Validator Nu.Validator contains an improper control of generation of code vulnerability which can allow an unauthenticated remote attacker to supply a malicious schema to an affected checker web service, which can result in arbitrary command execution in the context of the user running the checker service.

**dateAdded:** 2026-12-29

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/validator/validator/releases/tag/26.12.22 ; https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-161211

**nistReferences:** https://github.com/validator/validator/commit/cf8fa88594121556003c3cd852aab6e014b925c1 | https://github.com/validator/validator/commit/d604c23c94a5430b094d41c2497657cb58ce3671 | https://github.com/validator/validator/commit/f180e4c48fecf49e4d19f5d87a5f93d16fc4abba | https://github.com/validator/validator/releases/tag/26.12.22 | https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-161211

---
### cveID: CVE-2026-52728

**vendorProject:** pluginsGLPI

**product:** GenericObject

**vulnerabilityName:** pluginsGLPI GenericObject Improper Control of Generation of Code Vulnerability

**shortDescription:** pluginsGLPI GenericObject contains an improper control of generation of code vulnerability in object-type name handling. An authenticated user with permission to update GenericObject object types can inject PHP code into generated locale files, leading to arbitrary code execution in the web-server context. The vulnerability has been observed chained with a separate authorization weakness to achieve unauthenticated remote code execution.

**dateAdded:** 2026-12-29

**baseSeverity:** HIGH

**baseScore:** 7.2

**exploitabilityScore:** 1.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-52728

**nistReferences:** https://github.com/pluginsGLPI/genericobject/blob/2.14.15/CHANGELOG.md | https://github.com/pluginsGLPI/genericobject/commit/0da1bdac3a087d1562863936b8886f4bcaea51c6 | https://github.com/pluginsGLPI/genericobject/releases/tag/2.14.15 | https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52728

---
### cveID: CVE-2020-15175

**vendorProject:** GLPI Project / Teclib

**product:** GLPI

**vulnerabilityName:** Teclib GLPI Files or Directories Accessible to External Parties Vulnerability

**shortDescription:** Teclib GLPI contains a files or directories accessible to external parties vulnerability in the pluginimage.send.php endpoint. An unauthenticated remote attacker can submit crafted parameters that remove the .htaccess file protecting GLPI's files directory, potentially exposing sensitive files including logs and user sessions and enabling theft of administrator session credentials.

**dateAdded:** 2026-12-29

**baseSeverity:** HIGH

**baseScore:** 7.4

**exploitabilityScore:** 2.2

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp ; https://www.glpi-project.org/en/glpi-9-5-2; https://github.com/glpi-project/glpi/security ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2020-15175

**nistReferences:** https://github.com/glpi-project/glpi/commit/6ca9a0e77299a755c356d758344a23278df67f65 | https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp | https://github.com/glpi-project/glpi/commit/6ca9a0e77299a755c356d758344a23278df67f65 | https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2020-15175

---
### cveID: CVE-2026-149358

**vendorProject:** CAREL

**product:** boss Supervisors

**vulnerabilityName:** CAREL boss Supervisors Use of Weak Credentials Vulnerability

**shortDescription:** CAREL boss supervisors contain a use of weak credentials vulnerability that allows a remote attacker with access to the web management interface to use predictable credentials for a built-in privileged account. Successful exploitation can provide administrative access, expose supervision data, and allow changes to settings such as set points, schedules, and alarms, potentially disrupting refrigeration and HVAC supervision.

**dateAdded:** 2026-12-29

**baseSeverity:** UNKNOWN

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://cmslr.carel.com/documents/d/global/202673_security_advisory ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-149358

**nistReferences:** https://cmslr.carel.com/documents/d/global/202673_security_advisory | https://www.acn.gov.it/portale/w/d5a7aad7-c573-6919-99c8-f0c7fd2c4812

---
### cveID: CVE-2026-152654

**vendorProject:** SonicWall

**product:** SMA1000 Appliances

**vulnerabilityName:** SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Path or Channel Vulnerability

**shortDescription:** SonicWall SMA1000 Appliances contain an authentication bypass using an alternate path or channel in the management console REST API vulnerability. A remote unauthenticated attacker with access to the management interface can read appliance configuration and modify security-relevant settings; when SSH is reachable, exploitation may enable takeover of the underlying operating system.

**dateAdded:** 2026-12-28

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-152654

**nistReferences:** https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-152654

---
### cveID: CVE-2026-139968

**vendorProject:** Six Apart

**product:** Movable Type

**vulnerabilityName:** Six Apart Movable Type Code Injection Vulnerability

**shortDescription:** Six Apart Movable Type contains a code injection vulnerability that may allow a remote unauthenticated attacker to execute arbitrary Perl code.

**dateAdded:** 2026-12-28

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html ; https://movabletype.org/news/2026/12/mt-933-released.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-139968

**nistReferences:** https://jvn.jp/en/jp/JVN87281170/ | https://movabletype.org/news/2026/12/mt-933-released.html | https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-139968

---
### cveID: CVE-2026-155261

**vendorProject:** Rocket Software

**product:** Rocket Terminal Emulator

**vulnerabilityName:** Rocket Software Rocket Terminal Emulator Missing Authentication for Critical Function Vulnerability

**shortDescription:** Rocket Software Rocket Terminal Emulator Web Edition (RTE Web) contains a missing authentication for critical function vulnerability that could allow a remote, unauthenticated attacker to use the vulnerable application as a proxy to establish TCP connections via WebSocket to any address accessible by the application, including otherwise unreachable networks and hosts.

**dateAdded:** 2026-12-28

**baseSeverity:** HIGH

**baseScore:** 7.2

**exploitabilityScore:** 3.9

**impactScore:** 2.7

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://community.rocketsoftware.com/rocket-host-access-24/rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerability-36712 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-155261

**nistReferences:** https://community.rocketsoftware.com/rocket-host-access-24/rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerability-36712 | https://raw.githubusercontent.com/cisagov/CSAF/develop/csaf_files/IT/white/2026/va-26-351-01.json | https://www.cve.org/CVERecord?id=CVE-2026-155261 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-155261

---
### cveID: CVE-2026-156442

**vendorProject:** Quantum

**product:** CatDV

**vulnerabilityName:** Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability

**shortDescription:** Quantum CatDV Server contains an improper neutralization of special elements used in an SQL command vulnerability that allows a highly privileged authenticated user to impact application confidentiality and integrity over the network.

**dateAdded:** 2026-12-23

**baseSeverity:** HIGH

**baseScore:** 7.7

**exploitabilityScore:** 1.3

**impactScore:** 5.8

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.quantum.com/en/service-support/downloads-and-firmware/catdv ; https://www.squarebox.com/download/ServerReleaseNotes.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-156442

**nistReferences:** https://www.quantum.com/en/service-support/downloads-and-firmware/catdv/ | https://www.quantum.com/en/service-support/security-bulletins/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-156442

---
### cveID: CVE-2026-156441

**vendorProject:** Quantum

**product:** CatDV

**vulnerabilityName:** Quantum CatDV Server Missing Authentication for Critical Function Vulnerability

**shortDescription:** Quantum CatDV Server contains a missing authentication for critical function vulnerability that allows a remote unauthenticated attacker to create a user account, including an administrator account, and use the account to obtain authenticated access to the application.

**dateAdded:** 2026-12-23

**baseSeverity:** CRITICAL

**baseScore:** 9.1

**exploitabilityScore:** 3.9

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.quantum.com/en/service-support/downloads-and-firmware/catdv ; https://www.squarebox.com/download/ServerReleaseNotes.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-156441

**nistReferences:** https://www.quantum.com/en/service-support/downloads-and-firmware/catdv/ | https://www.quantum.com/en/service-support/security-bulletins/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-156441

---
### cveID: CVE-2026-125615

**vendorProject:** Six Apart

**product:** Movable Type

**vulnerabilityName:** Six Apart Movable Type OS Command Injection Vulnerability

**shortDescription:** Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.

**dateAdded:** 2026-12-23

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-125615

**nistReferences:** https://jvn.jp/en/jp/JVN47533099/ | https://jvn.jp/en/jp/JVN73624238/ | https://movabletype.org/news/2026/12/mt-932-released.html | https://www.powercms.jp/news/cve-2026-125615.html | https://www.powercms.jp/news/release-fix-202612.html | https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-125615

---
### cveID: CVE-2026-144980

**vendorProject:** Six Apart

**product:** Movable Type

**vulnerabilityName:** Six Apart Movable Type Observable Discrepancy Vulnerability

**shortDescription:** Six Apart Movable Type contains an observable discrepancy vulnerability in its Data API that allows a remote, unauthenticated attacker to obtain sensitive information through list endpoints.

**dateAdded:** 2026-12-23

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 3.9

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-144980

**nistReferences:** https://jvn.jp/en/jp/JVN87281170/ | https://movabletype.org/news/2026/12/mt-933-released.html | https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-144980

---
### cveID: CVE-2026-138442

**vendorProject:** ServiceNow

**product:** ServiceNow AI Platform

**vulnerabilityName:** ServiceNow AI Platform Unsafe Reflection Vulnerability

**shortDescription:** ServiceNow AI Platform contains a use of externally-controlled input to select classes or code (“unsafe reflection”) vulnerability that allows an unauthenticated remote attacker to bypass script sandbox restrictions and execute arbitrary code on an affected instance.

**dateAdded:** 2026-12-22

**baseSeverity:** CRITICAL

**baseScore:** 10

**exploitabilityScore:** 3.9

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-138442

**nistReferences:** https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-138442

---
### cveID: CVE-2026-145459

**vendorProject:** Apple

**product:** iOS and iPadOS

**vulnerabilityName:** Apple iOS and iPadOS SQL Injection Vulnerability

**shortDescription:** Apple iOS and iPadOS contain a SQL injection vulnerability in MobileBackup in which processing a maliciously crafted SQLite database during backup may lead to arbitrary code execution.

**dateAdded:** 2026-12-22

**baseSeverity:** HIGH

**baseScore:** 7

**exploitabilityScore:** 1

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.apple.com/en-us/150281 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-145459

**nistReferences:** https://support.apple.com/en-us/150281 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-145459

---
### cveID: CVE-2026-152070

**vendorProject:** Acronis

**product:** Acronis Backup

**vulnerabilityName:** Acronis Backup Improper Authorization Vulnerability

**shortDescription:** Acronis Backup plugin for cPanel & WHM contains an improper authorization vulnerability in the system log collection that allows for local privilege escalation.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 8.8

**exploitabilityScore:** 2

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://security-advisory.acronis.com/advisories/SEC-12765 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-152070

**nistReferences:** https://security-advisory.acronis.com/advisories/SEC-12765 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-152070

---
### cveID: CVE-2026-152079

**vendorProject:** Acronis

**product:** Acronis Backup

**vulnerabilityName:** Acronis Backup OS Command Injection Vulnerability

**shortDescription:** Acronis Backup plugin for cPanel & WHM contains an OS command injection vulnerability that allows for local privilege escalation.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 8.8

**exploitabilityScore:** 2

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://security-advisory.acronis.com/advisories/SEC-12778 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-152079

**nistReferences:** https://security-advisory.acronis.com/advisories/SEC-12778 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-152079

---
### cveID: CVE-2026-146888

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab OS Command Injection Vulnerability

**shortDescription:** Mitel MiCollab contains an OS command injection vulnerability that could allow an unauthenticated remote attacker to execute arbitrary commands on the affected system due to insufficient validation of attacker-controlled input.

**dateAdded:** 2026-12-18

**baseSeverity:** CRITICAL

**baseScore:** 9

**exploitabilityScore:** 2.2

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-146888

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-146888

---
### cveID: CVE-2026-146879

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab Use of Hard-coded Credentials Vulnerability

**shortDescription:** Mitel MiCollab contains a use of hard-coded credentials vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated remote attacker to gain unauthorized access to conferencing functionality due to embedded service account credentials. Successful exploitation could allow an attacker to create and schedule conferences, resulting in unauthorized use of conferencing resources and access to conference metadata.

**dateAdded:** 2026-12-18

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 3.9

**impactScore:** 2.5

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-146879

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-146879

---
### cveID: CVE-2026-146868

**vendorProject:** Mitel

**product:** MiCollab and MiVoice

**vulnerabilityName:** Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability

**shortDescription:** Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) contain an unrestricted upload of file with dangerous type vulnerability in the MiCollab Client Service component that could allow an authenticated remote attacker to upload a specially crafted file due to insufficient validation of uploaded content. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in unauthorized access to sensitive information, modification of system configuration and application data, and disruption of services.

**dateAdded:** 2026-12-18

**baseSeverity:** CRITICAL

**baseScore:** 9.9

**exploitabilityScore:** 3.1

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-146868

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-146868

---
### cveID: CVE-2026-146859

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab OS Command Injection Vulnerability

**shortDescription:** Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper handling of user-controlled input. Successful exploitation could allow remote code execution, potentially impacting the confidentiality, integrity, and availability of the system.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 7.2

**exploitabilityScore:** 1.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-146859

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-146859

---
### cveID: CVE-2026-146857

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab SQL Injection Vulnerability

**shortDescription:** Mitel MiCollab contains a SQL injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to conduct a SQL injection attack due to insufficient input validation. Successful exploitation could allow an attacker to execute arbitrary operating system commands, potentially impacting the confidentiality, integrity, and availability of the system.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 7.2

**exploitabilityScore:** 1.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-146857

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-146857

---
### cveID: CVE-2026-155117

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab Untrusted Search Path Vulnerability

**shortDescription:** Mitel MiCollab contains an untrusted search path vulnerability in the NuPoint Unified Messaging (NPM) component that could allow an authenticated local attacker to execute arbitrary commands with elevated privileges due to improper validation of externally supplied configuration files.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 7.8

**exploitabilityScore:** 1.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-155117

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-155117

---
### cveID: CVE-2026-155111

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability

**shortDescription:** Mitel MiCollab contains an initialization of a resource with an insecure default vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute pre-staged malicious content due to an insecure web server configuration. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in access to sensitive information, modification of system configuration and application data, and disruption of services.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 8.1

**exploitabilityScore:** 2.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-155111

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-155111

---
### cveID: CVE-2026-155112

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab OS Command Injection Vulnerability

**shortDescription:** Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. Successful exploitation could allow the attacker to achieve remote code execution, impacting the confidentiality, integrity, and availability of the system.

**dateAdded:** 2026-12-18

**baseSeverity:** HIGH

**baseScore:** 8.8

**exploitabilityScore:** 2.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-155112

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-155112

---
### cveID: CVE-2026-151754

**vendorProject:** Barracuda Networks

**product:** Email Security Gateway (ESG)

**vulnerabilityName:** Barracuda Email Security Gateway OS Command Injection Vulnerability

**shortDescription:** Barracuda Email Security Gateway (ESG) contains an OS command injection vulnerability that allows an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands. Successful exploitation may result in root-level access to the appliance.

**dateAdded:** 2026-12-17

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://trust.barracuda.com/security/cve-2026-151754 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-151754

**nistReferences:** https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0059.md | https://trust.barracuda.com/security/cve-2026-151754 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-151754

---
### cveID: CVE-2026-154269

**vendorProject:** Drupal

**product:** Core

**vulnerabilityName:** Drupal Core Missing Authorization Vulnerability

**shortDescription:** Drupal Core contains a missing authorization vulnerability in the JSON:API component that does not sufficiently enforce access restrictions on certain data and values. An unauthenticated remote attacker could exploit this vulnerability to access and disclose information that should otherwise be restricted.

**dateAdded:** 2026-12-17

**baseSeverity:** MEDIUM

**baseScore:** 5.3

**exploitabilityScore:** 3.9

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: ; https://www.drupal.org/sa-core-2026-020 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-154269

**nistReferences:** https://www.drupal.org/sa-core-2026-020 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-154269

---
### cveID: CVE-2026-133146

**vendorProject:** Ping Identity

**product:** PingAM

**vulnerabilityName:** Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability

**shortDescription:** Ping Identity PingAM contains an incomplete list of disallowed inputs vulnerability that could allow an attacker to register a username matching a reserved identity and gain temporary, unintended elevated access. The issue affects default, unhardened self-hosted deployments when self-service registration is exposed in the top-level realm, including certain deployments using PingIDM or ForgeOps.

**dateAdded:** 2026-12-17

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.pingidentity.com/s/article/SECADV202609-Privilege-Escalation-through-Self-Service-Registration-in-PingAM-and-ForgeOps-Platform-deployments ; https://product-downloads.pingidentity.com/browse/am/all/productId:am ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133146

**nistReferences:** https://product-downloads.pingidentity.com/browse/am/all/productId:am | https://support.pingidentity.com/s/article/SECADV202609-Privilege-Escalation-through-Self-Service-Registration-in-PingAM-and-ForgeOps-Platform-deployments | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133146

---
### cveID: CVE-2022-32793

**vendorProject:** Apple

**product:** Multiple Products

**vulnerabilityName:** Apple Multiple Products Out-of-Bounds Write Vulnerability

**shortDescription:** Apple iOS, iPadOS, macOS, tvOS, and watchOS contain an out-of-bounds write vulnerability in the GPU Drivers component that may allow an application to disclose kernel memory.

**dateAdded:** 2026-12-16

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 3.9

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.apple.com/en-us/HT213345 ; https://support.apple.com/en-us/HT213340 ; https://support.apple.com/en-us/HT213342 ; https://support.apple.com/en-us/HT213346 ; https://support.apple.com/kb/HT213446 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2022-32793

**nistReferences:** https://lists.fedoraproject.org/archives/list/package-announce%40lists.fedoraproject.org/message/7SETAAXEPGNBMYKTUDFEZHS5LGSQ64QL/ | https://lists.fedoraproject.org/archives/list/package-announce%40lists.fedoraproject.org/message/YKJGV2EXVMYQW3OAJNI4WUTKKVMD2YYK/ | https://support.apple.com/en-us/HT213340 | https://support.apple.com/en-us/HT213342 | https://support.apple.com/en-us/HT213345 | https://support.apple.com/en-us/HT213346 | https://support.apple.com/kb/HT213446 | https://lists.fedoraproject.org/archives/list/package-announce%40lists.fedoraproject.org/message/7SETAAXEPGNBMYKTUDFEZHS5LGSQ64QL/ | https://lists.fedoraproject.org/archives/list/package-announce%40lists.fedoraproject.org/message/YKJGV2EXVMYQW3OAJNI4WUTKKVMD2YYK/ | https://support.apple.com/en-us/HT213340 | https://support.apple.com/en-us/HT213342 | https://support.apple.com/en-us/HT213345 | https://support.apple.com/en-us/HT213346 | https://support.apple.com/kb/HT213446 | https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2022-32793

---
### cveID: CVE-2022-26771

**vendorProject:** Apple

**product:** Multiple Products

**vulnerabilityName:** Apple Multiple Products Out-of-Bounds Write Vulnerability

**shortDescription:** Apple iOS, iPadOS, watchOS, and tvOS contain a memory corruption vulnerability that could allow a malicious application to execute arbitrary code with kernel privileges. Apple identifies the affected component as IOSurfaceAccelerator.

**dateAdded:** 2026-12-16

**baseSeverity:** HIGH

**baseScore:** 7.8

**exploitabilityScore:** 1.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.apple.com/en-us/HT213258 ; https://support.apple.com/en-us/HT213253 ; https://support.apple.com/en-us/HT213254 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2022-26771

**nistReferences:** https://support.apple.com/en-us/HT213253 | https://support.apple.com/en-us/HT213254 | https://support.apple.com/en-us/HT213258 | https://support.apple.com/en-us/HT213253 | https://support.apple.com/en-us/HT213254 | https://support.apple.com/en-us/HT213258 | https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2022-26771

---
### cveID: CVE-2024-3157

**vendorProject:** Google

**product:** Chromium

**vulnerabilityName:** Google Chromium Out-of-Bounds Write Vulnerability

**shortDescription:** Google Chromium contains an out-of-bounds write vulnerability in the Compositing component that may allow a remote attacker who has compromised the GPU process to potentially perform a sandbox escape via specific UI gestures. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.6

**exploitabilityScore:** 2.8

**impactScore:** 6

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://chromereleases.googleblog.com/2024/04/stable-channel-update-for-desktop_10.html ; https://issues.chromium.org/issues/331237485 ; https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/5EW66LXDACTB5FCHLUPZOGD2KA2J62Q2/ ; https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/EVEJEW7UCSUSK2J2FYQRZZPI74P2D3JP/ ; ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2024-3157

**nistReferences:** https://chromereleases.googleblog.com/2024/04/stable-channel-update-for-desktop_10.html | https://issues.chromium.org/issues/331237485 | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/5EW66LXDACTB5FCHLUPZOGD2KA2J62Q2/ | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/EVEJEW7UCSUSK2J2FYQRZZPI74P2D3JP/ | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/NDHNEFD76ORM7WBWAEZT6HSYDMZVIED4/ | https://chromereleases.googleblog.com/2024/04/stable-channel-update-for-desktop_10.html | https://issues.chromium.org/issues/331237485 | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/5EW66LXDACTB5FCHLUPZOGD2KA2J62Q2/ | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/EVEJEW7UCSUSK2J2FYQRZZPI74P2D3JP/ | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/NDHNEFD76ORM7WBWAEZT6HSYDMZVIED4/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2024-3157

---
### cveID: CVE-2026-120017

**vendorProject:** SAP

**product:** NetWeaver AS ABAP and ABAP Platform

**vulnerabilityName:** SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability

**shortDescription:** SAP NetWeaver AS ABAP and ABAP Platform contain an improper verification of cryptographic signature vulnerability that, under certain configurations, could allow an unauthenticated attacker to bypass authentication and impersonate users, including privileged accounts. Successful exploitation could result in full system compromise, potentially affecting connected systems.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 10

**exploitabilityScore:** 3.9

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://me.sap.com/notes/3849308 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-120017

**nistReferences:** https://me.sap.com/notes/3849308 | https://url.sap/sapsecuritypatchday | https://onapsis.com/blog/cve-2026-120017-sap-netweaver-saml-auth-bypass/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-120017

---
### cveID: CVE-2025-29927

**vendorProject:** Vercel

**product:** Next.js

**vulnerabilityName:** Vercel Next.js Improper Authorization Vulnerability

**shortDescription:** "Vercel Next.js contains an improper authorization vulnerability that could allow an attacker to bypass authorization checks when an application relies on Next.js middleware to enforce them. This could allow unauthorized access to protected application resources.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.1

**exploitabilityScore:** 3.9

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-29927

**nistReferences:** https://github.com/vercel/next.js/commit/52a078da3884efe6501613c7834a3d02a91676d2 | https://github.com/vercel/next.js/commit/5fd3ae8f8542677c6294f32d18022731eab6fe48 | https://github.com/vercel/next.js/releases/tag/v12.3.5 | https://github.com/vercel/next.js/releases/tag/v13.5.9 | https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw | http://www.openwall.com/lists/oss-security/2025/03/23/3 | http://www.openwall.com/lists/oss-security/2025/03/23/4 | https://security.netapp.com/advisory/ntap-20250328-0002/ | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-29927

---
### cveID: CVE-2026-86934

**vendorProject:** Claris

**product:** FileMaker Server

**vulnerabilityName:** Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability

**shortDescription:** Claris FileMaker Server contains an authorization bypass vulnerability that could allow a request containing an extended privilege header to bypass the disabled Custom Web Publishing with XML setting and access the XML Web Publishing interface.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.1

**exploitabilityScore:** 3.9

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.claris.com/s/answerview?anum=000049217&language=en_US ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-86934

**nistReferences:** https://support.claris.com/s/answerview?anum=000049217&language=en_US | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-86934

---
### cveID: CVE-2026-58072

**vendorProject:** Veeam

**product:** Service Provider Console

**vulnerabilityName:** Veeam Service Provider Console Path Traversal Vulnerability

**shortDescription:** Veeam Service Provider Console contains a path traversal vulnerability that could allow an attacker to write arbitrary files to the management server, potentially resulting in remote code execution.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.9

**exploitabilityScore:** 3.1

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.veeam.com/kb4893 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-58072

**nistReferences:** https://www.veeam.com/kb4893 | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-58072

---
### cveID: CVE-2026-58073

**vendorProject:** Veeam

**product:** Service Provider Console

**vulnerabilityName:** Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability

**shortDescription:** Veeam Service Provider Console contains an authentication bypass using an alternate path or channel vulnerability that could allow an unauthenticated attacker to impersonate a managed agent and obtain that agent’s credentials.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.veeam.com/kb4893 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-58073

**nistReferences:** https://www.veeam.com/kb4893 | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-58073

---
### cveID: CVE-2026-41225

**vendorProject:** F5

**product:** BIG-IP

**vulnerabilityName:** F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability

**shortDescription:** F5 BIG-IP contains an incorrect use of privileged APIs vulnerability in iControl REST that could allow a highly privileged, authenticated attacker with at least the Manager role to create configuration objects that run arbitrary commands.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.1

**exploitabilityScore:** 2.3

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://my.f5.com/manage/s/article/K000160916 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-41225

**nistReferences:** https://my.f5.com/manage/s/article/K000160916 | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-41225

---
### cveID: CVE-2025-54249

**vendorProject:** Adobe

**product:** Experience Manager

**vulnerabilityName:** Adobe Experience Manager Server-Side Request Forgery Vulnerability

**shortDescription:** Adobe Experience Manager contains a server-side request forgery vulnerability that could allow a low-privileged attacker to manipulate server-side requests, bypass security controls, and obtain unauthorized read access

**dateAdded:** 2026-12-16

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 2.8

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://helpx.adobe.com/security/products/experience-manager/apsb25-90.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-54249

**nistReferences:** https://helpx.adobe.com/security/products/experience-manager/apsb25-90.html | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-54249

---
### cveID: CVE-2025-4576

**vendorProject:** Liferay

**product:** Portal and DXP

**vulnerabilityName:** Liferay Portal and DXP Cross-Site Scripting Vulnerability

**shortDescription:** Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the blogs component that could allow an unauthenticated remote attacker to inject JavaScript into a blog entry’s cover image caption. The script could execute in a user’s browser.

**dateAdded:** 2026-12-16

**baseSeverity:** MEDIUM

**baseScore:** 6.1

**exploitabilityScore:** 2.8

**impactScore:** 2.7

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4576 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-4576

**nistReferences:** https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4576 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-4576

---
### cveID: CVE-2025-4123

**vendorProject:** Grafana

**product:** Grafana

**vulnerabilityName:** Grafana Cross-Site Scripting and Open Redirect Vulnerability

**shortDescription:** Grafana contains a cross-site scripting involving client-side path traversal and an open redirect vulnerability where an attacker could redirect a user to a site hosting a malicious frontend plugin, resulting in arbitrary JavaScript execution in the user’s browser. If the Grafana Image Renderer plugin is installed, the open redirect could also enable server-side request forgery and unauthorized reading of resources.

**dateAdded:** 2026-12-16

**baseSeverity:** HIGH

**baseScore:** 7.6

**exploitabilityScore:** 2.8

**impactScore:** 4.7

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://grafana.com/security/security-advisories/cve-2025-4123/ ; https://grafana.com/blog/2025/05/23/grafana-security-release-medium-and-high-severity-security-fixes-for-cve-2025-4123-and-cve-2025-3580/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-4123

**nistReferences:** https://grafana.com/blog/2025/05/23/grafana-security-release-medium-and-high-severity-security-fixes-for-cve-2025-4123-and-cve-2025-3580/ | https://grafana.com/security/security-advisories/cve-2025-4123/ | https://www.exploit-db.com/exploits/52491 | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-4123

---
### cveID: CVE-2025-4388

**vendorProject:** Liferay

**product:** Portal and DXP

**vulnerabilityName:** Liferay Portal and DXP Cross-Site Scripting Vulnerability

**shortDescription:** Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the Marketplace App Manager component that could allow an unauthenticated remote attacker to inject JavaScript that executes in a user’s browser.

**dateAdded:** 2026-12-16

**baseSeverity:** MEDIUM

**baseScore:** 6.1

**exploitabilityScore:** 2.8

**impactScore:** 2.7

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4388 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-4388

**nistReferences:** https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4388 | https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-4388

---
### cveID: CVE-2025-46337

**vendorProject:** ADOdb

**product:** ADOdb

**vulnerabilityName:** ADOdb SQL Injection Vulnerability

**shortDescription:** ADOdb contains an SQL injection vulnerability that could allow an attacker to execute arbitrary SQL statements when an application connects to a PostgreSQL database and passes user-supplied data to the affected pg_insert_id() method.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 10

**exploitabilityScore:** 3.9

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/ADOdb/ADOdb/security/advisories/GHSA-8x27-jwjr-8545 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-46337

**nistReferences:** https://github.com/ADOdb/ADOdb/commit/11107d6d6e5160b62e05dff8a3a2678cf0e3a426 | https://github.com/ADOdb/ADOdb/issues/1070 | https://github.com/ADOdb/ADOdb/security/advisories/GHSA-8x27-jwjr-8545 | https://lists.debian.org/debian-lts-announce/2025/05/msg00029.html | https://xaliom.blogspot.com/2025/05/from-sast-to-cve-2025-46337.html | https://www.acn.gov.it/portale/en/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-46337

---
### cveID: CVE-2024-38474

**vendorProject:** Apache

**product:** HTTP Server

**vulnerabilityName:** Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability

**shortDescription:** Apache HTTP Server contains an improper encoding or escaping of output vulnerability in mod_rewrite that could allow an attacker to execute scripts in directories permitted by the server configuration but not directly reachable by a URL, or disclose the source of scripts intended to execute as CGI. Exploitability depends on the server’s rewrite rules and configuration.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://httpd.apache.org/security/vulnerabilities_24.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2024-38474

**nistReferences:** https://httpd.apache.org/security/vulnerabilities_24.html | https://security.netapp.com/advisory/ntap-20240712-0001/ | http://www.openwall.com/lists/oss-security/2024/07/01/7 | https://httpd.apache.org/security/vulnerabilities_24.html | https://security.netapp.com/advisory/ntap-20240712-0001/ | https://www.acn.gov.it/portale/en/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2024-38474

---
### cveID: CVE-2024-25608

**vendorProject:** Liferay

**product:** Portal and DXP

**vulnerabilityName:** Liferay Portal and DXP Open Redirect Vulnerability

**shortDescription:** Liferay Portal and Liferay DXP contain an open redirect vulnerability that could allow a remote attacker to bypass redirect validation and send users to an arbitrary external URL.

**dateAdded:** 2026-12-16

**baseSeverity:** MEDIUM

**baseScore:** 6.1

**exploitabilityScore:** 2.8

**impactScore:** 2.7

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/cve-2024-25608 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2024-25608

**nistReferences:** https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/cve-2024-25608 | https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/cve-2024-25608 | https://www.acn.gov.it/portale/en/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2024-25608

---
### cveID: CVE-2024-37152

**vendorProject:** Argo Project

**product:** Argo CD

**vulnerabilityName:** Argo Project Argo CD Improper Authentication Vulnerability

**shortDescription:** Argo CD contains an improper authentication vulnerability that could allow an unauthenticated attacker to access settings through the /api/v1/settings endpoint. The affected response hides other sensitive settings but exposes the passwordPattern setting.

**dateAdded:** 2026-12-16

**baseSeverity:** MEDIUM

**baseScore:** 5.3

**exploitabilityScore:** 3.9

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: ; https://github.com/argoproj/argo-cd/security/advisories/GHSA-87p9-x75h-p4j2 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2024-37152

**nistReferences:** https://github.com/argoproj/argo-cd/commit/256d90178b11b04bc8174d08d7b663a2a7b1771b | https://github.com/argoproj/argo-cd/security/advisories/GHSA-87p9-x75h-p4j2 | https://github.com/argoproj/argo-cd/commit/256d90178b11b04bc8174d08d7b663a2a7b1771b | https://github.com/argoproj/argo-cd/security/advisories/GHSA-87p9-x75h-p4j2 | https://www.acn.gov.it/portale/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2024-37152

---
### cveID: CVE-2023-45648

**vendorProject:** Apache

**product:** Tomcat

**vulnerabilityName:** Apache Tomcat Improper Input Validation Vulnerability

**shortDescription:** Apache Tomcat contains an improper input validation vulnerability in the parsing of HTTP trailer headers. An unauthenticated remote attacker can submit a specially crafted invalid trailer header that may cause Tomcat to treat a single request as multiple requests, potentially enabling HTTP request smuggling when Tomcat is deployed behind a reverse proxy.

**dateAdded:** 2026-12-16

**baseSeverity:** MEDIUM

**baseScore:** 5.3

**exploitabilityScore:** 3.9

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: ; https://tomcat.apache.org/security-9 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2023-45648

**nistReferences:** https://lists.apache.org/thread/2pv8yz1pyp088tsxfb7ogltk9msk0jdp | http://www.openwall.com/lists/oss-security/2023/10/10/10 | https://lists.apache.org/thread/2pv8yz1pyp088tsxfb7ogltk9msk0jdp | https://lists.debian.org/debian-lts-announce/2023/10/msg00020.html | https://security.netapp.com/advisory/ntap-20231103-0007/ | https://www.debian.org/security/2023/dsa-5521 | https://www.debian.org/security/2023/dsa-5522 | https://www.acn.gov.it/portale/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2023-45648

---
### cveID: CVE-2022-0342

**vendorProject:** Zyxel

**product:** Multiple Firewalls

**vulnerabilityName:** Zyxel Multiple Firewalls Improper Authentication Vulnerability

**shortDescription:** Zyxel USG/ZyWALL, USG FLEX, ATP, VPN, and NSG series firewalls contain an improper authentication vulnerability in the CGI program due to a lack of a proper access control mechanism. An unauthenticated remote attacker could exploit this vulnerability to bypass web authentication and obtain administrative access to an affected device.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.zyxel.com/support/Zyxel-security-advisory-for-authentication-bypass-vulnerability-of-firewalls.shtml ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2022-0342

**nistReferences:** https://www.zyxel.com/support/Zyxel-security-advisory-for-authentication-bypass-vulnerability-of-firewalls.shtml | https://www.zyxel.com/support/Zyxel-security-advisory-for-authentication-bypass-vulnerability-of-firewalls.shtml | https://www.acn.gov.it/portale/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2022-0342

---
### cveID: CVE-2026-142383

**vendorProject:** Fortinet

**product:** FortiWeb

**vulnerabilityName:** Fortinet FortiWeb Path Traversal Vulnerability

**shortDescription:** Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.fortiguard.com/psirt/FG-IR-26-280 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-142383

**nistReferences:** https://fortiguard.fortinet.com/psirt/#7607 | https://lava.security/blog/fortiweb-cve-2026-142383-exploited-in-the-wild | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-142383

---
### cveID: CVE-2026-131524

**vendorProject:** Cisco

**product:** Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software

**vulnerabilityName:** Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software Heap-based Buffer Overflow Vulnerability

**shortDescription:** Cisco Secure Firewall ASA Software and Secure Firewall FTD Software contain a heap-based buffer overflow vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device.

**dateAdded:** 2026-12-16

**baseSeverity:** CRITICAL

**baseScore:** 10

**exploitabilityScore:** 3.9

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-131524

**nistReferences:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-131524

---
### cveID: CVE-2026-145705

**vendorProject:** Microsoft

**product:** Windows

**vulnerabilityName:** Microsoft Windows Out-of-bounds Read Vulnerability

**shortDescription:** Microsoft Windows contains an out-of-bounds read vulnerability in HTTP.sys that allows an unauthenticated remote attacker to disclose sensitive memory by sending crafted HTTP requests.

**dateAdded:** 2026-12-16

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 3.9

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-145705

**nistReferences:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705 | https://cert-portal.siemens.com/productcert/html/ssa-135195.html | https://cert-portal.siemens.com/productcert/html/ssa-476645.html | https://cert-portal.siemens.com/productcert/html/ssa-774070.html | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-145705

---
### cveID: CVE-2026-142119

**vendorProject:** ONLYOFFICE

**product:** Workspace

**vulnerabilityName:** ONLYOFFICE Workspace Insufficient Verification of Data Authenticity Vulnerability

**shortDescription:** ONLYOFFICE Workspace contains an insufficient verification of data authenticity vulnerability in Linux deployments running on Mono. The affected authentication page does not validate the integrity of ViewState data, allowing an unauthenticated remote attacker to execute arbitrary commands with the privileges of the ONLYOFFICE service account.

**dateAdded:** 2026-12-15

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-142119

**nistReferences:** https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9 | https://barricadecyber.com/onlyoffice-community-server-viewstate-rce/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-142119

---
### cveID: CVE-2026-123903

**vendorProject:** Broadcom

**product:** VMware vCenter Server

**vulnerabilityName:** Broadcom VMware vCenter Server Improper Authentication Vulnerability

**shortDescription:** Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.

**dateAdded:** 2026-12-15

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-123903

**nistReferences:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123903 | https://www.hivepro.com/threat-advisory/ai-driven-actor-hijacks-vcenter-sso-via-cve-2026-123903

---
### cveID: CVE-2026-140097

**vendorProject:** Vite

**product:** Vite

**vulnerabilityName:** Vite Improper Encoding or Escaping of Output Vulnerability

**shortDescription:** Vite contains an improper encoding or escaping of output vulnerability that allows an unauthenticated remote attacker to inject code through crafted module identifiers. Successful exploitation can result in arbitrary code execution.

**dateAdded:** 2026-12-11

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability could affect an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: ; https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-140097

**nistReferences:** https://github.com/vitejs/vite/blob/v6.4.6/packages/vite/CHANGELOG.md | https://github.com/vitejs/vite/blob/v7.3.8/packages/vite/CHANGELOG.md | https://github.com/vitejs/vite/blob/v8.1.7/packages/vite/CHANGELOG.md | https://github.com/vitejs/vite/blob/v8.2.5/packages/vite/CHANGELOG.md | https://github.com/vitejs/vite/commit/4b4291018a34d1591a6a18ab5c406d5b6a7a4ea1 | https://github.com/vitejs/vite/commit/517affb174632db347a6a2426f12eab020277946 | https://github.com/vitejs/vite/commit/8ef8a1b27bcd0e8e7693569f98b52b1b111025ca | https://github.com/vitejs/vite/commit/e5f23b60f0c46a906a60986faad88a5bd7611a15 | https://github.com/vitejs/vite/pull/24043 | https://github.com/vitejs/vite/pull/24044 | https://github.com/vitejs/vite/releases/tag/v6.4.6 | https://github.com/vitejs/vite/releases/tag/v7.3.8 | https://github.com/vitejs/vite/releases/tag/v8.1.7 | https://github.com/vitejs/vite/releases/tag/v8.2.5 | https://github.com/vitejs/vite/releases/tag/v8.3.7 | https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7 | https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-140097

---
### cveID: CVE-2026-136858

**vendorProject:** JetBrains

**product:** TeamCity

**vulnerabilityName:** JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability

**shortDescription:** JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.

**dateAdded:** 2026-12-10

**baseSeverity:** CRITICAL

**baseScore:** 9.1

**exploitabilityScore:** 3.9

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-136858

**nistReferences:** https://www.jetbrains.com/privacy-security/issues-fixed/ | https://watchtowr.com/intelligence/jetbrains-teamcity-authentication-bypass-cve-2026-136858/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-136858

---
### cveID: CVE-2026-147577

**vendorProject:** Fortinet

**product:** FortiAnalyzer and FortiManager

**vulnerabilityName:** Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability

**shortDescription:** Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.

**dateAdded:** 2026-12-10

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.fortiguard.com/psirt/FG-IR-26-290 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-147577

**nistReferences:** https://fortiguard.fortinet.com/psirt/#9222 | https://fortiguard.fortinet.com/psirt/FG-IR-26-290 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-147577

---
### cveID: CVE-2026-0342

**vendorProject:** Palo Alto Networks

**product:** PAN-OS

**vulnerabilityName:** Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability

**shortDescription:** Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services.

**dateAdded:** 2026-12-10

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 3.9

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://security.paloaltonetworks.com/CVE-2026-0342 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-0342

**nistReferences:** https://security.paloaltonetworks.com/CVE-2026-0342 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-0342

---
### cveID: CVE-2026-105519

**vendorProject:** Microsoft

**product:** Windows

**vulnerabilityName:** Microsoft Windows Improper Resolution of Path Equivalence Vulnerability

**shortDescription:** Microsoft Windows Internet Information Services (IIS) contains an improper resolution of path equivalence vulnerability that allows an unauthenticated attacker to execute code over a network. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.

**dateAdded:** 2026-12-10

**baseSeverity:** HIGH

**baseScore:** 8.1

**exploitabilityScore:** 2.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519 ; https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519 ;  BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-105519

**nistReferences:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519 | https://cert-portal.siemens.com/productcert/html/ssa-135195.html | https://cert-portal.siemens.com/productcert/html/ssa-476645.html | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-105519

---
### cveID: CVE-2026-23871

**vendorProject:** Meta Platforms

**product:** WhatsApp

**vulnerabilityName:** Meta Platforms WhatsApp Improper Input Validation Vulnerability

**shortDescription:** Meta Platforms WhatsApp contains an improper input validation that could have caused a target's device to reveal its IP information to an attacker if an attacker sent media from an attacker-controlled URL when a crafted Click to WhatsApp ad-reply message was rendered and displayed in a message thread.

**dateAdded:** 2026-12-09

**baseSeverity:** LOW

**baseScore:** 3.5

**exploitabilityScore:** 2.1

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.whatsapp.com/security/advisories/2026 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-23871

**nistReferences:** https://www.facebook.com/security/advisories/cve-2026-23871 | https://www.whatsapp.com/security/advisories/2026 | https://www.facebook.com/security/advisories/cve-2026-23871 | https://www.facebook.com/security/advisories/cve-2026-23871 | https://www.whatsapp.com/security/advisories/2026 | https://www.whatsapp.com/security/advisories/2026 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-23871

---
### cveID: CVE-2026-52910

**vendorProject:** Linux

**product:** Kernel

**vulnerabilityName:** Linux Kernel BPF Reuseport Race Condition Vulnerability

**shortDescription:** Linux Kernel contains a race condition in the BPF reuseport mechanism due to improper synchronization when a cBPF program is detached while existing readers may still access it. This condition can result in use-after-free and memory corruption. An attacker with local access may exploit the vulnerability to escalate privileges and potentially obtain root-level execution.

**dateAdded:** 2026-12-09

**baseSeverity:** HIGH

**baseScore:** 7.8

**exploitabilityScore:** 1.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://git.kernel.org/stable/c/08264d5bba0bdd3a79bc2984fee09286aba0c4eb ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-52910

**nistReferences:** https://git.kernel.org/stable/c/08264d5bba0bdd3a79bc2984fee09286aba0c4eb | https://git.kernel.org/stable/c/18fc650ccd7fe3376eca89203668cfb8268f60df | https://git.kernel.org/stable/c/298db6167f81e9c470a57cf652e4e47757b4293e | https://git.kernel.org/stable/c/87dfb977bdb6eaa47e9993a34e18f44970f88b1f | https://git.kernel.org/stable/c/90e47dc5c572d1c73971ac51c7428803f42b78eb | https://git.kernel.org/stable/c/c3e3fddda6b5d9ba505d218b4055e7d8a282ac57 | https://git.kernel.org/stable/c/f8b8f1d4bb76098e87b8269a0631019648330e6d | https://git.kernel.org/stable/c/fec41484e7c2aa7ded44c541bba98872be937754 | https://access.redhat.com/security/cve/CVE-2026-52910 | https://bugzilla.redhat.com/show_bug.cgi?id=2490779 | https://cert-portal.siemens.com/productcert/html/ssa-019113.html | https://cert-portal.siemens.com/productcert/html/ssa-457936.html | https://cert-portal.siemens.com/productcert/html/ssa-784472.html | https://security.access.redhat.com/data/csaf/v2/vex/2026/cve-2026-52910.json | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52910 | https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas

---
### cveID: CVE-2026-142748

**vendorProject:** Microsoft

**product:** .NET Framework

**vulnerabilityName:** Microsoft .NET Framework Code Injection Vulnerability

**shortDescription:** Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.

**dateAdded:** 2026-12-09

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-142748

**nistReferences:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748 | https://nemesiis.org | https://www.aikido.dev/blog/nemesiis | https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet | https://www.slcyber.io/research/nemesiis | https://cert-portal.siemens.com/productcert/html/ssa-135195.html | https://cert-portal.siemens.com/productcert/html/ssa-476645.html | https://cert-portal.siemens.com/productcert/html/ssa-774070.html | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-142748

---
### cveID: CVE-2026-145717

**vendorProject:** F5

**product:** BIG-IP APM

**vulnerabilityName:** F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability

**shortDescription:** F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code.

**dateAdded:** 2026-12-09

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://my.f5.com/manage/s/article/K000163963 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-145717

**nistReferences:** https://my.f5.com/manage/s/article/K000163963 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-145717

---
### cveID: CVE-2026-144435

**vendorProject:** F5

**product:** AI Guardrails and Red Team

**vulnerabilityName:** F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability

**shortDescription:** F5 AI Guardrails and F5 AI Red Team contains a server-side request forgery vulnerability. When configured with the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting enabled, an authenticated attacker with high-level administrative access may cause the affected system to send HTTP requests to services on the local network.

**dateAdded:** 2026-12-09

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 1.2

**impactScore:** 5.2

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://my.f5.com/manage/s/article/K000163962 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-144435

**nistReferences:** https://my.f5.com/manage/s/article/K000163962 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-144435

---
### cveID: CVE-2026-131530

**vendorProject:** Cisco

**product:** Secure Email Gateway

**vulnerabilityName:** Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability

**shortDescription:** Cisco AsyncOS Software for Cisco Secure Email Gateway contains an improper neutralization of directives in dynamically evaluated code vulnerability in the Anti-Spam engine's email-header parsing logic. An unauthenticated remote attacker can send a crafted email containing arbitrary code in certain SMTP headers, which may result in root-level command execution on the underlying operating system.

**dateAdded:** 2026-12-09

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 3.9

**impactScore:** 2.5

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-131530

**nistReferences:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-131530

---
### cveID: CVE-2026-145693

**vendorProject:** Microsoft

**product:** Exchange Server

**vulnerabilityName:** Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability

**shortDescription:** Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.

**dateAdded:** 2026-12-07

**baseSeverity:** CRITICAL

**baseScore:** 9.3

**exploitabilityScore:** 2.8

**impactScore:** 5.8

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** Immediately apply and verify Microsoft’s recommended mitigations. Apply the permanent security update as soon as it becomes available. For more information, please see: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693 ; https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-145693

**nistReferences:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-145693

---
### cveID: CVE-2026-139934

**vendorProject:** Microsoft

**product:** Azure API Management (APIM)

**vulnerabilityName:** Microsoft Azure API Management Incorrect Authorization Vulnerability

**shortDescription:** Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations.

**dateAdded:** 2026-12-04

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** Additional vendor guidance must be followed to ensure full remediation, including rotating affected credentials and secrets and investigating unexpected activity on systems and services they grant access to. For more information, please see: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 ; https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478 ; https://learn.microsoft.com/en-us/azure/service-health/impacted-resources-security#viewing-impacted-resources-for-security-advisories-on-the-service-health-portal ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-139934

**nistReferences:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-139934

---
### cveID: CVE-2026-87887

**vendorProject:** Acronis

**product:** Acronis Backup

**vulnerabilityName:** Acronis Acronis Backup Incorrect Authorization Vulnerability

**shortDescription:** Acronis Backup plugin for cPanel & WHM and Acronis Backup extension for Plesk contain an incorrect authorization vulnerability that allows for sensitive information disclosure.

**dateAdded:** 2026-12-03

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 3.9

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://security-advisory.acronis.com/advisories/SEC-12645 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-87887

**nistReferences:** https://security-advisory.acronis.com/advisories/SEC-12645 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-87887

