# Monthly Vulnerability Summary: 2026-11

These vulnerabilities have been added to the CISA Known Exploited Vulnerabilities (KEV) Catalog.

## Executive Summary
This section provides a high-level overview of the vulnerabilities recently identified and added to the CISA Known Exploited Vulnerabilities (KEV) catalog. The table below summarizes the critical metrics and the overall risk landscape for this reporting period.

| Metric | Value |
| :--- | :--- |
| **Total Vulnerabilities** | 44 |
| **Critical Severity** | 21 |
| **High Severity** | 15 |
| **Medium Severity** | 8 |
| **Low Severity** | 0 |
| **Public Exploit (PoC) Available** | 7 |

### Affected Products
Here is the list of affected products included in this report:

* AK-SM 800A Series
* AntiCsrf
* Aspera Faspex
* Axis
* Barracuda Email Security Gateway (ESG)
* BroadWorks
* Chromium
* Core
* DiskStation Manager (DSM)
* Expressway Series
* FreeSwitch
* GeoServer
* GPUStack
* HTTP File Server (HFS)
* Juniper Session Smart Conductor and Session Smart Router
* LiteLLM
* MailAssure
* MiCollab
* MONAI Label
* Multiple Products
* NetWeaver
* Office
* OpenSSH
* Puppet Enterprise
* Research Electronic Data Capture (REDCap)
* Roller
* SonicOS SSLVPN
* TYPO3 CMS
* UnrealIRCd
* VMware vCenter
* Web Experimentation
* Webtop Media Transcoder
* WordPress Core
* Xen Orchestra

## Detailed Findings
Technical details for each identified CVE, including product impact, CVSS enrichment from the NIST NVD, and specific required actions.

---
### cveID: CVE-2026-125160

**vendorProject:** TYPO3

**product:** TYPO3 CMS

**vulnerabilityName:** TYPO3 CMS Information Disclosure Vulnerability

**shortDescription:** TYPO3 CMS contains a generation of error message containing sensitive information vulnerability that could allow an unauthenticated remote attacker to disclose upload storage paths and determine the public URL of attacker-uploaded files, potentially enabling cross-site scripting under affected configurations.

**dateAdded:** 2026-11-30

**baseSeverity:** MEDIUM

**baseScore:** 5.3

**exploitabilityScore:** 3.9

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://news.typo3.com/security/advisory/typo3-core-sa-2026-029 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-125160

**nistReferences:** https://github.com/TYPO3/typo3/commit/9a6ee621672ab2b5cdf49dd9f32ff83dc69b941e | https://github.com/TYPO3/typo3/commit/a85657b507e3f4c6fb62a94c1a41ad13441af655 | https://github.com/TYPO3/typo3/commit/aecfd9afaffdb9c924df7b62ef39aacd26a34c3c | https://news.typo3.com/security/advisory/typo3-core-sa-2026-029 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-125160

---
### cveID: CVE-2026-61500

**vendorProject:** Rejetto

**product:** HTTP File Server (HFS)

**vulnerabilityName:** Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability

**shortDescription:** Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.

**dateAdded:** 2026-11-30

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://github.com/rejetto/hfs/releases/tag/v3.2.1 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-61500

**nistReferences:** https://github.com/rejetto/hfs/releases/tag/v3.2.1 | https://www.vulncheck.com/advisories/rejetto-hfs-session-forgery-via-predictable-signing-key | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-61500 | https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign

---
### cveID: CVE-2026-120705

**vendorProject:** OSGeo

**product:** GeoServer

**vulnerabilityName:** OSGeo GeoServer XML Injection Vulnerability

**shortDescription:** OsGeo GeoServer contains an XML injection vulnerability that allows an unauthenticated remote attacker to cause the server to read local text files accessible to the GeoServer process or fetch attacker-specified HTTP or HTTPS URLs via a crafted ID parameter in the WFS 2.0 GetFeatureById stored query. This vulnerability can be chained with CVE-2026-129244, CVE-2026-129243, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.

**dateAdded:** 2026-11-27

**baseSeverity:** HIGH

**baseScore:** 8.6

**exploitabilityScore:** 3.9

**impactScore:** 4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://geoserver.org/vulnerability/2026/11/23/cve-update.html ; https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-120705

**nistReferences:** https://github.com/geoserver/geoserver/pull/9928 | https://github.com/geoserver/geoserver/releases/tag/2.27.7 | https://github.com/geoserver/geoserver/releases/tag/2.28.6 | https://github.com/geoserver/geoserver/releases/tag/3.0.2 | https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47 | https://osgeo-org.atlassian.net/jira/browse/GEOS-12199 | https://osgeo-org.atlassian.net/jira/browse/GEOT-7938 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-120705

---
### cveID: CVE-2026-129243

**vendorProject:** OSGeo

**product:** GeoServer

**vulnerabilityName:** OSGeo GeoServer Incorrect Authorization Vulnerability

**shortDescription:** GeoServer contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to bypass service-level role checks and invoke operations protected solely by those checks via a request with a prefixed service parameter. This vulnerability can be chained with CVE-2026-129244, CVE-2026-120705, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.

**dateAdded:** 2026-11-27

**baseSeverity:** HIGH

**baseScore:** 8.6

**exploitabilityScore:** 3.9

