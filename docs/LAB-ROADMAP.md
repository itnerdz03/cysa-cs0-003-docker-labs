# CySA+ Docker Lab Roadmap

The lab series is organized around progressively harder hands-on cybersecurity investigations.

---

# Phase 1 — Foundations

## Lab 01 — Network Discovery & Service Analysis

**Difficulty:** Guided

Skills:

- Linux network information
- CIDR
- Nmap host discovery
- TCP port scanning
- Service enumeration
- Version detection
- Netcat connectivity testing
- HTTP header analysis
- Redis ACL analysis
- PostgreSQL role analysis
- Authentication vs authorization
- Least privilege
- Network segmentation

Status:

**Complete**

---

## Lab 01B — Network Discovery Practical

**Difficulty:** Independent Practice

Changes from Lab 01:

- Neutral hostnames
- Different IP assignments
- Different services
- Reduced procedural guidance
- Student chooses scan order
- Student identifies findings independently

Status:

**In Development**

---

## Lab 01C — Network Discovery Challenge

**Difficulty:** Challenge / PBQ

Student receives primarily:

- Scenario
- Scope
- Objectives
- Required deliverables

Minimal command guidance.

Status:

**Planned**

---

# Phase 2 — Security Operations

## Lab 02 — Linux Security Log Analysis

Topics:

- auth.log
- syslog
- Failed authentication
- Successful authentication
- grep
- awk
- sort
- uniq
- Timeline analysis

---

## Lab 03 — Web Attack Analysis

Topics:

- HTTP access logs
- HTTP status codes
- Reconnaissance
- Directory enumeration
- Suspicious requests
- Web attack indicators
- Source identification

---

## Lab 04 — DNS Investigation

Topics:

- DNS queries
- DNS logs
- Suspicious domains
- Unusual query patterns
- DNS tunneling indicators

---

## Lab 05 — Network Traffic Analysis

Topics:

- tcpdump
- tshark
- PCAP analysis
- HTTP traffic
- DNS traffic
- TCP sessions
- Suspicious network behavior

---

# Phase 3 — Vulnerability Management

## Lab 06 — Vulnerability Scanning

Topics:

- Scan results
- Service vulnerabilities
- False positives
- Validation

---

## Lab 07 — CVSS & Risk Prioritization

Topics:

- CVSS
- Severity
- Exploitability
- Asset criticality
- Business impact
- Prioritization

---

## Lab 08 — Remediation Validation

Topics:

- Patch validation
- Configuration changes
- Rescanning
- Risk acceptance
- Compensating controls

---

# Phase 4 — Incident Response

## Lab 09 — Credential Attack Investigation

Topics:

- Authentication failures
- Brute force
- Password spraying
- Source analysis
- Account compromise indicators

---

## Lab 10 — Web Attack Investigation

Topics:

- Reconnaissance
- Exploitation attempts
- HTTP logs
- Source IP
- Targeted resources

---

## Lab 11 — Incident Investigation

Topics:

- Scope determination
- Timeline creation
- Evidence collection
- IOC correlation

---

## Lab 12 — Containment and Recovery

Topics:

- Containment
- Eradication
- Recovery
- Lessons learned
- Validation

---

# Phase 5 — Threat Hunting

## Lab 13 — IOC Investigation

Topics:

- IP indicators
- Domain indicators
- Hashes
- URLs
- Log searching

---

## Lab 14 — PCAP Investigation

Topics:

- Network evidence
- TCP streams
- DNS
- HTTP
- Suspicious conversations

---

## Lab 15 — Threat Hunting

Topics:

- Hypothesis-driven hunting
- Behavioral indicators
- Baselines
- Anomalies
- Evidence correlation

---

# Phase 6 — Final Practical

## Lab 16 — SOC Investigation

Student receives multiple evidence sources and determines:

- What happened
- Which systems were affected
- Attack timeline
- Severity
- Appropriate response

---

## Lab 17 — CySA+ PBQ Challenge

Minimal guidance.

Student must determine:

- Appropriate tools
- Investigation order
- Security findings
- Supporting evidence
- Risk
- Remediation

This serves as the capstone assessment for the lab series.

---

# Training Progression

Each major skill should generally follow:

```text
GUIDED
   ↓
PRACTICAL
   ↓
CHALLENGE
```

The goal is not command memorization alone.

The goal is to develop the ability to:

```text
Observe
  ↓
Investigate
  ↓
Correlate Evidence
  ↓
Identify Findings
  ↓
Assess Risk
  ↓
Recommend Action
```
