# Lab 04 Student Guide
## Network Traffic & PCAP Analysis - CySA+ CS0-003

## Mission
Analyze /evidence/lab04-traffic.pcap without initially knowing which host is suspicious.

## 1 - Validate
    capinfos /evidence/lab04-traffic.pcap

Record packet count, duration, timestamps, encapsulation, SHA-256, and time ordering.

## 2 - Protocols
    tshark -r /evidence/lab04-traffic.pcap -q -z io,phs

Identify application protocols and map Ethernet -> IPv4 -> TCP/UDP -> application.

## 3 - Hosts
    tshark -r /evidence/lab04-traffic.pcap -T fields -e ip.src -e ip.dst | tr '\t' '\n' | grep -v '^$' | sort | uniq -c | sort -nr

Determine which addresses are internal and which host appears most frequently. Frequency is a lead, not proof.

## 4 - Conversations
    tshark -r /evidence/lab04-traffic.pcap -q -z conv,ip

Investigate a host:
    tshark -r /evidence/lab04-traffic.pcap -Y "ip.addr == HOST"

## 5 - HTTP
    tshark -r /evidence/lab04-traffic.pcap -Y "ip.addr == 10.10.20.77 && http" -T fields -e frame.time -e ip.src -e ip.dst -e http.request.method -e http.host -e http.request.uri -e http.user_agent -e http.response.code

Identify destination, Host header, URI, User-Agent, and differences from normal browser traffic.

## 6 - DNS
    tshark -r /evidence/lab04-traffic.pcap -Y "ip.src == 10.10.20.77 && dns.flags.response == 0" -T fields -e frame.time_relative -e dns.qry.name

Look for unusual labels, common parent domains, and periodic timing.

Decode suspected Base64:
    echo "VALUE" | base64 -d

Base64 is encoding, not encryption.

## 7 - DNS Resolution
    tshark -r /evidence/lab04-traffic.pcap -Y 'dns.flags.response == 1 && dns.qry.name contains "c2-lab.example"' -T fields -e frame.time_relative -e dns.qry.name -e dns.a

Determine the resolved IP.

## 8 - C2 Conversation
    tshark -r /evidence/lab04-traffic.pcap -Y "ip.addr == 198.51.100.200" -T fields -e frame.time_relative -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e tcp.flags -e data.data

Decode hex:
    echo "HEX_VALUE" | xxd -r -p

Determine whether the remote endpoint sends commands back.

## 9 - New TCP Attempts
    tshark -r /evidence/lab04-traffic.pcap -Y "ip.src == 10.10.20.77 && tcp.flags.syn == 1 && tcp.flags.ack == 0" -T fields -e frame.time_relative -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport

Investigate TCP/445 (SMB) and TCP/22 (SSH).

    tshark -r /evidence/lab04-traffic.pcap -Y "ip.addr == 10.10.20.77 && (tcp.port == 445 || tcp.port == 22)" -T fields -e frame.time_relative -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e tcp.flags

Explain SYN versus SYN -> SYN-ACK -> ACK. Do not claim successful lateral movement without supporting evidence.

## 10 - Export HTTP Objects
    mkdir -p /evidence/http-objects
    tshark -r /evidence/lab04-traffic.pcap --export-objects http,/evidence/http-objects
    ls -lh /evidence/http-objects
    file /evidence/http-objects/*
    strings /evidence/http-objects/*
    sha256sum /evidence/http-objects/*
    xxd /evidence/http-objects/update.bin

Never execute an unknown artifact.

## 11 - Timeline
    tshark -r /evidence/lab04-traffic.pcap -Y "ip.addr == 10.10.20.77" -T fields -e frame.time_relative -e ip.src -e ip.dst -e _ws.col.Protocol -e tcp.dstport -e dns.qry.name -e http.request.uri

Build: suspicious download -> DNS beaconing -> resolution -> direct C2 -> payload exchange -> SMB/SSH probes.

## 12 - Containment
Decide when you have enough confidence to isolate the workstation. Explain evidence, confidence, risk of waiting, and what evidence you would preserve.

## Final Report
Include affected host, infrastructure, domains, download, DNS findings, C2 findings, internal reconnaissance, attempts vs successes, artifact hash, timeline, and recommended response.
