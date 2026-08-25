# CySA+ CS0-003 Docker Labs

Hands-on Docker-based cybersecurity labs designed to reinforce concepts from the CompTIA CySA+ CS0-003 exam.

The project uses small, disposable Docker Compose environments that can be deployed quickly, investigated, shut down, and recreated later.

The goal is to combine:

- Concept learning
- Guided hands-on practice
- Independent investigation
- PBQ-style challenge scenarios

without requiring a large permanent cyber range.

---

## Project Philosophy

Each topic progresses through increasing difficulty:

```text
Teach
  ↓
Guided Practice
  ↓
Independent Practice
  ↓
Challenge / PBQ
```

The early labs provide commands and explanations.

Later labs provide fewer hints and require the student to choose tools, interpret evidence, identify security findings, and recommend remediation.

---

# Quick Start

Enter a lab directory:

```bash
cd ~/cysa-labs/lab01-network-discovery
```

Start the environment:

```bash
docker compose up -d
```

Check status:

```bash
docker compose ps
```

Enter the Kali analyst container:

```bash
docker exec -it cysa-lab01-kali bash
```

When finished:

```bash
exit
docker compose down
```

The containers and temporary Docker network are removed, while the lab configuration remains available for future use.

---

# Lab Structure

Each lab may contain:

```text
compose.yaml
README.md
STUDENT-GUIDE.md
CHEATSHEET.md
INSTRUCTOR-GUIDE.md
```

## README.md

Overview, objectives, requirements, and startup instructions.

## STUDENT-GUIDE.md

Student-facing scenario and exercises.

## CHEATSHEET.md

Commands, concepts, protocols, and references introduced during the lab.

## INSTRUCTOR-GUIDE.md

Answer key, intentional findings, expected evidence, remediation, and teaching notes.

Students should avoid this file until completing the lab if they want to prevent spoilers.

---

# Current Labs

| Lab | Topic | Difficulty | Status |
|---|---|---|---|
| Lab 01 | Network Discovery & Service Analysis | Guided | Complete |
| Lab 01B | Network Discovery Practical | Independent | In Development |
| Lab 01C | Network Discovery Challenge | PBQ / Challenge | Planned |

---

# Planned Lab Series

## Foundations

- Lab 01 — Network Discovery & Service Analysis
- Lab 01B — Network Discovery Practical
- Lab 01C — Network Discovery Challenge

## Security Operations

- Lab 02 — Linux Security Log Analysis
- Lab 03 — Web Attack Analysis
- Lab 04 — DNS Investigation
- Lab 05 — Network Traffic Analysis

## Vulnerability Management

- Lab 06 — Vulnerability Scanning
- Lab 07 — CVSS & Risk Prioritization
- Lab 08 — Remediation Validation

## Incident Response

- Lab 09 — Credential Attack Investigation
- Lab 10 — Web Attack Investigation
- Lab 11 — Incident Investigation
- Lab 12 — Containment and Recovery

## Threat Hunting

- Lab 13 — IOC Investigation
- Lab 14 — PCAP Investigation
- Lab 15 — Threat Hunting

## Final Practical

- Lab 16 — SOC Investigation
- Lab 17 — CySA+ PBQ Challenge

---

# Concepts Covered

The series will reinforce topics such as:

- Network discovery
- Service enumeration
- Ports and protocols
- Security logging
- HTTP analysis
- Authentication
- Authorization
- Least privilege
- Network segmentation
- Vulnerability management
- CVSS
- Packet analysis
- DNS analysis
- IDS alerts
- Incident response
- Threat intelligence
- Threat hunting
- IOC analysis
- Remediation
- Evidence-based reporting

---

# Resource Model

The labs are intentionally designed as small disposable environments.

Typical workflow:

```text
docker compose up -d
        ↓
Complete Lab
        ↓
docker compose down
        ↓
CPU/RAM Released
        ↓
Configuration Preserved
```

Docker images may remain cached on disk, but stopped containers do not actively consume CPU or RAM.

---

# Security Warning

These labs intentionally contain insecure configurations.

Use them only on:

- Systems you own
- Networks you control
- Environments where you have explicit authorization

Do not expose intentionally vulnerable containers directly to the public Internet.

---

# Disclaimer

This project is an independent educational resource.

It is not affiliated with or endorsed by CompTIA.

CompTIA and CySA+ are trademarks of CompTIA, Inc.

The labs are intended to reinforce cybersecurity concepts and should not be treated as a replacement for official exam objectives, training materials, or documentation.

---

# License

This project is released under the MIT License.

See:

```text
LICENSE
```

for details.
