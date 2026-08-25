# Lab 03 Instructor Guide
## Web Attack & HTTP Log Analysis
### CompTIA CySA+ CS0-003

## Purpose

Lab 03 develops analyst reasoning using synthetic HTTP access logs.

The lab should be taught as an investigation rather than a command-following exercise. Students should first describe what they observe, then learn the terminology and commands needed to validate their hypotheses.

The central teaching objective is correlation:

    individual event
        ->
    sequence
        ->
    context
        ->
    evidence-based conclusion
        ->
    priority
        ->
    response

## Prerequisites

Students should have basic familiarity with:

- Linux terminal navigation
- grep
- Basic IP addressing
- HTTP concepts
- Security event analysis

Labs 01 and 02 provide useful preparation but are not strictly required.

## Environment

Start:

    cd ~/cysa-labs/lab03-web-attack-analysis
    docker compose up -d

Verify:

    docker compose ps

Enter:

    docker exec -it cysa-lab03-analyst bash

Evidence:

    /evidence/access.log

Expected evidence line count:

    60

Stop:

    docker compose down

## Recommended Teaching Method

Do not reveal all suspicious IP addresses immediately.

Suggested sequence:

1. Have students inspect the first portion of the log.
2. Teach access-log structure.
3. Establish normal browsing behavior.
4. Introduce filtering with grep.
5. Investigate one suspicious source at a time.
6. Ask students to classify behavior before supplying terminology.
7. Separate attack attempts from evidence of success.
8. Finish with alert prioritization and incident response.

## Expected Normal Baseline

### 10.30.40.21

Normal browser activity:

- GET /
- GET /css/main.css
- GET /images/logo.png
- GET /products
- GET /products/42

All return 200.

Teaching point:
Browsers automatically retrieve supporting resources. Multiple GET requests are not inherently suspicious.

### 10.30.40.35

Normal-looking authentication sequence:

- GET /login -> 200
- POST /login -> 302
- GET /dashboard -> 200
- Later GET /logout -> 302

Teaching point:
A 302 alone does not prove successful authentication. The subsequent dashboard access strengthens the conclusion.

### 10.30.40.52 and 10.30.40.61

Additional normal browsing/background traffic.

Use these sources to reinforce baseline comparison.

## Suspicious Source 1 - 203.0.113.88

Expected classification:

    Web reconnaissance / content enumeration / sensitive-file discovery

Requests include:

- /robots.txt
- /admin
- /administrator
- /phpmyadmin
- /wp-admin
- /wp-login.php
- /.git/config
- /.env
- /backup.zip
- HEAD /
- OPTIONS /

Key teaching points:

1. robots.txt is not inherently malicious.
2. Admin and common application paths suggest enumeration.
3. .env may contain application secrets/configuration.
4. .git exposure can reveal repository/application information.
5. 404 means not found.
6. 403 means forbidden and should not automatically be interpreted as proof the file exists.
7. HEAD and OPTIONS are legitimate HTTP methods but may assist reconnaissance.
8. There is no clear evidence that sensitive data was successfully retrieved.

Expected severity:
Lower than sources with stronger evidence of successful compromise.

## Suspicious Source 2 - 198.51.100.62

Expected classification:

    Likely automated authentication attack resulting in apparent successful account access, followed by post-authentication activity and possible unauthorized data extraction.

Timeline:

09:22:01
    GET / -> 200

09:22:02
    GET /login -> 200

09:22:04 through 09:22:09
    Six POST /login requests -> 401

09:22:10
    POST /login -> 302

09:22:11
    GET /dashboard -> 200

09:22:15
    GET /account/profile -> 200

09:22:19
    GET /account/export -> 200 / 18422 bytes

User-Agent:

    python-requests/2.32.5

Key teaching points:

