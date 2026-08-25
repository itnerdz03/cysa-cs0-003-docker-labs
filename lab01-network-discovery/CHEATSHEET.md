# Lab 01 — Network Discovery & Service Analysis
## Command & Study Cheat Sheet

CompTIA CySA+ CS0-003 Docker Lab Series

---

# 1. Linux Network Information

## Display Network Interfaces

```bash
ip addr
```

Purpose:

Displays network interfaces, IP addresses, subnet prefixes, and interface status.

Look for information such as:

```text
inet 172.20.0.4/16
```

This means:

- IP Address: `172.20.0.4`
- CIDR Prefix: `/16`

---

## Display Routing Table

```bash
ip route
```

Purpose:

Displays routes known by the Linux system.

Useful for identifying:

- Default gateway
- Local network
- Network interfaces

Example:

```text
default via 172.20.0.1 dev eth0
```

This indicates that the default gateway is:

```text
172.20.0.1
```

---

## Display Assigned IP Addresses

```bash
hostname -I
```

Purpose:

Quickly displays IP addresses assigned to the system.

---

# 2. CIDR Quick Reference

CIDR notation describes the size of an IP network.

Examples:

| CIDR | Subnet Mask | Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |

Example:

```text
172.20.0.4/16
```

means the system belongs to the `/16` network containing that address.

---

# 3. Nmap — Network Mapper

Nmap is used for network discovery, port scanning, service enumeration, and other network-security assessments.

---

## Host Discovery

```bash
nmap -sn <network>
```

Example:

```bash
nmap -sn 172.20.0.0/24
```

Purpose:

Discover active hosts without performing the normal TCP port scan.

Think:

```text
-sn = Host Discovery
```

Question being answered:

> What systems are alive on this network?

---

## Basic TCP Port Scan

```bash
nmap <target>
```

Example:

```bash
nmap 172.20.0.2
```

Purpose:

Scans Nmap's commonly selected TCP ports.

Question being answered:

> What common TCP ports are open on this host?

---

## Service and Version Detection

```bash
nmap -sV <target>
```

Example:

```bash
nmap -sV 172.20.0.2
```

Purpose:

Attempts to determine:

- Service
- Product
- Application version

Think:

```text
-sV = Service Version Detection
```

Example result:

```text
80/tcp open http Apache httpd 2.4.68
```

This provides more information than simply:

```text
80/tcp open
```

---

## Scan a Specific Port

```bash
nmap -p <port> <target>
```

Example:

```bash
nmap -p 6379 172.20.0.5
```

Think:

```text
-p = Port
```

Question being answered:

> What is the state of this particular TCP port?

---

## Scan Multiple Specific Ports

```bash
nmap -p 22,80,443 <target>
```

Example:

```bash
nmap -p 22,80,443 10.10.10.25
```

---

## Scan All TCP Ports

```bash
nmap -p- <target>
```

Example:

```bash
nmap -p- 172.20.0.5
```

Purpose:

Scans TCP ports:

```text
1 through 65535
```

Think:

```text
-p- = All TCP Ports
```

If Nmap reports:

```text
Not shown: 65534 closed tcp ports
6379/tcp open redis
```

that means:

```text
65535 total TCP ports scanned

65534 closed
    1 open
```

---

## Targeted Service Detection

Combine specific-port scanning with version detection:

```bash
nmap -sV -p <port> <target>
```

Example:

```bash
nmap -sV -p 6379 172.20.0.5
```

Question being answered:

> What application and version are listening on this particular port?

---

# 4. Understanding Nmap Port States

## OPEN

```text
open
```

A service/application is accepting connections on the port.

IMPORTANT:

An open port is NOT automatically a vulnerability.

---

## CLOSED

```text
closed
```

The host is reachable, but no application is currently accepting connections on that port.

---

## FILTERED

```text
filtered
```

Nmap cannot determine whether the port is open because traffic may be blocked by something such as:

- Firewall
- Network ACL
- Packet filtering device

---

# 5. Netcat

Netcat can be used to test basic TCP connectivity.

Command:

```bash
nc -vz <host> <port>
```

Example:

```bash
nc -vz 172.20.0.3 5432
```

