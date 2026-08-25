# Lab 02 Cheat Sheet
## Linux Security Log Analysis
### CompTIA CySA+ CS0-003

This cheat sheet provides command references, log-analysis techniques, and security concepts used throughout Lab 02.

The goal is not to memorize every Linux command or `awk` expression.

The goal is to understand the workflow:

```text
Collect Evidence
      ↓
Filter Events
      ↓
Extract Important Fields
      ↓
Count / Group Events
      ↓
Correlate Events
      ↓
Build Timeline
      ↓
Determine Severity
      ↓
Recommend Response
```

---

# 1. Lab Environment

## Start Lab 02

From the Lab 02 directory:

```bash
cd ~/cysa-labs/lab02-security-log-analysis
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

Enter the Kali analyst workstation:

```bash
docker exec -it cysa-lab02-analyst bash
```

The prompt should resemble:

```text
root@analyst:/#
```

---

# 2. Evidence Location

The primary evidence file is:

```text
/evidence/auth.log
```

Verify the evidence directory:

```bash
ls -lh /evidence
```

Verify the evidence file:

```bash
ls -lh /evidence/auth.log
```

Count the number of lines:

```bash
wc -l /evidence/auth.log
```

For the original Lab 02 dataset:

```text
45 lines
```

---

# 3. Basic File Viewing Commands

## cat

Display the entire file:

```bash
cat /evidence/auth.log
```

### Use Case

Useful for small files.

### Warning

Avoid using `cat` on extremely large production logs because the entire file will be sent to the terminal.

---

## head

Display the beginning of a file:

```bash
head /evidence/auth.log
```

Display the first 20 lines:

```bash
head -n 20 /evidence/auth.log
```

---

## tail

Display the end of a file:

```bash
tail /evidence/auth.log
```

Display the last 20 lines:

```bash
tail -n 20 /evidence/auth.log
```

On a live Linux system, this is commonly used to follow a growing log:

```bash
tail -f /var/log/auth.log
```

`-f` means:

```text
follow
```

New entries are displayed as they are written.

---

# 4. Using less

For larger files:

```bash
less /evidence/auth.log
```

Useful controls:

```text
Up / Down Arrow    Move through file
Page Up            Previous page
Page Down          Next page
/word              Search forward
n                  Next search result
N                  Previous search result
g                  Beginning of file
G                  End of file
q                  Quit
```

Example search inside `less`:

```text
/Failed password
```

---

# 5. grep

`grep` searches text for matching patterns.

Basic syntax:

```bash
grep "pattern" filename
```

Example:

```bash
grep "Failed password" /evidence/auth.log
```

Think of it as:

```text
grep
  ↓
Find lines containing
  ↓
"Failed password"
  ↓
inside auth.log
```

---

# 6. Failed SSH Authentication

Find failed password attempts:

```bash
grep "Failed password" /evidence/auth.log
```

Count them:

```bash
grep "Failed password" /evidence/auth.log | wc -l
```

Expected Lab 02 result:

```text
12
```

---

# 7. Successful SSH Authentication

Find successful authentication:

```bash
grep "Accepted" /evidence/auth.log
```

This identifies events such as:

```text
Accepted password
Accepted publickey
```

To search only successful password authentication:

```bash
grep "Accepted password" /evidence/auth.log
```

To search only successful public-key authentication:

```bash
grep "Accepted publickey" /evidence/auth.log
```

---

# 8. Search by Username

Example:

```bash
grep "jsmith" /evidence/auth.log
```

This can reveal activity associated with the account including:

```text
Authentication failures
Successful authentication
Session creation
sudo activity
Session closure
```

Other examples:

```bash
grep "backupsvc" /evidence/auth.log
```

```bash
grep "mbrown" /evidence/auth.log
```

---

# 9. Search by IP Address

Example:

```bash
grep "198.51.100.24" /evidence/auth.log
```

This isolates events associated with a particular source.

Other examples:

```bash
grep "203.0.113.77" /evidence/auth.log
```

```bash
grep "192.0.2.91" /evidence/auth.log
```

---

# 10. Pipes

The pipe character is:

```text
|
```

A pipe sends the output of one command into another command.

Example:

```bash
grep "Failed password" /evidence/auth.log | wc -l
```

Conceptually:

```text
auth.log
   ↓
grep
   ↓
Failed-password events
   ↓
|
   ↓
wc -l
   ↓
