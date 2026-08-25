# Lab 01 — Network Discovery & Service Analysis
## Instructor Guide / Answer Key

**CompTIA CySA+ CS0-003 Docker Lab Series**

> **SPOILER WARNING**
>
> This document contains the intended lab configuration, credentials, expected discoveries, security findings, answers, and remediation guidance.
>
> Students should complete `STUDENT-GUIDE.md` before reviewing this document.

---

# 1. Lab Overview

Lab 01 introduces students to the basic security analyst workflow for investigating an unfamiliar network segment.

The student begins from a Kali Linux analyst container and must progressively:

1. Identify the local network.
2. Discover active systems.
3. Identify open TCP ports.
4. Enumerate network services.
5. Determine service products and versions.
6. Validate services using application-specific tools.
7. Examine service configurations.
8. Identify security weaknesses.
9. Distinguish observations from confirmed findings.
10. Recommend appropriate remediation.

The environment intentionally contains both normal services and insecure configurations.

The primary teaching objective is:

> Discovery alone does not establish vulnerability. Analysts must gather evidence, validate findings, assess risk, and recommend remediation.

---

# 2. Lab Architecture

The Docker Compose environment contains:

| System | Function | Primary Service |
|---|---|---|
| Kali | Analyst workstation | Security tools |
| Apache | Web server | HTTP |
| Nginx | Web server | HTTP |
| PostgreSQL | Database server | PostgreSQL |
| Redis | Key-value/cache server | Redis |

The systems communicate through an isolated Docker bridge network.

The original guided deployment used the `172.20.0.0` Docker network.

Example topology:

```text
                 Docker Lab Network
                    172.20.0.0
                         |
          +--------------+--------------+
          |              |              |
          |              |              |
       Analyst          Web           Database
        Kali          Servers          Services
          |              |              |
          |         +----+----+     +---+------+
          |         |         |     |          |
          |       Apache    Nginx PostgreSQL  Redis
          |
          +---- Security Investigation
```

---

# 3. Important IP Address Note

During the original guided session, the environment appeared approximately as:

| Address | Role |
|---|---|
| `172.20.0.1` | Docker gateway |
| `172.20.0.2` | Apache web server |
| `172.20.0.3` | PostgreSQL |
| `172.20.0.4` | Kali analyst |
| `172.20.0.5` | Redis |
| `172.20.0.6` | Nginx web server |

These addresses SHOULD NOT be treated as permanent.

Docker may assign different container addresses when the environment is recreated.

Students should therefore perform discovery rather than being given the answers.

This is intentional and reinforces the purpose of the lab.

---

# 4. Expected Initial Network Discovery

The student should first determine the Kali system's network configuration.

Useful commands include:

```bash
ip addr
ip route
hostname -I
```

During the original exercise, Kali reported an address similar to:

```text
172.20.0.4/16
```

and a gateway of:

```text
172.20.0.1
```

Students should understand the following concepts:

```text
IP Address
CIDR Prefix
Network
Default Gateway
```

---

# 5. Host Discovery

Students should perform host discovery using:

```bash
nmap -sn <network>
```

Example:

```bash
nmap -sn 172.20.0.0/24
```

The original exercise discovered six responding addresses:

```text
Docker Gateway
Apache
PostgreSQL
Kali Analyst
Redis
Nginx
```

The exact IP-to-container mapping may change after redeployment.

---

# 6. Host Discovery Teaching Point

Students should understand that:

```bash
nmap -sn
```

primarily answers:

> Which hosts appear to be active?

It does not perform the same analysis as service/version enumeration.

The investigation should progress from broad discovery toward increasingly specific analysis.

---

# 7. Apache Web Server

## Expected Service

```text
TCP/80
HTTP
Apache HTTP Server
```

During the original lab:

```text
Apache/2.4.68
```

was identified.

Students may use:

```bash
nmap -sV <host>
```

and:

```bash
curl -I http://<host>
```

to gather information.

---

# 8. Expected Apache HTTP Response

