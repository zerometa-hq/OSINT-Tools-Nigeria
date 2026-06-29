# Investigating Phishing Infrastructure 🇳🇬

This playbook outlines steps for conducting OSINT investigations into phishing infrastructure targeting Nigerian entities or originating from Nigeria. The goal is to identify the components, actors, and patterns associated with phishing campaigns.

## 1. Initial Phishing Artifact Analysis

**Objective:** Extract initial indicators of compromise (IOCs) from phishing lures (emails, SMS, websites).

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **1.1 Analyze Email Headers** | Online Email Header Analyzers (e.g., [MXToolbox](https://mxtoolbox.com/EmailHeaders.aspx)) | Extract sender IP, mail servers, and routing paths. | Sender IP, SPF/DKIM/DMARC results, Received headers. | Helps identify originating infrastructure and potential spoofing. |
| **1.2 Extract URLs and Domains** | Manual extraction, URL decoders | Identify all URLs and domains present in the phishing lure. | Phishing URLs, Redirect URLs, Legitimate-looking domains. | These are primary targets for further investigation. |
| **1.3 Analyze Embedded Files/Attachments** | [VirusTotal](https://www.virustotal.com/), [Any.Run](https://any.run/) | Upload suspicious attachments for malware analysis. | File Hashes (MD5, SHA256), Detected Malware, C2 IPs. | Crucial for identifying malware delivery mechanisms. |

## 2. Domain & Hosting Infrastructure Investigation

**Objective:** Identify the hosting environment and registration details of phishing domains.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **2.1 WHOIS Lookup for Phishing Domains** | [NiRA WHOIS Service](https://whois.nic.net.ng/) (for .ng), Generic WHOIS (e.g., [Whois.com](https://www.whois.com/)) | Obtain registration details for the identified phishing domains. | Registrant Name, Email, Organization, Creation Date, Nameservers. | Look for privacy protection, recent registrations, or suspicious registrant data. |
| **2.2 DNS Record Analysis** | [MXToolbox](https://mxtoolbox.com/DNSLookup.aspx), [DNSdumpster](https://dnsdumpster.com/) | Query DNS records (A, MX, NS, TXT) for associated IPs and mail servers. | IP Addresses, Mail Exchange Servers, Nameservers. | Helps map the network infrastructure supporting the phishing site. |
| **2.3 Hosting Provider Identification** | [Shodan](https://www.shodan.io/), [Censys](https://censys.io/) | Identify the hosting provider and IP ranges associated with the phishing site. | Hosting Provider, ASN, IP Range, Open Ports. | Can reveal patterns of abuse by certain hosting providers. |
| **2.4 Passive DNS Analysis** | [PassiveTotal](https://community.riskiq.com/home), [VirusTotal](https://www.virustotal.com/gui/home/url) | Look for historical DNS records to identify previously used infrastructure. | Historical IP Addresses, Associated Domains. | Helps uncover related phishing campaigns or infrastructure. |

## 3. Phishing Kit & Content Analysis

**Objective:** Understand the nature of the phishing content and identify common patterns.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **3.1 URLScan.io Analysis** | [URLScan.io](https://urlscan.io/) | Scan the phishing URL to get screenshots, redirects, and extracted text. | Page Screenshot, Redirect Chain, Extracted Text, Technologies Used. | Provides visual evidence and technical details of the phishing page. |
| **3.2 PhishTank Search** | [PhishTank - Nigeria](https://www.phishtank.com/phish_search.php?valid=y&active=y&search_for=ng) | Check if the phishing URL is already reported and analyzed. | Phish Status, Submission Date, Target Brand. | Avoids duplicating effort and provides existing intelligence. |
| **3.3 Open-Source Code Repositories** | GitHub, Pastebin, Public Forums | Search for leaked phishing kits or templates used in campaigns. | Phishing Kit Names, Source Code, Configuration Files. | Can reveal the tools and methods used by threat actors. |

## 4. Actor Attribution & Reporting

**Objective:** Identify potential threat actors and report malicious infrastructure.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **4.1 ngCERT Reporting** | [ngCERT Official Website](https://cert.gov.ng/) | Report identified phishing infrastructure to the Nigerian CERT. | Phishing URL, IP Address, Email Headers, Screenshots. | Essential for national incident response and takedown efforts. |
| **4.2 Abuse Contact Reporting** | WHOIS data, Hosting Provider Abuse Contacts | Report malicious domains and IPs to registrars and hosting providers. | Abuse Email Address, Evidence of Abuse. | Facilitates the takedown of malicious infrastructure. |
| **4.3 Social Media Analysis** | Twitter, Facebook, Telegram (public channels) | Search for mentions of the phishing campaign or related activities. | Threat Actor Handles, Campaign Hashtags, Discussions. | Can provide clues about the actors behind the campaign. |
| **4.4 EFCC Cyber Crime Unit** | [EFCC Official Website](https://www.efcc.gov.ng/) | For severe cases involving financial fraud, consider reporting to the EFCC. | Detailed Incident Report, Financial Losses, Suspect Information. | For law enforcement intervention in financial cybercrimes. |
| **4.5 Threat Intelligence Feeds** | [Abuse.ch](https://abuse.ch/), [Spamhaus](https://www.spamhaus.org/) | Cross-reference IOCs with known threat intelligence feeds. | Blacklisted IPs/Domains, Threat Actor Groups. | Helps contextualize the campaign within broader threat landscape. |