**impactScore:** 4.7

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://geoserver.org/vulnerability/2026/11/23/cve-update.html ; https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-129243

**nistReferences:** https://github.com/geoserver/geoserver/releases/tag/2.27.7 | https://github.com/geoserver/geoserver/releases/tag/2.28.6 | https://github.com/geoserver/geoserver/releases/tag/3.0.2 | https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj | https://osgeo-org.atlassian.net/jira/browse/GEOS-12195 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-129243

---
### cveID: CVE-2026-136716

**vendorProject:** Drupal

**product:** Core

**vulnerabilityName:** Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability

**shortDescription:** Drupal Core contains an improper check for unusual or exceptional conditions vulnerability that allows an unauthenticated remote attacker to take over a site via the exposed Drupal installer when the site is in one of the affected unusual or incomplete installation states.

**dateAdded:** 2026-11-27

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.drupal.org/sa-core-2026-019 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-136716

**nistReferences:** https://www.drupal.org/sa-core-2026-019 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-136716

---
### cveID: CVE-2026-103406

**vendorProject:** Hewlett Packard Enterprise (HPE)

**product:** Juniper Session Smart Conductor and Session Smart Router

**vulnerabilityName:** Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router OS Command Injection Vulnerability

**shortDescription:** Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router contain an OS command injection vulnerability that could allow a remote attacker to execute arbitrary commands as root via a specially crafted salt minion ID.

**dateAdded:** 2026-11-25

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://supportportal.juniper.net/s/article/2026-10-On-Demand-Security-Bulletin-Session-Smart-Router-and-Session-Smart-Conductor-Multiple-internally-discovered-vulnerabilities-resolved ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-103406

**nistReferences:** https://supportportal.juniper.net/JSA112183 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-103406

---
### cveID: CVE-2026-133469

**vendorProject:** Vates

**product:** Xen Orchestra

**vulnerabilityName:** Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability

**shortDescription:** Vates Xen Orchestra contains an improper validation of specified type of input vulnerability that could allow an unauthenticated attacker to bypass authentication and perform actions with administrative privileges via a specially crafted authentication token containing an empty JSON object.

**dateAdded:** 2026-11-25

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-062/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133469

**nistReferences:** https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-062 | https://github.com/vatesfr/xen-orchestra/commit/50166fe3a49c02069d35ba9046ca4a1f77f4e11d | https://github.com/vatesfr/xen-orchestra/pull/10748 | https://github.com/vatesfr/xen-orchestra/security/advisories/GHSA-2r3w-c2vx-fv5g | https://github.com/vatesfr/xen-orchestra/security/advisories/GHSA-2r3w-c2vx-fv5g | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133469

---
### cveID: CVE-2025-41450

**vendorProject:** Danfoss

**product:** AK-SM 800A Series

**vulnerabilityName:** Danfoss AK-SM 800A Series Improper Authentication Vulnerability

**shortDescription:** Danfoss AK-SM 800A Series contains an improper authentication vulnerability that could allow an attacker to generate a web report exposing sensitive information, including internal IP addresses, usernames, and store names.

**dateAdded:** 2026-11-25

**baseSeverity:** HIGH

**baseScore:** 8.2

**exploitabilityScore:** 1.6

**impactScore:** 6

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2025-03-01 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-41450

**nistReferences:** https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2025-03-01/ | https://github.com/msuiche/fromagegate | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-41450

---
### cveID: CVE-2023-25914

**vendorProject:** Danfoss

**product:** AK-SM 800A Series

**vulnerabilityName:** Danfoss AK-SM 800A Series Path Traversal Vulnerability

**shortDescription:** Danfoss AK-SM 800A Series contains a path traversal vulnerability that could allow an attacker to access and read underlying server system files via the XML interface.

**dateAdded:** 2026-11-25

**baseSeverity:** HIGH

**baseScore:** 8.8

**exploitabilityScore:** 2.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2023-08-01 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2023-25914

**nistReferences:** https://csirt.divd.nl/CVE-2023-25914 | https://csirt.divd.nl/DIVD-2023-00025 | https://csirt.divd.nl/CVE-2023-25914 | https://csirt.divd.nl/DIVD-2023-00025 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2023-25914

---
### cveID: CVE-2023-25915

**vendorProject:** Danfoss

**product:** AK-SM 800A Series

**vulnerabilityName:** Danfoss AK-SM 800A Series Improper Input Validation Vulnerability

**shortDescription:** Danfoss AK-SM 800A Series contains an improper input validation vulnerability that could allow a remote attacker to run arbitrary commands on the affected system.

**dateAdded:** 2026-11-25

**baseSeverity:** CRITICAL

**baseScore:** 9.9

**exploitabilityScore:** 3.1

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2023-08-01 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2023-25915

**nistReferences:** https://csirt.divd.nl/CVE-2023-25915 | https://csirt.divd.nl/DIVD-2023-00025 | https://csirt.divd.nl/CVE-2023-25915 | https://csirt.divd.nl/DIVD-2023-00025 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2023-25915

---
### cveID: CVE-2026-133324

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab Not Failing Securely Vulnerability

**shortDescription:** Mitel MiCollab contains a not failing securely vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to bypass authentication controls and perform unauthorized actions.

**dateAdded:** 2026-11-25

