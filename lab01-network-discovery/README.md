# Lab 01 — Network Discovery & Service Analysis

## CompTIA CySA+ CS0-003 Docker Lab Series

**Difficulty:** Beginner / Guided  
**Lab Type:** Network Discovery and Security Analysis  
**Environment:** Docker Compose  
**Analyst Workstation:** Kali Linux

---

## Overview

Lab 01 introduces the basic workflow used by a cybersecurity analyst when investigating an unfamiliar network segment.

The student begins from a Kali Linux analyst container and progressively discovers hosts, identifies open ports, enumerates services, validates application connectivity, and investigates security configuration issues.

This lab intentionally contains security weaknesses for educational analysis.

---

## Learning Objectives

Students will practice:

- Linux network identification
- CIDR interpretation
- Host discovery
- TCP port scanning
- Full TCP port scanning
- Service enumeration
- Version detection
- Network connectivity testing
- HTTP response-header analysis
- Database service identification
- Authentication vs. authorization
- PostgreSQL role analysis
- Redis ACL analysis
- Least privilege
- Network segmentation
- Evidence-based security findings
- Remediation recommendations

---

## Lab Architecture

The environment contains:

- Kali Linux analyst workstation
- Apache HTTP server
- Nginx HTTP server
- PostgreSQL database
- Redis key-value store
- Isolated Docker bridge network

No container ports are intentionally published to the external host network.

---

## Requirements

Recommended host resources:

- Docker Engine
- Docker Compose
- 2+ CPU cores
- 4+ GB available RAM
- Approximately 5 GB free disk space

---

## Starting the Lab

From this directory:

```bash
docker compose up -d