Options:

```text
-v = Verbose
-z = Zero-I/O scanning mode
```

A successful connection demonstrates:

> The target TCP port is reachable and accepts a TCP connection.

It does NOT prove:

- Successful authentication
- Authorization
- Application security
- Lack of vulnerabilities

Example:

```text
Kali
  |
  | TCP connection
  v
172.20.0.3:5432
  |
  +-- Connection succeeds
```

This establishes network reachability.

---

# 6. HTTP Analysis with Curl

Curl allows interaction with HTTP and other application protocols.

---

## Retrieve HTTP Headers

```bash
curl -I http://<host>
```

Example:

```bash
curl -I http://172.20.0.2
```

Think:

```text
-I = Retrieve HTTP response headers
```

---

# 7. HTTP Status Code Families

| Range | Category |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client/request error |
| 5xx | Server error |

---

## Important HTTP Status Codes

| Code | Meaning |
|---:|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found / Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

## HTTP 200 OK

Example:

```text
HTTP/1.1 200 OK
```

Means:

> The HTTP server successfully processed the request.

IMPORTANT:

`200 OK` is an HTTP application-layer response.

It is NOT the same thing as a TCP ACK.

---

# 8. Important HTTP Headers

## Server

Example:

```text
Server: Apache/2.4.68
```

or:

```text
Server: nginx/1.31.4
```

Identifies the web-server software and potentially its version.

From a security perspective, detailed version disclosure can provide useful reconnaissance information.

---

## Date

Example:

```text
Date: ...
```

Indicates when the HTTP response was generated.

---

## Last-Modified

Example:

```text
Last-Modified: ...
```

Indicates when the requested resource was reportedly last modified.

This refers to the resource, not necessarily the server itself.

---

## ETag

Example:

```text
ETag: "bf-642fce432f300"
```

ETag means:

```text
Entity Tag
```

It identifies a particular representation/version of a web resource.

ETags are commonly used for caching.

If a browser already possesses the current version of a resource, the server may respond with:

```text
304 Not Modified
```

instead of sending the entire resource again.

---

## Content-Type

Example:

```text
Content-Type: text/html
```

Describes the type of data contained in the HTTP response.

Examples:

```text
text/html
text/plain
application/json
application/pdf
image/png
image/jpeg
```

---

## Content-Length

Example:

```text
Content-Length: 191
```

Means:

> The HTTP response body is 191 bytes long.

It does NOT indicate the maximum request or upload size.

---

## Accept-Ranges

Example:

```text
Accept-Ranges: bytes
```

Means:

> The server supports retrieving portions of a resource using byte ranges.

Useful for:

- Resuming downloads
- Streaming
- Large-file retrieval

---

## Connection: keep-alive

Example:

```text
Connection: keep-alive
```

Allows an existing TCP connection to remain available for additional HTTP requests.

Without persistent connections:

```text
Connect
Request
Response
Disconnect

Connect
Request
Response
Disconnect
```

With keep-alive:

```text
Connect

Request
Response

Request
Response

Request
Response

Disconnect
```

This reduces connection overhead.

---

# 9. Redis

Redis stands for:

```text
Remote Dictionary Server
```

Redis is an in-memory key-value data store commonly used for:

- Caching
- Sessions
- Queues
- Fast application data
- Key/value storage

Default TCP port:

```text
6379/tcp
```

---

## Test Redis Communication

```bash
redis-cli -h <host> ping
```

Example:

```bash
redis-cli -h 172.20.0.5 ping
```

Expected response:

```text
PONG
```

This proves application-layer communication with Redis.

---

## Retrieve Redis Server Information

```bash
redis-cli -h <host> INFO server
```

Possible information includes:

- Redis version
- Operating environment
- Architecture
- TCP port
- Uptime
- Operating mode
- Listener configuration

---

## Determine Current Redis User

```bash
redis-cli -h <host> ACL WHOAMI
```

Example response:

```text
default
```

---

## Examine Redis User ACL

```bash
redis-cli -h <host> ACL GETUSER default
```

Important ACL entries:

### on

```text
on
```

Means:

> The user account is enabled.

---

### nopass

