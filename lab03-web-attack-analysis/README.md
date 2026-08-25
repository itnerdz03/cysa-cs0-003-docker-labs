# Lab 03 - Web Attack & HTTP Log Analysis
## CompTIA CySA+ CS0-003 Docker Labs

## Overview

Lab 03 teaches web-server access-log analysis from a defensive security analyst perspective.

The analyst receives a synthetic HTTP access log containing a mixture of normal user activity, automated reconnaissance, authentication attacks, web application vulnerability probes, and post-authentication activity.

The objective is not simply to identify unusual strings. Students must correlate source IP addresses, HTTP methods, response codes, requested resources, User-Agent strings, timestamps, and response sizes to determine what occurred and how incidents should be prioritized.

## Learning Objectives

By completing this lab, students should be able to:

- Read common HTTP access-log fields.
- Distinguish GET, POST, HEAD, and OPTIONS requests.
- Interpret common HTTP response status codes.
- Establish a baseline of normal web activity.
- Identify content and sensitive-file enumeration.
- Recognize automated authentication attempts.
- Correlate repeated authentication failures with apparent successful authentication.
- Recognize indicators of cross-site scripting (XSS) testing.
- Recognize indicators of SQL injection (SQLi) testing.
- Recognize directory/path traversal attempts.
- Interpret URL-encoded request data.
- Use User-Agent strings as supporting evidence.
- Analyze response-size differences during suspicious requests.
- Distinguish an attack attempt from evidence of successful compromise.
- Prioritize multiple security alerts based on evidence and potential impact.
- Develop an initial incident-response plan.

## Lab Scenario

The SOC has received alerts regarding unusual HTTP activity against an organization's public web application.

You are the security analyst assigned to review the web access logs and determine:

1. What activity represents normal user behavior?
2. Which source IP addresses require investigation?
3. What attack techniques are being attempted?
4. Did any suspicious activity appear to succeed?
5. Which incident should receive the highest priority?
6. What containment and investigative actions should be recommended?

## Environment

The lab uses a disposable Kali Linux analyst container.

Primary evidence:

    /evidence/access.log

Scenario information:

    /evidence/README.txt

The analyst container includes:

- grep
- gawk
- coreutils
- less
- curl
- python3

## Start the Lab

From the Lab 03 directory:

    cd ~/cysa-labs/lab03-web-attack-analysis
    docker compose up -d

Check status:

    docker compose ps

View startup output:

    docker compose logs

Enter the analyst workstation:

    docker exec -it cysa-lab03-analyst bash

## Verify Evidence

Inside the analyst container:

    ls -lh /evidence
    wc -l /evidence/access.log
    head /evidence/access.log

Use less to browse the complete evidence file:

    less /evidence/access.log

Press q to exit less.

## Investigation Guidance

Students should begin by reading the log chronologically rather than immediately searching for known answers.

Recommended workflow:

    Understand log format
            |
            v
    Establish normal baseline
            |
            v
    Identify anomalies
            |
            v
    Isolate source IPs
            |
            v
    Correlate requests
            |
            v
    Determine attack technique
            |
            v
    Evaluate evidence of success
            |
            v
    Prioritize incidents
            |
            v
    Recommend response

## Major Concepts Covered

### HTTP Methods

GET
- Retrieves a resource.

POST
- Submits data to an application.

HEAD
- Requests response headers without the response body.

OPTIONS
- Requests information about supported HTTP methods/capabilities.

### Important HTTP Status Codes

200 - OK
301 - Moved Permanently
302 - Redirect/Found
400 - Bad Request
401 - Unauthorized
403 - Forbidden
404 - Not Found
500 - Internal Server Error

A successful HTTP response does not automatically mean activity is legitimate.

For example, a malicious request can receive HTTP 200.

## Security Activity Represented

The evidence contains examples of:

- Normal web browsing
- Normal authentication
- Content enumeration
- Administrative-interface probing
- Sensitive-file discovery
- Automated authentication attempts
- Apparent successful account compromise
- Possible unauthorized export activity
- XSS testing
- SQL injection testing
- Path traversal testing
- Automated SQL injection probing

## Important Analyst Principle

Do not classify an incident solely by the name of the attack.

Prioritize based on:

- Evidence of success
- Potential business impact
- Confidentiality risk
- Integrity risk
- Availability risk
- Post-compromise activity
- Scope
- Confidence in the evidence

An attempted SQL injection attack with no evidence of success may be lower priority than an authentication attack that resulted in access to an account and an export function.

## Stop the Lab

Exit the analyst container:

    exit

Stop and remove the running containers:

    cd ~/cysa-labs/lab03-web-attack-analysis
    docker compose down

The lab configuration remains preserved and can be recreated later with:

    docker compose up -d

## Safety

This lab contains synthetic evidence designed for authorized cybersecurity training.

Use offensive-security knowledge only against systems you own or have explicit authorization to test.

## Lab Completion

After completing Lab 03, students should be able to move from simply reading web logs to constructing an evidence-based security incident narrative.

The key question is no longer only:

    "What does this request mean?"

It becomes:

    "What does this request mean when correlated with the source,
     timestamp, response, surrounding activity, and resulting impact?"