**baseSeverity:** MEDIUM

**baseScore:** 5.3

**exploitabilityScore:** 3.9

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133324

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 | https://accenture.github.io/cyber-intelligence/micollab-exploitation/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133324

---
### cveID: CVE-2026-133275

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab Unrestricted Upload of File with Dangerous Type Vulnerability

**shortDescription:** Mitel MiCollab contains an unrestricted upload of file with dangerous type vulnerability in the Audio, Web and Video Conferencing (AWV) component due to insufficient file type validation that could allow an unauthenticated attacker to upload arbitrary files.

**dateAdded:** 2026-11-25

**baseSeverity:** MEDIUM

**baseScore:** 5.3

**exploitabilityScore:** 3.9

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133275

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 | https://accenture.github.io/cyber-intelligence/micollab-exploitation/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133275

---
### cveID: CVE-2026-133311

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab Weak Authentication Vulnerability

**shortDescription:** Mitel MiCollab contains a weak authentication vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to access sensitive information using a specific system-generated random identifier or pre-staged content.

**dateAdded:** 2026-11-25

**baseSeverity:** MEDIUM

**baseScore:** 5.9

**exploitabilityScore:** 2.2

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133311

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 | https://accenture.github.io/cyber-intelligence/micollab-exploitation/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133311

---
### cveID: CVE-2026-133303

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab XML Injection Vulnerability

**shortDescription:** Mitel MiCollab contains an XML injection vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary commands using pre-staged malicious content.

**dateAdded:** 2026-11-25

**baseSeverity:** CRITICAL

**baseScore:** 9

**exploitabilityScore:** 2.2

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133303

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 | https://accenture.github.io/cyber-intelligence/micollab-exploitation/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133303

---
### cveID: CVE-2026-133323

**vendorProject:** Mitel

**product:** MiCollab

**vulnerabilityName:** Mitel MiCollab OS Command Injection Vulnerability

**shortDescription:** Mitel MiCollab contains an improper neutralization of special elements used in an OS command (OS command injection) vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary system commands.

**dateAdded:** 2026-11-25

**baseSeverity:** CRITICAL

**baseScore:** 10

**exploitabilityScore:** 3.9

**impactScore:** 5.8

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133323

**nistReferences:** https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012 | https://accenture.github.io/cyber-intelligence/micollab-exploitation/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133323

---
### cveID: CVE-2026-132224

**vendorProject:** Optimizely

**product:** Web Experimentation

**vulnerabilityName:** Optimizely Web Experimentation External Control of Critical State Data Vulnerability

**shortDescription:** Optimizely Web Experimentation contains an external control of critical state data vulnerability in its account signup flow that could allow an attacker to impersonate existing customer users and modify Project JavaScript. Successful exploitation can result in attacker-controlled JavaScript being distributed through Optimizely-hosted assets and executed in browsers visiting affected customer websites.

**dateAdded:** 2026-11-24

**baseSeverity:** HIGH

**baseScore:** 8.7

**exploitabilityScore:** 2.3

**impactScore:** 5.8

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://pages.optimizely.com/rs/947-RKE-048/images/Security%20Incident%20Report%20-%20Optimizely%20Web%20Experimentation%20-%20Nov%2017%202026.pdf ; https://status.optimizely.com/incidents/ftw0fh9wx43z ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-132224

**nistReferences:** https://arstechnica.com/security/2026/11/malicious-code-delivered-through-optimizely-hits-visitors-to-hundreds-of-sites/ | https://blog.report-uri.com/worlds-largest-brands-infected-with-malware-via-optimizely/ | https://github.com/brave/adblock-resources/pull/355 | https://krebsonsecurity.com/2026/11/attackers-used-optimizely-to-a-b-test-malware-on-top-websites/ | https://news.ycombinator.com/item?id=50524767 | https://pages.optimizely.com/rs/947-RKE-048/images/Security%20Incident%20Report%20-%20Optimizely%20Web%20Experimentation%20-%20Nov%2017%202026.pdf | https://scotthelme.co.uk/reflecting-on-the-optimizely-incident-and-why-we-keep-failing/ | https://status.optimizely.com/incidents/ftw0fh9wx43z | https://therecord.media/optimizely-malicious-code-customer-sites | https://www.bleepingcomputer.com/news/security/optimizely-supply-chain-attack-delivers-malware-to-cnn-fox-news-bbc-salesforce-sites/ | https://www.thatprivacyguy.com/blog/optimizely-bbc-cnn-consent/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-132224

---
### cveID: CVE-2026-131914

**vendorProject:** Idunno

**product:** AntiCsrf

**vulnerabilityName:** Idunno AntiCsrf Deserialization of Untrusted Data Vulnerability

**shortDescription:** Idunno AntiCsrf contains a deserialization of untrusted data vulnerability that allows an unauthenticated remote attacker to execute arbitrary code via object injection. The impacted product(s) could be end-of-life (EoL) and/or end-of-service (EoS). Users are advised to discontinue use and/or transition to a supported version.

**dateAdded:** 2026-11-24

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability could affect an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0048.md ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-131914

**nistReferences:** https://codeplexarchive.org/project/AntiCSRF | https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0048.md | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-131914

---
### cveID: CVE-2026-132165

**vendorProject:** Drupal

