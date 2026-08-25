# Lab 04 Instructor Guide
## Network Traffic & PCAP Analysis - CySA+ CS0-003

## Purpose
Teach unknown-PCAP triage and evidence correlation. Do not reveal the suspicious host initially.

## Expected Environment
Evidence: /evidence/lab04-traffic.pcap
Expected: 55 packets, ~120.2 seconds, Ethernet, strict time order.

## Teaching Order
Validate -> protocols -> hosts -> conversations -> baseline -> HTTP -> DNS -> periodicity -> Base64 -> DNS resolution -> C2 TCP -> payloads -> internal SYNs -> HTTP extraction -> hashing -> timeline -> containment.

## Protocol Findings
Application layer: DNS and HTTP.
Transport: TCP and UDP.

## Host Discovery
10.10.20.77 appears most frequently and should emerge as the primary investigative lead. Frequency alone is not proof.

## Suspicious Download
10.10.20.77 -> 203.0.113.50
Host: portal.example
URI: /downloads/update.bin
User-Agent: curl/8.15.0

Expected conclusion: unusual relative to browser baseline and worth investigating; curl itself is legitimate.

## DNS Beaconing
Times: 29, 39, 49, 59, 69, 79 seconds.
Interval: ~10 seconds.
Parent: c2-lab.example.

Labels decode:
d3Mtc3RhdGlvbi03Nw -> ws-station-77
YmVhY29uLTAx -> beacon-01
YmVhY29uLTAy -> beacon-02
YmVhY29uLTAz -> beacon-03
YmVhY29uLTA0 -> beacon-04
YmVhY29uLTA1 -> beacon-05

Preferred terminology: DNS beacon/check-in queries. Base64 is encoding.

## Resolution
C2-related names resolve to 198.51.100.200.

## Direct C2
10.10.20.77:56001 -> 198.51.100.200:4444
56001 is ephemeral; 4444 is destination.

0x0018 = PSH+ACK and is not malicious by itself.

Decoded payloads:
BEACON host=WS-077 user=jsmith interval=10
CMD sleep 10
BEACON host=WS-077 status=alive

This strongly supports active command-and-control.

## tshark Root Warning
"Running as user root/group root" describes the analyst tool inside Kali. It does not establish privilege on WS-077.

## Internal Reconnaissance
SMB SYNs:
10.10.20.25:445
10.10.20.26:445
10.10.20.27:445
10.10.20.28:445

SSH SYNs:
10.10.20.25:22
10.10.20.26:22

0x0002 = SYN. No SYN-ACK responses are present.

Supported: service discovery/probing or attempted lateral-movement preparation.
Not supported: successful SMB/SSH sessions or successful lateral movement.

## HTTP Artifact
Export with:
    tshark -r /evidence/lab04-traffic.pcap --export-objects http,/evidence/http-objects

update.bin:
23 bytes
ASCII text
MZ...LAB_BINARY_DATA...
SHA-256:
959ca8f4ddb6710691fba89ee69a409e7cbab42fa800d208d1bb8c7e88bc80f3

MZ is associated with PE headers, but this is deliberately synthetic and not a complete executable. Do not call it confirmed malware or a confirmed Windows executable.

## Expected Timeline
~21.1s suspicious HTTP download.
~21.2s object returned.
~29s first encoded C2 DNS.
29-79s periodic 10-second DNS queries.
DNS resolves C2 names to 198.51.100.200.
~94s direct TCP/4444.
~94.1s BEACON.
~94.2s CMD sleep 10.
~104.1s status=alive beacon.
~111+s internal SMB probes, then SSH probes.

## Expected Assessment
Traffic analysis identifies 10.10.20.77 as a likely compromised workstation. It downloads update.bin using curl, then begins periodic encoded DNS activity. The labels decode to workstation/beacon identifiers. The C2-related domain resolves to 198.51.100.200, after which direct TCP/4444 communication contains explicit BEACON and CMD payloads. This strongly supports active C2.

The host subsequently sends SYNs to several internal SMB and SSH services. Because no SYN-ACKs are observed, the capture supports internal reconnaissance/probing or attempted lateral-movement preparation but not successful lateral movement.

## Containment
The download alone merits investigation. Encoded periodic DNS materially raises concern. Once direct C2 payload exchange is observed, isolation should not be unnecessarily delayed. Other decision points can be accepted if well justified.

## Response
Preserve original PCAP, endpoint/EDR telemetry, DNS, proxy, firewall, authentication and relevant forensic evidence. Hash evidence.

Isolate 10.10.20.77, investigate process lineage and whether update.bin executed, hunt for the domain/IP/hash across the environment, inspect user jsmith activity, check internal targets, investigate persistence and credential access, and rotate credentials if compromise is supported.

## Common Mistakes
- curl = malware (false)
- Base64 = encryption (false)
- port 4444 always = malicious (false)
- 56001 is another service (false; ephemeral here)
- SYN proves lateral movement (false)
- MZ proves malware (false)
- tshark root warning proves endpoint privilege (false)
- weird DNS alone proves C2 (too strong without correlation)

## Completion Standard
Student can independently triage the PCAP, identify 10.10.20.77, explain the suspicious download, recognize 10-second DNS beaconing, decode labels, follow resolution to 198.51.100.200, decode C2 payloads, explain TCP flags/source ports, distinguish probing from successful lateral movement, extract/hash the artifact, construct the timeline, and justify containment.
