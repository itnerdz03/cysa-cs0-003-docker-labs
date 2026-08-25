# Getting Started

This guide explains how to prepare a Linux system and run the CySA+ Docker Labs.

---

# Requirements

Recommended minimum resources:

- 2 CPU cores
- 4 GB available RAM
- 20 GB free disk space
- Linux host or Linux virtual machine
- Docker Engine
- Docker Compose

More advanced labs may require additional RAM or CPU resources.

---

# Verify Docker

Check Docker:

```bash
docker --version
```

Check Docker Compose:

```bash
docker compose version
```

Verify Docker access:

```bash
docker ps
```

If Docker returns a permissions error, the current account may need access to the Docker group.

Example:

```bash
sudo usermod -aG docker $USER
```

Log out and back in after changing group membership.

---

# Download the Labs

Once the repository is published:

```bash
git clone <repository-url>
cd cysa-labs
```

---

# View Available Labs

```bash
ls
```

Example:

```text
lab01-network-discovery
lab01b-network-discovery-practical
docs
```

---

# Start a Lab

Enter the lab directory:

```bash
cd lab01-network-discovery
```

Deploy:

```bash
docker compose up -d
```

The first launch may take longer while Docker downloads required images.

---

# Check Lab Status

```bash
docker compose ps
```

---

# Access the Analyst Container

For labs using Kali:

```bash
docker exec -it <container-name> bash
```

For Lab 01:

```bash
docker exec -it cysa-lab01-kali bash
```

---

# Leave the Container

```bash
exit
```

Leaving the shell does not stop the container.

---

# Stop the Lab

From the lab directory:

```bash
docker compose down
```

This removes the lab containers and Compose network.

The lab configuration remains preserved.

---

# Rebuild the Lab

```bash
docker compose up -d
```

Docker will recreate the environment from `compose.yaml`.

---

# Reset a Lab

If a lab uses Docker volumes and you want a completely fresh environment:

```bash
docker compose down -v
docker compose up -d
```

Use this only when the lab documentation recommends it.

---

# Important Docker Concept

The `compose.yaml` file is the blueprint.

The running containers are disposable.

Conceptually:

```text
compose.yaml
     ↓
docker compose up -d
     ↓
Running Lab
     ↓
docker compose down
     ↓
Containers Removed
     ↓
compose.yaml remains
```

This makes the training environments reusable and portable.

---

# Student Workflow

Recommended process:

1. Read the lab README.
2. Read the Student Guide.
3. Use the Cheat Sheet as needed.
4. Deploy the environment.
5. Perform the investigation.
6. Document findings.
7. Shut down the lab.
8. Review the Instructor Guide after completion.

---

# Security

Never expose vulnerable training services directly to the public Internet.

The labs should remain inside controlled Docker networks unless a specific exercise explicitly requires otherwise.

---

# Troubleshooting

## Container does not start

Check:

```bash
docker compose ps
```

Then:

```bash
docker compose logs
```

---

## Validate Compose File

```bash
docker compose config -q
```

A successful validation normally produces no output.

Check the return code:

```bash
echo $?
```

Expected:

```text
0
```

---

## View Running Containers

```bash
docker ps
```

---

## View All Containers

```bash
docker ps -a
```

---

# Recommended Learning Method

The labs progress from:

```text
Guided
  ↓
Practical
  ↓
Challenge
```

Do not worry about memorizing every command during the first guided labs.

Focus first on understanding:

- Why the command is being used
- What evidence it provides
- What conclusions can be supported
- What conclusions cannot yet be supported
