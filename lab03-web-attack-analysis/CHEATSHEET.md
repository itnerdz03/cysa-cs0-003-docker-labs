# Lab 03 Cheat Sheet
## Web Attack & HTTP Log Analysis
### CompTIA CySA+ CS0-003

This cheat sheet is a command and concept reference for Lab 03 and future web-log investigations.

============================================================
1. LAB COMMANDS
============================================================

Start:

    cd ~/cysa-labs/lab03-web-attack-analysis
    docker compose up -d

Status:

    docker compose ps

Logs:

    docker compose logs

Enter analyst container:

    docker exec -it cysa-lab03-analyst bash

Evidence:

    ls -lh /evidence
    wc -l /evidence/access.log

Stop:

    exit
    docker compose down

============================================================
2. VIEWING LOG FILES
============================================================

First 10 lines:

    head /evidence/access.log

First 20:

    head -n 20 /evidence/access.log

Last 10:

    tail /evidence/access.log

Entire file:

    cat /evidence/access.log

Interactive viewing:

    less /evidence/access.log

Inside less:

    Down Arrow   next line
    Up Arrow     previous line
    Space        next page
    b            previous page
    /text        search
    n            next match
    N            previous match
    g            beginning
    G            end
    q            quit

============================================================
3. HTTP ACCESS LOG ANATOMY
============================================================

Example:

    198.51.100.62 - - [25/Aug/2026:09:22:10 +0000] "POST /login HTTP/1.1" 302 0 "-" "python-requests/2.32.5"

Fields include:

    Source IP       198.51.100.62
    Timestamp       25/Aug/2026:09:22:10 +0000
    Method          POST
    URI             /login
    HTTP Version    HTTP/1.1
    Status          302
    Bytes           0
    Referrer        -
    User-Agent      python-requests/2.32.5

Always correlate multiple fields.

============================================================
4. HTTP METHODS
============================================================

GET
- Retrieve a resource.

Examples:

    GET /
    GET /products
    GET /account/profile

POST
- Submit data to the application.

Example:

    POST /login

HEAD
- Similar to GET but requests headers without the response body.
- Legitimate for metadata/resource checks.
- Also useful during reconnaissance.

OPTIONS
- Requests information about supported methods/capabilities.
- Legitimate, but can assist fingerprinting.

Important:

    HEAD or OPTIONS alone != malicious

Context determines significance.

============================================================
5. HTTP STATUS CODES
============================================================

200 OK
- Request successfully processed.
- Does NOT mean the request was benign.

301 Moved Permanently
- Permanent redirect.

302 Found / Redirect
- Client is redirected.
- Often appears in authentication workflows.

400 Bad Request
- Server rejected malformed/invalid request.

401 Unauthorized
- Authentication required or authentication failed.

403 Forbidden
- Server understood request but refused access.

404 Not Found
- Resource not found.

500 Internal Server Error
- Server/application encountered an error.
- Interesting when malformed input consistently triggers it.

============================================================
6. GET VS POST LOGIN WORKFLOW
============================================================

Common login sequence:

    GET /login       -> 200
    POST /login      -> 302
    GET /dashboard   -> 200

Interpretation:

    GET /login
       |
       v
    retrieve login form

    POST /login
       |
       v
    submit credentials

    302
       |
       v
    redirect

    GET /dashboard -> 200
       |
       v
    evidence consistent with successful authentication

A 302 alone does not universally prove successful authentication.

Correlate subsequent activity.

============================================================
7. GREP
============================================================

Search an IP:

    grep "198.51.100.62" /evidence/access.log

Search POST:

    grep '"POST ' /evidence/access.log

Search 401:

    grep ' 401 ' /evidence/access.log

Search 404:

    grep ' 404 ' /evidence/access.log

Search User-Agent/tool:

    grep -i "sqlmap" /evidence/access.log

Multiple patterns:

    grep -E "401|403|404|500" /evidence/access.log

Case insensitive:

    grep -i "python" /evidence/access.log

Count:

    grep -c ' 401 ' /evidence/access.log

============================================================
8. PIPES
============================================================

Pipe:

    |

Sends output from one command into another.

Example:

    grep ' 404 ' /evidence/access.log | wc -l

Concept:

    access.log
       |
       v
    grep 404
       |
       v
    matching events
       |
       v
    wc -l
       |
       v
    count

============================================================
9. AWK / SORT / UNIQ
============================================================

First field is source IP in this log format:

    awk '{print $1}' /evidence/access.log

Count requests by source:

    awk '{print $1}' /evidence/access.log | sort | uniq -c | sort -nr

