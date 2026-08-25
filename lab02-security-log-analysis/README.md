# Lab 02 - Linux Security Log Analysis

## CompTIA CySA+ CS0-003 Docker Lab

Lab 02 introduces security log analysis and event correlation using a simulated Linux SSH authentication incident.

The student assumes the role of a SOC analyst investigating authentication activity collected from a Linux server.

---

## Objectives

By completing this lab, students should be able to:

- Analyze Linux authentication logs
- Identify failed and successful SSH authentication events
- Identify targeted user accounts
- Identify source IP addresses
- Distinguish valid and invalid account attempts
- Correlate failed authentication with successful authentication
- Analyze post-authentication activity
- Build an incident timeline
- Identify suspicious privileged activity
- Use Linux command-line tools for log analysis
- Develop incident-response recommendations

---

## CySA+ Skills Practiced

This lab reinforces concepts associated with:

- Security operations
- Log analysis
- Event correlation
- Indicators of compromise
- Authentication analysis
- Account compromise
- Incident investigation
- Incident response
- Least privilege
- Credential security
- Evidence analysis

---

## Scenario

A SIEM alert has identified unusual SSH authentication activity against a Linux server named:

`srv-linux01`

The analyst has been provided an authentication log for investigation.

The analyst must determine:

1. What systems generated authentication failures
2. Which accounts were targeted
3. Whether authentication eventually succeeded
4. Whether successful authentication correlates with previous failures
5. What occurred after authentication
6. Whether the evidence indicates possible account compromise

---

## Environment

The lab uses a Kali Linux Docker container as the analyst workstation.

Evidence is automatically generated when the environment starts.

Evidence location:

`/evidence/auth.log`

---

## Start the Lab

From this directory:

```bash
docker compose up -d