The student should observe an HTTP response similar to:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.68
Content-Type: text/html
Content-Length: ...
Last-Modified: ...
ETag: ...
Accept-Ranges: bytes
```

Exact values such as:

```text
Date
Content-Length
ETag
Last-Modified
```

may vary.

---

# 9. Apache Teaching Points

Students should recognize:

### HTTP/1.1 200 OK

The HTTP request was successfully processed.

`200 OK` is an HTTP application-layer response.

It should NOT be referred to as a TCP ACK.

---

### Server Header

Example:

```text
Server: Apache/2.4.68
```

This reveals:

```text
Product: Apache
Version: 2.4.68
```

This information can assist analysts with asset identification and vulnerability research.

However:

> Version disclosure by itself does not prove that a vulnerability exists.

---

### Content-Type

Example:

```text
Content-Type: text/html
```

Indicates that the response body contains HTML content.

---

### Content-Length

Example:

```text
Content-Length: 191
```

Indicates that the response body is 191 bytes.

It does NOT indicate a maximum request or upload size.

---

### ETag

ETag means:

```text
Entity Tag
```

It identifies a particular representation/version of a resource and assists with HTTP caching.

---

### Accept-Ranges

Example:

```text
Accept-Ranges: bytes
```

Indicates that the server supports partial resource retrieval using byte ranges.

---

# 10. Apache Expected Finding

There is no intentional major vulnerability associated with the Apache container in Lab 01.

Students should document:

```text
TCP/80 open
HTTP service
Apache detected
Apache version identified
HTTP 200 response
```

but should NOT automatically conclude:

> Apache is vulnerable.

This is an intentional teaching point.

---

# 11. Nginx Web Server

## Expected Service

```text
TCP/80
HTTP
Nginx
```

During the original guided deployment:

```text
nginx/1.31.4
```

was identified.

Students should use:

```bash
nmap -sV <host>
```

and:

```bash
curl -I http://<host>
```

to identify the service.

---

# 12. Expected Nginx HTTP Information

Students should see information similar to:

```text
HTTP/1.1 200 OK
Server: nginx/1.31.4
Content-Type: text/html
Content-Length: ...
Last-Modified: ...
ETag: ...
Accept-Ranges: bytes
Connection: keep-alive
```

---

# 13. Nginx Teaching Points

The student should recognize that Apache and Nginx both:

```text
Listen on TCP/80
Speak HTTP
Return HTTP status codes
Return HTTP headers
Serve web content
```

but are different server products.

This demonstrates why:

```text
Port identification
```

and:

```text
Application identification
```

are not the same thing.

---

# 14. Connection: keep-alive

Students may encounter:

```text
Connection: keep-alive
```

This indicates that the TCP connection may remain available for additional HTTP requests instead of requiring a new connection for every resource request.

This reduces connection overhead.

---

# 15. Nginx Expected Finding

As with Apache, there is no intentional major vulnerability associated with the basic Nginx service in Lab 01.

Students should not report:

> TCP/80 is open; therefore Nginx is vulnerable.

They should document it as an exposed/identified service unless additional evidence demonstrates a weakness.

---

# 16. PostgreSQL Database

## Expected Service

```text
TCP/5432
PostgreSQL
```

During the original guided exercise, PostgreSQL identified itself as version:

```text
17.11
```

The exact build/platform string may contain additional operating-environment information.

Students should avoid claiming an exact host operating system unless the available evidence establishes it.

---

# 17. PostgreSQL Network Connectivity

Students can test network reachability using:

```bash
nc -vz <host> 5432
```

A successful result demonstrates:

> TCP/5432 is reachable from the analyst workstation.

It does NOT demonstrate successful database authentication.

This distinction should be reinforced.

---

# 18. PostgreSQL Authentication Test

Students may attempt:

```bash
psql -h <host> -U postgres
```

The database should require authentication.

This demonstrates that PostgreSQL is not configured like the intentionally unauthenticated Redis service.

Students should cancel unauthorized/unknown credential attempts rather than repeatedly guessing passwords.

---

# 19. PostgreSQL Lab Credentials

For the guided training exercise:

```text
Database: labdb
Username: labuser
Password: CysaLab123!
```

These credentials are intentionally part of the training environment.

They must NEVER be reused for real systems.

If this project is published publicly, these credentials are not secrets because they exist solely for an isolated disposable training lab.

---

# 20. PostgreSQL Connection

Students can authenticate using:

```bash
psql -h <host> -U labuser -d labdb
```

When prompted:

```text
Password for user labuser:
```

enter:

```text
CysaLab123!
```

---

# 21. PostgreSQL Enumeration Commands

Once authenticated:

## Determine Version

```sql
SELECT version();
```

Expected major finding from the original environment:

```text
PostgreSQL 17.11
```

---

## Determine Current User

```sql
SELECT current_user;
```

Expected:

```text
labuser
```

---

## Determine Current Database

```sql
SELECT current_database();
```

Expected:

```text
labdb
```

---

## List Databases

```text
\l
```

---

## List Roles

```text
\du
```

This command is particularly important for the security assessment.

---

# 22. Intended PostgreSQL Vulnerability / Misconfiguration

The `labuser` training account is intentionally configured with excessive privileges.

The student should discover privileges including:

```text
Superuser
Create role
Create DB
Replication
Bypass RLS
```

This represents a significant:

> Principle of Least Privilege violation.

---

# 23. PostgreSQL Privilege Interpretation

## Superuser

Provides extremely broad administrative privileges within PostgreSQL.

A normal application account generally should not be a PostgreSQL Superuser.

---

## Create Role

Allows creation and management of PostgreSQL roles.

A normal application account usually does not require this capability.

---

## Create DB

Allows the user to create databases.

This should only be granted where required.

---

## Replication

Allows replication-related functionality.

Application accounts normally do not require this privilege unless replication is specifically part of their function.

---

## Bypass RLS

Allows the account to bypass:

```text
Row-Level Security
```

This can defeat security policies designed to limit access to particular database rows.

---

# 24. PostgreSQL Security Finding

Suggested finding title:

> **Excessive PostgreSQL Account Privileges**

Example analyst wording:

> The PostgreSQL `labuser` account successfully authenticates to the `labdb` database but possesses administrative privileges substantially beyond those expected for an application-style account, including Superuser, Create Role, Create Database, Replication, and Bypass RLS capabilities.

---

# 25. PostgreSQL Risk

If credentials for this account were compromised, an attacker could potentially gain extensive control over the PostgreSQL environment.

The excessive privileges increase the potential impact of credential compromise.

Relevant concepts:

- Least privilege
- Privileged account management
- Authorization
- Access control
- Defense in depth

---

# 26. PostgreSQL Network Segmentation Observation

The Kali analyst workstation can communicate directly with:

```text
TCP/5432
```

on the PostgreSQL system.

This should prompt the student to ask:

> Should this network segment be permitted to communicate directly with the database tier?

This should initially be described as:

```text
Database service reachable from analyst segment
```

Whether this constitutes a confirmed vulnerability depends on the intended network architecture and security policy.

A preferred architecture might resemble:

```text
User Network --------X--------> PostgreSQL