**product:** Core

**vulnerabilityName:** Drupal Core Remote Code Execution Vulnerability

**shortDescription:** Drupal Core contains a not failing securely vulnerability that could allow an unauthenticated attacker to take over an existing site or execute arbitrary code via the Drupal installer. Under specific conditions, the attacker can use install.php to attempt to reinstall Drupal on the site.

**dateAdded:** 2026-11-24

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.drupal.org/sa-core-2026-017 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-132165

**nistReferences:** https://www.drupal.org/sa-core-2026-017 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-132165

---
### cveID: CVE-2026-133968

**vendorProject:** Project MONAI

**product:** MONAI Label

**vulnerabilityName:** Project MONAI MONAI Label Path Traversal Vulnerability

**shortDescription:** Project MONAI MONAI Label contains a path traversal vulnerability that allows an unauthenticated remote attacker to write arbitrary files outside the intended datastore directory, potentially resulting in remote code execution.

**dateAdded:** 2026-11-23

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94 ; https://github.com/Project-MONAI/MONAILabel/pull/1915 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-133968

**nistReferences:** https://github.com/Project-MONAI/MONAILabel/pull/1915 | https://github.com/Project-MONAI/MONAILabel/releases/tag/0.8.6 | https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94 | https://www.theregister.com/security/2026/11/20/china-attackers-deployed-ai-agents-that-autonomously-found-and-exploited-a-0-day-to-take-over-a-university-server/5311382 | https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-133968

---
### cveID: CVE-2026-134624

**vendorProject:** N-able

**product:** MailAssure

**vulnerabilityName:** N-able MailAssure (SpamExperts) Server-Side Request Forgery (SSRF) Vulnerability

**shortDescription:** N-able MailAssure (SpamExperts) contains a server-side request forgery vulnerability in the LDAP synchronization connection check that allows an authenticated API user to connect to arbitrary internal hosts and ports, determine which are reachable, and send crafted data to internal services.

**dateAdded:** 2026-11-23

**baseSeverity:** HIGH

**baseScore:** 8.7

**exploitabilityScore:** 2.3

**impactScore:** 5.8

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://me.n-able.com/s/security-advisory/aArVy0000002mrlKAA ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-134624

**nistReferences:** https://me.n-able.com/s/security-advisory/aArVy0000002mrlKAA | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-134624

---
### cveID: CVE-2026-129448

**vendorProject:** Apache

**product:** Roller

**vulnerabilityName:** Apache Roller Deserialization of Untrusted Data Vulnerability

**shortDescription:** Apache Roller contains a deserialization of untrusted data vulnerability that allows an unauthenticated remote attacker to execute arbitrary code via the XML-RPC endpoint, which accepts and deserializes vendor extension types before authentication. This CVE covers the same underlying vulnerability as CVE-2026-82384 but applies to a broader range of affected versions.

**dateAdded:** 2026-11-20

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://lists.apache.org/thread/cc0jck13nb9vvcmzxzwotr6n16mx28z9 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-129448

**nistReferences:** https://github.com/apache/roller/pull/171 | https://lists.apache.org/thread.html/lnz4s26tv6hdo03wngtdbpfj4hg4gtds | https://lists.apache.org/thread/cc0jck13nb9vvcmzxzwotr6n16mx28z9 | https://www.cve.org/CVERecord?id=CVE-2026-82384 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-129448

---
### cveID: CVE-2026-123890

**vendorProject:** Broadcom

**product:** VMware vCenter

**vulnerabilityName:** VMWare vCenter Authentication Bypass Using an Alternate Path or Channel Vulnerability

**shortDescription:** Broadcom VMware vCenter contains an authentication bypass using an alternate path or channel vulnerability in the VMware Directory Service that allows an unauthenticated attacker with network access to vCenter to bypass authentication and gain unauthorized access to the system.

**dateAdded:** 2026-11-20

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines

**notes:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-123890

**nistReferences:** https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495 | https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere?e=48754805 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123890

---
### cveID: CVE-2025-42884

**vendorProject:** SAP

**product:** NetWeaver

**vulnerabilityName:** SAP NetWeaver Improper Neutralization of Special Elements in Data Query Logic Vulnerability

**shortDescription:** SAP NetWeaver Enterprise Portal contains an improper neutralization of special elements in data query logic vulnerability that allows an unauthenticated attacker to disclose or modify server information via injected JNDI environment properties or a URL used during JNDI lookup operations.

**dateAdded:** 2026-11-20

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 3.9

**impactScore:** 2.5

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.sap.com/en/my-support/knowledge-base/security-notes-news/bulletin-2025.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2025-42884

**nistReferences:** https://me.sap.com/notes/3660969 | https://url.sap/sapsecuritypatchday | https://onapsis.com/blog/cve-2025-42884-sap-netweaver-jndi-injection-rce/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-42884

---
### cveID: CVE-2026-76466

**vendorProject:** Cisco

**product:** Expressway Series

**vulnerabilityName:** Cisco Expressway Series Use of Hard-coded Credentials Vulnerability

**shortDescription:** Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on a clustered device via the database service.

**dateAdded:** 2026-11-20

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-vcs-static-cred-hr7EWZ8t ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-76466

