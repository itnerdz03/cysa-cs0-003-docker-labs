# Lab 01 — Network Discovery & Service Analysis
## Student Guide

### Scenario

You are a cybersecurity analyst assigned to investigate a newly connected network segment.

Asset documentation is incomplete.

Your objectives are to:

1. Determine your network configuration.
2. Discover active systems.
3. Identify exposed TCP services.
4. Determine service products and versions where possible.
5. Validate application connectivity.
6. Investigate service configurations.
7. Identify security weaknesses.
8. Recommend remediation.

---

## Exercise 1 — Analyst Workstation

Enter the Kali analyst container.

Determine:

- IP address
- CIDR prefix
- Network address
- Default gateway

Document your findings.

---

## Exercise 2 — Host Discovery

Identify active hosts on the local lab network.

Document:

| IP Address | Host Up? | Initial Notes |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

Determine which system is your analyst workstation.

---

## Exercise 3 — Port Discovery

Perform TCP port discovery against the identified systems.

Document:

| Host | Open Port | Protocol | Suspected Service |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

If the default scan does not identify an expected service, determine how you could perform a more comprehensive TCP scan.

---

## Exercise 4 — Service Enumeration

Attempt to determine the products and versions associated with discovered services.

Document:

| Host | Port | Product | Version |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### Question

Why is identifying an open port different from identifying the application listening on that port?

---

## Exercise 5 — HTTP Analysis

Investigate discovered HTTP services.

Identify:

- HTTP response status
- Server software
- Server version
- Content type
- Content length
- ETag
- Other interesting headers

### Questions

What does HTTP `200 OK` indicate?

Why could software/version disclosure be useful to a security analyst?

---

## Exercise 6 — Redis Assessment

If Redis is discovered:

1. Determine whether the service responds.
2. Determine whether authentication is required.
3. Determine the active Redis user.
4. Examine the user's ACL configuration.

Consider:

- Authentication
- Authorization
- Least privilege
- Network exposure

Document any confirmed security findings.

---

## Exercise 7 — PostgreSQL Assessment

If PostgreSQL is discovered:

1. Verify network connectivity.
2. Determine whether authentication is required.
3. Authenticate using credentials provided for the training environment.
4. Determine the PostgreSQL version.
5. Determine the current user.
6. Determine the current database.
7. Examine database roles.

Consider whether the authenticated account has more privileges than required.

---

# Final Assessment

Prepare a short analyst report containing:

## Asset Inventory

What systems and services were discovered?

## Findings

What security weaknesses were confirmed?

## Evidence

What evidence supports each finding?

## Risk

Why does each finding matter?

## Remediation

What controls would you recommend?

---

# Key Concepts

Explain the difference between:

- An exposed service
- A misconfiguration
- A vulnerability
- Risk

Also explain:

**Authentication:** Who are you?

**Authorization:** What are you allowed to do?

**Least Privilege:** Users and services should receive only the permissions required to perform their intended function.
