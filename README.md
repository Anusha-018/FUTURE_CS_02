# Phishing Email Detection & Awareness Report

## Internship
Future Interns — Cyber Security Track  
Task 2 (2026)

---

## Objective
The goal of this task is to analyze phishing emails and identify security threats using email header analysis and URL inspection tools.

This project focuses on **security awareness and analysis**, not hacking.

---

## Emails Analyzed

### 1. Legitimate Email
- Subject: Call for Paper | AI-SIIS 2026
- Sender: noreply@ieee.org
- Result: SAFE

### 2. Phishing Email
- Subject: Unusual sign-in activity
- Sender: security@microsoft-support-alert.com
- Result: PHISHING

---

## Tools Used

| Tool | Purpose |
|-----|------|
| MXToolbox | Email Header Analysis |
| VirusTotal | URL Reputation Check |
| Gmail | Email sample collection |
| Microsoft Outlook sample | Phishing example |

---

## Analysis Performed

1. Collected email samples
2. Analyzed email headers
3. Checked sender domain
4. Inspected links
5. Classified email risk
6. Created awareness guidelines

---

## Findings

### Legitimate Email Indicators
- SPF: PASS
- DKIM: PASS
- DMARC: PASS
- Official domain (ieee.org)
- Clean URL on VirusTotal

### Phishing Email Indicators
- SPF: FAIL
- DKIM: FAIL
- DMARC: FAIL
- Reply-To mismatch
- Suspicious domain
- Malicious URL detection
- Urgent language

---

## Risk Classification

| Email | Risk Level |
|-----|------|
| IEEE Conference Mail | SAFE |
| Microsoft Alert Mail | PHISHING |

---

## Prevention Guidelines

- Never click unknown links
- Verify sender domain carefully
- Check SPF/DKIM results
- Avoid urgent action emails
- Do not share OTP or passwords
- Use VirusTotal before opening links

---

## Conclusion
The phishing email attempted to impersonate Microsoft and trick users into revealing credentials.  
Header authentication failures and malicious URL detection confirm it as a phishing attack.

This task demonstrates practical SOC analyst skills in identifying phishing threats.