**nistReferences:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-vcs-static-cred-hr7EWZ8t | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-76466 | https://www.f6.ru/media-center/press-releases/cisco-cve-2026-76466/

---
### cveID: CVE-2024-10441

**vendorProject:** Synology

**product:** DiskStation Manager (DSM)

**vulnerabilityName:** Synology DiskStation Manager (DSM) Improper Encoding or Escaping of Output Vulnerability

**shortDescription:** Synology DSM contains an improper encoding or escaping of output vulnerability in the system plugin daemon in Synology BeeStation OS (BSM) that could allow a remote attacker to execute arbitrary code via unspecified vectors.

**dateAdded:** 2026-11-18

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.synology.com/zh-tw/security/advisory/Synology_SA_24_20 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2024-10441

**nistReferences:** https://www.synology.com/en-global/security/advisory/Synology_SA_24_20 | https://www.synology.com/en-global/security/advisory/Synology_SA_24_23 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2024-10441

---
### cveID: CVE-2026-40217

**vendorProject:** BerriAI

**product:** LiteLLM

**vulnerabilityName:** BerriAI LiteLLM Unprotected Alternate Channel Vulnerability

**shortDescription:** BerriAI LiteLLM contains an unprotected alternate channel vulnerability that could allow remote attackers to execute arbitrary code via bytecode rewriting at the /guardrails/test_custom_code URI.

**dateAdded:** 2026-11-18

**baseSeverity:** HIGH

**baseScore:** 8.8

**exploitabilityScore:** 2.8

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/BerriAI/litellm/security/advisories/GHSA-wxxx-gvqv-xp7p ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-40217

**nistReferences:** https://www.x41-dsec.de/lab/advisories/x41-2026-001-litellm/ | https://access.redhat.com/errata/RHSA-2026:24866 | https://access.redhat.com/errata/RHSA-2026:30056 | https://access.redhat.com/security/cve/CVE-2026-40217 | https://bugzilla.redhat.com/show_bug.cgi?id=2457301 | https://security.access.redhat.com/data/csaf/v2/vex/2026/cve-2026-40217.json | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-40217

---
### cveID: CVE-2026-90817

**vendorProject:** Vanderbilt University

**product:** Research Electronic Data Capture (REDCap)

**vulnerabilityName:** Vanderbilt University Research Electronic Data Capture (REDCap) Code Injection Vulnerability

**shortDescription:** Vanderbilt University Research Electronic Data Capture (REDCap) contains a code injection vulnerability which could allow an unauthenticated attacker to execute arbitrary code on the server. An attacker could exploit this via crafted HTTP requests that access an unintended controller route from a public survey context and supply a crafted file-path or stream parameter during data import processing. Exploitation requires knowledge of a valid public survey hash.

**dateAdded:** 2026-11-18

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://projectredcap.org/resources/community ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-90817

**nistReferences:** https://www.securifera.com/advisories/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-90817

---
### cveID: CVE-2026-90436

**vendorProject:** Apache

**product:** Axis

**vulnerabilityName:** Apache Axis Unsafe Reflection Vulnerability

**shortDescription:** Apache Axis contains an unsafe reflection vulnerability that could allow an unauthenticated remote attacker to execute arbitrary code via a crafted SOAP fault message that causes Axis to load and instantiate an attacker-specified class when a suitable class is available on the application classpath. The impacted product(s) could be end-of-life (EoL) and/or end-of-service (EoS). Users are advised to discontinue use and/or transition to a supported version.

**dateAdded:** 2026-11-18

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability could affect an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: ; https://lists.apache.org/thread/8slf0j9gz35z56t0glt5h0ncwlbn4bdz ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-90436

**nistReferences:** https://github.com/apache/axis-axis1-java/commit/41f3b4e8d04e310ca81f86b92630ab2c11d608bd | https://lists.apache.org/thread.html/8slf0j9gz35z56t0glt5h0ncwlbn4bdz | http://www.openwall.com/lists/oss-security/2026/11/06/12 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-90436

---
### cveID: CVE-2026-115731

**vendorProject:** Perforce

**product:** Puppet Enterprise

**vulnerabilityName:** Perforce Puppet Enterprise Deserialization of Untrusted Data Vulnerability

**shortDescription:** Perforce Puppet Enterprise contains a deserialization of untrusted data vulnerability in Puppet’s report-processing code that allows a client with any CA-signed agent certificate to execute arbitrary code on the Puppet Server as the service user by submitting a report containing a crafted rich-data type through a PUT request. If the certificate authority automatically signs requests without strong verification, an unauthenticated network attacker can obtain a valid certificate and exploit the vulnerability.

**dateAdded:** 2026-11-17

**baseSeverity:** CRITICAL

**baseScore:** 9.9

**exploitabilityScore:** 3.1

**impactScore:** 6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://portal.perforce.com/s/cve/a91Qi000003IaHpIAK/report-deserialization-code-execution ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-115731

**nistReferences:** https://portal.perforce.com/s/cve/a91Qi000003IaHpIAK/report-deserialization-code-execution | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-115731

---
### cveID: CVE-2026-114713

**vendorProject:** UnrealIRCd

**product:** UnrealIRCd

**vulnerabilityName:** UnrealIRCd Improper Neutralization of Delimiters Vulnerability

