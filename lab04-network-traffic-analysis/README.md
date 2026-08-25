# Lab 04 - Network Traffic & PCAP Analysis
## CompTIA CySA+ CS0-003 Docker Labs

## Overview
Lab 04 teaches defensive packet-capture analysis using a synthetic PCAP containing normal and suspicious network activity. Students must discover the affected host, correlate DNS/HTTP/TCP evidence, identify command-and-control behavior, recognize internal reconnaissance, safely extract a transferred object, and make an evidence-based containment decision.

## Learning Objectives
- Validate PCAP evidence with capinfos.
- Use tshark to identify protocols, endpoints, and conversations.
- Establish a normal network baseline.
- Analyze DNS queries/responses and HTTP requests.
- Recognize periodic beaconing and decode Base64 DNS labels.
- Interpret TCP source/destination ports and flags.
- Distinguish connection attempts from established sessions.
- Identify command-and-control communications.
- Recognize SMB/SSH probing and possible lateral-movement preparation.
- Export HTTP objects and perform safe static inspection.
- Calculate SHA-256 hashes.
- Build an incident timeline and recommend containment.

## Scenario
The SOC receives an alert concerning unusual activity involving an internal workstation. Evidence is provided as:

    /evidence/lab04-traffic.pcap
    /evidence/README.txt

The analyst is not initially told which host is suspicious.

## Start
    cd ~/cysa-labs/lab04-network-traffic-analysis
    docker compose up -d
    docker compose ps
    docker exec -it cysa-lab04-analyst bash

## Validate Evidence
    ls -lh /evidence
    capinfos /evidence/lab04-traffic.pcap

Expected capture: 55 packets over approximately 120.2 seconds, Ethernet encapsulation, strict chronological order.

## Investigation Workflow
Validate capture -> Identify protocols -> Identify hosts -> Review conversations -> Establish baseline -> Investigate anomalies -> Analyze DNS/HTTP -> Correlate timing -> Inspect C2 traffic -> Check internal probes -> Extract artifact -> Build timeline -> Recommend containment

## Core Findings
The lab allows students to discover an internal workstation downloading a suspicious object, beginning periodic encoded DNS queries, communicating directly with the resolved C2 infrastructure, exchanging explicit beacon/command payloads, and subsequently probing internal SMB and SSH services.

Students must distinguish observations from conclusions. A SYN proves a connection attempt, not successful lateral movement. An HTTP object named update.bin was transferred, but the synthetic 23-byte artifact is not a complete real malware executable.

## Stop
    exit
    cd ~/cysa-labs/lab04-network-traffic-analysis
    docker compose down

## CySA+ Focus
Network traffic analysis, packet captures, DNS, HTTP, beaconing, C2, TCP flags, internal reconnaissance, lateral-movement indicators, evidence integrity, timeline construction, triage, and containment.