- Python requests is legitimate software; behavior makes it suspicious.
- Six failed attempts occur rapidly.
- The 302 followed by dashboard/profile access strongly supports successful authentication.
- /account/export is the most concerning post-authentication request.
- Access logs show that an export endpoint returned data but do not establish exactly what the response contained.
- Phrase the finding as possible data extraction rather than confirmed sensitive-data exfiltration.

Expected priority:
#1.

## Suspicious Source 3 - 192.0.2.44

Expected classification:

    Multi-technique web application vulnerability probing.

Initial normal-looking searches:

    q=router
    q=firewall

Suspicious requests decode to:

    <script>alert(1)</script>

Expected technique:
    Cross-site scripting (XSS) testing

Response:
    200 / 4188

Teaching point:
HTTP 200 does not prove script execution.

Second payload:

    ' OR 1=1--

Expected technique:
    SQL injection testing

Response:
    500 / 891

Teaching point:
An application error is concerning but does not prove successful SQL injection.

Third payload:

    ../../etc/passwd

Expected technique:
    Directory/path traversal

Response:
    400 / 622

Teaching point:
The request appears rejected. Successful retrieval is not demonstrated.

Expected priority:
Below likely account compromise and strong SQLi vulnerability indicators.

## Suspicious Source 4 - 203.0.113.141

Expected classification:

    Automated SQL injection probing with evidence suggesting a potentially injectable parameter.

User-Agent:

    sqlmap/1.9

Target:

    /product

Parameter:

    id

Sequence:

Baseline:

    id=1
    -> 200 / 3201

Single quote:

    id=1'
    -> 500 / 901

Boolean TRUE:

    id=1' AND 1=1--
    -> 200 / 3201

Boolean FALSE:

    id=1' AND 1=2--
    -> 200 / 1178

ORDER BY:

    ORDER BY 1 -> 200 / 3201
    ORDER BY 2 -> 200 / 3201
    ORDER BY 3 -> 500 / 901

Key teaching points:

1. %27 is an encoded single quote.
2. The quote causing a 500 suggests input may affect backend processing.
3. 1=1 is true.
4. 1=2 is false.
5. Different response sizes indicate different application behavior despite both returning 200.
6. This is consistent with Boolean-based SQL injection testing.
7. ORDER BY progression is commonly used to infer query structure/column count.
8. The evidence supports SQL injection probing and potential vulnerability.
9. The evidence does NOT establish database extraction or compromise.

Expected priority:
#2.

## Suggested Alert Priority

A defensible ranking is:

1. 198.51.100.62
2. 203.0.113.141
3. 192.0.2.44
4. 203.0.113.88

Rationale:

### #1 198.51.100.62

Strongest evidence of actual unauthorized access:

    failures
      ->
    apparent authentication success
      ->
    dashboard
      ->
    profile
      ->
    export

Potential confidentiality impact is immediate.

### #2 203.0.113.141

Strong evidence of active SQL injection testing and application behavior consistent with a vulnerability.

No confirmed database compromise.

### #3 192.0.2.44

Multiple vulnerability probes.

Some concerning responses, but successful exploitation is not established.

### #4 203.0.113.88

Reconnaissance/content enumeration.

No demonstrated sensitive retrieval.

Other rankings may be accepted if the student provides defensible evidence-based reasoning.

## Incident Response Discussion

For 198.51.100.62, expected recommendations include:

### Preservation

- Preserve access logs.
- Preserve authentication logs.
- Preserve application logs.
- Preserve WAF/reverse proxy logs.
- Preserve database audit logs.
- Capture relevant active session information.
- Document timestamps and analyst actions.
- Hash forensic evidence where appropriate.
- Maintain chain of custody if legal/regulatory requirements apply.
- Analyze copies where practical.

### Containment

- Terminate suspicious sessions.
- Revoke active session tokens/cookies.
- Restrict or disable the affected account as appropriate.
- Reset compromised credentials.
- Block confirmed malicious source infrastructure where appropriate.
- Search for related sessions and activity.