**shortDescription:** UnrealIRCd UnrealIRCd contains an improper neutralization of delimiters vulnerability that allows any user on a network with two or more linked servers to inject server-to-server commands that are executed with server authority.

**dateAdded:** 2026-11-13

**baseSeverity:** HIGH

**baseScore:** 8.6

**exploitabilityScore:** 3.9

**impactScore:** 4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://forums.unrealircd.org/viewtopic.php?t=9487 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-114713

**nistReferences:** https://forums.unrealircd.org/viewtopic.php?t=9487 | https://www.unrealircd.org/ | https://www.unrealircd.org/index/news | http://www.openwall.com/lists/oss-security/2026/11/08/1 | http://www.openwall.com/lists/oss-security/2026/11/23/16 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-114713

---
### cveID: CVE-2026-123039

**vendorProject:** Check Point

**product:** Multiple Products

**vulnerabilityName:** Check Point Multiple Products Incorrect Permission Assignment for Critical Resource Vulnerability

**shortDescription:** Check Point Firewall, Multi-Domain Security Management Server, Scalable Platforms, Security Gateway, and Security Management Server contain an incorrect permissions assignment for critical resources vulnerability when the Gaia OS DynamicCLI daemon runs as root and listens on a world-writable local socket without authenticating connecting processes. An authenticated local user can send a command to the socket and have it executed as root.

**dateAdded:** 2026-11-13

**baseSeverity:** HIGH

**baseScore:** 7.8

**exploitabilityScore:** 1.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.checkpoint.com/results/sk/sk1000362 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-123039

**nistReferences:** https://support.checkpoint.com/results/sk/sk1000362 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123039

---
### cveID: CVE-2026-124194

**vendorProject:** Microsoft

**product:** Office

**vulnerabilityName:** Microsoft Office Outlook Missing User Interaction for Potentially Unsafe Action Vulnerability

**shortDescription:** Microsoft Office Outlook contains a missing user interaction for potentially unsafe action vulnerability that allows an unauthorized attacker to perform spoofing over a network.

**dateAdded:** 2026-11-10

**baseSeverity:** MEDIUM

**baseScore:** 6.5

**exploitabilityScore:** 2.8

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2026-124194 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-124194

**nistReferences:** https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124194 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-124194

---
### cveID: CVE-2026-111793

**vendorProject:** Openwave Messaging Limited

**product:** Webtop Media Transcoder

**vulnerabilityName:** Openwave Messaging Limited Webtop Media Transcoder Incorrect Resource Transfer Between Spheres Vulnerability

**shortDescription:** Openwave Messaging Limited Webtop Media Transcoder contains an incorrect resource transfer between spheres vulnerability that may allow an authenticated user to process and convert unintended document types if bypassing the Webmail experience.

**dateAdded:** 2026-11-10

**baseSeverity:** MEDIUM

**baseScore:** 4.3

**exploitabilityScore:** 2.8

**impactScore:** 1.4

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://github.com/GISOpenwave/security-advisories-public/blob/main/CAN-2026-2032674.md ; https://jvn.jp/en/vu/JVNVU93403064/ ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-111793

**nistReferences:** https://github.com/GISOpenwave/security-advisories-public/blob/main/CAN-2026-2032674.md | https://openwave.ai | https://jvn.jp/en/vu/JVNVU93403064/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-111793

---
### cveID: CVE-2026-20320

**vendorProject:** Cisco

**product:** BroadWorks

**vulnerabilityName:** Cisco BroadWorks Improper Restriction of XML External Entity Reference Vulnerability

**shortDescription:** Cisco BroadWorks contains an improper restriction of XML external entity reference vulnerability that could allow an unauthenticated, remote attacker to read sensitive configuration information on an affected system.

**dateAdded:** 2026-11-10

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 3.9

**impactScore:** 3.6

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-bworks-xxe-uwUd7CEt ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-20320

**nistReferences:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-bworks-xxe-uwUd7CEt | https://malbearlabs.com/posts/operation-snowball-inside-an-autonomous-ai-intrusion-campaign | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-20320

---
### cveID: CVE-2026-111560

**vendorProject:** Barracuda Networks

**product:** Multiple Products

**vulnerabilityName:** Barracuda Networks Multiple Products OS Command Injection Vulnerability

**shortDescription:** Barracuda Networks Email Security Gateway (ESG), Load Balancer, Application Delivery Controller (ADC), Message Archiver (BMA), WAF Control Center (WCC), Web Application Firewall (WAF), and Web Security Gateway (WSG) contain an OS command injection vulnerability. This vulnerability could allow an authenticated administrator to inject OS commands that execute with root privileges when the crafted timezone value is subsequently processed. This vulnerability can be chained with CVE-2026-116606

**dateAdded:** 2026-11-10

**baseSeverity:** HIGH

**baseScore:** 7.2

**exploitabilityScore:** 1.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection ; https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0041.md ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-111560

**nistReferences:** https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0041.md | https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-111560

---
### cveID: CVE-2026-116606

**vendorProject:** Barracuda Networks

**product:** Barracuda Email Security Gateway (ESG)

**vulnerabilityName:** Barracuda Networks Email Security Gateway (ESG) Authentication Bypass Using an Alternate Path or Channel Vulnerability

