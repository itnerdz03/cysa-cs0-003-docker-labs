# Lab 04 Cheat Sheet
## Network Traffic & PCAP Analysis - CySA+ CS0-003

## PCAP Validation
    capinfos /evidence/lab04-traffic.pcap

## Protocol Hierarchy
    tshark -r /evidence/lab04-traffic.pcap -q -z io,phs

## Count IPs
    tshark -r /evidence/lab04-traffic.pcap -T fields -e ip.src -e ip.dst | tr '\t' '\n' | grep -v '^$' | sort | uniq -c | sort -nr

## Conversations
    tshark -r /evidence/lab04-traffic.pcap -q -z conv,ip

## Display Filters
Any host: ip.addr == 10.10.20.77
Source: ip.src == 10.10.20.77
Destination: ip.dst == 10.10.20.77
HTTP: http
DNS query: dns.flags.response == 0
DNS response: dns.flags.response == 1
Port: tcp.port == 445
AND: &&
OR: ||

## Common Fields
frame.time, frame.time_relative, ip.src, ip.dst, tcp.srcport, tcp.dstport, tcp.flags, dns.qry.name, dns.a, http.request.method, http.host, http.request.uri, http.user_agent, http.response.code, data.data

## Private IPv4
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16

## DNS Beaconing
Lab times: 29, 39, 49, 59, 69, 79 seconds.
Interval: ~10 seconds.
Parent domain: c2-lab.example.

Decode:
    echo "VALUE" | base64 -d

Decoded labels:
ws-station-77
beacon-01 through beacon-05

Base64 is encoding, not encryption.

## Suspicious HTTP Transfer
10.10.20.77 -> 203.0.113.50
Host: portal.example
URI: /downloads/update.bin
User-Agent: curl

curl is legitimate; context makes the transfer suspicious.

## C2 Resolution
c2-lab.example-related queries -> 198.51.100.200

## Source vs Destination Ports
10.10.20.77:56001 -> 198.51.100.200:4444
56001 = ephemeral source port
4444 = destination/service port in this evidence

## TCP Flags
0x0002 = SYN
0x0010 = ACK
0x0018 = PSH + ACK

Three-way handshake:
SYN -> SYN-ACK -> ACK

SYN only proves an attempt.

## Hex Decode
    echo "HEX_DATA" | xxd -r -p

Lab payloads:
BEACON host=WS-077 user=jsmith interval=10
CMD sleep 10
BEACON host=WS-077 status=alive

These strongly support C2 communications.

## Internal Reconnaissance
10.10.20.77 -> 10.10.20.25-.28:445 (SMB)
10.10.20.77 -> 10.10.20.25-.26:22 (SSH)

Only SYNs are present. Correct conclusion: internal service discovery/probing or preparation for lateral movement. Successful lateral movement is NOT demonstrated.

## Export HTTP Objects
    mkdir -p /evidence/http-objects
    tshark -r /evidence/lab04-traffic.pcap --export-objects http,/evidence/http-objects
    file /evidence/http-objects/*
    strings /evidence/http-objects/*
    sha256sum /evidence/http-objects/*
    xxd /evidence/http-objects/update.bin

Never execute unknown evidence.

## update.bin
Size: 23 bytes
Type: ASCII text
String: MZ...LAB_BINARY_DATA...
SHA-256:
959ca8f4ddb6710691fba89ee69a409e7cbab42fa800d208d1bb8c7e88bc80f3

MZ is associated with DOS/Windows PE headers, but this synthetic artifact is not a complete executable.

## Root Warning
A tshark warning saying it runs as root describes the analyst process inside Kali. It does NOT prove malware or WS-077 has root privileges.

## Timeline
~21.1s: update.bin download
~29s: encoded C2 DNS begins
29-79s: ~10-second DNS beaconing
DNS -> 198.51.100.200
~94s: TCP/4444 C2
~94.1s: BEACON host=WS-077 user=jsmith interval=10
~94.2s: CMD sleep 10
~104.1s: BEACON status=alive
~111+s: SMB then SSH probes

## Evidence-Calibrated Language
Good: "Host sent SYN packets to multiple TCP/445 targets."
Bad: "Host compromised four SMB servers."

Good: "Traffic strongly supports active C2."
Bad: "Every connection to port 4444 is malware."

Good: "update.bin is suspicious and precedes C2."
Bad: "update.bin is confirmed malware."

## Key Evidence
Affected workstation: 10.10.20.77 / WS-077
User identifier in payload: jsmith
Download host: portal.example / 203.0.113.50
C2 parent domain: c2-lab.example
C2 IP: 198.51.100.200
C2 port: TCP/4444
Internal targets: 10.10.20.25-.28
Services: SMB/445 and SSH/22

## Analyst Rule
Correlate WHO talked to WHOM, using WHAT protocol/port, WHEN, containing WHAT data, followed by WHAT behavior.
