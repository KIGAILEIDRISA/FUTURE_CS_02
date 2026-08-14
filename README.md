# FUTURE_CS_02
#  Phishing Detection & Awareness

A practical **cybersecurity project** focused on identifying phishing emails through email-header analysis, sender-domain investigation, URL inspection, risk scoring, and security awareness.

This project was developed as part of **Future Interns – Cyber Security Task 2 (2026)** by **Idrisa Haruni Kigaile**.


## Project Overview

Phishing is a common social-engineering technique used to trick users into revealing credentials, making payments, opening malicious attachments, or visiting fraudulent websites.

This project analyses **five email samples** using a repeatable phishing-detection methodology:

* **4 malicious/phishing emails**
* **1 legitimate email used as a control sample**
* **14 phishing indicators**
* **Weighted risk scoring**
* Email header analysis
* SPF, DKIM and DMARC analysis
* Sender-domain investigation
* URL and attachment inspection
* Security awareness and prevention recommendations

The goal is to determine whether an email is **Safe, Suspicious, or Phishing**, and explain the evidence behind the classification.


##  Objectives

The main objectives of this project are to:

* Identify common phishing indicators.
* Analyse email headers and authentication results.
* Investigate suspicious sender domains.
* Examine potentially malicious URLs and attachments safely.
* Apply a consistent phishing risk-scoring methodology.
* Detect credential-harvesting and payment-fraud attempts.
* Identify Business Email Compromise (BEC).
* Provide practical recommendations for users and organisations.
* Improve phishing awareness and safe email-handling practices.

---

##  Email Samples Analysed

| ID       | Email / Theme                 | Attack Type               | Score | Classification         |
| -------- | ----------------------------- | ------------------------- | ----: | ---------------------- |
| **E-01** | Account Will Be Locked        | Credential Harvesting     | 13/14 |  Phishing – Critical |
| **E-02** | Microsoft 365 Password Expiry | Credential Harvesting     | 12/14 |  Phishing – Critical |
| **E-03** | DHL Parcel Customs Fee        | Payment Fraud + Malware   | 10/14 |  Phishing – High     |
| **E-04** | “Are you at your desk?”       | Business Email Compromise |  7/14 |  Phishing – Critical |
| **E-05** | GitHub Sign-in Alert          | Legitimate Notification   |  1/14 |  Safe                |

The four malicious samples demonstrated different phishing and social-engineering techniques, while E-05 was used as a legitimate control sample for comparison.

---

##  Methodology

Each email was analysed using the same seven-step process:

1. **Collect samples** – Preserve emails in `.eml` format.
2. **Analyse headers** – Examine From, Return-Path, Reply-To, Received chain and authentication results.
3. **Investigate sender domains** – Check domain ownership, age and characteristics.
4. **Inspect links and attachments safely** – Use reputation and sandboxing tools without directly opening malicious content.
5. **Identify indicators** – Apply the 14-point checklist.
6. **Classify risk** – Calculate the weighted score.
7. **Document findings** – Provide an explanation and recommended response.

---

##  Risk Scoring Model

The project uses a **14-indicator weighted phishing checklist**.

Important indicators include:

* Sender domain does not belong to the claimed organisation
* SPF, DKIM or DMARC failure
* Reply-To / Return-Path mismatch
* Link destination mismatch
* Look-alike or newly registered domains
* Suspicious attachments
* Urgency or threats
* Generic greetings
* Requests for credentials or financial information
* Authority pressure or secrecy
* Unexpected messages

Technical indicators are given higher weights where they provide stronger evidence of malicious activity.

### Risk Classification

|     Score | Classification | Severity      |
| --------: | -------------- | ------------- |
|   **0–1** | Safe           | Informational |
|   **2–4** | Suspicious     | Medium        |
|   **5–9** | Phishing       | High          |
| **10–14** | Phishing       | Critical      |

Emails requesting credentials, OTPs or payment changes are subject to additional classification rules.

---

##  Email Authentication Analysis

### SPF

**Sender Policy Framework (SPF)** helps verify whether a server is authorised to send email for a domain.

### DKIM

**DomainKeys Identified Mail (DKIM)** provides cryptographic verification of email content and sender-domain signing.

### DMARC

**Domain-based Message Authentication, Reporting and Conformance (DMARC)** checks whether authenticated email identities align with the visible sender domain.

A key lesson from the analysis is that **an SPF or DKIM pass alone does not guarantee that an email is legitimate**. Authentication must be considered together with the domain being impersonated and the wider context.