Guest Network -------X--------> PostgreSQL

Internet ------------X--------> PostgreSQL

Application Server --5432-----> PostgreSQL
```

---

# 27. PostgreSQL Remediation

Expected recommendations include:

- Remove Superuser privileges from application accounts.
- Remove unnecessary Create Role permissions.
- Remove unnecessary Create Database permissions.
- Remove unnecessary Replication privileges.
- Remove Bypass RLS unless specifically required.
- Create application-specific roles.
- Apply least privilege.
- Use strong authentication.
- Restrict TCP/5432 using network controls.
- Allow database connectivity only from systems requiring access.
- Regularly audit database accounts and privileges.
- Monitor privileged database activity.

---

# 28. Redis Server

## Expected Service

```text
TCP/6379
Redis
```

During the original guided exercise:

```text
Redis key-value store 8.10.1
```

was detected.

---

# 29. Redis Discovery

Students may use:

```bash
nmap -p- <host>
```

to identify TCP/6379 if necessary.

Then:

```bash
nmap -sV -p 6379 <host>
```

to perform targeted service/version detection.

Expected result:

```text
6379/tcp open redis
Redis key-value store 8.10.1
```

---

# 30. Redis Connectivity Validation

Students should use:

```bash
redis-cli -h <host> ping
```

Expected response:

```text
PONG
```

This establishes application-layer communication with Redis.

---

# 31. Redis Server Information

Students may use:

```bash
redis-cli -h <host> INFO server
```

The original exercise exposed information including:

```text
redis_version:8.10.1
redis_mode:standalone
arch_bits:64
tcp_port:6379
```

The listener configuration also indicated broad interface binding.

Students should treat detailed server information as evidence and avoid making unsupported claims about the underlying host.

---

# 32. Redis Current User

Students should use:

```bash
redis-cli -h <host> ACL WHOAMI
```

Expected result:

```text
default
```

---

# 33. Redis Default User ACL

Students should use:

```bash
redis-cli -h <host> ACL GETUSER default
```

Important expected characteristics include:

```text
on
nopass
~*
+@all
```

---

# 34. Redis ACL Interpretation

## on

The default Redis account is enabled.

---

## nopass

The account does not require password authentication.

---

## ~*

The account has access to all key patterns.

---

## +@all

The account can execute all command categories.

---

# 35. Intended Redis Security Finding

Suggested title:

> **Unauthenticated and Overly Permissive Redis Access**

Evidence:

```text
TCP/6379 reachable
Redis responds to PING
No credentials supplied
Current user = default
default user enabled
nopass configured
all key patterns accessible
all command categories permitted
```

---

# 36. Redis Security Analysis

The student should conclude that the Redis configuration demonstrates multiple security-control weaknesses.

## Authentication

Weak/missing.

The analyst can interact with Redis without supplying credentials.

## Authorization

Overly permissive.

The default user has broad access.

## Least Privilege

Violated.

The account possesses substantially more capability than a restricted application account would normally require.

## Network Exposure

Redis is reachable from the analyst network.

This should prompt investigation of segmentation requirements.

---

# 37. Redis Risk

If an unauthorized system can reach Redis, the absence of meaningful authentication combined with excessive permissions could allow unauthorized access to application data or Redis functionality.

Students should NOT claim:

> The Redis server has been compromised.

No evidence of compromise was collected.

The correct conclusion is:

> The Redis configuration permits unauthorized/unauthenticated access with excessive privileges.

---

# 38. Redis Remediation

Expected recommendations include:

- Require authentication.
- Disable or restrict the default user.
- Create application-specific Redis users.
- Apply least-privilege ACLs.
- Restrict accessible key patterns.
- Restrict permitted commands.
- Restrict TCP/6379 using firewall/network ACL controls.
- Permit access only from required application systems.
- Periodically audit Redis ACL configuration.
- Monitor Redis authentication and administrative activity.

---

# 39. Primary Lab Security Findings

Lab 01 intentionally contains two major findings.

## Finding 1

```text
Redis — Inadequate Authentication and Excessive Authorization
```

Primary concepts:

```text
Authentication
Authorization
Least Privilege
Access Control
Network Segmentation
```

---

## Finding 2

```text
PostgreSQL — Excessive Account Privileges
```

Primary concepts:

```text
Authorization
Least Privilege
Privileged Account Management
Network Segmentation
```

---

# 40. Expected Asset Summary

The student should eventually produce an inventory similar to:

| Asset | Service | Port | Assessment |
|---|---|---:|---|
| Apache server | Apache HTTP | 80/tcp | Service identified; no confirmed major vulnerability |
| PostgreSQL server | PostgreSQL | 5432/tcp | Excessive account privileges |
| Redis server | Redis | 6379/tcp | Missing authentication and excessive authorization |
| Nginx server | Nginx HTTP | 80/tcp | Service identified; no confirmed major vulnerability |
| Kali | Analyst workstation | N/A | Investigation platform |
| Docker gateway | Network gateway | N/A | Infrastructure |

Addresses should be discovered dynamically.

---

# 41. Expected Student Summary

A good student summary should resemble:

> Network discovery identified two HTTP servers, a PostgreSQL database server, and a Redis key-value server in addition to the analyst workstation and Docker gateway.
>
> Apache and Nginx responded successfully over HTTP and disclosed their server products and versions. No major vulnerability was confirmed solely from their exposure.
>
> PostgreSQL required authentication, but the supplied `labuser` account possessed excessive administrative privileges, violating the principle of least privilege.
>
> Redis permitted interaction without supplied credentials through the enabled default account, which had broad key and command permissions. This represents inadequate authentication and excessive authorization.
>
> Backend database services were reachable from the analyst network, which should prompt review of network segmentation and access-control requirements.

---

# 42. Authentication vs Authorization

This distinction should be reinforced throughout the exercise.

## Authentication

> Who are you?

Examples:

```text
Username
Password
Certificate
Token
MFA
```

---

## Authorization

> What are you allowed to do?

Examples:

```text
Read
Write
Delete
Create users
Create databases
Execute administrative commands
```

---

# 43. Lab Comparison

## PostgreSQL

```text
Authentication Required: YES
Authorization Restricted: NO
```

The security problem is primarily excessive authorization.

## Redis

```text
Authentication Required: NO
Authorization Restricted: NO
```

The security problem involves both authentication and authorization.

---

# 44. Least Privilege

Students should be able to explain:

> Users, applications, and services should receive only the access necessary to perform their intended functions.

Examples from Lab 01:

```text
PostgreSQL labuser
        |
        +-- Superuser        X
        +-- Create Role      X
        +-- Create DB        X
        +-- Replication      X
        +-- Bypass RLS       X