Workflow:

    awk
     |
     v
    extract

    sort
     |
     v
    group

    uniq -c
     |
     v
    count

    sort -nr
     |
     v
    rank

============================================================
10. BASELINE NORMAL ACTIVITY
============================================================

Normal browsing can include:

    GET /
    GET /css/main.css
    GET /images/logo.png
    GET /products
    GET /products/42

Normal browser User-Agents may resemble:

    Mozilla/5.0 ... Chrome
    Mozilla/5.0 ... Safari
    Mozilla/5.0 ... Firefox
    Mozilla/5.0 ... Edge

Supporting resource requests such as CSS and images are normal.

Establish baseline before declaring anomalies.

============================================================
11. USER-AGENT ANALYSIS
============================================================

User-Agent identifies information presented by the HTTP client.

Examples:

    Mozilla/5.0 ...
    python-requests/2.32.5
    sqlmap/1.9

A User-Agent can be spoofed.

Therefore:

    suspicious User-Agent alone
        !=
    proof of malicious activity

But:

    suspicious User-Agent
       +
    suspicious requests
       +
    suspicious response patterns
        =
    stronger evidence

============================================================
12. CONTENT ENUMERATION
============================================================

Common targets:

    /admin
    /administrator
    /phpmyadmin
    /wp-admin
    /wp-login.php
    /.git/config
    /.env
    /backup.zip

This can indicate:

    reconnaissance
    content discovery
    sensitive-file discovery
    administrative-interface enumeration

Rapid sequential requests strengthen automation/scanning indicators.

============================================================
13. ROBOTS.TXT
============================================================

Request:

    GET /robots.txt

Not inherently malicious.

Legitimate search-engine crawlers use robots.txt.

However:

    robots.txt
       +
    admin paths
       +
    sensitive files
       +
    rapid requests

can support a reconnaissance assessment.

============================================================
14. .ENV SECURITY
============================================================

An exposed .env file may contain:

    database credentials
    API keys
    service credentials
    application secrets
    environment settings

Best defense:

Do not merely hide .env.

Do not expose it through the web document root.

============================================================
15. .GIT SECURITY
============================================================

An exposed .git directory may reveal:

    source code history
    repository configuration
    remote repository information
    application files
    sensitive historical data

Again, the goal is not simply making the path difficult to discover.

It should not be web-accessible.

============================================================
16. DIRECTORY ENUMERATION VS PATH TRAVERSAL
============================================================

Enumeration:

    /admin
    /.env
    /.git/config

The requester is checking known paths.

Path traversal:

    ../../etc/passwd

The requester attempts to move outside the intended application directory.

Do not confuse these concepts.

============================================================
17. URL ENCODING
============================================================

Common encodings:

    %20 = space
    %27 = '
    %2E = .
    %2F = /
    %28 = (
    %29 = )
    %3C = <
    %3D = =
    %3E = >

Decode with Python:

    python3 -c "import urllib.parse; print(urllib.parse.unquote('ENCODED_TEXT'))"

Example:

    python3 -c "import urllib.parse; print(urllib.parse.unquote('%3Cscript%3Ealert%281%29%3C%2Fscript%3E'))"

Result:

    <script>alert(1)</script>

============================================================
18. XSS INDICATORS
============================================================

Example payload:

    <script>alert(1)</script>

Encoded:

    %3Cscript%3Ealert%281%29%3C%2Fscript%3E

This indicates cross-site scripting testing.

Possible categories include reflected, stored, and DOM-based XSS, but access logs alone may not establish which occurred.

Important:

    XSS payload -> HTTP 200

does NOT prove JavaScript executed.

Additional evidence is required.

============================================================
19. SQL INJECTION INDICATORS
============================================================

Example:

    ' OR 1=1--

This contains SQL-style syntax and may indicate SQL injection testing.

Other indicators:

    single quotes
    AND
    OR
    ORDER BY
    UNION
    database error behavior
    true/false response differences

Do not conclude database compromise solely from a suspicious request.

============================================================
20. SQLMAP
============================================================

User-Agent:

    sqlmap/1.9

sqlmap is an automated SQL injection testing tool.

Strong evidence in Lab 03 comes from correlation:

    sqlmap User-Agent
       +
    SQL syntax
       +
    response changes
       +
    server errors

============================================================
21. BOOLEAN-BASED SQL INJECTION TESTING
============================================================

Baseline:

    /product?id=1
    -> 200 / 3201 bytes

Single quote:

    /product?id=1'
    -> 500 / 901 bytes

True condition:

    /product?id=1' AND 1=1--
    -> 200 / 3201 bytes