```text
nopass
```

Means:

> Password authentication is not required for the account.

---

### ~*

```text
~*
```

Means:

> The account can access keys matching all key names.

`*` is a wildcard.

---

### +@all

```text
+@all
```

Breakdown:

```text
+     Allow
@     Command category
all   All categories
```

Meaning:

> The account can execute all command categories.

---

# 10. Redis Security Analysis

A configuration containing:

```text
default
on
nopass
~*
+@all
```

should raise significant security concerns.

It indicates:

```text
Default account enabled
        +
No password required
        +
All key patterns accessible
        +
All command categories permitted
```

Relevant CySA+ concepts:

- Authentication
- Authorization
- Least privilege
- Access control
- Network segmentation
- Attack surface reduction
- Defense in depth

---

# 11. PostgreSQL

PostgreSQL is a relational database management system.

Default TCP port:

```text
5432/tcp
```

---

## Test PostgreSQL Network Reachability

```bash
nc -vz <host> 5432
```

Example:

```bash
nc -vz 172.20.0.3 5432
```

This confirms TCP connectivity.

---

## Connect to PostgreSQL

```bash
psql -h <host> -U <username> -d <database>
```

Example structure:

```bash
psql -h 172.20.0.3 -U labuser -d labdb
```

Options:

```text
-h = Host
-U = User
-d = Database
```

---

# 12. PostgreSQL Enumeration

Once authenticated:

## Determine PostgreSQL Version

```sql
SELECT version();
```

---

## Determine Current User

```sql
SELECT current_user;
```

---

## Determine Current Database

```sql
SELECT current_database();
```

---

## List Databases

```text
\l
```

---

## List Roles and Privileges

```text
\du
```

---

## Exit PostgreSQL

```text
\q
```

---

# 13. PostgreSQL Privileges

## Superuser

Provides extremely broad PostgreSQL administrative privileges.

A normal application account generally should NOT require Superuser access.

---

## Create Role

Allows the account to create/manage PostgreSQL roles.

---

## Create DB

Allows creation of databases.

---

## Replication

Allows use of PostgreSQL replication functionality.

---

## Bypass RLS

Allows the account to bypass:

```text
Row-Level Security
```

RLS can restrict which rows a database user is permitted to access.

---

# 14. Principle of Least Privilege

Least privilege means:

> Users, applications, and services should receive only the permissions required to perform their intended function.

Example:

Instead of:

```text
Application User
 |
 +-- SUPERUSER
 +-- CREATE ROLE
 +-- CREATE DATABASE
 +-- REPLICATION
 +-- BYPASS RLS
```

prefer something more like:

```text
Application User
 |
 +-- Connect to required database
 +-- Read required tables
 +-- Insert required records
 +-- Update required records
 |
 +-- NO unnecessary administrative permissions
```

---

# 15. Authentication vs Authorization

This distinction is extremely important.

## Authentication

Question:

> Who are you?

Examples:

- Username/password
- Certificate
- Token
- MFA

---

## Authorization

Question:

> What are you allowed to do?

Examples:

- Read data
- Modify records
- Create users
- Delete data
- Execute administrative commands

---

## Lab Example

PostgreSQL:

```text
Authentication required     YES
Authorization restricted    NO
```

The user successfully authenticates but has excessive privileges.

Redis:

```text
Authentication required     NO
Authorization restricted    NO
```

This represents both an authentication and authorization problem.

---

# 16. Network Segmentation

Sensitive backend systems should normally only be reachable by systems with a legitimate requirement.

Example:

```text
User Workstations -------X-------> Database

Guest Network -----------X-------> Database

Internet ----------------X-------> Database

Application Server ----5432-----> PostgreSQL
```

Likewise:

```text
User Workstations -------X-------> Redis

Application Server ----6379-----> Redis
```

Network controls may include:

- Firewalls
- VLANs
- Security groups
- Network ACLs
- Host firewalls

---

# 17. Defense in Depth

Do not rely on a single security control.

Example:

```text
Network Segmentation
        +
Authentication
        +
Least Privilege
        +
Application Security
        +
Logging
        +
Monitoring
        +
Patching
```

If one control fails, others can still reduce the impact.