```

and:

```text
Redis default
        |
        +-- No password      X
        +-- All keys         X
        +-- All commands     X
```

---

# 45. Network Segmentation

The student should understand that authentication does not replace segmentation.

Even a password-protected database may not need to be reachable from:

```text
User networks
Guest networks
Analyst workstations
Internet-facing networks
```

A defense-in-depth approach might require:

```text
Application Server
       |
       | Required DB port
       v
Database Server
```

while denying unnecessary sources.

---

# 46. Defense in Depth

Expected controls may include:

```text
Network segmentation
        +
Firewall rules
        +
Authentication
        +
Least privilege
        +
Secure configuration
        +
Patching
        +
Logging
        +
Monitoring
```

Students should understand that no single control should carry the entire security burden.

---

# 47. Open Port vs Vulnerability

One of the most important Lab 01 lessons:

```text
OPEN PORT != VULNERABILITY
```

Examples:

```text
80/tcp open
```

does not prove Apache or Nginx is vulnerable.

Likewise:

```text
5432/tcp open
```

does not automatically prove PostgreSQL is vulnerable.

The analyst must continue investigating.

---

# 48. Progressive Enumeration

The lab demonstrates the following progression:

```text
Unknown Host
     |
     v
Host Is Alive
     |
     v
Port Is Open
     |
     v
