# 🛡️ Incident Investigation Report: [Retail Breach]

> **Lab:** CyberDefenders: JetBrains &nbsp;|&nbsp; **Type:** Simulated exercise &nbsp;|&nbsp; **Classification:** Confidential (simulated)

| Field | Details |
|---|---|
| **Report ID** | IR-2026-002 |
| **Analyst** | Nidhesh Kewal Solanki |
| **Date** | 15 DEC 2026 |
| **Severity** | Low: [one-line reason] |
| **Status** | Under investigatio |
| **Detected** | [Date/time UTC and how it was detected] |
| **Affected systems** | [Hosts, IPs, applications, versions] |

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope, Evidence and Methodology](#2-scope-evidence-and-methodology)
3. [Incident Timeline](#3-incident-timeline)
4. [Technical Analysis](#4-technical-analysis)
5. [MITRE ATT&CK Mapping](#5-mitre-attck-mapping)
6. [Indicators of Compromise](#6-indicators-of-compromise-iocs)
7. [Impact Assessment](#7-impact-assessment)
8. [Response and Recommendations](#8-response-and-recommendations)
9. [Detection Engineering Ideas](#9-detection-engineering-ideas)
10. [Lessons Learned and Conclusion](#10-lessons-learned-and-conclusion)
11. [Appendix](#appendix)

---

## 1. Executive Summary

[4 to 6 plain-language sentences for a non-technical reader: what happened, how, what was affected, the impact, and what must be done now. No jargon or tool names.]

**Key findings**

- [Finding 1]
- [Finding 2]
- [Finding 3]

---

## 2. Scope, Evidence and Methodology

**Scenario (paraphrased):** [In your own words]

**Objectives:** [What you had to determine]

**Evidence reviewed**

| Evidence | Type | Description |
|---|---|---|
| [file name] | [PCAP / logs / disk image / SIEM] | [What it contained] |

**Tools used**

| Tool | Purpose |
|---|---|
| [Splunk / Wireshark / Volatility / CyberChef] | [What you used it for] |

**Methodology:** [2 to 4 sentences on your approach]

**Assumptions and limitations:** [e.g., only the provided evidence was available]

---

## 3. Incident Timeline

> All times in UTC.

| # | Time (UTC) | Event | Evidence source | Analyst notes |
|---|---|---|---|---|
| 1 | [YYYY-MM-DD HH:MM:SS] | [Recon / first suspicious request] | [ ] | [ ] |
| 2 | [ ] | [Exploitation / initial access] | [ ] | [ ] |
| 3 | [ ] | [Execution] | [ ] | [ ] |
| 4 | [ ] | [Persistence / privilege escalation] | [ ] | [ ] |
| 5 | [ ] | [Lateral movement / data access] | [ ] | [ ] |
| 6 | [ ] | [C2 / exfiltration] | [ ] | [ ] |
| 7 | [ ] | [Detection and response] | [ ] | [ ] |

---

## 4. Technical Analysis

> For each stage answer: **What** did the attacker do? **Where** did I find it? **How** did I find it (query/filter)? **Why** does it matter?

### 4.1 Initial Access

- **What happened:**
- **Vulnerability / weakness (CVE, product, version):**
- **Evidence:**
- **How I found it:**
- **Significance:**

![Figure 1: caption](screenshots/figure1.png)

### 4.2 Execution

- **What happened (commands, processes):**
- **Evidence:**
- **Significance:**

### 4.3 Persistence and Privilege Escalation

- **What happened (accounts, tasks, tokens, services):**
- **Evidence:**
- **Significance:**

### 4.4 Credential Access and Lateral Movement

- **What happened:**
- **Evidence:**
- **Significance:**

### 4.5 Command and Control

- **What happened (protocols, beaconing, destinations):**
- **Evidence:**
- **Significance:**

### 4.6 Collection, Exfiltration and Impact

- **What happened:**
- **Evidence:**
- **Significance:**

---

## 5. MITRE ATT&CK Mapping

| Tactic | Technique | ID | Evidence |
|---|---|---|---|
| Initial Access | Exploit Public-Facing Application | T1190 | [ ] |
| Execution | [ ] | [ ] | [ ] |
| Persistence | [ ] | [ ] | [ ] |
| Credential Access | [ ] | [ ] | [ ] |
| Command and Control | [ ] | [ ] | [ ] |
| Exfiltration | [ ] | [ ] | [ ] |

> Only list techniques you actually observed. Verify IDs at [attack.mitre.org](https://attack.mitre.org).

---

## 6. Indicators of Compromise (IOCs)

> Defang IPs and URLs (e.g., `203[.]0[.]113[.]10`).

| Type | Value | First seen (UTC) | Context |
|---|---|---|---|
| IP address | `[ ]` | [ ] | [Attacker / C2] |
| Domain / URL | `[ ]` | [ ] | [ ] |
| File name / path | `[ ]` | [ ] | [ ] |
| SHA-256 hash | `[ ]` | [ ] | [ ] |
| User account | `[ ]` | [ ] | [Created / abused] |
| User-Agent / command | `[ ]` | [ ] | [ ] |

---

## 7. Impact Assessment

| Area | Assessment |
|---|---|
| **Confidentiality** | [What was exposed] |
| **Integrity** | [What was modified] |
| **Availability** | [Any disruption] |
| **Affected assets** | [Hosts, accounts, services] |
| **Business risk** | [e.g., supply-chain risk] |

---

## 8. Response and Recommendations

### 8.1 Immediate (containment and eradication)

- [ ] Isolate affected hosts
- [ ] Block IOCs at firewall, proxy and DNS
- [ ] Rotate exposed credentials, tokens, keys and secrets
- [ ] Remove persistence; disable rogue accounts
- [ ] Patch / upgrade to version [X]

### 8.2 Short-term (1 to 4 weeks)

- [ ] Hunt for the same IOCs across the environment
- [ ] Audit accounts, permissions and build/pipeline configurations

### 8.3 Long-term

- [ ] Improve patch management and vulnerability scanning
- [ ] Reduce internet exposure of internal dev/build systems
- [ ] Apply network segmentation and least privilege
- [ ] Improve logging and retention

---

## 9. Detection Engineering Ideas

| Detection | Logic / query | Data source | Expected false positives |
|---|---|---|---|
| [Name] | `[SPL / Sigma-style logic]` | [ ] | [ ] |

```spl
// Example: paste your detection query here
```

---

## 10. Lessons Learned and Conclusion

**What went well:** [ ]

**What could be improved:** [ ]

**Skills practiced:** Log analysis, timeline building, IOC extraction, ATT&CK mapping

**Conclusion:** [3 to 4 sentences: the incident, root cause, and the most important next steps.]

---

## Appendix

### A. Screenshots and Evidence

[Figure 1, Figure 2, ... with captions]

### B. Queries and Commands Used

```
[Paste your key searches, filters and commands here]
```

### C. References

- [CVE entry / vendor advisory]
- [MITRE ATT&CK technique pages]

### D. Glossary

| Term | Meaning |
|---|---|
| IOC | Indicator of Compromise |

---

*Prepared by [Your Name] · [LinkedIn] · [Email]*
*This report documents a simulated training exercise. No flag or answer values are included.*