---

# 18. Open Port vs Vulnerability

This is an important analyst distinction.

Example:

```text
80/tcp OPEN
```

means:

> A service is accepting TCP connections on port 80.

It does NOT automatically mean:

> The system is vulnerable.

Likewise:

```text
5432/tcp OPEN
```

does not automatically mean PostgreSQL is vulnerable.

Further analysis is required.

---

# 19. Exposure vs Misconfiguration vs Vulnerability vs Risk

## Exposure

A service is reachable.

Example:

```text
TCP/5432 reachable from analyst network
```

---

## Misconfiguration

A service is configured in an insecure or inappropriate manner.

Example:

```text
Redis default user:
nopass
+@all
```

---

## Vulnerability

A weakness that may be exploitable.

A vulnerability may result from:

- Software flaws
- Insecure configurations
- Weak authentication
- Excessive privileges
- Missing patches

---

## Risk

Risk considers the potential consequences of a weakness.

Factors include:

- Likelihood
- Exploitability
- Exposure
- Asset value
- Business impact
- Existing controls

---

# 20. Evidence-Based Analysis

Security analysts should separate:

```text
Observation
Finding
Conclusion
```

Example:

### Observation

```text
TCP/6379 is open.
```

### Additional Evidence

```text
Redis responds without supplied credentials.
```

### Additional Evidence

```text
default user:
on
nopass
~*
+@all
```

### Finding

> Redis permits unauthenticated access using an overly permissive default account.

Do NOT jump directly from:

```text
6379 OPEN
```

to:

```text
Redis has been compromised.
```

There is no evidence supporting that conclusion.

---

# 21. Common Ports to Recognize

| Port | Service |
|---:|---|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 123 | NTP |
| 143 | IMAP |
| 161/162 | SNMP |
| 389 | LDAP |
| 443 | HTTPS |
| 445 | SMB |
| 514 | Syslog |
| 636 | LDAPS |
| 1433 | Microsoft SQL Server |
| 1521 | Oracle Database |
| 3306 | MySQL / MariaDB |
| 3389 | RDP |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 8080 | Alternate HTTP |

---

# 22. Lab 01 Commands Learned

## Network Identification

```bash
ip addr
ip route
hostname -I
```

## Host Discovery

```bash
nmap -sn <network>
```

## Basic Port Scan

```bash
nmap <target>
```

## Service Detection

```bash
nmap -sV <target>
```

## Specific Port

```bash
nmap -p <port> <target>
```

## All TCP Ports

```bash
nmap -p- <target>
```

## Targeted Service Detection

```bash
nmap -sV -p <port> <target>
```

## TCP Connectivity

```bash
nc -vz <host> <port>
```

## HTTP Analysis

```bash
curl -I http://<host>
```

## Redis

```bash
redis-cli -h <host> ping
redis-cli -h <host> INFO server
redis-cli -h <host> ACL WHOAMI
redis-cli -h <host> ACL GETUSER default
```

## PostgreSQL

```bash
psql -h <host> -U <username> -d <database>
```

Then:

```sql
SELECT version();
SELECT current_user;
SELECT current_database();
```

And:

```text
\l
\du
\q
```

---

# 23. CySA+ Analyst Workflow

Remember this workflow:

```text
Network Identification
        |
        v
Host Discovery
        |
        v
Port Discovery
        |
        v
Service Enumeration
        |
        v
Version Identification
        |
        v
Application Validation
        |
        v
Configuration Assessment
        |
        v
Security Finding
        |
        v
Risk Assessment
        |
        v
Remediation
```

---

# 24. Lab 01 Key Takeaways

1. An open port is not automatically a vulnerability.

2. Nmap can identify hosts, ports, services, and versions.

3. Application-specific tools provide deeper information than basic port scanning.

4. Multiple sources of evidence increase confidence.

5. Authentication and authorization are different controls.

6. A valid account can still be dangerous if it has excessive privileges.

7. Least privilege applies to users, applications, databases, and networks.

8. Sensitive backend services should be appropriately segmented.

9. Security findings should be supported by evidence.

10. Analysts should recommend remediation based on the underlying security-control failure.