Service Identified
     |
     v
Version Identified
     |
     v
Application Interaction
     |
     v
Configuration Assessment
     |
     v
Security Finding
```

Each stage increases the analyst's confidence and understanding.

---

# 49. Evidence vs Conclusion

Students should distinguish between evidence and conclusions.

Example:

## Evidence

```text
6379/tcp open
```

This supports:

> A TCP service is reachable.

It does NOT support:

> Redis has been compromised.

---

Additional evidence:

```text
Redis responds to PING without credentials.
```

Additional evidence:

```text
default
on
nopass
~*
+@all
```

Now the analyst can support:

> Redis permits unauthenticated interaction through an overly permissive default account.

---

# 50. Nmap Commands Expected

Students should become comfortable with:

```bash
nmap -sn <network>
```

Host discovery.

```bash
nmap <host>
```

Common TCP port scan.

```bash
nmap -sV <host>
```

Service/version detection.

```bash
nmap -p <port> <host>
```

Specific port.

```bash
nmap -p- <host>
```

All TCP ports.

```bash
nmap -sV -p <port> <host>
```

Targeted service/version enumeration.

---

# 51. Application Tools Introduced

## Netcat

```bash
nc -vz <host> <port>
```

Used for basic TCP reachability validation.

---

## Curl

```bash
curl -I http://<host>
```

Used for HTTP response/header analysis.

---

## Redis CLI

```bash
redis-cli
```

Used for Redis interaction and configuration assessment.

---

## PostgreSQL Client

```bash
psql
```

Used for PostgreSQL authentication and database/role enumeration.

---

# 52. Suggested Finding Severity

For educational purposes:

| Finding | Suggested Severity |
|---|---|
| Redis unauthenticated excessive access | High |
| PostgreSQL excessive privileges | High |
| Database reachable from analyst network | Requires architecture/context |
| Apache TCP/80 exposure | Informational |
| Nginx TCP/80 exposure | Informational |
| Server version disclosure | Informational / contextual |

Severity in real environments should be based on actual organizational risk, exposure, asset value, exploitability, and existing controls.

---

# 53. Suggested Grading Rubric

A possible scoring model:

| Area | Points |
|---|---:|
| Network identification | 10 |
| Host discovery | 10 |
| Port discovery | 10 |
| Service/version enumeration | 15 |
| HTTP analysis | 10 |
| Redis assessment | 15 |
| PostgreSQL assessment | 15 |
| Security findings | 5 |
| Remediation | 5 |
| Analyst report quality | 5 |
| **Total** | **100** |

---

# 54. Example Performance Levels

## 90–100 — Excellent

Student independently discovers the environment, correctly identifies services, distinguishes exposure from vulnerability, identifies both intentional security findings, explains the associated security principles, and recommends appropriate remediation.

## 80–89 — Good

Student identifies most assets and both primary findings but requires minor assistance with interpretation or remediation.

## 70–79 — Developing

Student completes discovery but struggles to transition from service identification to configuration/security analysis.

## Below 70 — Needs Additional Practice

Student requires substantial assistance with network discovery, service enumeration, or interpreting security findings.

---

# 55. Common Student Mistakes

## Mistake

> Port 80 is open, so the web server is vulnerable.

Correction:

An open port demonstrates exposure, not necessarily vulnerability.

---

## Mistake

> Netcat connected, so I logged into PostgreSQL.

Correction:

Netcat demonstrated TCP reachability only.

---

## Mistake

> HTTP 200 is an ACK.

Correction:

`200 OK` is an HTTP status response.

ACK is a TCP flag.

---

## Mistake

> PostgreSQL has no security because I can reach TCP/5432.

Correction:

PostgreSQL requires authentication in this lab.

The confirmed weakness is excessive account authorization.

---

## Mistake

> Redis is compromised.

Correction:

The lab demonstrates insecure configuration and unauthorized-access potential, not evidence of an actual compromise.

---

# 56. Instructor Discussion Questions

Ask students:

1. Why is an open port not automatically a vulnerability?

2. What is the difference between authentication and authorization?

3. Why is `labuser` dangerous even though PostgreSQL requires a password?

4. Why is Redis more concerning than the PostgreSQL authentication configuration?

5. Why might a database still need network segmentation even with strong authentication?

6. What evidence would be required before claiming a system had actually been compromised?

7. Why should analysts corroborate findings using multiple tools?

8. What is the principle of least privilege?

9. What is defense in depth?

10. How would the impact change if these services were directly exposed to the Internet?

---

# 57. Instructor Knowledge Check Answers

## Question 1

An open port proves a service is reachable. It does not establish that the service contains an exploitable weakness.

## Question 2

Authentication establishes identity.

Authorization determines permitted actions.

## Question 3

The PostgreSQL account possesses excessive administrative privileges. If its credentials were compromised, the attacker could inherit those privileges.

## Question 4

Redis permits interaction without supplied credentials and provides broad authorization to the default account.

## Question 5

Segmentation limits which systems can even attempt to communicate with the database and provides another layer of defense.

## Question 6

Evidence could include unauthorized logins, malicious commands, changed data, suspicious processes, logs, network indicators, persistence mechanisms, or other indicators of compromise.

## Question 7

Corroboration increases confidence and helps reduce false conclusions.

## Question 8

Grant only the permissions required to perform an intended function.

## Question 9

Use multiple complementary security controls so failure of one control does not necessarily result in complete compromise.

## Question 10

Internet exposure could significantly increase attack likelihood and overall risk.

---

# 58. Lab Reset Procedure

Stop the environment:

```bash
docker compose down
```

Recreate it:

```bash
docker compose up -d
```

Check status:

```bash
docker compose ps
```

Enter Kali:

```bash
docker exec -it cysa-lab01-kali bash
```

The exact container addresses may change after recreation.

Students should rediscover them.

---

# 59. Resource Conservation

When Lab 01 is not being used:

```bash
docker compose down
```

This removes the running containers and Compose network.

The configuration remains stored in:

```text
compose.yaml
```

Docker images may remain cached on disk but do not consume active CPU or RAM while containers are stopped.

---

# 60. Lab Preservation

Lab 01 should now be treated as the permanent:

```text
GUIDED NETWORK DISCOVERY LAB
```

Do not modify Lab 01 to create future exercises.

Instead create separate environments:

```text
Lab 01   Guided Network Discovery
Lab 01B  Network Discovery Practical
Lab 01C  Network Discovery Challenge
```

This preserves the original teaching environment for future students.

---

# 61. Planned Learning Progression

## Lab 01

Guided.

Instructor explains commands and concepts.

## Lab 01B

Practical.

Student receives a command reference but decides what tools and commands to use.

Hostnames should not reveal system functions.

## Lab 01C

Challenge / PBQ style.

Student receives primarily:

- Scenario
- Scope
- Objectives
- Required deliverables

Minimal procedural guidance should be provided.

---

# 62. Future CySA+ Lab Series

The broader project can expand into:

```text
FOUNDATIONS

