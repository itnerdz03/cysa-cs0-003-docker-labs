# Lab 02 Instructor Guide
## Linux Security Log Analysis

## Purpose

This lab teaches students to analyze Linux authentication evidence and correlate multiple events into an incident timeline.

The intended learning outcome is not simply command-line proficiency. Students should learn how individual security events become meaningful when correlated.

---

## Expected Findings

### Total Failed Authentication Attempts

12

### Failed Sources

- 203.0.113.77 - 5
- 198.51.100.24 - 5
- 192.0.2.91 - 2

### Targeted Accounts

- jsmith - 5
- guest - 2
- admin - 1
- administrator - 1
- test - 1
- oracle - 1
- postgres - 1

---

## Successful Authentication

Successful accounts include:

- jsmith
- backupsvc
- mbrown

Successful source addresses include:

- 10.20.30.41
- 10.20.30.15
- 198.51.100.24
- 10.20.30.52

---

# Primary Incident

The most significant activity originates from:

`198.51.100.24`

and targets:

`jsmith`

Timeline:

```text
08:31:42  Failed authentication
08:31:44  Failed authentication
08:31:47  Failed authentication
08:31:51  Failed authentication
08:31:55  Failed authentication

08:32:02  Successful authentication

08:33:17  sudo cat /etc/shadow

08:34:09  sudo find /home -type f

08:36:44  SSH session closed
