# Lab 02 Student Guide
## Linux Security Log Analysis

### Scenario

You are a SOC analyst investigating unusual SSH authentication activity against `srv-linux01`.

The SIEM has generated an alert, but the alert alone does not establish whether a compromise occurred.

Your task is to analyze the supplied authentication evidence and determine what happened.

---

## Investigation Questions

Determine:

1. How many failed authentication attempts occurred?
2. Which accounts were targeted?
3. Which source IP addresses generated failures?
4. Which accounts successfully authenticated?
5. Which source addresses generated successful authentication?
6. Did any source generate failures followed by successful authentication?
7. What occurred after suspicious authentication?
8. Was privileged access used?
9. What sensitive resources were accessed?
10. What remediation actions would you recommend?

---

## Access the Analyst Workstation

Start the environment:

```bash
docker compose up -d