Count
```

Pipes are extremely useful for security log analysis.

---

# 11. wc

`wc` means:

```text
word count
```

Count lines:

```bash
wc -l filename
```

Example:

```bash
wc -l /evidence/auth.log
```

Count failed authentication events:

```bash
grep "Failed password" /evidence/auth.log | wc -l
```

---

# 12. awk

`awk` is useful for extracting and manipulating fields.

Example:

```bash
awk '{print $1}' filename
```

This prints field 1.

For whitespace-separated log entries:

```text
$1    Field 1
$2    Field 2
$3    Field 3
...
```

---

# 13. NF in awk

`NF` means:

```text
Number of Fields
```

Therefore:

```text
$NF
```

means:

```text
last field
```

and:

```text
$(NF-1)
```

means:

```text
one field before the last field
```

Lab 02 uses:

```bash
awk '{print $(NF-3)}'
```

to extract source IP addresses from SSH authentication events.

---

# 14. Extract Failed Authentication Source IPs

Run:

```bash
grep "Failed password" /evidence/auth.log | awk '{print $(NF-3)}'
```

This produces source addresses from each failed authentication event.

Example output:

```text
203.0.113.77
203.0.113.77
203.0.113.77
198.51.100.24
198.51.100.24
192.0.2.91
```

---

# 15. sort

Sort output:

```bash
sort
```

Example:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | sort
```

Sorting identical values together allows `uniq` to process them.

---

# 16. uniq

Remove adjacent duplicate entries:

```bash
uniq
```

Count duplicate entries:

```bash
uniq -c
```

Important:

`uniq` normally works best after `sort`.

Example:

```bash
sort | uniq -c
```

---

# 17. Count Failed Authentication Attempts by Source IP

Use:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort | \
uniq -c
```

Expected Lab 02 result:

```text
5 198.51.100.24
2 192.0.2.91
5 203.0.113.77
```

---

# 18. Rank Results by Frequency

Use:

```bash
sort -nr
```

Options:

```text
-n    Numeric sorting
-r    Reverse order
```

This places the largest number first.

Complete command:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort | \
uniq -c | \
sort -nr
```

Expected result:

```text
5 203.0.113.77
5 198.51.100.24
2 192.0.2.91
```

---

# 19. Unique Values

`sort -u` sorts and removes duplicate values.

Example:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort -u
```

Expected failed-authentication sources:

```text
192.0.2.91
198.51.100.24
203.0.113.77
```

---

# 20. Valid vs Invalid SSH Users

SSH failure logs can have different formats.

## Existing User

Example:

```text
Failed password for jsmith from 198.51.100.24
```

The username appears immediately after:

```text
for
```

## Invalid User

Example:

```text
Failed password for invalid user admin from 203.0.113.77
```

The username occurs after:

```text
invalid user
```

Because these formats differ, extracting usernames using a single fixed field can produce incorrect results.

---

# 21. Extract Targeted Usernames

Lab 02 command:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{
    if ($9 == "invalid")
        print $11;
    else
        print $9
}'
```

Logic:

```text
IF field 9 contains "invalid"
    username is field 11
ELSE
    username is field 9
```

---

# 22. Count Authentication Failures by Username

Use:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{
    if ($9 == "invalid")
        print $11;
    else
        print $9
}' | \
sort | \
uniq -c | \
sort -nr
```

Expected Lab 02 result:

```text
5 jsmith
2 guest
1 test
1 postgres
1 oracle
1 administrator
1 admin
```

---

# 23. Extract Successful Authentication Sources

Use:

```bash
grep "Accepted" /evidence/auth.log | \
awk '{print $(NF-3)}'
```

Expected:

```text
10.20.30.41
10.20.30.15
198.51.100.24
10.20.30.52
```

Unique successful sources:

```bash
grep "Accepted" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort -u
```

---

# 24. Correlating Failed and Successful Sources

Failed sources:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort -u
```

Successful sources:

```bash
grep "Accepted" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort -u
```

Compare the results.

Lab 02 contains an important overlap:

```text
198.51.100.24
```

This source generated repeated authentication failures and subsequently successfully authenticated.

That correlation is more significant than an isolated failed login.

---

# 25. Search sudo Activity

Find all sudo events:

```bash
grep "sudo" /evidence/auth.log
```

Find sudo activity involving `jsmith`:

```bash
grep "sudo" /evidence/auth.log | grep "jsmith"
```

This is an example of chained filtering:

```text
All Logs
   ↓
sudo events
   ↓
jsmith events
```

---

# 26. Search Multiple Patterns

`grep -E` enables extended regular expressions.

Example:

