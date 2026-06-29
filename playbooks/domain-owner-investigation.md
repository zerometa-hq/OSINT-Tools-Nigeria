# Investigating a Domain Owner 🇳🇬

This playbook details the process of conducting OSINT on domain owners in Nigeria, focusing on identifying individuals or entities behind websites, their associated infrastructure, and potential connections.

## 1. Initial Domain Information Gathering

**Objective:** Extract basic registration details and technical information about the domain.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **1.1 WHOIS Lookup (.ng domains)** | [NiRA WHOIS Service](https://whois.nic.net.ng/) | Query the official Nigerian registry for `.ng` domains to retrieve registrant contact information. | Registrant Name, Organization, Address, Email, Phone, Registration Date, Expiry Date, Nameservers. | Prioritize official `.ng` WHOIS for accuracy. Note if privacy protection is used. |
| **1.2 Generic WHOIS Lookup (other TLDs)** | [Whois.com](https://www.whois.com/), [DomainTools](https://whois.domaintools.com/) | For domains with other Top-Level Domains (TLDs), use generic WHOIS services. | Registrant Name, Organization, Address, Email, Phone, Registration Date, Expiry Date, Nameservers. | Be aware of GDPR and other privacy regulations that may redact information. |
| **1.3 DNS Record Analysis** | [MXToolbox](https://mxtoolbox.com/DNSLookup.aspx), [DNSdumpster](https://dnsdumpster.com/) | Examine DNS records (A, MX, NS, TXT) to identify associated IP addresses, mail servers, and nameservers. | IP Addresses, Mail Exchange Servers, Nameservers, SPF/DKIM records. | Helps map the technical infrastructure linked to the domain. |

## 2. Hosting & Infrastructure Identification

**Objective:** Determine where the website is hosted and identify the hosting provider.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **2.1 IP Address Lookup** | [IPinfo.io](https://ipinfo.io/), [ARIN/RIPE/AFRINIC Databases](https://apps.db.ripe.net/db-web-ui/query) | Perform a lookup on the IP address(es) identified from DNS records to find the hosting provider and Autonomous System Number (ASN). | Hosting Provider, ASN, Country, IP Range, Abuse Contact. | The abuse contact can be useful for reporting malicious activity. |
| **2.2 Shodan & Censys Scans** | [Shodan](https://www.shodan.io/), [Censys](https://censys.io/) | Search for the domain or IP address to discover open ports, services, and associated certificates. | Open Ports, Running Services, SSL Certificates, HTTP Headers. | Can reveal server configurations, technologies used, and potential vulnerabilities. |
| **2.3 Reverse IP Lookup** | [ViewDNS.info](https://viewdns.info/reverseip/) | Identify other domains hosted on the same IP address. | List of Co-hosted Domains. | Can uncover networks of related websites or shared hosting environments. |

## 3. Historical Data & Changes Over Time

**Objective:** Investigate past ownership, content, and infrastructure changes.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **3.1 Internet Archive (Wayback Machine)** | [Internet Archive](https://archive.org/) | Access historical snapshots of the website content. | Past Website Layouts, Content, Contact Information, Technologies. | Useful for identifying changes in ownership, purpose, or content. |
| **3.2 WHOIS History** | [DomainTools](https://whois.domaintools.com/whois-history/) (paid), [ViewDNS.info](https://viewdns.info/whois/) | Look for historical WHOIS records to identify previous registrants. | Past Registrant Details, Changes in Nameservers. | Can reveal previous owners or changes in administrative contacts. |
| **3.3 Passive DNS History** | [PassiveTotal](https://community.riskiq.com/home) (account required) | Examine historical DNS records to see changes in IP addresses and nameservers over time. | Historical IP Addresses, Nameservers, Dates of Change. | Helps track infrastructure shifts and identify related domains. |

## 4. Association & Attribution

**Objective:** Link the domain owner to other online and offline identities.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **4.1 Email Address Search** | Google, Social Media, Breach Databases (e.g., [Have I Been Pwned](https://haveibeenpwned.com/)) | Search for the registrant's email address to find other online profiles or associated accounts. | Social Media Profiles, Forum Posts, Data Breach Mentions. | Can reveal personal details or other online activities of the registrant. |
| **4.2 Name & Organization Search** | Google, LinkedIn, [CAC Public Search](https://icrp.cac.gov.ng/public-search/) | Search for the registrant's name or organization to find corporate registrations, professional profiles, or news mentions. | Company Registrations, Professional Affiliations, News Articles. | Connects the domain owner to legal entities or professional roles. |
| **4.3 Social Media Analysis** | Facebook, Twitter, Instagram, LinkedIn | Search for profiles matching the registrant's name or associated with the domain. | Personal Details, Connections, Posts, Photos. | Provides insights into personal life, interests, and networks. |
| **4.4 Reverse Image Search** | [Google Images](https://images.google.com/), [TinEye](https://tineye.com/) | If any unique images are found on the website, perform a reverse image search. | Other Websites Hosting the Same Image. | Can link the website to other online presences or individuals. |

## 5. Reporting & Further Action

**Objective:** Document findings and take appropriate action if malicious activity is suspected.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **5.1 Document Findings** | Local Text Editor (e.g., VS Code) | Compile all gathered information into a structured report. | All Data Points Collected, Analysis, Conclusions. | Essential for comprehensive record-keeping. |
| **5.2 Report Malicious Activity** | [ngCERT Official Website](https://cert.gov.ng/), Hosting Provider Abuse Contacts, Domain Registrar Abuse Contacts | If the domain is involved in phishing, malware, or other illicit activities, report it to relevant authorities. | Domain, IP, Evidence of Abuse, Contact Information. | Contributes to the takedown of malicious infrastructure. |