False condition:

    /product?id=1' AND 1=2--
    -> 200 / 1178 bytes

Logic:

    1=1 -> TRUE
    1=2 -> FALSE

If the application's output changes based on true versus false injected conditions, the parameter may be influencing a backend query.

Response size matters:

    TRUE  -> 3201
    FALSE -> 1178

Both return HTTP 200, yet the responses differ substantially.

This demonstrates why status code alone is insufficient.

============================================================
22. ORDER BY TESTING
============================================================

Observed pattern:

    ORDER BY 1 -> 200
    ORDER BY 2 -> 200
    ORDER BY 3 -> 500

This may help an attacker/tester infer the number of columns involved in an underlying SQL query.

For defensive analysis, recognize the pattern as SQL injection probing.

Do not needlessly reproduce offensive testing against unauthorized systems.

============================================================
23. PATH TRAVERSAL
============================================================

Encoded:

    %2E%2E%2F%2E%2E%2Fetc%2Fpasswd

Decoded:

    ../../etc/passwd

Purpose:

Attempt to escape the intended directory and access a filesystem resource.

In Lab 03:

    traversal attempt -> HTTP 400

This suggests rejection, not successful retrieval.

============================================================
24. AUTOMATED AUTHENTICATION ATTACK
============================================================

Lab 03 pattern:

    POST /login -> 401
    POST /login -> 401
    POST /login -> 401
    POST /login -> 401
    POST /login -> 401
    POST /login -> 401
    POST /login -> 302
    GET /dashboard -> 200

Supporting clue:

    python-requests/2.32.5

Interpretation:

Likely automated authentication attempts followed by apparent successful authentication.

Do not call Python requests malicious by itself.

Behavior provides the context.

============================================================
25. POST-AUTHENTICATION ACTIVITY
============================================================

Observed:

    GET /dashboard
    GET /account/profile
    GET /account/export

The export request returns:

    200 / 18422 bytes

Supported conclusion:

    Export functionality successfully returned a response.

Reasonable concern:

    Possible unauthorized data extraction.

Not proven from access log alone:

    Exact contents
    Sensitivity of data
    Confirmed data exfiltration

============================================================
26. ATTEMPT VS SUCCESS
============================================================

Always separate:

    ATTACK ATTEMPT

from:

    SUCCESSFUL EXPLOITATION

Examples:

XSS payload -> 200
- Attack attempt: yes
- XSS execution proven: no

Traversal -> 400
- Attack attempt: yes
- File retrieval proven: no

SQLi syntax -> 500
- SQLi probing: yes
- Database compromise proven: no

Repeated 401 -> 302 -> dashboard 200
- Authentication attack: yes
- Successful access: strongly supported

============================================================
27. RESPONSE SIZE ANALYSIS
============================================================

Status codes are only one data point.

Compare:

    HTTP status
    response bytes
    URI
    parameter values
    timestamps
    source
    User-Agent

Example:

    TRUE SQL condition  -> 200 / 3201
    FALSE SQL condition -> 200 / 1178

Same status, different content size.

This can reveal application behavior differences.

============================================================
28. EVENT CORRELATION
============================================================

Security conclusions become stronger when multiple indicators align.

Example:

    same source
       +
    repeated login failures
       +
    successful-looking redirect
       +
    dashboard access
       +
    account export
       =
    likely account compromise

Correlation beats isolated log interpretation.

============================================================
29. ALERT TRIAGE
============================================================

Ask:

1. Did the activity succeed?
2. What happened afterward?
3. Was sensitive information accessed?
4. Is there ongoing attacker access?
5. What is the potential business impact?
6. How confident are we?
7. What must be contained immediately?

Lab 03 priority example:

    1. 198.51.100.62
       Likely successful authentication and post-authentication activity

    2. 203.0.113.141
       Strong SQL injection vulnerability indicators

    3. 192.0.2.44
       Multiple web vulnerability probes; success not established

    4. 203.0.113.88
       Reconnaissance/content enumeration; no demonstrated sensitive access

============================================================
30. CIA TRIAD DURING TRIAGE
============================================================

Confidentiality:
- Unauthorized viewing/export of information
- Credential disclosure
- Sensitive-file exposure

Integrity:
- Unauthorized modification
- SQL injection altering data
- Account/configuration changes

Availability:
- Service disruption
- Resource exhaustion
- Application crashes
- Denial of service

Use potential impact when assigning priority.

============================================================
31. EVIDENCE PRESERVATION
============================================================

Preserve relevant:

    access logs
    application logs
    authentication logs
    WAF logs
    reverse proxy logs
    database audit logs
    system logs
    active session information
    EDR telemetry
    network evidence