---

##  Key Findings

The analysis identified several recurring phishing indicators.

| Indicator                              | Malicious Samples |
| -------------------------------------- | ----------------: |
| Urgency / threat language              |               4/4 |
| SPF/DKIM/DMARC failure or misalignment |               4/4 |
| Mismatched / look-alike domain         |               4/4 |
| Reply-To differs from From             |               3/4 |
| Generic greeting                       |               3/4 |

The report found that **urgency was present in every malicious sample**, while the legitimate control email did not use a deadline or threat.


## Attack Techniques Demonstrated

### Credential Harvesting

Phishing emails can direct users to fake login pages designed to capture usernames, passwords and authentication information.

### Brand Impersonation

Attackers may use domains that visually resemble trusted organisations.

### Payment Fraud

Fraudulent emails may request small payments, card details, bank information or other financial actions.

### Business Email Compromise

BEC attacks can impersonate executives or other trusted individuals and may contain **no malicious links or attachments**. Instead, attackers rely heavily on authority, urgency and secrecy.


##  Tools Used

The analysis used security and investigation tools including:

* Google Admin Toolbox – Message Header Analyzer
* MXToolbox Email Header Analyzer
* WHOIS and DNS lookup
* VirusTotal
* urlscan.io
* Google Safe Browsing
* Raw email/text inspection

These tools were used for header analysis, domain investigation, URL reputation, attachment analysis and safe inspection.



##  Prevention & Awareness

### The 5-Second Check

Before clicking, paying, logging in or sharing information:

1. **Sender** – Is the domain exactly correct?
2. **Expectation** – Was the email expected?
3. **Urgency** – Is it forcing immediate action?
4. **Link** – Does the actual URL match the displayed link?
5. **Ask** – Can the request be independently verified?

### Recommended User Practices

* Check the real sender domain.
* Hover over links before clicking.
* Use bookmarks or manually type important websites.
* Enable multi-factor authentication.
* Verify financial requests independently.
* Report suspicious emails immediately.
* Treat unexpected attachments as suspicious.
* Do not share passwords or OTPs.
* Do not trust display names or logos alone.
* Do not act simply because an email creates urgency.

---

##  Organisational Security Recommendations

The project recommends a layered approach to phishing defence:

* Enforce SPF, DKIM and DMARC.
* Use DMARC `p=reject` for owned domains.
* Display external-sender warnings.
* Implement executive impersonation protection.
* Block high-risk attachment types.
* Use URL scanning and reputation controls.
* Deploy phishing-resistant MFA such as FIDO2/passkeys.
* Require dual authorisation for sensitive payments.
* Provide a one-click **Report Phishing** function.
* Conduct regular phishing-awareness training.
* Monitor look-alike and typosquatted domains.


##  Safe & Ethical Analysis

This project follows defensive cybersecurity practices.

* No phishing infrastructure was operated.
* No attacks were performed.
* No credentials were intentionally submitted.
* Malicious URLs were defanged.
* Suspicious links were not directly opened.
* Attachments were not executed.
* Personal information was redacted.
* Analysis was performed in an isolated, non-production environment.



##  Project Outcome

The project demonstrates that effective phishing detection requires a combination of:

**Technical Analysis + Threat Intelligence + Risk Scoring + User Awareness**

A major conclusion is that phishing is not only a technical problem. Attackers also exploit human behaviour through urgency, authority, secrecy and trust. Technical controls should therefore be combined with strong security processes and user awareness.


## Learning Outcomes

Through this project, practical experience was gained in:

* Phishing detection
* Email forensics
* Header analysis
* SPF/DKIM/DMARC
* Domain investigation
* URL reputation analysis
* Social-engineering detection
* Business Email Compromise analysis
* Risk assessment
* Security awareness
* Incident-response recommendations

---

##  Author

**Idrisa Haruni Kigaile**

**Future Interns – Cyber Security Task 2 (2026)**

**Project:** Phishing Detection & Awareness

---

##  Disclaimer

This repository is intended strictly for **educational, research and defensive cybersecurity purposes**.

No systems were compromised, no phishing infrastructure was operated or visited, and malicious URLs are intentionally defanged to prevent accidental access. Personal information has been redacted.

---

##  Conclusion

Phishing attacks often succeed when users act before verifying the request.

**Stop. Check. Verify. Report.**

Combining technical security controls with user awareness can significantly improve an organisation's ability to identify and respond to phishing threats.