```bash
grep -E "Failed password|Accepted" /evidence/auth.log
```

This displays authentication failures OR successful authentication.

The `|` inside the quoted regular expression means:

```text
OR
```

This is different from the shell pipe outside the quotes.

Compare:

```bash
grep -E "Failed|Accepted" auth.log
```

versus:

```bash
grep "Failed" auth.log | wc -l
```

---

# 27. Search a Time Window

Example:

```bash
grep -E "08:3[1-6]" /evidence/auth.log
```

This matches:

```text
08:31
08:32
08:33
08:34
08:35
08:36
```

Useful when building an incident timeline.

---

# 28. Lab 02 Suspicious Timeline

The primary suspicious activity is:

```text
08:31:42  Failed authentication for jsmith
08:31:44  Failed authentication for jsmith
08:31:47  Failed authentication for jsmith
08:31:51  Failed authentication for jsmith
08:31:55  Failed authentication for jsmith

08:32:02  Successful authentication for jsmith

08:33:17  sudo cat /etc/shadow

08:34:09  sudo find /home -type f

08:36:44  SSH session closed
```

Source:

```text
198.51.100.24
```

Target:

```text
jsmith
```

---

# 29. Session Duration

Suspicious authentication succeeded at:

```text
08:32:02
```

Session closed at:

```text
08:36:44
```

Duration:

```text
4 minutes 42 seconds
```

Short sessions can still result in significant compromise.

Do not assume that a short session means low impact.

---

# 30. Understanding /etc/shadow

The suspicious session executed:

```bash
sudo cat /etc/shadow
```

`/etc/shadow` contains protected local account authentication information.

It may contain:

```text
Usernames
Password hashes
Password-aging information
Password expiration information
Account password state
```

Ordinary users normally cannot read `/etc/shadow`.

Access to this file during suspicious activity may indicate:

```text
Credential Access
```

---

# 31. Understanding find

The suspicious session executed:

```bash
sudo find /home -type f
```

Breakdown:

```text
find        Search filesystem
/home       Begin searching under /home
-type f     Return regular files
```

This can identify files belonging to users.

Within suspicious post-compromise activity, this may represent:

```text
File Discovery
Data Discovery
User Data Enumeration
```

Context matters.

`find` itself is not malicious.

---

# 32. Understanding sudo

`sudo` allows an authorized user to execute commands with elevated privileges.

Example:

```text
USER=root
```

indicates the command was executed with root privileges.

Important:

```text
sudo activity ≠ automatically malicious
```

Compare:

```bash
sudo apt update
```

with:

```bash
sudo cat /etc/shadow
```

Both use elevated privileges, but their context and security significance are very different.

---

# 33. Legitimate vs Suspicious jsmith Sessions

## Earlier Session

Source:

```text
10.20.30.41
```

Authentication:

```text
Successful password authentication
```

Activity:

```bash
sudo apt update
```

This appears consistent with routine administrative activity.

---

## Later Session

Source:

```text
198.51.100.24
```

Activity:

```text
5 failed password attempts
        ↓
Successful authentication
        ↓
sudo cat /etc/shadow
        ↓
sudo find /home -type f
        ↓
Session closed
```

The complete sequence is highly suspicious.

---

# 34. Source Ports

Lab 02 includes source ports such as:

```text
44102
44107
44113
44120
44127
44134
```

These are client-side ephemeral source ports.

They do NOT mean the attacker accessed six different services.

The SSH server would normally be listening on destination:

```text
TCP/22
```

A connection can conceptually look like:

```text
198.51.100.24:44134
        ↓
srv-linux01:22
```

Source ports commonly change between connections.

---

# 35. Authentication Methods

Lab 02 demonstrates multiple authentication methods.

## Password

Example:

```text
Accepted password for jsmith
```

## Public Key

Example:

```text
Accepted publickey for backupsvc
```

Public-key authentication uses cryptographic keys rather than a traditional account password.

Analysts should pay attention to authentication method changes.

Unexpected authentication methods can be important indicators.

---

# 36. SSH Session Events

A successful authentication may be followed by:

```text
session opened
```

and later:

```text
session closed
```

These events help determine session duration and correlate subsequent activity.

---

# 37. Important Log Fields

When reading authentication logs, identify:

```text
Timestamp
Hostname
Process
Process ID
Event Type
Username
Source IP
Source Port
Authentication Method
Session Activity
```

Example:

```text
Aug 24 08:32:02 srv-linux01 sshd[1420]:
Accepted password for jsmith
from 198.51.100.24
port 44134
ssh2
```