Teaching point:
A password reset alone may not invalidate existing session tokens.

### Scope

Determine:

- Which user account was compromised.
- Whether credentials were reused.
- Whether the source targeted other users.
- What dashboard/profile information was accessed.
- What /account/export returned.
- Whether additional systems were affected.
- Whether persistence or new tokens/keys were created.

### Eradication

- Remove unauthorized persistence.
- Revoke unauthorized credentials/tokens.
- Patch discovered vulnerabilities.
- Correct insecure application configuration.
- Remove sensitive resources from web-accessible locations.

### Recovery

- Restore legitimate account access securely.
- Require MFA where appropriate.
- Validate security fixes.
- Monitor the account and application.
- Increase detection coverage.

### Lessons Learned

Potential improvements:

- MFA
- Login rate limiting
- Progressive delays
- Risk-based authentication
- Session revocation capability
- Better failed-login/success correlation
- Least privilege
- Secure handling of .env/.git/backups
- Web application testing
- Improved WAF/SIEM detections

## Least Privilege Discussion

Ask students:

If a normal employee account can export every customer's information, what additional security failure exists?

Expected concepts:

- Excessive authorization
- Broken access control
- Violation of least privilege
- Potential authorization design failure

Teaching distinction:

Authentication:
    Who are you?

Authorization:
    What are you allowed to access/do?

Valid credentials do not justify excessive access.

## Common Student Mistakes

### Mistake 1
"HTTP 200 means the attack succeeded."

Correction:
200 means the HTTP request was successfully processed. It does not prove malicious payload execution.

### Mistake 2
"HTTP 500 means SQL injection succeeded."

Correction:
500 indicates an application/server error. It is an indicator worth investigating, not proof of exploitation.

### Mistake 3
"python-requests is malware."

Correction:
It is a legitimate Python HTTP library. Context and behavior make the activity suspicious.

### Mistake 4
"robots.txt means attacker."

Correction:
Legitimate crawlers request robots.txt. Correlate subsequent behavior.

### Mistake 5
"Requesting /.env is path traversal."

Correction:
That is sensitive-file/content discovery. Traversal uses constructs such as ../.

### Mistake 6
"The export proves sensitive data was stolen."

Correction:
The log supports successful access to export functionality and a returned response. Exact contents and confirmed sensitive-data exfiltration require additional evidence.

### Mistake 7
"Block the IP and the incident is over."

Correction:
Blocking one source does not remove compromised credentials, sessions, persistence, or determine scope.

## CySA+ Concepts Reinforced

- Log analysis
- Event correlation
- Indicators of compromise
- HTTP methods
- HTTP status codes
- Web application attacks
- Authentication attacks
- XSS
- SQL injection
- Path traversal
- Reconnaissance
- Alert triage
- Incident prioritization
- Evidence preservation
- Chain of custody
- Containment
- Eradication
- Recovery
- Least privilege
- MFA
- Attack-surface reduction

## Instructor Debrief

Students should leave the lab understanding that good security analysis requires calibrated conclusions.

Strong wording:

    "The source performed SQL injection probing."

Appropriately cautious wording:

    "Response behavior suggests the parameter may be vulnerable."

Unsupported wording:

    "The attacker stole the database."

Similarly:

Supported:

    "The account export endpoint returned 18,422 bytes after apparent unauthorized authentication."

Reasonable concern:

    "Possible unauthorized data extraction."

Not established:

    "Sensitive customer records were definitely exfiltrated."

The goal is evidence-based analysis rather than overstatement.

## Completion Standard

A student has successfully completed Lab 03 when they can:

- Explain the major HTTP fields.
- Identify normal baseline traffic.
- Correctly classify the four suspicious sources.
- Explain why 198.51.100.62 is highest priority.
- Explain the significance of true/false SQLi response differences.
- Distinguish enumeration from traversal.
- Distinguish attack attempts from confirmed compromise.
- Produce a reasonable incident-response plan.
