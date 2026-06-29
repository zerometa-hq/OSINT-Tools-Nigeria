# Investigating a Nigerian Company 🇳🇬

This playbook outlines a structured approach to conducting open-source intelligence (OSINT) investigations on Nigerian companies, focusing on legal, financial, and operational aspects.

## 1. Initial Company Identification & Verification

**Objective:** Confirm the company's legal existence and basic registration details.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **1.1 Search CAC Public Register** | [CAC Public Search](https://icrp.cac.gov.ng/public-search/) | Verify company registration, RC number, and registered address. | Company Name, RC Number, Registration Date, Status, Registered Address. | Essential first step for any corporate investigation. |
| **1.2 Check Beneficial Ownership** | [CAC Beneficial Ownership Register](https://bor.cac.gov.ng/) | Identify ultimate beneficial owners (UBOs) and persons of significant control. | UBO Names, Dates of Birth, Nationality, Residential Address, % Ownership. | Crucial for understanding true ownership and potential conflicts of interest. |
| **1.3 Review NGX/SEC Listings (if applicable)** | [NGX Company Directory](https://ngxgroup.com/exchange/data/company-directory/), [SEC Nigeria Search](https://sec.gov.ng/) | For public companies, access financial filings, annual reports, and regulatory disclosures. | Financial Statements, Board of Directors, Shareholding Structure, Regulatory Filings. | Provides deeper financial and governance insights for listed entities. |

## 2. Financial & Procurement Intelligence

**Objective:** Assess financial health, identify government contracts, and check for sanctions.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **2.1 Search Open Contracting Portals** | [Nigeria Open Contracting Portal](https://nocopo.bpp.gov.ng/), [BudgIT GovSpend](https://govspend.ng/), [Budeshi](https://www.budeshi.ng/) | Identify government contracts awarded to the company. | Contract Value, Awarding Entity, Contract Description, Dates. | Reveals public sector engagement and potential revenue streams. |
| **2.2 Check Sanctions Lists** | [NFIU Official Website](https://www.nfiu.gov.ng/), [CBN Sanctions List](https://www.cbn.gov.ng/Out/2024/CCD/Sanctions_List.pdf), [Nigerian Sanctions Portal](https://sanctions.gov.ng/) | Screen the company and its key personnel against local and international sanctions. | Sanctioned Entities/Individuals, Reason for Sanction, Date. | Critical for compliance and risk assessment. |
| **2.3 Review Financial News & Reports** | [Proshare Nigeria](https://www.proshare.co/), [Nairametrics](https://nairametrics.com/) | Gather news, market analysis, and financial performance reports. | News Articles, Analyst Reports, Economic Commentary. | Provides qualitative insights into company performance and reputation. |

## 3. Digital Footprint & Infrastructure Analysis

**Objective:** Map the company's online presence and technical assets.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **3.1 Domain & IP Research** | [NiRA WHOIS Service](https://whois.nic.net.ng/), [Hurricane Electric BGP (NG)](https://bgp.he.net/country/NG), [IPIP.NET Nigeria ASNs](https://whois.ipip.net/iso/NG) | Identify registered domains, IP ranges, and hosting providers. | Domain Registrar, Registration Date, Nameservers, IP Addresses, ASN. | Helps in mapping digital assets and identifying related entities. |
| **3.2 Open-Source Code Repositories** | GitHub, GitLab, Bitbucket (public searches) | Search for public code repositories associated with the company or its employees. | Code Commits, Developer Profiles, Exposed API Keys/Credentials. | Can reveal internal projects, technologies used, and potential vulnerabilities. |
| **3.3 Social Media Presence** | LinkedIn, Facebook, Twitter, Instagram | Identify official company profiles and key employee presence. | Company Pages, Employee Profiles, Posts, Connections. | Provides insights into corporate culture, marketing, and public relations. |

## 4. Media & Reputation Analysis

**Objective:** Understand public perception and identify any adverse media.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **4.1 News Media Search** | [Premium Times](https://www.premiumtimesng.com/), [The ICIR](https://www.icirnigeria.org/), [The Cable Newspaper](https://www.thecable.ng/), [Sahara Reporters](https://saharareporters.com/) | Search for news articles, investigations, and reports related to the company. | Positive/Negative News, Controversies, Legal Issues, Partnerships. | Essential for due diligence and understanding reputational risks. |
| **4.2 Fact-Checking & Verification** | [FactCheckHub](https://factcheckhub.com/), [Africa Check - Nigeria](https://africacheck.org/nigeria), [Dubawa](https://dubawa.org/) | Verify any questionable claims or rumors circulating about the company. | Verified Facts, Debunked Claims. | Mitigates the risk of relying on misinformation. |
| **4.3 Internet Archive (Wayback Machine)** | [Internet Archive](https://archive.org/) | Access historical versions of the company's website. | Past Website Content, Changes Over Time. | Useful for identifying past claims, services, or partnerships that have been removed. |

## 5. Regulatory & Compliance Checks

**Objective:** Ensure the company operates within regulatory frameworks.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **5.1 Sector-Specific Regulators** | [NERC](https://nerc.gov.ng/) (Electricity), [NUPRC](https://www.nuprc.gov.ng/) (Upstream Oil), [NMDPRA](https://www.nmdpra.gov.ng/) (Mid/Downstream Oil), [NAICOM](https://naicom.gov.ng/) (Insurance) | Check if the company is licensed and compliant with industry-specific regulations. | Licenses, Permits, Regulatory Notices, Compliance Status. | Varies significantly by industry; identify relevant regulators. |
| **5.2 Environmental Records (if applicable)** | [NOSDRA](https://nosdra.gov.ng/), [Oil Spill Monitor](https://oilspillmonitor.ng/) | For companies in extractive industries, check for environmental incidents. | Oil Spill Reports, Environmental Impact Assessments. | Assesses environmental risk and compliance with environmental laws. |

## 6. People Intelligence (Key Personnel)

**Objective:** Investigate key individuals associated with the company.

| Step | Tool/Resource | Description | Key Data Points | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **6.1 Professional Networking Sites** | [LinkedIn - Nigeria](https://www.linkedin.com/search/results/people/?origin=FACETED_SEARCH&locationCode=%5B%22ng%3A0%22%5D) | Research profiles of directors, executives, and key employees. | Work History, Education, Connections, Endorsements. | Provides insights into professional background and networks. |
| **6.2 Academic & Research Databases** | [ResearchGate - Nigeria](https://www.researchgate.net/directory/profiles/Nigeria), [Google Scholar - Nigeria](https://scholar.google.com/citations?view_op=search_authors&mauthors=Nigeria) | For individuals with academic backgrounds, check publications and affiliations. | Publications, Citations, Research Interests, Institutional Affiliations. | Reveals expertise and potential academic conflicts of interest. |
| **6.3 Public Records & News** | General Web Search, News Archives | Search for any adverse media, legal issues, or political affiliations of key individuals. | News Articles, Court Records (if publicly available), Political Donations. | Comprehensive background check on individuals. |