**shortDescription:** Barracuda Networks Email Security Gateway (ESG) contains an authentication bypass using an alternate path or channel that could allow an unauthenticated remote attacker to invoke a configuration-import function and restore a crafted, compatible backup archive, resulting in unauthorized modification of the appliance’s global configuration. This vulnerability can be chained with CVE-2026-111560.

**dateAdded:** 2026-11-10

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection ; https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0042.md ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-116606

**nistReferences:** https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0042.md | https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-116606

---
### cveID: CVE-2026-125350

**vendorProject:** Google

**product:** Chromium

**vulnerabilityName:** Google Chromium Use-After-Free Vulnerability

**shortDescription:** Google Chromium contains a use-after-free vulnerability in the XML component that could allow a remote attacker to execute arbitrary code inside the sandbox via a specially crafted webpage. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera.

**dateAdded:** 2026-11-10

**baseSeverity:** HIGH

**baseScore:** 8.8

**exploitabilityScore:** 2.8

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_018223192.html ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-125350

**nistReferences:** https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_018223192.html | https://issues.chromium.org/issues/582442907 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-125350

---
### cveID: CVE-2026-102895

**vendorProject:** GPUStack

**product:** GPUStack

**vulnerabilityName:** GPUStack Improper Authentication Vulnerability

**shortDescription:** GPUStack contains an improper authentication vulnerability which could allow unauthenticated administrative access, including user and model changes, persistent administrator API-key creation, disclosure of worker and cloud-provider secrets, and code execution through POST /v2/inference-backends/from-yaml.

**dateAdded:** 2026-11-09

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: ; https://github.com/gpustack/gpustack/security/advisories/GHSA-gj9m-f8ph-pmhr ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-102895

**nistReferences:** https://github.com/gpustack/gpustack/commit/53f42a6a553542974396d16a4ff6b12bcbedb48d | https://github.com/gpustack/gpustack/pull/5346 | https://github.com/gpustack/gpustack/releases/tag/v2.2.0 | https://github.com/gpustack/gpustack/security/advisories/GHSA-gj9m-f8ph-pmhr | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-102895

---
### cveID: CVE-2026-123158

**vendorProject:** OpenBSD

**product:** OpenSSH

**vulnerabilityName:** OpenBSD OpenSSH Unexpected Status Code or Return Value Vulnerability

**shortDescription:** OpenBSD OpenSSH on Linux contains an unexpected status code or return value vulnerability that could allow for authentication bypass.

**dateAdded:** 2026-11-09

**baseSeverity:** HIGH

**baseScore:** 8.1

**exploitabilityScore:** 2.2

**impactScore:** 5.9

**hasPublicExploit:** Yes

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://www.openssh.org/releasenotes.html ; https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/ ; https://github.com/openssh/openssh-portable/commit/4353fdc43ef646c43a8dda7025cc1a898caf1482 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-123158

**nistReferences:** https://github.com/leonjza/sshhole-lab | https://github.com/openssh/openssh-portable/commit/4353fdc43ef646c43a8dda7025cc1a898caf1482 | https://github.com/predkambrij/sshhole-repro | https://hachyderm.io/@damienmiller/117563026759098135 | https://marc.info/?l=openssh-unix-dev&m=179388064263131&w=2 | https://news.ycombinator.com/item?id=50377976 | https://news.ycombinator.com/item?id=50378228 | https://www.openssh.org/releasenotes.html#10.6p2 | http://www.openwall.com/lists/oss-security/2026/11/09/27 | https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/ | https://github.com/coollabsio/coolify/discussions/12484 | https://github.com/google/goonami-scanner/pull/277 | https://github.com/panubo/docker-sshd/issues/93 | https://news.ycombinator.com/item?id=50379704 | https://isc.sans.edu/diary.html?storyid=33498 | https://sshhole.com | https://sshole.events.greynoise.io/ | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123158

---
### cveID: CVE-2026-116779

**vendorProject:** SignalWire

**product:** FreeSwitch

**vulnerabilityName:** SignalWire FreeSwitch Code Injection Vulnerability

**shortDescription:** SignalWire FreeSwitch contains a code injection vulnerability that permits configuration and credential disclosure, arbitrary call control, and command execution.

**dateAdded:** 2026-11-09

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** This vulnerability affects an open-source component, third-party library, protocol, or proprietary implementation that could be used by different products. For more information, please see: https://github.com/signalwire/freeswitch/security/advisories/GHSA-mg63-h38w-8p9p ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-116779

**nistReferences:** https://github.com/signalwire/freeswitch/commit/7015f6a73ab3d67fed5fbfc277ecfb88a74c2a86 | https://github.com/signalwire/freeswitch/pull/3135 | https://github.com/signalwire/freeswitch/releases/tag/v1.11.3 | https://github.com/signalwire/freeswitch/security/advisories/GHSA-mg63-h38w-8p9p | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-116779

---
### cveID: CVE-2026-123218

**vendorProject:** IBM

**product:** Aspera Faspex

**vulnerabilityName:** IBM Aspera Faspex Incorrect Authorization Vulnerability

**shortDescription:** IBM Aspera Faspex contains an incorrect authorization vulnerability that could allow an authenticated user to craft a specific message to bypass authorization, causing privilege escalations.

**dateAdded:** 2026-11-09

**baseSeverity:** CRITICAL

**baseScore:** 9.8