Interpretation:

```text
Date:                 Aug 24
Time:                 08:32:02
Host:                 srv-linux01
Process:              sshd
PID:                  1420
Result:               Accepted
Authentication:       Password
Account:              jsmith
Source IP:            198.51.100.24
Source Port:          44134
Protocol:             SSH2
```

---

# 38. Common Authentication Patterns

## Account Enumeration

Example:

```text
admin
administrator
test
oracle
postgres
```

attempted from the same source.

This may indicate an automated scanner searching for valid accounts.

---

## Password Guessing / Brute Force

Repeated authentication attempts against the same account:

```text
jsmith
jsmith
jsmith
jsmith
jsmith
```

may indicate password guessing or brute-force activity.

---

## Failed Then Successful Authentication

Pattern:

```text
FAIL
FAIL
FAIL
FAIL
FAIL
SUCCESS
```

against the same account and source is especially important.

It may indicate:

```text
Successful password guessing
Account compromise
Credential compromise
```

Additional evidence should be analyzed before reaching a final conclusion.

---

# 39. Event Correlation

Security analysts rarely make decisions based on one log entry.

Instead correlate:

```text
Source IP
   +
Username
   +
Timestamp
   +
Authentication result
   +
Session activity
   +
Privileged commands
   =
Incident Context
```

Example:

```text
5 authentication failures
        +
same source
        +
same account
        +
successful authentication
        +
credential-related file access
        =
High-confidence suspicious activity
```

---

# 40. Why Context Matters

Consider:

```text
sudo
```

By itself:

```text
Not necessarily malicious
```

Consider:

```text
SSH login
```

By itself:

```text
Not necessarily malicious
```

Consider:

```text
cat /etc/shadow
```

By itself:

```text
Suspicious depending on role/context
```

But:

```text
Repeated failed SSH logins
        ↓
Successful login
        ↓
sudo
        ↓
/etc/shadow access
        ↓
File discovery
```

creates a much stronger incident story.

---

# 41. Potential Indicators of Compromise

Indicators in an authentication investigation may include:

```text
Repeated failed authentication
Unexpected source IP
Successful authentication after failures
Unexpected account usage
Privileged commands
Credential-file access
File enumeration
Unusual authentication method
Activity outside normal hours
Unexpected geographic origin
Multiple systems targeted
```

One indicator alone may not prove compromise.

Correlation increases confidence.

---

# 42. Incident Response Priorities

If this were a real incident, reasonable actions could include:

## Containment

```text
Disable or restrict compromised account
Terminate suspicious sessions
Block confirmed malicious sources when appropriate
Restrict affected systems
```

## Credential Security

```text
Reset affected credentials
Review password reuse
Rotate related credentials
Review privileged access
```

## Evidence Preservation

Preserve:

```text
Authentication logs
System logs
sudo logs
Shell history
Network logs
SIEM events
EDR telemetry
Relevant timestamps
Disk/memory evidence when required
```

Do not destroy useful evidence before understanding the scope of the incident.

---

# 43. Scope Analysis

Ask:

```text
Was jsmith used on other systems?

Did 198.51.100.24 access other hosts?

Were other credentials compromised?

Was /etc/shadow copied?

Were password hashes cracked?

Was persistence established?

Were files accessed?

Was data transferred?

Were additional accounts created?

Were SSH keys added?

Were scheduled tasks created?

Did privilege escalation occur elsewhere?
```

Containment is important, but determining scope is also critical.

---

# 44. SIEM Correlation Concept

A basic detection rule might look conceptually like:

```text
IF

multiple failed authentications

FROM
same source

AGAINST
same account

WITHIN
short time period

FOLLOWED BY
successful authentication

THEN
generate high-priority alert
```

This is more useful than generating a high-severity incident for every individual failed login.

---

# 45. False Positives

Failed authentication does not automatically mean an attack.

Possible legitimate causes include:

```text
User mistyped password
Expired credentials
Old stored credentials
Misconfigured service
Scheduled task with old password
Application using outdated credentials
User forgot password
```

Analysts must determine whether the observed pattern is consistent with legitimate behavior.

---

# 46. Useful grep Options

## Case-insensitive search

```bash
grep -i "failed" /evidence/auth.log
```

`-i` ignores capitalization.

---

## Show line numbers

```bash
grep -n "Failed password" /evidence/auth.log
```

---

## Extended regular expressions

```bash
grep -E "Failed|Accepted" /evidence/auth.log
```

---

## Invert match

Show lines that do NOT match:

```bash
grep -v "sshd" /evidence/auth.log
```

---

## Count matches

```bash
grep -c "Failed password" /evidence/auth.log
```

This is a shorter alternative to:

```bash
grep "Failed password" /evidence/auth.log | wc -l
```

---

# 47. Command Pipeline Reference

## Count failures

```bash
grep "Failed password" /evidence/auth.log | wc -l
```

## Count failures by source

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort | uniq -c | sort -nr
```

## Unique failed sources

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort -u
```

## Successful sources

```bash
grep "Accepted" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort -u
```

## User activity

```bash
grep "jsmith" /evidence/auth.log
```

## Source activity

```bash
grep "198.51.100.24" /evidence/auth.log
```

## sudo activity

```bash
grep "sudo" /evidence/auth.log
```

## User sudo activity

```bash
grep "sudo" /evidence/auth.log | grep "jsmith"
```

## Suspicious time window

```bash
grep -E "08:3[1-6]" /evidence/auth.log
```

---

# 48. Core Linux Log Analysis Workflow

Remember:

```text
grep
 ↓
FILTER

awk
 ↓
EXTRACT

sort
 ↓
GROUP

uniq -c
 ↓
COUNT

sort -nr
 ↓
RANK
```

Example:

```bash
grep "Failed password" /evidence/auth.log | \
awk '{print $(NF-3)}' | \
sort | \
uniq -c | \
sort -nr
```

---

# 49. CySA+ Analysis Mindset

Do not stop at:

```text
"There were 12 failed logins."
```

Ask:

```text
Who generated them?

Which accounts were targeted?

How frequently?

Over what period?

Did any authentication succeed?

Did the source change?

What happened after authentication?

Was privilege used?

Was sensitive information accessed?

What other systems may be affected?

What should be contained first?

What evidence should be preserved?
```

This converts raw logs into security analysis.

---

# 50. Lab 02 Key Findings

## Failed Authentication

Total:

```text
12
```

Sources:

```text
203.0.113.77     5
198.51.100.24    5
192.0.2.91       2
```

Target accounts:

```text
jsmith           5
guest            2
admin            1
administrator    1
test             1
oracle           1
postgres         1
```

---

## Successful Authentication Sources

```text
10.20.30.41
10.20.30.15
198.51.100.24
10.20.30.52
```

Accounts successfully authenticated:

```text
jsmith
backupsvc
jsmith
mbrown
```

---

# 51. Primary Finding

The highest-priority source is:

```text
198.51.100.24
```

Target:

```text
jsmith
```

Evidence:

```text
Repeated failed authentication
        ↓
Successful authentication
        ↓
Privileged command execution
        ↓
Access to /etc/shadow
        ↓
File discovery under /home
```

Assessment:

```text
Likely account compromise requiring incident response
```

---

# 52. Quick Exam Review

Know the purpose of:

```text
grep       Search/filter text
awk        Extract/process fields
sort       Sort results
uniq       Remove/count duplicate entries
wc -l      Count lines
head       Beginning of file
tail       End of file
less       Interactive file viewing
|          Pipe output between commands
grep -E    Extended regular expressions
grep -i    Case-insensitive search
sort -u    Unique sorted values
uniq -c    Count occurrences
sort -nr   Rank numerically highest-first
```

Know how to recognize:

```text
Failed authentication
Successful authentication
Password authentication
Public-key authentication
Invalid users
Account enumeration
Password guessing
Potential brute force
Successful compromise
Privileged activity
Credential access
File discovery
Session opening
Session closure
```

---

# 53. Analyst Reminder

Do not ask only:

> "What does this log entry mean?"

Ask:

> "What does this log entry mean in relation to the events before and after it?"

That is the difference between simply reading logs and performing security analysis.

---

# 54. Stop the Lab

Exit Kali:

```bash
exit
```

Stop Lab 02:

```bash
cd ~/cysa-labs/lab02-security-log-analysis
docker compose down
```

Verify:

```bash
docker compose ps
```

The environment is disposable and can be recreated with:

```bash
docker compose up -d
```

---

# Lab 02 Complete

Skills practiced:

- Linux authentication log analysis
- SSH log interpretation
- `grep`
- `awk`
- `sort`
- `uniq`
- Linux pipes
- Event counting
- IOC extraction
- Authentication correlation
- Timeline development
- Privileged activity analysis
- Credential-access identification
- Incident assessment
- Incident-response reasoning

These skills directly support defensive cybersecurity analysis and CompTIA CySA+ CS0-003 preparation.