01   Network Discovery — Guided
01B  Network Discovery — Practical
01C  Network Discovery — Challenge

SECURITY OPERATIONS

02   Security Log Analysis
03   Web Attack Analysis
04   DNS Investigation
05   Network Traffic Analysis

VULNERABILITY MANAGEMENT

06   Vulnerability Scanning
07   CVSS and Prioritization
08   Remediation Validation

INCIDENT RESPONSE

09   Credential Attack Investigation
10   Web Attack Investigation
11   Incident Investigation
12   Containment and Recovery

THREAT HUNTING

13   IOC Investigation
14   PCAP Investigation
15   Threat Hunting

FINAL PRACTICAL

16   SOC Investigation
17   CySA+ PBQ Challenge
```

---

# 63. Instructor Final Takeaways

Students completing Lab 01 should understand:

1. How to identify their local network.

2. How to discover active systems.

3. How to identify open TCP ports.

4. How to perform service/version enumeration.

5. Why an open port is not automatically a vulnerability.

6. How application-specific tools provide deeper evidence.

7. How to analyze basic HTTP response headers.

8. The difference between authentication and authorization.

9. How excessive privileges violate least privilege.

10. Why network segmentation matters.

11. Why security conclusions must be supported by evidence.

12. How to recommend remediation based on the underlying control failure.

---

# Lab 01 Status

**Lab:** Network Discovery & Service Analysis  
**Level:** Guided  
**Platform:** Docker Compose  
**Analyst:** Kali Linux  
**CySA+ Track:** CS0-003  
**Status:** COMPLETE / PRESERVED
