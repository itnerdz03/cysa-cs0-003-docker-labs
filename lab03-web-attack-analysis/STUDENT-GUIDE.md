# Lab 03 Student Guide
## Web Attack & HTTP Log Analysis
### CompTIA CySA+ CS0-003

## Mission

The SOC has received alerts about unusual HTTP activity against a public web application.

You are assigned to analyze:

    /evidence/access.log

Your job is to identify normal activity, suspicious sources, potential attack techniques, evidence of successful access, and appropriate incident priorities.

Do not assume every unusual request is malicious.

Do not assume HTTP 200 means a request was benign.

## Part 1 - Prepare the Lab

Start Lab 03:

    cd ~/cysa-labs/lab03-web-attack-analysis
    docker compose up -d

Verify:

    docker compose ps

Enter the analyst workstation:

    docker exec -it cysa-lab03-analyst bash

Verify evidence:

    ls -lh /evidence
    wc -l /evidence/access.log
    head /evidence/access.log

Browse the complete file:

    less /evidence/access.log

Press q to exit.

## Part 2 - Understand the Log Format

Identify the following fields in several entries:

- Source IP
- Timestamp
- HTTP method
- Requested URI
- HTTP version
- Status code
- Response size
- Referrer
- User-Agent

Example questions:

1. What does GET indicate?
2. What does POST indicate?
3. What does HTTP 200 mean?
4. What does HTTP 302 mean?
5. What is a User-Agent?
6. Why can response size be useful during an investigation?

## Part 3 - Establish Normal Activity

Review activity from internal-looking client addresses.

Identify examples of:

- Loading the home page
- Loading CSS/images
- Browsing products
- Visiting a login page
- Submitting a login
- Accessing a dashboard
- Logging out

Questions:

1. Which source appears to perform normal browsing?
2. Which source appears to perform a normal login?
3. What sequence suggests the login completed successfully?
4. What does the browser User-Agent tell you?

## Part 4 - Investigate 203.0.113.88

Isolate the source:

    grep "203.0.113.88" /evidence/access.log

Analyze:

- Requested paths
- Status codes
- Request timing
- HTTP methods
- Whether the behavior resembles human browsing

Questions:

1. Why might requests for /admin, /administrator, /phpmyadmin, /wp-admin, and /wp-login.php be significant?
2. Why are /.git/config, /.env, and /backup.zip sensitive targets?
3. What does 404 mean?
4. What does 403 mean?
5. What do HEAD and OPTIONS do?
6. Is there evidence that sensitive content was successfully retrieved?
7. How would you classify this activity?

## Part 5 - Investigate 198.51.100.62

Run:

    grep "198.51.100.62" /evidence/access.log

Determine:

- First observed activity
- Number of failed login attempts
- Time of apparent successful login
- User-Agent
- Post-authentication activity

Record:

    Attack start:
    Failed logins:
    Apparent successful login:
    Evidence of successful authentication:
    Post-authentication resources:
    Most concerning request:
    Incident classification:

Questions:

1. What does HTTP 401 indicate?
2. What does the later HTTP 302 suggest when followed by /dashboard returning 200?
3. Why is python-requests interesting?
4. Does the User-Agent alone prove malicious activity?
5. Why is /account/export important?
6. Can the access log prove what information was contained in the export?

## Part 6 - Investigate 192.0.2.44

Run:

    grep "192.0.2.44" /evidence/access.log

Compare the first two searches with the later searches.

Decode the suspicious URL-encoded values.

Useful Python example:

    python3 -c "import urllib.parse; print(urllib.parse.unquote('%3Cscript%3Ealert%281%29%3C%2Fscript%3E'))"

Investigate all suspicious q parameter values.

Questions:

1. Which request resembles XSS testing?
2. Which request resembles SQL injection testing?
3. Which request resembles path traversal?
4. What status code did each receive?
5. Does HTTP 200 prove XSS execution?
6. Does HTTP 500 prove SQL injection succeeded?
7. Does HTTP 400 suggest the traversal request was accepted or rejected?

## Part 7 - Investigate 203.0.113.141

Run:

    grep "203.0.113.141" /evidence/access.log

Identify:

- User-Agent
- Target endpoint
- Parameter being manipulated
- Response to a normal request
- Response after adding an encoded single quote
- Response to a true Boolean condition
- Response to a false Boolean condition
- ORDER BY behavior

Questions:

1. What tool is identified by the User-Agent?
2. What does %27 decode to?
3. Why is a 500 response after adding a quote significant?
4. Why compare 1=1 with 1=2?
5. Why does the difference between 3201 and 1178 response bytes matter?
6. What can ORDER BY testing reveal?
7. Is there evidence of SQL injection probing?
8. Is there enough evidence to claim database compromise?

## Part 8 - Alert Prioritization

Rank these sources from highest to lowest immediate priority:

    198.51.100.62
    203.0.113.141
    192.0.2.44
    203.0.113.88

For each source explain:

- Attack/activity type
- Evidence of success
- Potential impact
- Confidence level
- Why it belongs at that priority

Do not rank only by which attack name sounds most dangerous.

## Part 9 - Incident Response

For the highest-priority incident, develop a response plan covering:

### Evidence Preservation
- What logs should be preserved?
- What volatile information should be captured?
- Why should analysts work from copies?
- Why are hashes and chain of custody relevant?

### Containment
- What should happen to the affected account?
- Should active sessions/tokens be revoked?
- Should the source IP be blocked?
- What additional systems/accounts should be checked?

### Scope
- Which account was compromised?
- What resources were accessed?
- What did /account/export return?
- Was the same credential used elsewhere?

### Eradication
- Reset compromised credentials.
- Remove unauthorized persistence if discovered.
- Revoke unauthorized tokens or keys.
- Correct application weaknesses.

### Recovery
- Restore access securely.
- Require MFA where appropriate.
- Monitor the account.
- Validate security controls.

### Lessons Learned
Consider:

- Rate limiting
- MFA
- Session controls
- Authentication alerts
- Least privilege
- Secure handling of .env/.git/backups
- Web application testing
- Improved monitoring

## Final Student Report

Produce a short incident summary containing:

1. Normal activity observed
2. Suspicious sources
3. Attack techniques
4. Evidence supporting each conclusion
5. Evidence of success or lack of success
6. Priority ranking
7. Highest-priority incident timeline
8. Recommended response actions

## Key Rule

Attack attempt does not automatically equal successful compromise.

Your conclusions must match the strength of the evidence.