**exploitabilityScore:** 3.9

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://www.ibm.com/support/pages/node/7295921 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-123218

**nistReferences:** https://www.ibm.com/support/pages/node/7295921 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123218

---
### cveID: CVE-2026-19868

**vendorProject:** SonicWall

**product:** SonicOS SSLVPN

**vulnerabilityName:** SonicWall SonicOS SSLVPN Use of Single-factor Authentication Vulnerability

**shortDescription:** SonicWall SonicOS SSLVPN contains a use of single-factor authentication vulnerability that may allow a user with valid credentials for an alternate authentication method to bypass SAML authentication controls. Successful exploitation may also bypass SAML-enforced multi-factor authentication (MFA).

**dateAdded:** 2026-11-06

**baseSeverity:** HIGH

**baseScore:** 7.5

**exploitabilityScore:** 2.2

**impactScore:** 4.7

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0014 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-19868

**nistReferences:** https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0014 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-19868

---
### cveID: CVE-2024-27834

**vendorProject:** Apple

**product:** Multiple Products

**vulnerabilityName:** Apple Multiple Products Improper Authentication Vulnerability

**shortDescription:** Apple iOS, iPadOS, macOS, Safari, tvOS and watchOS 10.5 contain an improper authentication vulnerability which could allow an attacker with arbitrary read and write capability to bypass pointer authentication.

**dateAdded:** 2026-11-04

**baseSeverity:** MEDIUM

**baseScore:** 5.5

**exploitabilityScore:** 1.8

**impactScore:** 3.6

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://support.apple.com/en-us/120896 ; https://support.apple.com/en-us/120898 ; https://support.apple.com/en-us/120901 ; https://support.apple.com/en-us/120902 ; https://support.apple.com/en-us/120903 ; https://support.apple.com/en-us/120905 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2024-27834

**nistReferences:** https://support.apple.com/en-us/120896 | https://support.apple.com/en-us/120898 | https://support.apple.com/en-us/120901 | https://support.apple.com/en-us/120902 | https://support.apple.com/en-us/120903 | https://support.apple.com/en-us/120905 | http://seclists.org/fulldisclosure/2024/May/10 | http://seclists.org/fulldisclosure/2024/May/12 | http://seclists.org/fulldisclosure/2024/May/16 | http://seclists.org/fulldisclosure/2024/May/17 | http://seclists.org/fulldisclosure/2024/May/9 | http://www.openwall.com/lists/oss-security/2024/05/21/1 | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/ADCLQW54XN37VJZNYD3UKCYATJFIMYXG/ | https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/WKIXADCW3O4R2OOSDZGPU55XQFE6NA3M/ | https://support.apple.com/en-us/HT214101 | https://support.apple.com/en-us/HT214102 | https://support.apple.com/en-us/HT214103 | https://support.apple.com/en-us/HT214104 | https://support.apple.com/en-us/HT214106 | https://support.apple.com/kb/HT214100 | https://support.apple.com/kb/HT214102 | https://support.apple.com/kb/HT214104 | https://support.apple.com/kb/HT214106 | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2024-27834 | https://www.sekoia.com/blog/poisoned-source-apt29-watering-holes-targets-mobile-devices-with-n-day-exploits

---
### cveID: CVE-2026-119977

**vendorProject:** WordPress

**product:** WordPress Core

**vulnerabilityName:** WordPress WordPress Core Time-of-check Time-of-use (TOCTOU) Race Condition Vulnerability

**shortDescription:** WordPress WordPress Core contains a time-of-check time-of-use (TOCTOU) race condition vulnerability that could allow unauthenticated attackers to execute code on the server during the upgrade window. This is due to predictable, web-accessible staging paths used during full-package core upgrades.

**dateAdded:** 2026-11-03

**baseSeverity:** HIGH

**baseScore:** 8.1

**exploitabilityScore:** 2.2

**impactScore:** 5.9

**hasPublicExploit:** No

**requiredAction:** Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.

**notes:** https://wordpress.org/news/2026/10/wordpress-7-1-4 ; https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-core/wordpress-core-470-713-unauthenticated-upgrade-window-staged-installer-remote-code-execution ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-119977

**nistReferences:** https://core.trac.wordpress.org/browser/tags/7.1.3/src/wp-admin/includes/class-core-upgrader.php#L162 | https://core.trac.wordpress.org/browser/tags/7.1.3/src/wp-admin/includes/class-wp-upgrader.php#L378 | https://core.trac.wordpress.org/browser/tags/7.1.3/src/wp-admin/includes/update-core.php#L1549 | https://core.trac.wordpress.org/browser/tags/7.1.3/src/wp-admin/setup-config.php#L282 | https://core.trac.wordpress.org/browser/tags/7.1.4/src/wp-admin/includes/class-wp-upgrader.php#L346 | https://core.trac.wordpress.org/browser/tags/7.1.4/src/wp-admin/includes/update-core.php#L1545 | https://wordpress.org/news/2026/10/wordpress-7-1-4/ | https://www.wordfence.com/threat-intel/vulnerabilities/id/4b4da0cf-d9f4-47c4-a0e8-6c4dc5a6f250?source=cve | https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-119977 | https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-core/wordpress-core-470-713-unauthenticated-upgrade-window-staged-installer-remote-code-execution