Where appropriate:

    capture volatile evidence
    document timestamps
    hash evidence
    maintain chain of custody
    analyze copies instead of originals

============================================================
32. CONTAINMENT
============================================================

For likely account compromise:

    capture required volatile evidence
    terminate suspicious sessions
    revoke session tokens/cookies
    restrict or disable affected account
    reset credentials
    block confirmed malicious sources where appropriate
    hunt for related activity

Password reset alone may not invalidate an existing session.

Think:

    reset credential
       +
    revoke sessions/tokens

============================================================
33. SCOPE ANALYSIS
============================================================

Ask:

    Which account was compromised?
    Was the credential used elsewhere?
    Did the same source attack other accounts?
    What did the account access?
    What did /account/export return?
    Were other systems affected?
    Were tokens/keys created?
    Was persistence established?
    Was privileged access obtained?

============================================================
34. ERADICATION
============================================================

Potential actions:

    remove unauthorized persistence
    reset/rotate compromised credentials
    revoke unauthorized tokens/keys
    patch vulnerabilities
    correct insecure application configuration
    remove sensitive files from web-accessible locations

============================================================
35. RECOVERY
============================================================

Potential actions:

    restore account securely
    require MFA
    validate patches/configuration
    monitor affected account
    monitor source indicators
    increase logging/detection
    confirm normal operation

============================================================
36. LESSONS LEARNED / HARDENING
============================================================

Consider:

    MFA
    rate limiting
    progressive login delays
    intelligent lockout policy
    strong password policy
    session expiration
    session revocation
    WAF controls
    application input validation
    parameterized queries
    secure output encoding
    least privilege
    secure document root
    improved alert correlation

============================================================
37. ACCOUNT LOCKOUT CONSIDERATION
============================================================

Hard lockouts can create a denial-of-service opportunity.

Attackers may intentionally lock legitimate users out.

Alternatives/complements:

    rate limiting
    progressive delays
    MFA
    risk-based authentication
    intelligent thresholds
    alerting

============================================================
38. LEAST PRIVILEGE
============================================================

If a normal user account can export data far beyond what the user requires, that is an authorization/least-privilege problem.

Authentication asks:

    Who are you?

Authorization asks:

    What are you allowed to do?

A valid login does not justify unlimited access.

============================================================
39. QUICK COMMAND REFERENCE
============================================================

Browse evidence:

    less /evidence/access.log

Find source:

    grep "203.0.113.141" /evidence/access.log

Find errors:

    grep -E " 400 | 401 | 403 | 404 | 500 " /evidence/access.log

Count 401s:

    grep -c ' 401 ' /evidence/access.log

Find POST:

    grep '"POST ' /evidence/access.log

Find sqlmap:

    grep -i "sqlmap" /evidence/access.log

Count sources:

    awk '{print $1}' /evidence/access.log | sort | uniq -c | sort -nr

Decode URL:

    python3 -c "import urllib.parse; print(urllib.parse.unquote('ENCODED_TEXT'))"

============================================================
40. LAB 03 SOURCE SUMMARY
============================================================

10.30.40.21
- Normal browsing
- CSS/images/products
- HTTP 200 responses
- Browser User-Agent

10.30.40.35
- Normal-looking login
- POST /login -> 302
- GET /dashboard -> 200
- Later logout
- Safari User-Agent

203.0.113.88
- Content/sensitive-file enumeration
- Admin paths
- .git/config
- .env
- backup.zip
- HEAD and OPTIONS
- No demonstrated sensitive retrieval

198.51.100.62
- python-requests
- Six failed login attempts
- Apparent successful login
- Dashboard/profile access
- Account export
- Highest-priority incident

192.0.2.44
- Normal searches followed by:
- XSS test
- SQLi test
- Path traversal test
- Successful exploitation not established

10.30.40.61
- Normal browsing
- Home/about/contact

203.0.113.141
- sqlmap/1.9
- /product?id parameter
- Quote-triggered 500
- Boolean true/false response differences
- ORDER BY probing
- Strong SQL injection vulnerability indicators
- Database compromise not established

============================================================
41. FINAL ANALYST REMINDERS
============================================================

Do not ask only:

    "Was the request unusual?"

Ask:

    "What does the complete sequence show?"

Do not assume:

    200 = safe
    500 = successful exploit
    scanner = compromise
    failed login = attacker
    unusual User-Agent = malicious

Correlate:

    source
    time
    method
    URI
    status
    bytes
    User-Agent
    prior events
    subsequent events
    impact

Most important:

    Attack attempt != confirmed compromise.

Match your conclusion to the strength of your evidence.
